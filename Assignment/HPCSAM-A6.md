# HPCSAM Assignment 6 — Cluster Monitoring with Node Exporter, Prometheus & Grafana

 
**Monitoring Node:** `monitor.param.com` (`192.168.100.40` on `ens37`, Ubuntu 24.04.4 LTS)  
**DNS / Head Node:** `head.param.com` (`192.168.100.128`)

---

## 1. Network & DNS Registration (`monitor.param.com`)

### 1.1 Static IP on `monitor` (`ens37`)

Configure `ens37` (via `nmtui` or NetworkManager) with:
- IPv4 Address: `192.168.100.40/24`
- Gateway: `192.168.100.128`
- DNS Server: `192.168.100.128`
- Search domain: `param.com`

Verify connectivity and DNS:

```bash
ip -br a
ping -c 3 192.168.100.128
host -t a head.param.com
```

### 1.2 Add Forward & Reverse Records on `head.param.com`

In `/etc/bind/zones/internal/db.param.com.internal`, add (and increment the `SOA` serial):

```text
ldap         IN A     192.168.100.30
monitor      IN A     192.168.100.40
```

In `/etc/bind/zones/internal/db.192.168.100.internal`, add (and increment the `SOA` serial):

```text
30           IN PTR   ldap.param.com.
40           IN PTR   monitor.param.com.
```

Validate and reload BIND9:

```bash
sudo named-checkconf -z
sudo systemctl reload bind9
dig @192.168.100.128 monitor.param.com
dig @192.168.100.128 -x 192.168.100.40
```

---

## 2. Install & Run Prometheus Node Exporter

Run on each monitored node (shown on `monitor`):

```bash
cd /opt
sudo wget -q [https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz](https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz)
sudo tar xvf node_exporter-1.13.1.linux-amd64.tar.gz
sudo mv node_exporter-1.13.1.linux-amd64 node_exporter
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo chown -R node_exporter:node_exporter /opt/node_exporter
```

Create `/etc/systemd/system/node_exporter.service`:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/opt/node_exporter/node_exporter --web.listen-address=0.0.0.0:9100

[Install]
WantedBy=multi-user.target
```

Enable, start, and test metrics:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo apt update && sudo apt install -y curl
curl -s [http://192.168.100.40:9100/metrics](http://192.168.100.40:9100/metrics) | head -n 20
```

---

## 3. Install & Configure Prometheus Server

### 3.1 Download & Extract

```bash
cd /opt
sudo wget [https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v3.17.0/prometheus-3.17.0.linux-amd64.tar.gz)
sudo tar -xvf prometheus-3.17.0.linux-amd64.tar.gz
sudo mv prometheus-3.17.0.linux-amd64 prometheus
```

### 3.2 Configure `/opt/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets:
          - "192.168.100.20:9100"   # storage
          - "192.168.100.128:9100"  # head
          - "192.168.100.30:9100"   # ldap (verify reachable / powered on)
```

### 3.3 Run as a `systemd` Service

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo mkdir -p /var/lib/prometheus
sudo chown -R prometheus:prometheus /opt/prometheus /var/lib/prometheus
```

Create `/etc/systemd/system/prometheus.service`:

```ini
[Unit]
Description=Prometheus Monitoring Server
After=network.target

[Service]
User=prometheus
Group=prometheus
ExecStart=/opt/prometheus/prometheus \
  --config.file=/opt/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --web.listen-address=0.0.0.0:9090

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

Open `http://192.168.100.40:9090/targets` to verify target scrape health.

---

## 4. Install & Configure Grafana

### 4.1 Add Grafana APT Repository & Install

```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https wget gpg
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - [https://apt.grafana.com/gpg.key](https://apt.grafana.com/gpg.key) | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] [https://apt.grafana.com](https://apt.grafana.com) stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update && sudo apt-get install -y grafana
```

### 4.2 Start Service & Verify Port

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
sudo lsof -i :3000
```

### 4.3 Connect Prometheus & Import Dashboard

1. Open `http://192.168.100.40:3000` (initial login: `admin` / `admin`).
2. Go to **Connections → Add new connection → Prometheus**.
3. Set **Prometheus server URL** to `http://192.168.100.40:9090`, then click **Save & test**.
4. Go to **Dashboards → New → Import dashboard**, load the **Node Exporter Full** dashboard (`1860` on Grafana.com), select your Prometheus data source, and import.
````
