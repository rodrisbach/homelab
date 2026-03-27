# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack management

Each stack has its own `docker-compose.yml` and `.env` (gitignored). Always `cd` into the stack directory before running compose commands.

```bash
# Homepage (root)
docker compose up -d
docker compose down

# Monitoring
cd monitoring && docker compose up -d
cd monitoring && docker compose down

# Reload Prometheus config without restart
curl -X POST http://192.168.0.5:9090/-/reload
```

## Repository structure

```
homelab/
├── docker-compose.yml          # Homepage
├── .env                        # HOMEPAGE_DATA_DIR (gitignored)
├── .env.example
├── homepage/config/            # Homepage config snippets tracked in git
└── monitoring/
    ├── docker-compose.yml      # All 6 monitoring services
    ├── .env                    # DATA_DIR for bind mounts (gitignored)
    ├── .env.example
    ├── prometheus/
    │   ├── prometheus.yml      # Scrape configs — edit to add targets
    │   └── rules/alerts.yml   # Alert rules
    ├── alertmanager/
    │   └── alertmanager.yml    # Routing config — null receiver by default
    ├── blackbox/
    │   └── blackbox.yml        # HTTP probe modules
    └── grafana/provisioning/   # Auto-loaded datasource + dashboard config
```

## Architecture notes

- **Homepage** and **monitoring** are independent stacks with no shared Docker networks
- **Node Exporter** uses `network_mode: host` — it is scraped via the host IP (`192.168.0.5:9100`), not by container name
- All other monitoring services communicate over the `monitoring` bridge network using container names as hostnames (e.g., `prometheus`, `cadvisor`, `alertmanager`)
- Grafana data persists at `DATA_DIR/data/grafana`. Community dashboard JSONs go in `DATA_DIR/data/grafana/dashboards/` — Grafana auto-loads them every 30 seconds
- Alertmanager is wired to Prometheus but silences all alerts until a real receiver is configured

## Ports

| Service | Port |
|---|---|
| Homepage | 3000 |
| Grafana | 3001 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Node Exporter | 9100 |
| cAdvisor | 8080 |
| Blackbox Exporter | 9115 |

## Environment variables

| File | Variable | Purpose |
|---|---|---|
| `.env` | `HOMEPAGE_DATA_DIR` | Host path to Homepage config directory |
| `monitoring/.env` | `DATA_DIR` | Host path for Prometheus/Grafana/Alertmanager persistent data |
