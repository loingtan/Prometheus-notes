# Video 2: Getting Started with Prometheus

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 8:08  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=OxZmn4svOyA

---

## Table of Contents

1. [Overview](#overview)
2. [Downloading Prometheus](#downloading-prometheus)
3. [Understanding the Prometheus Configuration File](#understanding-the-prometheus-configuration-file)
4. [Starting the Prometheus Server](#starting-the-prometheus-server)
5. [Exploring the Prometheus Web UI](#exploring-the-prometheus-web-ui)
6. [Verifying Prometheus is Scraping Itself](#verifying-prometheus-is-scraping-itself)
7. [Key Files and Directories](#key-files-and-directories)
8. [Troubleshooting Tips](#troubleshooting-tips)
9. [Key Takeaways](#key-takeaways)
10. [Further Reading](#further-reading)

---

## Overview

This video is a **hands-on, minimal setup tutorial** that walks you through downloading, configuring, and running Prometheus for the first time. By the end of this video, you will have a working Prometheus server scraping itself — the foundation for everything else in the series.

**What you will learn:**
- How to download Prometheus for your platform
- The structure of a basic `prometheus.yml` configuration file
- How to start the Prometheus server
- How to navigate the built-in web UI
- How to verify that scraping is working

**Prerequisites:**
- Basic command-line knowledge
- A Linux/macOS/Windows machine
- No prior Prometheus experience required

---

## Downloading Prometheus

### Step 1: Go to the Official Download Page

Visit: https://prometheus.io/download/

You will find pre-built binaries for:
- Linux (amd64, arm64, armv7, etc.)
- macOS/Darwin (amd64, arm64)
- Windows (amd64)
- FreeBSD

### Step 2: Download and Extract

**For Linux (most common):**

```bash
# Download the latest release (check the website for the current version)
wget https://github.com/prometheus/prometheus/releases/download/v2.47.0/prometheus-2.47.0.linux-amd64.tar.gz

# Extract the archive
tar xvfz prometheus-2.47.0.linux-amd64.tar.gz

# Change into the directory
cd prometheus-2.47.0.linux-amd64/
```

**For macOS (using Homebrew):**

```bash
brew install prometheus
```

**For Docker:**

```bash
docker run -p 9090:9090 prom/prometheus
```

### What's Inside the Archive

```
prometheus-2.47.0.linux-amd64/
├── prometheus              # The main server binary
├── promtool                # Configuration validation and debugging tool
├── prometheus.yml          # Default configuration file
├── console_libraries/      # Console template libraries
├── consoles/               # Console templates
├── LICENSE
├── NOTICE
└── *.md
```

| File/Directory | Purpose |
|----------------|---------|
| `prometheus` | The main Prometheus server binary |
| `promtool` | CLI tool for checking configs, running queries, debugging |
| `prometheus.yml` | Default configuration file (YAML) |
| `consoles/` | Built-in console templates for the web UI |
| `console_libraries/` | Shared libraries for console templates |

---

## Understanding the Prometheus Configuration File

The configuration file (`prometheus.yml`) is the heart of your Prometheus setup. Let's examine a minimal configuration.

### Minimal Configuration Example

```yaml
global:
  scrape_interval: 15s     # How often to scrape targets
  evaluation_interval: 15s  # How often to evaluate rules

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

### Configuration Sections Explained

#### `global` Section

Sets default values that apply to all scrape configurations unless overridden.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `scrape_interval` | 1m | How frequently to scrape targets |
| `evaluation_interval` | 1m | How frequently to evaluate rules |
| `scrape_timeout` | 10s | How long until a scrape request times out |
| `external_labels` | none | Labels to add to any time series when alerting or remote-writing |

#### `scrape_configs` Section

Defines the list of targets Prometheus should scrape. Each entry is called a **"job"**.

| Parameter | Description |
|-----------|-------------|
| `job_name` | A name for this group of targets (becomes the `job` label) |
| `static_configs` | Manually defined list of targets |
| `targets` | List of `host:port` addresses to scrape |

### Understanding Jobs and Instances

When Prometheus scrapes a target, it automatically adds two labels:

- **`job`** — The value of `job_name` from the scrape config
- **`instance`** — The `host:port` of the target being scraped

So for the config above, scraped metrics will have:
```
up{job="prometheus", instance="localhost:9090"}
```

### Common Configuration Options

A more complete scrape configuration:

```yaml
scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 5s           # Override global interval for this job
    metrics_path: '/metrics'       # The HTTP path to scrape (default: /metrics)
    scheme: 'http'                 # HTTP or HTTPS
    static_configs:
      - targets: 
        - 'localhost:9090'
        - 'localhost:9091'         # Multiple targets
        labels:
          env: 'production'         # Additional labels for all targets
```

---

## Starting the Prometheus Server

### Basic Start

```bash
# Run with default config (prometheus.yml in current directory)
./prometheus
```

### With Custom Config

```bash
# Specify a custom configuration file
./prometheus --config.file=prometheus-custom.yml
```

### Common Command-Line Flags

| Flag | Description |
|------|-------------|
| `--config.file` | Path to configuration file |
| `--storage.tsdb.path` | Where to store TSDB data (default: `data/`) |
| `--storage.tsdb.retention.time` | How long to retain data (default: 15d) |
| `--storage.tsdb.retention.size` | Maximum storage size |
| `--web.listen-address` | Address to listen on (default: `0.0.0.0:9090`) |
| `--web.enable-lifecycle` | Enable reload and shutdown via HTTP endpoints |
| `--log.level` | Log level: debug, info, warn, error (default: info) |

### Example with Options

```bash
./prometheus \
  --config.file=prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=30d \
  --web.listen-address=0.0.0.0:9090 \
  --web.enable-lifecycle
```

### Expected Output

When Prometheus starts successfully, you'll see logs like:

```
ts=2023-01-01T00:00:00.000Z caller=main.go:XXX level=info msg="No time or size retention was set so using the default time retention" duration=15d
ts=2023-01-01T00:00:00.000Z caller=main.go:XXX level=info msg="Starting Prometheus Server" mode=server version="(version=2.47.0, branch=HEAD, ...)"
ts=2023-01-01T00:00:00.000Z caller=main.go:XXX level=info msg="Start listening for connections" address=0.0.0.0:9090
...
ts=2023-01-01T00:00:00.000Z caller=main.go:XXX level=info msg="Server is ready to receive web requests."
```

The last line confirms Prometheus is ready.

### Running in Background / As a Service

**Using `nohup`:**
```bash
nohup ./prometheus --config.file=prometheus.yml &
```

**Using `systemd` (production):**
```ini
# /etc/systemd/system/prometheus.service
[Unit]
Description=Prometheus Monitoring System
After=network.target

[Service]
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus
Restart=always
User=prometheus

[Install]
WantedBy=multi-user.target
```

---

## Exploring the Prometheus Web UI

Once Prometheus is running, open your browser to: **http://localhost:9090**

### Main Pages

#### 1. Expression Browser ("/graph")

The default landing page. Two tabs:

- **Graph tab** — Visualize query results as a graph over time
- **Console tab** — See tabular results of your query

**How to use:**
1. Enter a PromQL expression in the query box
2. Click "Execute"
3. Switch between Graph and Console views

**Try these queries:**
```promql
up                                      # Show all targets and their up/down status
prometheus_http_requests_total          # Total HTTP requests to Prometheus itself
prometheus_tsdb_head_series             # Number of active time series
```

#### 2. Status Pages

| Page | Path | What It Shows |
|------|------|---------------|
| Targets | `/targets` | All configured scrape targets and their health |
| Service Discovery | `/service-discovery` | Discovered targets from SD mechanisms |
| Configuration | `/config` | Currently loaded configuration |
| Rules | `/rules` | Currently loaded alerting/recording rules |
| Runtime & Build Info | `/status` | Version, flags, runtime information |
| TSDB Status | `/tsdb-status` | Time-series database statistics |

#### 3. Alerts Page ("/alerts")

Shows the current state of all configured alerts:
- **Inactive** — Condition not met
- **Pending** — Condition met but `for` duration not yet elapsed
- **Firing** — Condition met for required duration, alert sent to Alertmanager

---

## Verifying Prometheus is Scraping Itself

### Step 1: Check the Targets Page

Navigate to **http://localhost:9090/targets**

You should see:
```
prometheus (1/1 up)
  - http://localhost:9090/metrics   STATE: UP
```

A green "UP" indicator means scraping is successful. "DOWN" would indicate a problem.

### Step 2: Query the `up` Metric

In the expression browser, run:
```promql
up
```

You should see:
```
up{instance="localhost:9090", job="prometheus"}  1
```

The value `1` means the target is up. A value of `0` means it's down.

### Step 3: Explore Built-in Metrics

Prometheus exposes many metrics about itself. Try these:

```promql
# Total scrape time
prometheus_target_interval_length_seconds

# Number of samples ingested per second
rate(prometheus_tsdb_head_samples_appended_total[5m])

# Memory usage
process_resident_memory_bytes{job="prometheus"}

# Build info
prometheus_build_info
```

---

## Key Files and Directories

### After First Run

```
prometheus-2.47.0.linux-amd64/
├── prometheus
├── promtool
├── prometheus.yml
├── data/                    # Created automatically — stores TSDB data
│   ├── wal/                 # Write-ahead log
│   └── chunks_head/         # In-memory chunks
└── ...
```

**Important:** The `data/` directory contains all your time-series data. In production:
- Place it on fast, durable storage (SSD recommended)
- Back it up if retention is critical
- Monitor its size — it grows with the number of time series and retention period

### Configuration Reload

You can reload the configuration without restarting:

```bash
# Method 1: Send SIGHUP signal
kill -HUP <prometheus-pid>

# Method 2: HTTP POST (requires --web.enable-lifecycle flag)
curl -X POST http://localhost:9090/-/reload
```

### Graceful Shutdown

```bash
# Send SIGTERM for graceful shutdown
kill -TERM <prometheus-pid>

# Or via HTTP (requires --web.enable-lifecycle)
curl -X POST http://localhost:9090/-/quit
```

---

## Troubleshooting Tips

### Problem: "bind: address already in use"

**Cause:** Something is already using port 9090.  
**Fix:** Use a different port: `--web.listen-address=0.0.0.0:9091`

### Problem: "permission denied"

**Cause:** Prometheus can't write to the data directory.  
**Fix:** Ensure the user running Prometheus has write permissions:
```bash
mkdir -p /var/lib/prometheus
chown -R prometheus:prometheus /var/lib/prometheus
```

### Problem: Target shows as DOWN

**Checklist:**
- Is the target process running?
- Can you reach it manually? `curl http://localhost:9090/metrics`
- Is the port and path correct in `prometheus.yml`?
- Check the error message on the /targets page
- Check Prometheus logs for scrape errors

### Problem: Changes to config not applied

**Cause:** You need to reload or restart Prometheus after config changes.  
**Fix:** Send SIGHUP or use the reload endpoint.

### Problem: "unknown long flag" errors

**Cause:** Using an old version of Prometheus with new flags.  
**Fix:** Check `./prometheus --help` for available flags in your version.

---

## Key Takeaways

1. **Prometheus is a single binary** — Download, extract, and run. No complex dependencies.

2. **Configuration is YAML-based** — The `prometheus.yml` file controls everything. Start simple and build up.

3. **Prometheus scrapes itself by default** — The minimal config includes self-monitoring, so you immediately have data to explore.

4. **The web UI is powerful** — Expression browser, targets page, status pages — all built-in at `:9090`.

5. **Use `promtool` to validate configs** — Before reloading, check your config:
   ```bash
   ./promtool check config prometheus.yml
   ```

6. **Data is stored locally** — The `data/` directory is your TSDB. Plan storage accordingly.

7. **Production considerations:**
   - Run as a systemd service for auto-restart
   - Use persistent storage for the data directory
   - Enable configuration reload endpoint
   - Set appropriate retention policies
   - Monitor Prometheus itself (meta-monitoring)

---

## Quick Reference Card

```bash
# Download & extract
wget https://github.com/prometheus/prometheus/releases/download/v2.47.0/prometheus-2.47.0.linux-amd64.tar.gz
tar xvfz prometheus-2.47.0.linux-amd64.tar.gz
cd prometheus-2.47.0.linux-amd64/

# Validate config
./promtool check config prometheus.yml

# Start Prometheus
./prometheus --config.file=prometheus.yml

# Start with common options
./prometheus \
  --config.file=prometheus.yml \
  --storage.tsdb.retention.time=30d \
  --web.enable-lifecycle

# Reload config
kill -HUP $(pgrep prometheus)
# or
curl -X POST http://localhost:9090/-/reload

# Useful URLs
# http://localhost:9090          - Expression browser
# http://localhost:9090/targets  - Targets status
# http://localhost:9090/config   - Current configuration
# http://localhost:9090/metrics  - Prometheus's own metrics
```

---

## Further Reading

- [First Steps with Prometheus (Official)](https://prometheus.io/docs/introduction/first_steps/)
- [Configuration Documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [promtool Documentation](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)
- [Prometheus: Up & Running, Chapter 2](https://www.oreilly.com/library/view/prometheus-up/9781098123918/)

### Next Video in Series
- [Video 3: Understanding Prometheus Metric Types](../03-understanding-metric-types.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
