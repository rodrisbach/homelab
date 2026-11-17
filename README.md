# Homelab

Self-hosted services running on Ubuntu Server on a private network (`192.168.0.5`).

## Stacks

| Stack | Directory | Description |
|---|---|---|
| Proxy | `proxy/` | Traefik reverse proxy, Docker socket proxy, Cloudflare Tunnel |
| Homepage | root | Service dashboard |
| Monitoring | `monitoring/` | Grafana, Prometheus, and exporters |
| Automation | `automation/` | n8n with Postgres |

---

## Setup

Each stack has a `.env` file (gitignored). Copy the examples and fill in your values before starting:

```bash
cp .env.example .env
cp proxy/.env.example proxy/.env
cp monitoring/.env.example monitoring/.env
cp automation/.env.example automation/.env
```

- `proxy/.env`: `CF_DNS_API_TOKEN` (Cloudflare → My Profile → API Tokens → "Edit zone DNS" template scoped to `rodrisbach.com`) and `TUNNEL_TOKEN` (Zero Trust → Networks → Tunnels).
- `automation/.env`: Postgres credentials and `N8N_ENCRYPTION_KEY` (`openssl rand -hex 32`). **Back up the encryption key** — losing it makes every credential stored in n8n unrecoverable.
- `monitoring/.env`: `GF_ADMIN_USER` / `GF_ADMIN_PASSWORD` (only applied when Grafana creates its database).

### Startup order

Start the proxy stack first: it creates the shared `proxy` Docker network that the other stacks join as external.

```bash
(cd proxy && docker compose up -d)
docker compose up -d
(cd monitoring && docker compose up -d)
(cd automation && docker compose up -d)
```

### Data directories

```bash
# Traefik: acme.json must be mode 600 or Traefik refuses to use it.
# Alternatively create only the directory and let Traefik create the file.
mkdir -p /home/rodri/data/proxy/data/traefik
touch /home/rodri/data/proxy/data/traefik/acme.json
chmod 600 /home/rodri/data/proxy/data/traefik/acme.json

# n8n runs as uid 1000 (node); the postgres image fixes its own ownership
mkdir -p /home/rodri/data/automation/data/{n8n,postgres}
sudo chown -R 1000:1000 /home/rodri/data/automation/data/n8n
```

Monitoring directories are covered in [Persistent data](#persistent-data).

### DNS (Cloudflare)

Create one record in the `rodrisbach.com` zone:

| Type | Name | Content | Proxy status |
|---|---|---|---|
| A | `*.home` | `192.168.0.5` | DNS only (grey cloud) |

Every service is then reachable at `https://<name>.home.rodrisbach.com` from the LAN or over Tailscale, with a wildcard certificate Traefik obtains via the DNS-01 challenge.

> Some home routers enable DNS-rebind protection, which drops public DNS answers that point to private IPs. If `*.home.rodrisbach.com` does not resolve on the LAN, whitelist `rodrisbach.com` in the router or use a different resolver.

### Cloudflare Tunnel (public n8n webhooks)

In Zero Trust → Networks → Tunnels, open the tunnel whose token is in `proxy/.env` and add a public hostname:

| Hostname | Service |
|---|---|
| `hooks.rodrisbach.com` | `http://traefik:8081` |

Traefik only routes `/webhook/` and `/webhook-test/` on that entrypoint; any other path (including the n8n UI) returns 404.

### Remote access (Tailscale)

Install Tailscale on the server and advertise the LAN as a subnet route:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale up --advertise-routes=192.168.0.0/24
```

Then approve the route in the Tailscale admin console (Machines → the server → Edit route settings).

---

## Homepage

```bash
# Start
docker compose up -d

# Stop
docker compose down
```

**URL:** https://homepage.home.rodrisbach.com (or http://192.168.0.5:3000)

**Config:** Lives at `HOMEPAGE_DATA_DIR/config` (set in `.env`). The `homepage/config/services.yaml` in this repo contains the Monitoring, Automation and Infrastructure groups — merge them into your live `services.yaml`.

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
| Grafana | https://grafana.home.rodrisbach.com (http://192.168.0.5:3001) | `GF_ADMIN_USER` / `GF_ADMIN_PASSWORD` from `monitoring/.env` |
| Prometheus | https://prometheus.home.rodrisbach.com (http://192.168.0.5:9090) | — |
| Alertmanager | https://alertmanager.home.rodrisbach.com (http://192.168.0.5:9093) | — |
| Node Exporter | http://192.168.0.5:9100 | — |
| cAdvisor | https://cadvisor.home.rodrisbach.com (http://192.168.0.5:8080) | — |
| Blackbox Exporter | http://192.168.0.5:9115 | — |

### Persistent data

Prometheus and Grafana data is stored at `DATA_DIR/data/` (set in `monitoring/.env`). Before the first start, create the directories and set ownership so each container can write to its volume.

Each image runs as a specific non-root user — you can verify with `docker run --rm <image> id`:

| Service | User | UID |
|---|---|---|
| Prometheus | nobody | 65534 |
| Alertmanager | nobody | 65534 |
| Grafana | grafana | 472 |

```bash
mkdir -p /home/rodri/data/monitoring/data/{prometheus,grafana,alertmanager}
sudo chown -R 65534:65534 /home/rodri/data/monitoring/data/prometheus
sudo chown -R 65534:65534 /home/rodri/data/monitoring/data/alertmanager
sudo chown -R 472:472 /home/rodri/data/monitoring/data/grafana
```

### Grafana dashboards

Prometheus is auto-provisioned as a datasource. To load community dashboards, download the JSON from grafana.com and place it in `/home/rodri/data/monitoring/data/grafana/dashboards/`. Grafana picks up new files every 30 seconds.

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

---

## Proxy

```bash
cd proxy
docker compose up -d
```

| Service | Purpose |
|---|---|
| Traefik | Reverse proxy on 80/443; dashboard at https://traefik.home.rodrisbach.com (no auth, LAN/Tailscale only) |
| socket-proxy | Read-only Docker API for Traefik (containers only), so Traefik never mounts the socket |
| cloudflared | Cloudflare Tunnel connector for `hooks.rodrisbach.com` |

To expose a new service, join the external `proxy` network and add labels:

```yaml
labels:
  - traefik.enable=true
  - traefik.docker.network=proxy
  - traefik.http.routers.<name>.entrypoints=websecure
  - traefik.http.routers.<name>.rule=Host(`<name>.home.rodrisbach.com`)
  - traefik.http.routers.<name>.tls.certresolver=cloudflare
  - traefik.http.routers.<name>.middlewares=secure-headers@file
  - traefik.http.services.<name>.loadbalancer.server.port=<container port>
```

---

## Automation

```bash
cd automation
docker compose up -d
```

| Service | URL |
|---|---|
| n8n editor | https://n8n.home.rodrisbach.com (LAN / Tailscale only) |
| n8n webhooks | https://hooks.rodrisbach.com/webhook/... (public) |
