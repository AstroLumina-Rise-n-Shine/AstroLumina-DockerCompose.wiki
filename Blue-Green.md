# Blue-Green

Both application stacks (blue and green) **always run** — one color is LIVE, the other idle — each pinned to its own image tag (`*_BLUE_DOCKER_IMAGE_TAG` / `*_GREEN_DOCKER_IMAGE_TAG` in `<env>/versions.env`, tracked in git). Deploys go to the idle color only; the traffic switch is a **4-line edit** in `traefik/dynamic/routes.yml`, which Traefik reloads automatically (`watch: true`) — no restart, near-zero downtime.

```mermaid
flowchart TD
    START["New version released<br/>(fresh image tag in GHCR)"]
    DEPLOY["Deploy new tag to the IDLE color<br/>e.g. green is idle → update *-green"]
    HEALTH["Healthcheck the idle stack directly<br/>container IPs or internal curl"]
    DECIDE{"Green healthy?"}
    SWITCH["Flip the 4 × service: fields<br/>*-blue → *-green in routes.yml"]
    RELOAD["Traefik auto-reloads (watch: true)<br/>traffic moves to green"]
    VERIFY["Smoke-test public Host<br/>frontend + /api/* health"]
    KEEP["Keep blue running as instant rollback"]
    ROLLBACK["Flip back: *-green → *-blue"]

    START --> DEPLOY --> HEALTH --> DECIDE
    DECIDE -- "yes" --> SWITCH --> RELOAD --> VERIFY --> KEEP
    DECIDE -- "no" --> DEPLOY
    VERIFY -- "broken" --> ROLLBACK
```

## The live switch

The four fields (staging example; production is identical except host/TLS):

```yaml
service: astrology-blue # LIVE: change to astrology-green to switch
service: booking-blue   # LIVE: change to booking-green to switch
service: payment-blue   # LIVE: change to payment-green to switch
service: frontend-blue  # LIVE: change to frontend-green to switch
```

Rollback is the same edit in reverse — the old color keeps running until you take it down, so recovery is one edit away. The idle color keeps serving no traffic while it exists, which is what makes deploying to it safe.

Also worth knowing:

- Tags are **per color** — same value on both colors means both stacks run the current version; the automation bumps the idle color and flips traffic in one commit/PR.
- The routers stay in the file provider (`watch: true`); only the dashboard router uses the Docker provider in production.
- Verify after a switch with the health endpoints (see the [Operations](Operations) runbook commands).

## Who flips it

- Manually: edit the four `service:` lines in `<env>/traefik/dynamic/routes.yml` and save — Traefik picks it up.
- Automatically: the `Deploy` workflow (`deploy.yml`) reads the live color from `routes.yml`, bumps the idle color's tag in `versions.env`, and flips the router in the **same PR** — traffic moves when the merged state is applied on the host (see [Operations](Operations)).
- In CI: each app repo's `Promote Staging` workflow flips `staging/traefik/dynamic/routes.yml` identically while bumping `<SVC>_<IDLE>_DOCKER_IMAGE_TAG` in `staging/versions.env`.
