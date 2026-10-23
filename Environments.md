# Environments

Three environments, each a self-contained directory (`cd` into it and run `docker compose` there):

| Aspect | Development | Staging | Production |
|---|---|---|---|
| Compose files | `docker-compose.yml` | `docker-compose.yml` + `.blue.yml` + `.green.yml` | same as staging |
| Reverse proxy | None (direct ports) | Traefik `:80` + dashboard `:8080` | Traefik `:80` + `:443` + dashboard `:8080` |
| TLS | No | No (HTTP only) | Yes (Let's Encrypt `httpChallenge`) |
| Replicas | 1 | 3 per service | 3 per service |
| Network | `astrolumina-development` | `astrolumina-staging` | `astrolumina-production` |
| Host | `localhost` ports | `staging.dc.astrolumina.ro` | `production.dc.astrolumina.ro` |
| Dashboard | None | Open on `:8080` (`insecure: true`) | `dashboard.dc.astrolumina.ro` + basic auth |
| Deploy | Manual | `deploy.yml` (env + versions, branch + PR) | `deploy.yml` (env + versions, branch + PR) |

## Services

Images from GHCR; **only Traefik publishes ports** in staging/production — app services use `expose:` (container-network only):

| Service | Image (GHCR app name) | Container port | Dev publish | Staging/Prod |
|---|---|---|---|---|
| `frontend` | `astrolumina-frontend` | 80 | `${FRONTEND_SERVER_DC_PORT}:80` | `expose: 80` (Traefik only) |
| `astrology-api` | `astrolumina-astrologyapi` | 3031 | `${ASTROLOGY_API_SERVER_DC_PORT}:3031` | `expose: 3031` |
| `booking-api` | `astrolumina-bookingapi` | 3033 | `${BOOKING_API_SERVER_DC_PORT}:3033` | `expose: 3033` |
| `payment-api` | `astrolumina-paymentapi` | 3032 | `${PAYMENT_API_SERVER_DC_PORT}:3032` | `expose: 3032` |

Every service pulls on every start (`pull_policy: always`), restarts automatically (`restart: unless-stopped`), and has a `wget --spider` healthcheck (5m interval, 10s timeout, 3 retries, 40s start period).

Resource limits (staging/production, per README table): frontend 2 CPU / 2G RAM limited · 0.5 CPU / 512M reserved; each API 1 CPU / 1G limited · 0.125 CPU / 128M reserved. The development compose file currently pins smaller budgets (frontend 0.2 CPU / 64M, each API 0.3 CPU / 128M) — see `development/docker-compose.yml`.

> **Memory units:** this repo uses `G`/`M` (e.g. `memory: 2G`). Docker Compose interprets these as **1024-based** (2G = 2147483648 bytes — verified via `docker compose config`). This differs from Kubernetes, where `G`/`M` are decimal (1000-based) and you would need `Gi`/`Mi` for the same values.

## Traefik: static vs dynamic config

```mermaid
flowchart LR
    subgraph STATIC["Static config — traefik/traefik.yml<br/>(requires Traefik restart to change)"]
        EP["entryPoints<br/>staging: web :80<br/>prod: web :80 + websecure :443"]
        API["api.dashboard<br/>staging insecure: true<br/>prod insecure: false"]
        PROV["providers.file<br/>routes.yml, watch: true"]
        ACME["certificatesResolvers<br/>prod only: letsencrypt httpChallenge"]
    end
    subgraph DYNAMIC["Dynamic config — traefik/dynamic/routes.yml<br/>(auto-reload, no restart)"]
        MW["middlewares<br/>security-headers · compress<br/>rate-limit · strip-*"]
        RO["routers<br/>Host + PathPrefix rules"]
        SV["services<br/>*-blue and *-green loadBalancer URLs"]
    end
    STATIC --> DYNAMIC
    RO -->|"service: points to the LIVE color"| SV
    MW -->|"applied per router"| RO
```

| Setting | Staging `traefik.yml` | Production `traefik.yml` |
|---|---|---|
| Entrypoints | `web: :80` only | `web: :80` + `websecure: :443` |
| Dashboard API | `insecure: true` (open `:8080`) | `insecure: false` (via router + basic auth) |
| ACME resolver | None | `letsencrypt` (`httpChallenge` on `web`, storage `/certs/acme.json`) |
| Logs | JSON `traefik.log` + `access.log` | Same |

Production also stores the dashboard basic-auth pair in `TRAEFIK_DASHBOARD_AUTH` (generate with `htpasswd -nb admin PASSWORD`) and exposes the Docker provider only for that dashboard router.

## Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Traefik
    participant MW as Middleware chain
    participant S as LIVE backend (e.g. astrology-api-blue:3031)
    C->>T: GET staging.dc.astrolumina.ro/api/astrology/horoscope
    T->>T: Router match: Host + PathPrefix(/api/astrology)
    T->>MW: 1. security-headers (OWASP headers + noindex)
    MW->>MW: 2. compress (gzip)
    MW->>MW: 3. rate-limit (100 avg / 50 burst / 1s)
    MW->>MW: 4. strip-astrology (remove /api/astrology prefix)
    MW->>S: GET /horoscope
    S-->>C: JSON response (via Traefik)
```

| Public path | Middleware strips | Backend receives |
|---|---|---|
| `/api/astrology/*` | `/api/astrology` | `http://astrology-api-<color>:3031/*` |
| `/api/booking/*` | `/api/booking` | `http://booking-api-<color>:3033/*` |
| `/api/payment/*` | `/api/payment` | `http://payment-api-<color>:3032/*` |
| `/` (everything else) | — | `http://frontend-<color>:80` |

## Networks

One dedicated bridge per environment (`astrolumina-development` / `-staging` / `-production`). Blue, green and Traefik share their environment's network, so Traefik reaches backends by service name (e.g. `http://frontend-blue:80` in staging/production; the README's sequence example uses the `:8080` port naming).
