# Video 8: Creating Grafana Dashboards for Prometheus

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 13:51  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=EGgtJUjky8w

---

## Table of Contents

1. [Overview](#overview)
2. [Chapter 1: Grafana Setup](#chapter-1-grafana-setup)
3. [Chapter 2: Adding Prometheus as a Data Source](#chapter-2-adding-prometheus-as-a-data-source)
4. [Chapter 3: Creating Your First Dashboard](#chapter-3-creating-your-first-dashboard)
5. [Chapter 4: Time Series Charts](#chapter-4-time-series-charts)
6. [Chapter 5: Gauge Panels](#chapter-5-gauge-panels)
7. [Chapter 6: Table Panels](#chapter-6-table-panels)
8. [Chapter 7: Dashboard Best Practices](#chapter-7-dashboard-best-practices)
9. [Useful Dashboard Queries](#useful-dashboard-queries)
10. [Key Takeaways](#key-takeaways)
11. [Further Reading](#further-reading)

---

## Overview

This video walks you through **setting up Grafana and creating dashboards** for Prometheus metrics. Grafana is the most popular visualization tool for Prometheus, providing rich, interactive dashboards that go far beyond Prometheus's built-in expression browser.

**What you will learn:**
- How to install and configure Grafana
- How to add Prometheus as a data source
- How to create dashboards with different panel types
- How to build time series charts, gauges, and tables
- Dashboard design best practices
- Useful PromQL queries for common dashboard panels

---

## Chapter 1: Grafana Setup

### What Is Grafana?

Grafana is an **open-source analytics and monitoring platform** that integrates with many data sources, including Prometheus. It provides:

- Rich, interactive visualizations
- Dashboard creation with drag-and-drop
- Alerting capabilities
- User authentication and access control
- Templating and variables
- Panel plugins for extended functionality

### Installation Options

#### Option 1: Docker (Recommended for Quick Start)

```bash
docker run -d \
  -p 3000:3000 \
  --name=grafana \
  -e "GF_SECURITY_ADMIN_PASSWORD=admin" \
  grafana/grafana
```

#### Option 2: Linux Package

```bash
# Ubuntu/Debian
sudo apt-get install -y apt-transport-https software-properties-common
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install grafana

# Start Grafana
sudo systemctl start grafana-server
```

#### Option 3: macOS (Homebrew)

```bash
brew install grafana
brew services start grafana
```

#### Option 4: Kubernetes

```bash
kubectl apply -f https://raw.githubusercontent.com/grafana/grafana/main/deployment/kubernetes/grafana.yaml
```

### Accessing Grafana

After installation, open your browser to: **http://localhost:3000**

- Default username: `admin`
- Default password: `admin` (you'll be prompted to change it)

---

## Chapter 2: Adding Prometheus as a Data Source

### Step-by-Step Configuration

1. **Open Grafana** → Navigate to **Configuration** → **Data Sources**
2. Click **"Add data source"**
3. Select **Prometheus**
4. Fill in the configuration:

| Setting | Value | Description |
|---------|-------|-------------|
| Name | `Prometheus` | Display name for the data source |
| URL | `http://localhost:9090` | Prometheus server URL |
| Access | `Server (default)` | How Grafana accesses Prometheus |
| Scrape interval | `15s` | Your Prometheus scrape interval |

5. Click **"Save & Test"**

If successful, you'll see a green "Data source is working" message.

### Multiple Prometheus Instances

You can add multiple Prometheus data sources (e.g., prod, staging, dev):

| Data Source Name | URL | Purpose |
|-----------------|-----|---------|
| `Prometheus-Prod` | `http://prom-prod:9090` | Production metrics |
| `Prometheus-Staging` | `http://prom-staging:9090` | Staging metrics |
| `Prometheus-Dev` | `http://prom-dev:9090` | Development metrics |

---

## Chapter 3: Creating Your First Dashboard

### Creating a New Dashboard

1. Click the **+** icon → **Dashboard**
2. Click **"Add new panel"**
3. Configure the panel in the edit mode

### Dashboard Structure

```
Dashboard
├── Row 1: Overview
│   ├── Panel: Request Rate (Graph)
│   ├── Panel: Error Rate (Graph)
│   └── Panel: P99 Latency (Graph)
├── Row 2: Resources
│   ├── Panel: CPU Usage (Gauge)
│   ├── Panel: Memory Usage (Gauge)
│   └── Panel: Disk Usage (Gauge)
└── Row 3: Details
    └── Panel: Target Status (Table)
```

### Panel Configuration

Every panel in Grafana has:

| Element | Description |
|---------|-------------|
| **Query** | The PromQL query that fetches data |
| **Visualization** | How data is displayed (graph, gauge, table, etc.) |
| **Title** | Panel name shown on the dashboard |
| **Legend** | How series names are displayed |
| **Axes** | Y-axis configuration (units, min, max) |
| **Thresholds** | Color-coded value ranges |
| **Alerts** | Alert rules for this panel |

---

## Chapter 4: Time Series Charts

### Creating a Time Series Panel

1. **Add panel** → Select **Time series** visualization
2. **Enter your PromQL query:**

```promql
# Request rate per endpoint
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

3. **Configure the legend:**
   - Use `{{endpoint}}` to show endpoint names

4. **Set unit:**
   - Type: `reqps` (requests per second)
   - Or: `short` with custom label

5. **Configure axes:**
   - Left Y-axis: "requests/sec"
   - Auto min/max or set fixed ranges

### Time Series Panel Examples

#### CPU Usage Over Time

```promql
# CPU usage percentage per instance
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

**Visualization settings:**
- Unit: `percent`
- Min: 0, Max: 100
- Thresholds: 70 (yellow), 85 (red)

#### Memory Usage Over Time

```promql
# Memory usage percentage
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
)
/
node_memory_MemTotal_bytes * 100
```

**Visualization settings:**
- Unit: `percent`
- Min: 0, Max: 100
- Fill: gradient for visual effect

#### Request Latency Percentiles

```promql
# Multiple percentiles on the same graph
histogram_quantile(0.50, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

**Visualization settings:**
- Use overrides to set different line styles for each percentile
- Unit: `seconds` (Grafana auto-formats to ms/us)

#### Error Rate

```promql
# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100
```

**Visualization settings:**
- Unit: `percent`
- Color: red
- Threshold: > 1% = yellow, > 5% = red

---

## Chapter 5: Gauge Panels

### What Is a Gauge?

A gauge shows a **single current value** on a dial or bar — perfect for "how full is it?" metrics.

### Creating a Gauge Panel

1. **Add panel** → Select **Gauge** visualization
2. **Enter query:**

```promql
# Current memory usage percentage
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
)
/
node_memory_MemTotal_bytes * 100
```

3. **Configure thresholds:**
   - 0-70: Green
   - 70-85: Yellow
   - 85-100: Red

### Gauge Panel Examples

#### CPU Utilization Gauge

```promql
# CPU usage
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

| Threshold | Color |
|-----------|-------|
| 0-60 | Green |
| 60-80 | Yellow |
| 80-100 | Red |

#### Disk Usage Gauge

```promql
# Disk usage percentage per mountpoint
100 - (
  node_filesystem_avail_bytes{mountpoint="/"}
  /
  node_filesystem_size_bytes{mountpoint="/"}
  * 100
)
```

| Threshold | Color |
|-----------|-------|
| 0-70 | Green |
| 70-85 | Yellow |
| 85-100 | Red |

#### Available Memory Gauge

```promql
# Available memory in GB
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
```

- Unit: `gigabytes`
- Show as numeric with color thresholds

---

## Chapter 6: Table Panels

### What Is a Table Panel?

Tables display **multiple values in rows and columns** — great for lists of targets, top-N queries, and status overviews.

### Creating a Table Panel

1. **Add panel** → Select **Table** visualization
2. **Set query format to Table**
3. **Enter query:**

```promql
# Target status
up
```

4. **Transform data** if needed (organize fields, filter)

### Table Panel Examples

#### Target Health Status

```promql
# All targets with their up status
up
```

**Table columns:**
| Column | Source |
|--------|--------|
| Job | `job` label |
| Instance | `instance` label |
| Status | Value (1=UP, 0=DOWN) |
| Uptime | Calculated field |

**Format:**
- Use value mappings: 1 → "UP" (green), 0 → "DOWN" (red)

#### Top 10 Slowest Endpoints

```promql
# Top 10 endpoints by p99 latency
topk(10,
  histogram_quantile(0.99,
    sum by (endpoint, le) (
      rate(http_request_duration_seconds_bucket[5m])
    )
  )
)
```

#### Resource Usage by Instance

```promql
# CPU and memory per instance
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

With multiple queries for CPU, memory, disk in the same table.

---

## Chapter 7: Dashboard Best Practices

### 1. Use Variables for Reusability

Create template variables to make dashboards reusable across environments:

```
Variable: $job
Type: Query
Query: label_values(http_requests_total, job)
```

Then use in queries:
```promql
rate(http_requests_total{job="$job"}[5m])
```

### 2. Organize with Rows

Group related panels into collapsible rows:
- Overview (key metrics at a glance)
- Request Metrics (rates, latencies, errors)
- Resource Usage (CPU, memory, disk, network)
- Infrastructure (targets, exporters)

### 3. Use Consistent Units

- Latency: always in **seconds** (Grafana auto-formats)
- Bytes: let Grafana handle the scaling
- Percentages: 0-100 scale with clear thresholds

### 4. Set Meaningful Thresholds

Configure thresholds based on your SLOs:

| Metric | Green | Yellow | Red |
|--------|-------|--------|-----|
| CPU | < 60% | 60-80% | > 80% |
| Memory | < 70% | 70-85% | > 85% |
| Disk | < 70% | 70-85% | > 85% |
| Error Rate | < 0.1% | 0.1-1% | > 1% |
| P99 Latency | < SLO | SLO-2x | > 2x SLO |

### 5. Add Annotations

Show deployment markers, incidents, and other events on your graphs:

```promql
# Deployment events
changes(prometheus_build_info[1m]) > 0
```

### 6. Keep It Simple

- **5-9 panels** per dashboard row (cognitive load research)
- **3-5 rows** per dashboard
- Use the **same time range** across panels
- Title panels clearly
- Add panel descriptions

### 7. Use the `$__rate_interval` Variable

Grafana provides a special variable that adapts to the dashboard's time range:

```promql
# Better than hardcoding [5m]
rate(http_requests_total[$__rate_interval])
```

This automatically adjusts the range window based on the dashboard resolution.

---

## Useful Dashboard Queries

### Golden Signals Dashboard

The four golden signals of monitoring:

```promql
# 1. Latency (p50, p95, p99)
histogram_quantile(0.50, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))

# 2. Traffic (requests per second)
sum(rate(http_requests_total[$__rate_interval]))

# 3. Errors (error rate %)
sum(rate(http_requests_total{status=~"5.."}[$__rate_interval]))
/
sum(rate(http_requests_total[$__rate_interval])) * 100

# 4. Saturation (resource utilization)
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval])) * 100)
```

### Node Exporter Dashboard (Host Metrics)

```promql
# CPU Usage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory Usage
(
  node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
) / node_memory_MemTotal_bytes * 100

# Disk Usage
(
  node_filesystem_size_bytes{mountpoint="/"} - node_filesystem_avail_bytes{mountpoint="/"}
) / node_filesystem_size_bytes{mountpoint="/"} * 100

# Network Traffic
rate(node_network_receive_bytes_total[5m])
rate(node_network_transmit_bytes_total[5m])

# Load Average
node_load1
node_load5
node_load15
```

---

## Key Takeaways

1. **Grafana is the standard visualization tool for Prometheus** — Rich, flexible, and purpose-built for time-series data.

2. **Add Prometheus as a data source** — Point to `http://prometheus:9090`, set the scrape interval.

3. **Three main panel types:**
   - **Time series** — Trends over time (request rates, latency percentiles)
   - **Gauge** — Current value on a dial (CPU, memory, disk usage)
   - **Table** — Multiple values in rows (target status, top-N lists)

4. **Use `$__rate_interval`** — Grafana's smart variable adapts to zoom level.

5. **Use template variables** — Make dashboards reusable across jobs, instances, environments.

6. **Set meaningful thresholds** — Green/yellow/red based on your actual SLOs.

7. **Follow the Golden Signals** — Latency, traffic, errors, saturation.

8. **Keep dashboards simple** — 5-9 panels per row, clear titles, consistent units.

---

## Further Reading

- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Prometheus Data Source Guide](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
- [Grafana Dashboard Best Practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Grafana Dashboard Examples](https://grafana.com/grafana/dashboards/)
- Pre-built dashboards: [Node Exporter Full](https://grafana.com/grafana/dashboards/1860), [Prometheus 2.0 Overview](https://grafana.com/grafana/dashboards/3662)

### Next Video in Series
- [Video 9: Monitoring Linux Host Metrics with Prometheus](../09-monitoring-linux-hosts.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
