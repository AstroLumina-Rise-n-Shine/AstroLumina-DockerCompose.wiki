# Operations

## Deploy workflow (`deploy.yml`)

Single manual workflow (replaced the older `deploy-staging.yml` / `deploy-production.yml`), triggered via `workflow_dispatch`. Inputs: required `environment` (`development` / `staging` / `production`) plus four optional version texts (`frontend_version`, `astrology_version`, `booking_version`, `payment_version` — `X.Y.Z` or `latest`); **at least one must be set**, and only components with a version are touched.

```mermaid
flowchart LR
    OP["Operator (Actions tab)"] -->|"workflow_dispatch<br/>env + versions"| WF["deploy.yml"]
    WF --> BUMP["Bump tags + flip live<br/>(dev: plain tags;<br/>staging/prod: idle bump + traffic flip)"]
    BUMP --> PR["Branch push"]
    PR --> MERGE["Human merges to main"]
    MERGE --> APPLY["Apply on the env host<br/>compose pull + up -d"]
    APPLY --> LIVE["New version serves traffic<br/>(live was already flipped in the PR)"]
```

- Per-env logic: development replaces the four plain tags in `development/versions.env` in place; staging/production read the live color from `traefik/dynamic/routes.yml`, bump the **idle** color's tag and flip the router's `service:` field in the same commit (see [Blue-Green](Blue-Green)).
- No secrets are needed by the workflow (the same-repo `GITHUB_TOKEN` opens the PR); merge stays manual.
- After merge, apply on the env host (`compose pull + up -d` with the three `-f` files on staging/production); smoke-test after apply; rollback is a revert + re-apply.

## Runbook

```bash
# ── Development ─────────────────────────────────────────────
cd development
cp .env.example .env          # then fill in values
docker compose up --build -d
docker compose ps
curl http://localhost:${FRONTEND_SERVER_DC_PORT}
curl http://localhost:${ASTROLOGY_API_SERVER_DC_PORT}/health

# ── Staging / Production (Traefik + blue + green) ───────────
cd staging                    # or: production
cp .env.example .env          # then fill in values
docker compose -f docker-compose.yml \
               -f docker-compose.blue.yml \
               -f docker-compose.green.yml up -d
docker compose ps

# Verify routing
curl http://staging.dc.astrolumina.ro                            # staging (HTTP)
curl https://production.dc.astrolumina.ro/api/astrology/health   # production (HTTPS)

# Validate config without starting anything
docker compose config | grep -E "replicas|memory|cpus"
```

**Switch LIVE color** (staging example): edit the four `service:` fields in `staging/traefik/dynamic/routes.yml`, save, verify — no restart needed:

```bash
curl http://staging.dc.astrolumina.ro/api/astrology/health
curl http://staging.dc.astrolumina.ro/api/booking/health
curl http://staging.dc.astrolumina.ro/api/payment/health
curl http://staging.dc.astrolumina.ro
```

`refresh.sh` (repo root) is a local helper that runs `docker compose down` across the four app repos via Doppler — unrelated to server deploys. It is covered by CI (`shellcheck`, `bash -n`, plus a syntax check of `aliases`).

## CI (`ci.yml`)

Runs on every push and pull request: `yamllint` (1.38.0) over the three env dirs; `compose-validate` — full `${VAR}` interpolation check against the committed `.env.example` skeletons (`docker compose config --quiet`, with dummy ports injected for development); `shellcheck` (`--severity=warning`) + `bash -n` for `refresh.sh`; `trivy-config` misconfiguration scan (blocking on HIGH/CRITICAL, SARIF to the Security tab); and `gitleaks` v8.30.1 full-history secret scan with `.gitleaks.toml` allowlists.

## Configuration reference

- **Env files:** copy `<env>/.env.example` to `<env>/.env` and fill in values. Every app variable (service `*_SERVER_PORT`, shared `*_SERVER_DC_PORT`/`*_DC_DNS`/`*_K8S_PORT`/`*_K8S_DNS` endpoint pairs, `*_SENTRY_DSN`, Revolut Pay keys, R2/D1, Resend, CalCom, RapidAPI astrologer key, and the three frontend `_API_DC_URL` URLs) flows into the containers via `environment:`. `${VAR}` interpolation means a missing `.env` breaks `docker compose config` — that is expected, not a bug.
- **Image tags (`<env>/versions.env`, tracked in git):** the `*_DOCKER_IMAGE_TAG` values are config, not secrets — source of truth in git (4 vars in dev, 8 per-color vars in staging/production). They must be **deleted from Doppler** after a one-time copy, otherwise Doppler silently wins (process env beats `.env` file in compose interpolation; `doppler run` never deletes file vars, it only overlays its own). Local flow:

  ```bash
  set -a; source versions.env; set +a
  doppler run -- docker compose …
  ```

  Service-level `env_file` would **not** work for `image:` — interpolation happens at compose parse time, from process env. Server flow is unchanged: the deploy workflow pins explicit tags into the server `.env` via `sed`.
- **Production extra:** `TRAEFIK_DASHBOARD_AUTH` holds an `htpasswd`-generated `admin:<hash>` pair (keep the quotes in `.env`).
- **Networks:** one dedicated bridge per environment; blue, green and Traefik share it, so Traefik reaches backends by service name.
- **Only Traefik publishes ports** in staging/production. If an app service ever shows up under `ports:` there, that's a mistake — app services use `expose:`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `docker compose config` fails on missing variable | No `.env` file yet | Copy `.env.example` → `.env` and fill values |
| Container won't start | Image tag wrong / secret missing | `docker compose logs <service>` |
| 404 via Traefik, direct container OK | Router rule or `service:` typo in `routes.yml` | Check rules; Traefik dashboard `:8080` shows active routers |
| API gets `/api/astrology/...` unprefixed 404 | Missing `strip-*` middleware on router | Add `strip-astrology`/`strip-booking`/`strip-payment` |
| No HTTPS in production | ACME challenge failing | Check `/certs/acme.json` exists; port 80 reachable for `httpChallenge` |
| Dashboard asks for password (prod) | Expected — basic auth | Use credentials matching `TRAEFIK_DASHBOARD_AUTH` |
| CORS errors | `*_URL` / DNS vars mismatch | Align env URLs with the public host |
| Switch didn't take effect | Edited wrong file or indentation broke YAML | Validate YAML; confirm `watch: true` in `traefik.yml` |
