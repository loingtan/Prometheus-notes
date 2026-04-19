# Video 9: Monitoring Linux Host Metrics with Prometheus

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 10:21  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=dcb59H_iLj4

---

## Table of Contents

1. [Overview](#overview)
2. [What Is the Node Exporter?](#what-is-the-node-exporter)
3. [Downloading and Running Node Exporter](#downloading-and-running-node-exporter)
4. [Configuring Prometheus to Scrape Node Exporter](#configuring-prometheus-to-scrape-node-exporter)
5. [Key Metrics from Node Exporter](#key-metrics-from-node-exporter)
6. [Querying Node Exporter Metrics in PromQL](#querying-node-exporter-metrics-in-promql)
7. [Creating a Grafana Dashboard for Host Metrics](#creating-a-grafana-dashboard-for-host-metrics)
8. [Node Exporter Best Practices](#node-exporter-best-practices)
9. [Key Takeaways](#key-takeaways)
10. [Further Reading](#further-reading)

---

## Overview

This video demonstrates how to monitor Linux host metrics using the **Node Exporter** — the official Prometheus exporter for hardware and OS metrics. This is one of the most common use cases for Prometheus and a great starting point for infrastructure monitoring.

**What you will learn:**
- What the Node Exporter is and what it exposes
- How to download, configure, and run Node Exporter
- How to configure Prometheus to scrape Node Exporter
- Key metrics: CPU, memory, disk, network, filesystem
- How to query host metrics in PromQL
- How to build a Grafana dashboard for host monitoring

---

## What Is the Node Exporter?

### Definition

The **Node Exporter** is an official Prometheus exporter that collects hardware and operating system metrics from *NIX kernels. It exposes these metrics in the Prometheus format for scraping.

### What It Monitors

| Category | Metrics |
|----------|---------|
| **CPU** | Usage by mode (user, system, idle, iowait, steal, etc.) |
| **Memory** | Total, available, free, buffers, cached, used |
| **Disk** | Usage by mountpoint, read/write operations, I/O time |
| **Network** | Bytes/packets transmitted and received, errors, drops |
| **Filesystem** | Size, available, used, inodes |
| **Load** | 1-minute, 5-minute, 15-minute load averages |
| **Processes** | Number of processes, states, limits |
| **System** | Boot time, interrupt counts, context switches |

### Architecture

```
┌─────────────────┐      HTTP GET /metrics      ┌─────────────────┐
│   Prometheus    │◄────────────────────────────│  Node Exporter  │
│   Server        │   http://host:9100/metrics  │   (port 9100)   │
└─────────────────┘                             └─────────────────┘
                                                          │
                                                          │ reads
                                                          ▼
                                                   ┌──────────────┐
                                                   │  Linux Kernel │
                                                   │   /proc, /sys │
                                                   └──────────────┘
```

### Collector Modules

Node Exporter uses **collector modules** to gather different types of metrics:

| Collector | Description | Default |
|-----------|-------------|---------|
| `cpu` | CPU statistics | Enabled |
| `meminfo` | Memory information | Enabled |
| `diskstats` | Disk I/O statistics | Enabled |
| `filesystem` | Filesystem statistics | Enabled |
| `netdev` | Network interface statistics | Enabled |
| `loadavg` | Load average | Enabled |
| `stat` | Kernel/system statistics | Enabled |
| `uname` | System information | Enabled |
| `time` | System time | Enabled |
| `textfile` | Read metrics from text files | Enabled |
| `hwmon` | Hardware monitoring (sensors) | Enabled |
| `systemd` | systemd service states | Disabled |
| `processes` | Process statistics | Enabled |

---

## Downloading and Running Node Exporter

### Step 1: Download

```bash
# Download the latest release (check https://prometheus.io/download/)
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz

# Extract
tar xvfz node_exporter-1.6.1.linux-amd64.tar.gz
cd node_exporter-1.6.1.linux-amd64/
```

### Step 2: Run

```bash
# Run with default settings (uses port 9100)
./node_exporter

# Run with specific collectors enabled/disabled
./node_exporter \
  --collector.systemd \
  --no-collector.hwmon

# Run with custom port
./node_exporter --web.listen-address=:9101
```

### Verify It's Working

```bash
curl http://localhost:9100/metrics
```

You should see a long list of metrics in the Prometheus exposition format.

### Running as a Systemd Service

```ini
# /etc/systemd/system/node_exporter.service
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --collector.systemd
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
```

### Docker

```bash
docker run -d \
  --name node_exporter \
  --net="host" \
  --pid="host" \
  -v "/:/host:ro,rslave" \
  prom/node_exporter \
  --path.rootfs=/host
```

---

## Configuring Prometheus to Scrape Node Exporter

### Add to `prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets:
        - 'localhost:9100'           # Local node
        - 'webserver-1:9100'         # Remote server 1
        - 'webserver-2:9100'         # Remote server 2
        - 'db-server:9100'           # Database server
```

### With Labels

```yaml
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['webserver-1:9100']
        labels:
          environment: production
          role: webserver
      - targets: ['db-server:9100']
        labels:
          environment: production
          role: database
      - targets: ['staging-server:9100']
        labels:
          environment: staging
          role: webserver
```

### Reload Configuration

```bash
# Send SIGHUP to Prometheus
kill -HUP $(pgrep prometheus)

# Or use the HTTP endpoint
curl -X POST http://localhost:9090/-/reload
```

### Verify in Prometheus

1. Open http://localhost:9090/targets
2. Look for the `node-exporter` job
3. All targets should show as **UP**

---

## Key Metrics from Node Exporter

### CPU Metrics

```promql
# CPU seconds by mode (counter)
node_cpu_seconds_total{mode="user"}      # Time in user mode
node_cpu_seconds_total{mode="system"}    # Time in kernel mode
node_cpu_seconds_total{mode="idle"}      # Idle time
node_cpu_seconds_total{mode="iowait"}    # Waiting for I/O
node_cpu_seconds_total{mode="steal"}     # Stolen by hypervisor (VMs)
node_cpu_seconds_total{mode="irq"}       # Hardware interrupts
node_cpu_seconds_total{mode="softirq"}   # Software interrupts
```

### Memory Metrics

```promql
# Memory information (gauge)
node_memory_MemTotal_bytes       # Total physical memory
node_memory_MemAvailable_bytes   # Available memory (Linux-specific)
node_memory_MemFree_bytes        # Free memory
node_memory_Buffers_bytes        # Buffer cache
node_memory_Cached_bytes         # Page cache
node_memory_SwapTotal_bytes      # Total swap space
node_memory_SwapFree_bytes       # Free swap space
```

### Disk and Filesystem Metrics

```promql
# Filesystem usage (gauge)
node_filesystem_size_bytes{mountpoint="/"}      # Total size
node_filesystem_avail_bytes{mountpoint="/"}      # Available
node_filesystem_used_bytes{mountpoint="/"}       # Used

# Disk I/O (counter)
node_disk_io_time_seconds_total{device="sda"}     # Time spent on I/O
node_disk_read_bytes_total{device="sda"}           # Bytes read
node_disk_written_bytes_total{device="sda"}        # Bytes written
node_disk_reads_completed_total{device="sda"}      # Read operations
node_disk_writes_completed_total{device="sda"}     # Write operations
```

### Network Metrics

```promql
# Network I/O (counter)
node_network_receive_bytes_total{device="eth0"}      # Bytes received
node_network_transmit_bytes_total{device="eth0"}     # Bytes transmitted
node_network_receive_packets_total{device="eth0"}    # Packets received
node_network_receive_errs_total{device="eth0"}       # Receive errors
node_network_receive_drop_total{device="eth0"}       # Dropped packets
```

### System Metrics

```promql
# Load average (gauge)
node_load1     # 1-minute load average
node_load5     # 5-minute load average
node_load15    # 15-minute load average

# System information (gauge, value always 1)
node_uname_info{machine="x86_64", release="5.15.0", ...}

# Boot time (gauge, Unix timestamp)
node_boot_time_seconds
```

---

## Querying Node Exporter Metrics in PromQL

### CPU Usage Queries

```promql
# CPU usage percentage (all cores averaged)
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)

# CPU usage by mode (stacked graph)
avg by (mode) (
  rate(node_cpu_seconds_total{mode!="idle"}[5m])
) * 100

# Per-CPU core usage
100 - (
  rate(node_cpu_seconds_total{mode="idle"}[5m]) * 100
)
```

### Memory Usage Queries

```promql
# Memory usage percentage
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
)
/
node_memory_MemTotal_bytes * 100

# Memory used in GB
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
) / 1024 / 1024 / 1024

# Swap usage percentage
(
  node_memory_SwapTotal_bytes - node_memory_SwapFree_bytes
)
/
node_memory_SwapTotal_bytes * 100
```

### Disk Usage Queries

```promql
# Disk usage percentage per mountpoint
(
  node_filesystem_size_bytes - node_filesystem_avail_bytes
)
/
node_filesystem_size_bytes * 100

# Disk I/O utilization
rate(node_disk_io_time_seconds_total[5m]) * 100

# Disk read/write rates (MB/s)
rate(node_disk_read_bytes_total[5m]) / 1024 / 1024
rate(node_disk_written_bytes_total[5m]) / 1024 / 1024
```

### Network Queries

```promql
# Network throughput (MB/s)
rate(node_network_receive_bytes_total[5m]) / 1024 / 1024
rate(node_network_transmit_bytes_total[5m]) / 1024 / 1024

# Network packet rates
rate(node_network_receive_packets_total[5m])
rate(node_network_transmit_packets_total[5m])

# Network errors
rate(node_network_receive_errs_total[5m])
```

### System Load Queries

```promql
# Load average comparison
node_load1
node_load5
node_load15

# Load relative to CPU cores (good indicator of saturation)
node_load1 / count by (instance) (node_cpu_seconds_total{mode="idle"})
```

### Uptime Query

```promql
# System uptime in days
time() - node_boot_time_seconds
```

---

## Creating a Grafana Dashboard for Host Metrics

### Dashboard Layout

```
Row 1: Overview
├── CPU Usage (Time series + Gauge)
├── Memory Usage (Gauge)
└── System Uptime (Stat panel)

Row 2: CPU Details
├── CPU Usage by Mode (Stacked area graph)
└── Load Average (Time series)

Row 3: Memory & Disk
├── Memory Usage Breakdown (Time series)
└── Disk Usage by Mountpoint (Gauge bar)

Row 4: Network
├── Network Traffic (Time series)
└── Network Errors (Time series)

Row 5: Disk I/O
├── Disk I/O Utilization (Time series)
└── Disk Read/Write Rates (Time series)
```

### Panel Configurations

#### CPU Usage Panel

```promql
# Query
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)

# Visualization: Time series
# Unit: percent (0-100)
# Thresholds: 70 (yellow), 85 (red)
```

#### Memory Usage Gauge

```promql
# Query
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
)
/
node_memory_MemTotal_bytes * 100

# Visualization: Gauge
# Unit: percent
# Thresholds: 70 (yellow), 85 (red)
```

#### Disk Usage Bar Gauge

```promql
# Query
(
  node_filesystem_size_bytes - node_filesystem_avail_bytes
)
/
node_filesystem_size_bytes * 100

# Visualization: Bar gauge
# Unit: percent
# Group by: mountpoint
```

---

## Node Exporter Best Practices

### 1. Run as a Systemd Service

For production deployments, always run Node Exporter under systemd with auto-restart.

### 2. Use the Textfile Collector

For custom host-level metrics (see Video 11), use the textfile collector:

```bash
# Enable the textfile collector
./node_exporter --collector.textfile.directory=/var/lib/node_exporter/textfile/
```

### 3. Filter Unnecessary Collectors

Disable collectors you don't need to reduce resource usage:

```bash
./node_exporter \
  --no-collector.wifi \
  --no-collector.hwmon \
  --no-collector.btrfs
```

### 4. Handle Multiple Network Interfaces

When querying network metrics, exclude virtual interfaces:

```promql
# Only physical interfaces
node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|br.*"}
```

### 5. Handle Multiple Filesystems

Exclude pseudo filesystems from disk usage queries:

```promql
# Only real filesystems
node_filesystem_avail_bytes{fstype!~"tmpfs|ramfs|rootfs|overlay"}
```

### 6. Security Considerations

- Node Exporter exposes system-level information — restrict access
- Use a firewall to limit access to port 9100
- In Kubernetes, use NetworkPolicies
- Do not expose Node Exporter to the public internet

---

## Key Takeaways

1. **Node Exporter is the standard way** to monitor Linux hosts with Prometheus — it exposes CPU, memory, disk, network, and system metrics.

2. **Runs on port 9100 by default** — Exposes `/metrics` endpoint just like any other Prometheus target.

3. **Configure Prometheus to scrape it** — Add a `node-exporter` job to `prometheus.yml`.

4. **Key metric patterns:**
   - **CPU:** `100 - rate(node_cpu_seconds_total{mode="idle"}) * 100`
   - **Memory:** `(MemTotal - MemAvailable) / MemTotal * 100`
   - **Disk:** `(size - avail) / size * 100`
   - **Network:** `rate(node_network_*_bytes_total)`

5. **Use `node_memory_MemAvailable_bytes`** — Not `MemFree`; `MemAvailable` accounts for cache.

6. **Filter virtual devices** — Exclude `lo`, `veth*`, `docker*` from network metrics.

7. **Run as a service** — Use systemd for production deployments.

8. **Textfile collector** — Use for custom host metrics (see Video 11).

---

## Further Reading

- [Node Exporter GitHub](https://github.com/prometheus/node_exporter)
- [Node Exporter Documentation](https://prometheus.io/docs/guides/node-exporter/)
- [Node Exporter Collectors](https://github.com/prometheus/node_exporter#collectors)
- [Grafana Node Exporter Dashboard](https://grafana.com/grafana/dashboards/1860)

### Next Video in Series
- [Video 10: Don't Make These 6 Prometheus Monitoring Mistakes](../10-monitoring-mistakes.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
