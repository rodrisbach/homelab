# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack management

Each stack has its own `docker-compose.yml` and `.env` (gitignored). Always `cd` into the stack directory before running compose commands.

**Startup order:** start the `proxy` stack first — it creates the shared `proxy` Docker network that every other stack joins as `external`. The other stacks fail to start if that network does not exist.

```bash
# Proxy (start first)
cd proxy && docker compose up -d

# Monitoring
cd monitoring && docker compose up -d
cd monitoring && docker compose down

# Automation (n8n + Postgres)
cd automation && docker compose up -d

# Productivity (Actual Budget)
cd productivity && docker compose up -d

# Reload Prometheus config without restart
curl -X POST http://192.168.0.5:9090/-/reload
```

## Repository structure

```
homelab/
├── proxy/
│   ├── docker-compose.yml      # socket-proxy, Traefik, cloudflared; defines the `proxy` network
│   ├── .env                    # DATA_DIR, CF_DNS_API_TOKEN, TUNNEL_TOKEN (gitignored)
│   ├── .env.example
│   └── traefik/
│       ├── traefik.yml         # Static config: entrypoints, providers, ACME resolver
│       └── dynamic/
│           └── middlewares.yml # secure-headers middleware + dashboard router (hot-reloaded)
├── automation/
│   ├── docker-compose.yml      # n8n + Postgres
│   ├── .env                    # DATA_DIR, Postgres creds, N8N_ENCRYPTION_KEY (gitignored)
│   └── .env.example
├── productivity/
│   ├── docker-compose.yml      # Actual Budget
│   ├── .env                    # DATA_DIR (gitignored)
│   └── .env.example
└── monitoring/
    ├── docker-compose.yml      # All 6 monitoring services
    ├── .env                    # DATA_DIR, Grafana admin creds (gitignored)
    ├── .env.example
    ├── prometheus/
    │   ├── prometheus.yml      # Scrape configs — edit to add targets
    │   └── rules/alerts.yml   # Alert rules
    ├── alertmanager/
    │   ├── alertmanager.yml    # Routing config (Telegram receiver)
    │   └── secrets/            # telegram_bot_token (gitignored)
    ├── blackbox/
    │   └── blackbox.yml        # HTTP probe modules
    └── grafana/provisioning/   # Auto-loaded datasource + dashboard config
```

## Architecture notes

- **Traefik** (proxy stack) is the single ingress. Services opt in with `traefik.enable=true` labels and must join the external `proxy` network and set `traefik.docker.network=proxy`
- Traefik never mounts the Docker socket: it reads container labels through `socket-proxy` (`tcp://socket-proxy:2375`, containers read-only) over the internal-only `socket` network
- TLS: one wildcard cert for `*.home.rodrisbach.com` via Let's Encrypt DNS-01 on Cloudflare, stored at `proxy DATA_DIR/data/traefik/acme.json`
- Internal hostnames resolve via a public wildcard `*.home.rodrisbach.com` A record → `192.168.0.5` (DNS-only), so they only work on the LAN or over Tailscale (subnet router, no config in repo)
- **Public webhooks:** cloudflared runs a remotely managed Cloudflare Tunnel; `hooks.rodrisbach.com` → `http://traefik:8081` (the `tunnel` entrypoint, not published on the host). Only n8n's `/webhook/` and `/webhook-test/` paths are routed there; everything else on that entrypoint is a 404. The n8n UI is only on `websecure`
- Existing host ports (3000, 3001, 9090, ...) remain published alongside the Traefik routes
- **Node Exporter** uses `network_mode: host` — it is scraped via the host IP (`192.168.0.5:9100`), not by container name
- All other monitoring services communicate over the `monitoring` bridge network using container names as hostnames (e.g., `prometheus`, `cadvisor`, `alertmanager`). Prometheus also scrapes Traefik at `traefik:8082` over the `proxy` network
- Grafana data persists at `DATA_DIR/data/grafana`. Community dashboard JSONs go in `DATA_DIR/data/grafana/dashboards/` — Grafana auto-loads them every 30 seconds
- n8n stores data in Postgres (`automation` network only); `N8N_ENCRYPTION_KEY` must be backed up or stored credentials become unrecoverable
- Actual Budget stores everything (SQLite + budget files) in `productivity DATA_DIR/data/actual`; the server password is set on the first visit

## Alerting

- Rules live in `monitoring/prometheus/rules/alerts.yml` (groups: host, containers, targets, endpoints); Alertmanager sends everything to Telegram with `parse_mode: HTML`
- The bot token is read from `monitoring/alertmanager/secrets/telegram_bot_token` (gitignored, mounted at `/etc/alertmanager/secrets/`, must be mode 644 because Alertmanager runs as `nobody`)
- `ContainerDown` fires for any container seen in the last 24h that is not running now, so an intentionally removed container keeps alerting for up to 24h — silence it in Alertmanager
- Host warning/critical pairs share a `check` label (cpu, memory, disk) so the critical alert inhibits the matching warning

## Hostnames

| Hostname | Service | Exposure |
|---|---|---|
| `grafana.home.rodrisbach.com` | Grafana | LAN / Tailscale |
| `prometheus.home.rodrisbach.com` | Prometheus | LAN / Tailscale |
| `alertmanager.home.rodrisbach.com` | Alertmanager | LAN / Tailscale |
| `cadvisor.home.rodrisbach.com` | cAdvisor | LAN / Tailscale |
| `traefik.home.rodrisbach.com` | Traefik dashboard | LAN / Tailscale |
| `n8n.home.rodrisbach.com` | n8n editor | LAN / Tailscale |
| `budget.home.rodrisbach.com` | Actual Budget | LAN / Tailscale |
| `hooks.rodrisbach.com` | n8n webhooks only | Public (Cloudflare Tunnel) |

## Ports

| Service | Port | Notes |
|---|---|---|
| Traefik | 80, 443 | Published; 80 redirects to 443 |
| Traefik `tunnel` entrypoint | 8081 | Internal only (cloudflared → Traefik) |
| Traefik `metrics` entrypoint | 8082 | Internal only (Prometheus) |
| n8n | 5678 | Internal only, reached via Traefik |
| Actual Budget | 5006 | Internal only, reached via Traefik |
| Grafana | 3001 | |
| Prometheus | 9090 | |
| Alertmanager | 9093 | |
| Node Exporter | 9100 | |
| cAdvisor | 8080 | |
| Blackbox Exporter | 9115 | |

## Environment variables

| File | Variable | Purpose |
|---|---|---|
| `monitoring/.env` | `DATA_DIR` | Host path for Prometheus/Grafana/Alertmanager persistent data |
| `monitoring/.env` | `GF_ADMIN_USER`, `GF_ADMIN_PASSWORD` | Grafana admin account (applied on first init only) |
| `proxy/.env` | `DATA_DIR` | Host path for Traefik ACME storage |
| `proxy/.env` | `CF_DNS_API_TOKEN` | Cloudflare token for DNS-01 challenge |
| `proxy/.env` | `TUNNEL_TOKEN` | Cloudflare Tunnel token |
| `automation/.env` | `DATA_DIR` | Host path for Postgres/n8n persistent data |
| `automation/.env` | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | n8n database |
| `automation/.env` | `N8N_ENCRYPTION_KEY` | Encrypts n8n credentials — back it up |
| `productivity/.env` | `DATA_DIR` | Host path for Actual Budget data |
