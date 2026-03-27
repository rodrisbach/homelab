# Homelab

Self-hosted services running on Ubuntu Server on a private network (`192.168.0.5`).

## Stacks

| Stack | Directory | Description |
|---|---|---|
| Homepage | root | Service dashboard |
| Monitoring | `monitoring/` | Grafana, Prometheus, and exporters |

---

## Setup

Each stack has a `.env` file (gitignored). Copy the example and fill in your paths before starting:

```bash
cp .env.example .env
cp monitoring/.env.example monitoring/.env
```

---

## Homepage

```bash
# Start
docker compose up -d

# Stop
docker compose down
```

**Config:** Lives at `HOMEPAGE_DATA_DIR/config` (set in `.env`). The `homepage/config/services.yaml` in this repo contains the Monitoring group — merge it into your live `services.yaml`.

---

## Monitoring

```bash
cd monitoring

# Start
docker compose up -d

# Stop
docker compose down

# Reload Prometheus config without restarting
curl -X POST http://192.168.0.5:9090/-/reload
```

### Services

| Service | URL | Credentials |
|---|---|---|
| Grafana | http://192.168.0.5:3001 | admin / admin (change on first login) |
| Prometheus | http://192.168.0.5:9090 | — |
| Alertmanager | http://192.168.0.5:9093 | — |
| Node Exporter | http://192.168.0.5:9100 | — |
| cAdvisor | http://192.168.0.5:8080 | — |
| Blackbox Exporter | http://192.168.0.5:9115 | — |

### Persistent data

Prometheus and Grafana data is stored at `DATA_DIR/data/` (set in `monitoring/.env`). Ensure the directory exists and has correct permissions before first start:

```bash
mkdir -p /home/rodri/projects/monitoring/data/prometheus
mkdir -p /home/rodri/projects/monitoring/data/grafana
mkdir -p /home/rodri/projects/monitoring/data/alertmanager
sudo chown -R 472:472 /home/rodri/projects/monitoring/data/grafana  # Grafana user
```

### Grafana dashboards

Prometheus is auto-provisioned as a datasource. To load community dashboards, download the JSON from grafana.com and place it in `DATA_DIR/data/grafana/dashboards/`. Grafana picks up new files every 30 seconds.

Recommended dashboards:
- **Node Exporter Full** — [#1860](https://grafana.com/dashboards/1860)
- **cAdvisor** — [#14282](https://grafana.com/dashboards/14282)
- **Blackbox Exporter** — [#7587](https://grafana.com/dashboards/7587)
- **Alertmanager** — [#9578](https://grafana.com/dashboards/9578)

### Alerting

Alertmanager ships with a `null` receiver (alerts are silenced). Edit `monitoring/alertmanager/alertmanager.yml` to configure email or Slack notifications — commented examples are included in the file.

### Adding a new scrape target

Edit `monitoring/prometheus/prometheus.yml` and add a target to the relevant job, or create a new `scrape_configs` entry. Then reload:

```bash
curl -X POST http://192.168.0.5:9090/-/reload
```

### Adding a new endpoint to probe

Add the URL to the `blackbox` job targets in `monitoring/prometheus/prometheus.yml` and reload Prometheus.
