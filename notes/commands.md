# NOC Project — All Commands Reference
> Arch Linux + ML4W Setup | Grafana + Prometheus + Node Exporter  

# This is for my pc install accordingly for your pc requirements

---

## Installation

```bash
# Update system
sudo pacman -Syu

# Install core tools
sudo pacman -S prometheus prometheus-node-exporter grafana stress

# Verify installations
prometheus --version
grafana-server -v
```

---

## Important File Locations (Arch Linux)

| File | Path |
|------|------|
| Prometheus config | `/etc/prometheus/prometheus.yml` |
| Alert rules | `/etc/prometheus/alert_rules.yml` |
| Prometheus data | `/var/lib/prometheus/` |
| Grafana config | `/etc/grafana.ini` |
| Grafana data | `/var/lib/grafana/` |

---

##  Config File Editing

```bash
# Edit Prometheus config
sudo nano /etc/prometheus/prometheus.yml

# Edit alert rules
sudo nano /etc/prometheus/alert_rules.yml

# Edit Grafana config
sudo nano /etc/grafana.ini
```

---


---

##  Starting Services

```bash
# Start all three services
sudo systemctl start prometheus
sudo systemctl start prometheus-node-exporter
sudo systemctl start grafana

# Enable on boot (run once)
sudo systemctl enable prometheus
sudo systemctl enable prometheus-node-exporter
sudo systemctl enable grafana
```

---

## Stopping Services

```bash
sudo systemctl stop prometheus
sudo systemctl stop prometheus-node-exporter
sudo systemctl stop grafana
```

---

## Restarting Services (after config changes)

```bash
sudo systemctl restart prometheus
sudo systemctl restart grafana
```

---

##  Checking Service Status

```bash
# Check if all services are running
sudo systemctl status prometheus
sudo systemctl status prometheus-node-exporter
sudo systemctl status grafana

# Watch live logs (press Ctrl+C to exit)
journalctl -u prometheus -f
journalctl -u prometheus-node-exporter -f
journalctl -u grafana -f
```

---

##  Browser URLs

| Tool | URL | Default Login |
|------|-----|---------------|
| Prometheus UI | http://localhost:9090 | No login needed |
| Prometheus Alerts | http://localhost:9090/alerts | No login needed |
| Node Exporter raw metrics | http://localhost:9100/metrics | No login needed |
| Grafana Dashboard | http://localhost:3000 | admin / admin |

---



---

## Stress Testing (Simulate Alerts)

```bash
# Install stress tool
sudo pacman -S stress

# Stress CPU for 2 minutes (4 cores)
stress --cpu 4 --timeout 120

# Stress Memory (512MB for 2 minutes)
stress --vm 2 --vm-bytes 512M --timeout 120

# Stress Disk (write 1GB then delete)
dd if=/dev/zero of=/tmp/testfile bs=1M count=1000 && rm /tmp/testfile

# Stress CPU + Memory together
stress --cpu 2 --vm 1 --vm-bytes 256M --timeout 120
```

---

## Useful Prometheus Queries (paste in http://localhost:9090/graph)

```promql
# Current CPU usage percentage
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100)

# Current Memory usage percentage
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Current Disk usage percentage (root partition)
(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100

# Check if node exporter is up (1 = up, 0 = down)
up

# System uptime in seconds
node_time_seconds - node_boot_time_seconds

# Network traffic received (bytes per second)
rate(node_network_receive_bytes_total[1m])
```
