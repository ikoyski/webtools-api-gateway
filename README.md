# Webtools API Gateway 

Reactive edge gateway for the Webtools microservice ecosystem, built on **Spring Cloud Gateway** (WebFlux / Netty). It is the single public entry point: it authenticates callers with access tokens issued by the auth server, rate-limits (per client IP on public routes, per user on authenticated ones), routes to downstream services discovered through Eureka, and degrades gracefully when a service is down.

The gateway itself is small and holds no routes. **Route definitions, the token issuer settings, Redis settings and the server port all come from the Spring Cloud Config Server at startup** (see [Configuration](#configuration)).

## Features

| Capability | Implementation |
|---|---|
| Routing & service discovery | Spring Cloud Gateway + Netflix Eureka client (`lb://` URIs); routes defined in the Config Server |
| Authentication and authorization | `AuthenticationFilter` verifies RS256 tokens, issuer, configured resource audience and method-specific app scopes, then forwards trusted identity claims |
| Rate limiting | Redis-backed `RequestRateLimiter` using the `ipKeyResolver` bean (per client IP) |
| Resilience | Resilience4j circuit breaker; `/fallback/default` returns `503` with `Retry-After: 20` |
| Observability | Spring Boot Actuator, Micrometer Tracing (Brave bridge), Zipkin reporter |
| Externalized config | Spring Cloud Config client, imported as an `optional:` config source |

**Stack:** Java 21 · Spring Boot 3.4.2 · Spring Cloud 2024.0.0 · Spring Security OAuth2 JOSE (JWKS) · Maven (wrapper included)

## Architecture

```
                        ┌──────────────────────────────────────────┐
  Client ──HTTPS──▶ ─── │  webtools-api-gateway                    │
 (Cloudflare tunnel     │                                          │
  or direct)            │  1. ipKeyResolver  → Redis rate limiter  │
                        │  2. AuthenticationFilter (JWT)           │
                        │  3. Route → lb://<service> via Eureka    │
                        │  4. CircuitBreaker → /fallback/default   │
                        └───────┬───────────────┬──────────────────┘
                                │               │
                   Config Server (startup)   Eureka / Redis / Zipkin
```

### Request flow

1. **Rate limit**: `RateLimiterConfig.ipKeyResolver` keys requests by the `CF-Connecting-IP` header when present, otherwise by the TCP remote address (`unknown` if unavailable).
2. **Authentication and authorization** (routes that opt in): `AuthenticationFilter` verifies the RS256 signature, issuer and expiry. When configured for the route, it also requires the exact resource `aud` and method-specific scopes (`readScope` for GET/HEAD/OPTIONS; `writeScope` for other methods). It then replaces untrusted incoming headers with verified identity claims:
   - `X-User-Id` ← JWT `uid` (the central identity UUID; equal to `sub`)
   - `X-User-Email` ← JWT `email`
   - `X-User-Display-Name` ← JWT `name` when present
   - `X-User-Avatar-Url` ← JWT `picture` when present
   - `X-User-Scopes` ← JWT `scope` values

   Invalid tokens or audience mismatch get `401`; an authenticated token without the required method scope gets `403 insufficient_scope`.
3. **Routing**: the request is forwarded to the matching downstream service.
4. **Fallback**: if a route's circuit breaker trips, it forwards to `/fallback/default`:
   ```json
   { "status": 503, "error": "Service temporarily unavailable", "message": "Please try again in a few seconds." }
   ```
   with header `Retry-After: 20`.

> Downstream services should trust `X-User-Email` / `X-User-Id` **only** on routes protected by `AuthenticationFilter`, and should not be reachable except through the gateway. See [Security notes](#security-notes).

## Homelab MCP boundary

The Homelab Management MCP service is a separate resource server and is not routed through this API Gateway. Its public MCP endpoint is exposed through its own Cloudflare Tunnel origin, advertises its own OAuth protected-resource metadata, and validates the Homelab MCP audience and `homelab.read` scope. Its application also enforces a central Webtools identity UUID allowlist.

Do not add a Homelab MCP route, path rewrite or Gateway audience configuration as part of the Kanban MCP routing work. Change this boundary only through an explicit architecture decision that updates the Auth Server, Homelab MCP and deployment configuration together.

## Project structure

```
src/main/java/com/ikoyski/webtools/apigateway/
├── WebtoolsApiGatewayApplication.java     # Spring Boot entry point
├── config/RateLimiterConfig.java          # ipKeyResolver KeyResolver bean
├── controller/FallbackController.java     # /fallback/default (503 + Retry-After)
└── filter/AuthenticationFilter.java       # JWT gateway filter factory

src/main/resources/
├── application.yaml                       # default profile: local dev Config Server
├── application-homelab.yaml               # prod-pve Config Server
└── application-public.yaml                # public/Render Config Server from env vars

Dockerfile · docker-compose.yml            # image build; local Redis
Jenkinsfile · .github/workflows/maven.yml  # CI/CD
Deploy-webtools-api-gateway-private.yaml   # Kubernetes Deployment + Service
```

There are currently no unit or integration tests (`src/test` does not exist).

## Getting started

### Prerequisites

- JDK 21
- A reachable **Spring Cloud Config Server** that serves `webtools-api-gateway` config (routes, token issuer settings, port, Eureka and Redis settings)
- **Redis** for rate limiting (`docker compose up -d redis` starts one on `6379`)
- Eureka and Zipkin if you want discovery-based routing and tracing locally

### Build and run

```bash
./mvnw clean verify          # build + (no) tests; also re-sorts pom.xml
./mvnw spring-boot:run       # run with the default profile
java -jar target/webtools-api-gateway-0.0.1-SNAPSHOT.jar   # run the packaged jar
```

With no profile set, the gateway looks for a Config Server at `http://localhost:8089` using `user` / `password`. Because the import is `optional:`, the app still starts if the server is unreachable, but it will then have **no routes and no token issuer settings** and will fail on startup when the JWT decoder is created (the `security.oauth2.issuer` and `security.oauth2.jwk-set-uri` properties are required).

## Configuration

### Profiles

| Profile | Config Server URL | Credentials |
|---|---|---|
| *(default)* | `http://localhost:8089` | `user` / `password` (local development on dev-pve only; Config Server import is restricted to the `default` profile) |
| `homelab` | `http://webtools-config-server:8189` | `SPRING_CLOUD_CONFIG_USERNAME` / `SPRING_CLOUD_CONFIG_PASSWORD` from production Compose |
| `public` | `$CONFIG_SERVER_URL` | `$CONFIG_USER` / `$CONFIG_PASSWORD` (Render/public deployment) |

The production Dockerfile activates `homelab` and loads `application-homelab.yaml`. The Render-specific `Dockerfile.render` activates `public` and loads `application-public.yaml`.

```bash
export CONFIG_SERVER_URL=https://config.example.internal
export CONFIG_USER=...
export CONFIG_PASSWORD=...
./mvnw spring-boot:run -Dspring-boot.run.profiles=public
```

### Properties expected from the Config Server

| Property | Used by | Notes |
|---|---|---|
| `security.oauth2.issuer` | `JwtDecoderConfig` | **Required.** Issuer the tokens must carry in `iss`, for example `https://auth.ikoyski.top`. |
| `security.oauth2.protected-resource` | `OAuthMetadataController` | Optional. Public URL of the MCP resource, for example `https://api.ikoyski.top/kanban-mcp/mcp`. When set, the gateway serves its OAuth protected-resource metadata (RFC 9728) at `/.well-known/oauth-protected-resource[/<resource path>]`. |
| `security.oauth2.scopes` | `OAuthMetadataController` | Optional, default `kanban.read,kanban.write`. Scopes advertised in that metadata. |
| `security.oauth2.jwk-set-uri` | `JwtDecoderConfig` | **Required.** Where to fetch the auth server's public keys, for example `http://<auth host>:8084/oauth2/jwks` (internal) or `https://auth.ikoyski.top/oauth2/jwks`. Fetched lazily and cached; the gateway starts even if the auth server is down. |
| `server.port` | Netty | Not set in this repo. Kubernetes manifest assumes **8190**. |
| `spring.cloud.gateway.routes[*]` | Gateway | Route definitions |
| `eureka.client.*` | Discovery | Service registry location |
| `spring.data.redis.*` | Rate limiter | Redis connection |
| `management.zipkin.tracing.endpoint`, `management.tracing.sampling.probability` | Tracing | Zipkin export |

### Example route

Routes live in the Config Server's `webtools-api-gateway*.yaml`. A typical protected route looks like:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: kanban
          uri: lb://webtools-kanban
          predicates:
            - Path=/api/kanban/**
          filters:
            - AuthenticationFilter                 # JWT check, sets X-User-* headers
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@ipKeyResolver}"
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
            - name: CircuitBreaker
              args:
                name: kanbanCB
                fallbackUri: forward:/fallback/default
```

(Service name, path and limits above are illustrative; the real values are in the Config Server.)

A public route simply omits `AuthenticationFilter`. For every protected application route, configure its own exact resource audience and read/write scopes. Example for Kanban:

```yaml
          filters:
            - name: AuthenticationFilter
              args:
                audience: https://api.example.com/kanban-backend
                readScope: kanban.read
                writeScope: kanban.write
            # rate limiter and circuit breaker follow
```

The audience must exactly match the resource URI assigned to the Kanban OAuth client in the Auth Server. Use different audience and scope names for each application (for example, Ipon uses `ipon.read` / `ipon.write`). For an MCP route, also configure `resourceMetadata` so a 401 challenge tells MCP clients where the authorization server is.

## Docker

```bash
./mvnw clean package -DskipTests
docker build -t ikoyski/webtools-api-gateway:latest .
```

The production homelab container is launched through the Compose service in `myhomelab/pve/prod-pve`, which provides the Config Server credentials, remote `homelab` profile and shared Docker network. Do not run the homelab image with only the public-profile `CONFIG_SERVER_URL` variables. For Render, use `Dockerfile.render` and the `public` profile.

- The production image (`eclipse-temurin:21-jre-jammy`) copies `target/*.jar` and runs with `-Dspring.profiles.active=homelab`. It loads `application-homelab.yaml`; production Compose supplies Config Server credentials and selects the remote `homelab` profile. The Render-specific `Dockerfile.render` remains on `public`.
- The Dockerfile `EXPOSE`s `8080`, but the actual listening port is whatever `server.port` the Config Server provides (the Kubernetes manifest uses `8190`). Publish the port that matches your config.
- `docker-compose.yml` only provides Redis (`redis:7-alpine` on `6379`); it does not run the gateway.

## CI/CD

**GitHub Actions** (`.github/workflows/maven.yml`): on push or pull request to `master`, sets up JDK 21 and runs `mvn -B clean verify`. Docker Hub login and image build/push run only on pushes to `master`, publishing `ikoyski/webtools-api-gateway:latest`. Requires the `DOCKER_USERNAME` and `DOCKER_PASSWORD` secrets.

**Jenkins** (`Jenkinsfile`): checks out `master`, runs `mvn clean install`, builds and pushes the same `:latest` image, then copies `Deploy-webtools-api-gateway-private.yaml` to the Kubernetes host over SSH and runs `kubectl apply -f`. Requires the Jenkins credentials `Dockerhub-Credentials`, `K8s-Host-IP` and `K8s-Host-User-With-Key`.

**Kubernetes** (`Deploy-webtools-api-gateway-private.yaml`): a single-replica Deployment (`imagePullPolicy: Always`) and a `NodePort` Service, both on port `8190`. There are no probes, resource limits, or env vars in the manifest; `CONFIG_SERVER_URL`, `CONFIG_USER` and `CONFIG_PASSWORD` must be provided to the pod some other way (cluster-level config, or add them to the manifest via a Secret).

## Observability

- Actuator endpoints are exposed according to the Config Server's `management.*` settings.
- Traces are exported to Zipkin through Brave.

## Security notes

- **Spoofable client IP.** `ipKeyResolver` trusts the `CF-Connecting-IP` header unconditionally. That is safe only when the gateway is reachable exclusively through Cloudflare (e.g. a Cloudflare tunnel). If it is reachable directly, a client can rotate that header to evade rate limits.
- **Identity headers on unprotected routes.** Only routes with `AuthenticationFilter` overwrite `X-User-*`. On other routes, client-supplied values pass through untouched. Do not rely on them there.
- **Configure route authorization.** The new audience and scope checks are opt-in route arguments for backwards compatibility. A protected application route is not isolated by audience/scope until its private Config Server route supplies `audience`, `readScope` and `writeScope`. Do not leave first-party application routes without these values.
- **Downstream exposure.** Services behind the gateway must not be directly reachable from untrusted networks, or the identity headers can be forged.
- **Secrets.** Config Server credentials must never be committed. There is no signing secret in the gateway: it only holds the auth server's public keys. The default profile's `user` / `password` is for local development only.
- **Token claims.** `uid` is the central identity UUID (same as `sub`), not an application-specific user ID. Email is required; name and picture are optional. A token missing uid/email, with a wrong issuer/signature/audience, or expired gets a `401`. Routes configured with read/write scopes return `403 insufficient_scope` when the required scope is absent.

## Homelab deployment context

This repository owns the reactive Webtools API Gateway. In the homelab it is the edge for the Kanban API and Kanban MCP paths, performs JWT/resource checks and routes to downstream services.

Private deployment owner: `ikoyski/myhomelab`, `pve/prod-pve/`; public ingress and local Caddy route are maintained there.

The application repository owns implementation and tests; the private homelab repository owns the deployment definition, host assignment, published ports, Caddy/Cloudflare routes, persistent volumes and operational runbooks. Read `ikoyski/myhomelab/docs/agent-start-here.md` and `docs/repository-catalog.md` there, then inspect the target guest's Compose/Caddy/configuration before operating. If you lack access to that private repository, do not infer private addresses, ports, routes, mounts, credentials or live health. Do not duplicate private allowlists, OAuth client details, tokens, certificates or host mappings into this repository.
