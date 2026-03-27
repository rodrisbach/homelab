# Monitoring Stack Design

**Date:** 2026-03-27
**Status:** Approved

## Overview

Add a self-hosted monitoring stack to the homelab using Grafana, Prometheus, and supporting exporters. The stack lives in its own `monitoring/` subdirectory with a dedicated `docker-compose.yml`, separate from the root Homepage compose file.

## Architecture

The monitoring stack is isolated from the root compose file. Services communicate over a dedicated `monitoring` Docker network using container names as hostnames. Node Exporter runs with `network_mode: host` to accurately expose host network interface metrics.

```
homelab/
├── .gitignore
├── .env                                        # Root env (Homepage paths)
├── .env.example
├── docker-compose.yml                          # Homepage
└── monitoring/
    ├── .env                                    # Monitoring env (DATA_DIR)
    ├── .env.example
    ├── docker-compose.yml                      # All monitoring services
    ├── prometheus/
    │   ├── prometheus.yml                      # Scrape configs
    │   └── rules/
    │       └── alerts.yml                      # Basic alert rules
    ├── alertmanager/
    │   └── alertmanager.yml                    # Alert routing config
    ├── blackbox/
    │   └── blackbox.yml                        # HTTP probe config
    └── grafana/
        └── provisioning/
            ├── datasources/
            │   └── prometheus.yml              # Auto-wired Prometheus datasource
            └── dashboards/
                └── dashboard.yml               # Dashboard provisioning config
```

## Services

| Service | Port | Image | Purpose |
|---|---|---|---|
| Grafana | 3001 | `grafana/grafana:latest` | Dashboards UI |
| Prometheus | 9090 | `prom/prometheus:latest` | Metrics storage & query engine |
| Node Exporter | 9100 | `prom/node-exporter:latest` | Host system metrics (CPU, RAM, disk, network) |
| cAdvisor | 8080 | `gcr.io/cadvisor/cadvisor:latest` | Per-container metrics |
| Alertmanager | 9093 | `prom/alertmanager:latest` | Alert routing (email/Slack/webhook) |
| Blackbox Exporter | 9115 | `prom/blackbox-exporter:latest` | HTTP/TCP endpoint probing |

## Networking

- All services (except Node Exporter) join a Docker bridge network named `monitoring`
- Node Exporter uses `network_mode: host` to see real host network interfaces
- Services are accessed from the LAN at `192.168.0.5:<port>` (private network only, no internet exposure)
- No reverse proxy at this stage; reverse proxy integration is a future concern

## Storage

- A `.env` file in each compose directory defines `DATA_DIR` as the base bind-mount path
- Prometheus data: `${DATA_DIR}/prometheus/data`
- Grafana data: `${DATA_DIR}/grafana/data`
- Config files (prometheus.yml, alertmanager.yml, etc.) are stored in the repository under `monitoring/`
- `.env` files are excluded from git via `.gitignore`; `.env.example` files document required variables

## Configuration

- **Prometheus** scrapes all targets: Node Exporter, cAdvisor, Alertmanager, Blackbox Exporter, and itself
- **Blackbox Exporter** is configured with an `http_2xx` probe module for HTTP endpoint checks
- **Alertmanager** ships with a placeholder routing config (receiver set to `null`) — user fills in notification targets (email/Slack)
- **Grafana** auto-provisions Prometheus as a datasource and points to a dashboards directory; user imports community dashboards (e.g., Node Exporter Full #1860, cAdvisor #14282)
- **Basic alert rules** included: high CPU, high memory, high disk usage, and container down

## Homepage Integration

A "Monitoring" service group is added to Homepage's `services.yaml` with entries for all 6 services, each linking to `http://192.168.0.5:<port>`. Uses Homepage's built-in ping widget to show uptime status.

## Out of Scope

- Reverse proxy / TLS termination (future)
- Grafana user management beyond the default admin account
- Loki / log aggregation (separate stack if needed later)
- Alertmanager notification channel configuration (left as placeholder for user to fill in)
