# AstroLumina DockerCompose Wiki — Docker Infrastructure

Docker Compose infrastructure for AstroLumina across three environments — **development**, **staging** and **production**. Application images are pulled from GHCR (`ghcr.io/astrolumina-rise-n-shine`); this repo contains only orchestration: compose files, Traefik configs, env templates, image-tag pinning (`versions.env`) and the deploy workflow. The applications themselves live in the Frontend/API repos ([Frontend](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Frontend/wiki), [AstrologyAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AstrologyAPI/wiki), [PaymentAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki), [BookingAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-BookingAPI/wiki)).

## Pages

| Page | Purpose |
|---|---|
| [Environments](Environments) | Development / staging / production layout, Traefik routing, request flow |
| [Blue-Green](Blue-Green) | Per-color images, the 4-line live switch, rollback |
| [Operations](Operations) | Deploy workflow, runbooks, configuration reference, troubleshooting |

## Repository layout

```text
AstroLumina-DockerCompose/
├── development/          # 4 services, direct ports, no Traefik
│   ├── docker-compose.yml / .env.example / versions.env
├── staging/              # Traefik :80 + dashboard :8080 + blue/green stacks
│   ├── docker-compose.yml / .blue.yml / .green.yml
│   ├── traefik/traefik.yml + traefik/dynamic/routes.yml
│   └── .env.example / versions.env
├── production/           # Traefik :80 + :443 (TLS) + blue/green stacks
└── .github/workflows/    # ci.yml, deploy.yml (manual: env + versions)
```

Each environment directory is self-contained: `cd` into it and run `docker compose` there. The `.env` files are gitignored and contain secrets — never commit them.
