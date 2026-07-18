# infra

Shared homelab infrastructure as a single Docker Compose stack: one Cloudflare Tunnel for public ingress, one Watchtower for continuous deployment — serving every app on the server.

## Overview

Every self-hosted app on my server needs two things that have nothing to do with the app itself: a way to be reached from the internet, and a way to get redeployed when CI publishes a new image. Instead of duplicating a tunnel connector and an updater inside each app's compose file, this repo runs exactly one of each and shares them with every stack on the host through a common Docker network. App stacks opt in with a single container label; the result is that a push to `main` in any app repo becomes a live deploy roughly two minutes later, with no inbound ports open on the server at all.

## What's in the stack

| Service | Image | Role |
|---|---|---|
| `cloudflared` | `cloudflare/cloudflared` | The one Cloudflare Tunnel connector fronting all apps. Token-authenticated; hostname → service routing is managed in the Cloudflare Zero Trust dashboard, not here. |
| `watchtower` | `nickfedor/watchtower` (maintained fork) | The one host-wide auto-updater. Polls every 120 s, updates only containers labelled `com.centurylinklabs.watchtower.enable=true`, and cleans up superseded images. |

Both services join the shared external `a3server` network, which the application stacks — [a3watch](https://github.com/chrisJuresh/dashboard), [which](https://github.com/chrisJuresh/which), [films](https://github.com/chrisJuresh/films), … — also attach to.

## How it works

```mermaid
flowchart LR
    subgraph Internet
        U[Users] --> CF[Cloudflare edge]
        CI[App repo CI] -->|push image| REG[(Image registry)]
    end
    subgraph "Home server — a3server network"
        CF <-->|outbound-only tunnel| T[cloudflared]
        T --> A1[app stack]
        T --> A2[app stack]
        W[watchtower] -->|poll every 120 s| REG
        W -.->|pull + recreate labelled containers| A1 & A2 & T
    end
```

- **Ingress**: `cloudflared` dials out to Cloudflare's edge, so the server exposes no inbound ports. Requests to public hostnames are routed down the tunnel to app containers by service name on the shared network.
- **Deploys**: Watchtower watches the registry, not the apps. Any container carrying the enable label — in any compose project on the host — gets pulled and recreated when its image changes (`--interval 120 --cleanup --label-enable`). That includes `cloudflared` itself, which is labelled so the tunnel connector stays current too.
- **Isolation of concerns**: app repos know nothing about the tunnel or the updater. Their entire contract with this stack is one label and one network name.

## Quick start

Prerequisites: Docker with the Compose plugin, a Cloudflare Tunnel (Zero Trust → Networks → Tunnels) with its token.

```sh
# 1. The shared network is external — create it once if it doesn't exist
docker network create a3server

# 2. Provide the tunnel token (the only secret; .env is gitignored)
cp .env.example .env   # then set TUNNEL_TOKEN=

# 3. Start
docker compose up -d
```

The stack fails fast with a clear error if `TUNNEL_TOKEN` is unset (`${TUNNEL_TOKEN:?…}` in `compose.yaml`).

To make one of your own containers auto-deploy, join it to `a3server` and label it:

```yaml
labels:
  - "com.centurylinklabs.watchtower.enable=true"
networks: [a3server]
```

## Configuration

| Setting | Where | Notes |
|---|---|---|
| `TUNNEL_TOKEN` | `.env` | Cloudflare tunnel token. Required; never committed (`.gitignore` blocks `.env` and backups). |
| Update interval | `compose.yaml` | `--interval 120` — seconds between registry polls; keeps deploys ~2 min behind CI. |
| Update scope | `compose.yaml` | `--label-enable` — only opted-in containers are touched. |
| Ingress rules | Cloudflare Zero Trust dashboard | Hostname → service mapping lives with the tunnel, not in this repo. |

## Design notes

- **One tunnel, one updater, host-wide.** Redeploying an app never tears down public ingress, and there's a single place to reason about update behaviour.
- **Watchtower manages containers via the Docker socket** (`/var/run/docker.sock`), which is the standard trade-off for this pattern: the updater effectively has root-equivalent control of the Docker host, so it runs unscoped but label-gated.
- **`--no-autoupdate` on cloudflared**: the connector's updates are delegated to Watchtower rather than having two competing update mechanisms.
- **Migration-safe**: this stack was extracted from an app repo using the same tunnel token, so the tunnel identity and ingress config carried over unchanged — only the container that runs it moved.

## Status

Personal homelab infrastructure, in active use. Small by design — the repo is a single well-commented `compose.yaml` plus its env template, and is only expected to change when the host's shared infrastructure does.
