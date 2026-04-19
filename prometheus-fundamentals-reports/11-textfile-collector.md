# Video 11: Exposing Custom Host Metrics Using the Prometheus Node Exporter Textfile Collector

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 4:12  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=dGMhynriydE

---

## Table of Contents

1. [Overview](#overview)
2. [What Is the Textfile Collector?](#what-is-the-textfile-collector)
3. [How the Textfile Collector Works](#how-the-textfile-collector-works)
4. [Use Cases](#use-cases)
5. [Creating Textfile Metrics](#creating-textfile-metrics)
6. [Configuring the Textfile Collector](#configuring-the-textfile-collector)
7. [Best Practices](#best-practices)
8. [Example: Cron Job Monitoring](#example-cron-job-monitoring)
9. [Example: Custom System Metrics](#example-custom-system-metrics)
10. [Key Takeaways](#key-takeaways)
11. [Further Reading](#further-reading)

---

## Overview

This short video explains how to use the Node Exporter's **textfile collector** to expose custom metrics from your hosts. The textfile collector is a simple but powerful mechanism for integrating shell scripts, cron jobs, and other non-Prometheus-native tools with your monitoring system.

**What you will learn:**
- What the textfile collector is and when to use it
- How to write metrics to a text file in the Prometheus format
- How to configure Node Exporter to read textfile metrics
- Common use cases and best practices

---

## What Is the Textfile Collector?

### Definition

The **textfile collector** is a Node Exporter module that reads Prometheus-formatted metrics from **text files** on disk and exposes them alongside other system metrics.

### Architecture

```
┌──────────────────┐     writes      ┌─────────────────┐
│  Your Script     │────────────────▶│  Text File      │
│  (Bash/Python)   │   /var/lib/node │  (*.prom)       │
└──────────────────┘   _exporter/    └─────────────────┘
                                         │ reads
                                         ▼
                                    ┌─────────────────┐
                                    │  Node Exporter  │◀── Prometheus
                                    │  (Textfile      │    scrapes
                                    │   Collector)    │
                                    └─────────────────┘
```

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **File format** | Standard Prometheus text exposition format |
| **File extension** | `.prom` (recommended, not required) |
| **Read interval** | On every scrape (metrics are always fresh) |
| **Atomic updates** | Use atomic file writes (write temp, rename) |
| **Metric types** | Supports all Prometheus metric types |

---

## How the Textfile Collector Works

1. Node Exporter reads all `.prom` files from a configured directory
2. Parses the metrics in each file
3. Exposes them at `http://host:9100/metrics` alongside other node metrics
4. Prometheus scrapes the combined output

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| **Cron job monitoring** | Track success/failure and duration of cron jobs |
| **Custom hardware metrics** | Temperature sensors, fan speeds, UPS status |
| **Application-specific data** | Queue depths, cache hit rates from non-HTTP apps |
| **Backup monitoring** | Last backup time, backup size, backup success |
| **Security audits** | Failed login attempts, certificate expiration |
| **Batch job metrics** | Track progress and completion of batch processing |
| **Third-party integration** | Bridge data from tools that don't natively support Prometheus |

---

## Creating Textfile Metrics

### Step 1: Write a Script

Create a script that outputs metrics in the Prometheus text format:

```bash
#!/bin/bash
# /usr/local/bin/generate-custom-metrics.sh

TEXTFILE_DIR="/var/lib/node_exporter/textfile"

# Example 1: Track last successful backup
LAST_BACKUP=$(stat -c %Y /backup/latest.tar.gz 2>/dev/null || echo 0)
echo "# HELP backup_last_success_timestamp Unix timestamp of last successful backup" > "$TEXTFILE_DIR/backup.prom.$$"
echo "# TYPE backup_last_success_timestamp gauge" >> "$TEXTFILE_DIR/backup.prom.$$"
echo "backup_last_success_timestamp $LAST_BACKUP" >> "$TEXTFILE_DIR/backup.prom.$$"

# Example 2: Track certificate expiration
echo "# HELP ssl_cert_expiry_timestamp Unix timestamp of SSL certificate expiration" >> "$TEXTFILE_DIR/backup.prom.$$"
echo "# TYPE ssl_cert_expiry_timestamp gauge" >> "$TEXTFILE_DIR/backup.prom.$$"
echo "ssl_cert_expiry_timestamp $(openssl x509 -enddate -noout -in /etc/ssl/cert.pem -dateopt iso_8601 | date -f - +%s 2>/dev/null || echo 0)" >> "$TEXTFILE_DIR/backup.prom.$$"

# Atomically move the file into place
mv "$TEXTFILE_DIR/backup.prom.$$" "$TEXTFILE_DIR/backup.prom"
```

### Step 2: Schedule the Script

```bash
# Run every 5 minutes via cron
crontab -e
*/5 * * * * /usr/local/bin/generate-custom-metrics.sh
```

### Step 3: Configure Node Exporter

```bash
./node_exporter --collector.textfile.directory=/var/lib/node_exporter/textfile
```

---

## Configuring the Textfile Collector

### Command-Line Flag

```bash
# Enable textfile collector with custom directory
./node_exporter \
  --collector.textfile.directory=/var/lib/node_exporter/textfile

# Or in systemd service file
ExecStart=/usr/local/bin/node_exporter \
  --collector.textfile.directory=/var/lib/node_exporter/textfile
```

### File Permissions

```bash
# Create directory
sudo mkdir -p /var/lib/node_exporter/textfile

# Set ownership (node_exporter user needs read access)
sudo chown -R node_exporter:node_exporter /var/lib/node_exporter/textfile

# Allow script to write there (if script runs as different user)
sudo chmod 775 /var/lib/node_exporter/textfile
```

---

## Best Practices

### 1. Atomic File Writes

Always write to a temporary file, then rename:

```bash
# Good: Atomic update
write_metrics > "$TEXTFILE_DIR/metrics.prom.$$"
mv "$TEXTFILE_DIR/metrics.prom.$$" "$TEXTFILE_DIR/metrics.prom"

# Bad: Partial reads if Prometheus scrapes during write
write_metrics > "$TEXTFILE_DIR/metrics.prom"
```

### 2. Use `.prom` Extension

While not required, it's the convention and helps identify metric files.

### 3. Include HELP and TYPE Lines

```prometheus
# HELP my_metric_description What this metric measures
# TYPE my_metric_type gauge
my_metric_name{label="value"} 42
```

### 4. Clean Up Old Files

Remove stale `.prom` files to avoid exposing outdated metrics:

```bash
# Remove files older than 24 hours
find /var/lib/node_exporter/textfile -name "*.prom" -mtime +1 -delete
```

### 5. Validate Output

Use `promtool` to validate your textfile metrics:

```bash
promtool check metrics /var/lib/node_exporter/textfile/metrics.prom
```

---

## Example: Cron Job Monitoring

### Problem

You need to monitor whether a cron job is running successfully and how long it takes.

### Solution

```bash
#!/bin/bash
# /usr/local/bin/backup-with-metrics.sh

TEXTFILE_DIR="/var/lib/node_exporter/textfile"
JOB_NAME="database_backup"

# Record start time
START_TIME=$(date +%s)

# Run the actual job
if pg_dump mydb > /backup/mydb-$(date +%Y%m%d).sql 2>/tmp/backup.err; then
    STATUS=1  # Success
else
    STATUS=0  # Failure
fi

# Calculate duration
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))

# Write metrics
{
    echo "# HELP cron_job_last_run_timestamp Unix timestamp of last job run"
    echo "# TYPE cron_job_last_run_timestamp gauge"
    echo "cron_job_last_run_timestamp{job=\"$JOB_NAME\"} $END_TIME"
    
    echo "# HELP cron_job_last_run_duration_seconds Duration of last job run"
    echo "# TYPE cron_job_last_run_duration_seconds gauge"
    echo "cron_job_last_run_duration_seconds{job=\"$JOB_NAME\"} $DURATION"
    
    echo "# HELP cron_job_last_run_success Whether the last job run succeeded (1) or not (0)"
    echo "# TYPE cron_job_last_run_success gauge"
    echo "cron_job_last_run_success{job=\"$JOB_NAME\"} $STATUS"
} > "$TEXTFILE_DIR/cron.prom.$$"

mv "$TEXTFILE_DIR/cron.prom.$$" "$TEXTFILE_DIR/cron.prom"
```

### PromQL Queries

```promql
# Check if backup ran in the last 25 hours
time() - cron_job_last_run_timestamp{job="database_backup"} < 25 * 3600

# Alert: backup took too long
cron_job_last_run_duration_seconds{job="database_backup"} > 3600

# Alert: last backup failed
cron_job_last_run_success{job="database_backup"} == 0
```

---

## Example: Custom System Metrics

### SSL Certificate Expiration

```bash
#!/bin/bash
# /usr/local/bin/check-certs.sh

TEXTFILE_DIR="/var/lib/node_exporter/textfile"

for cert in /etc/ssl/certs/*.pem; do
    NAME=$(basename "$cert" .pem)
    EXPIRY=$(openssl x509 -enddate -noout -in "$cert" 2>/dev/null | cut -d= -f2 | date -f - +%s 2>/dev/null)
    
    if [ -n "$EXPIRY" ]; then
        echo "ssl_cert_expiry_timestamp{cert=\"$NAME\"} $EXPIRY"
    fi
done > "$TEXTFILE_DIR/certs.prom.$$"

mv "$TEXTFILE_DIR/certs.prom.$$" "$TEXTFILE_DIR/certs.prom"
```

### PromQL Alert

```promql
# Alert: certificate expires in less than 30 days
ssl_cert_expiry_timestamp - time() < 30 * 24 * 3600
```

### Custom Temperature Monitoring

```bash
#!/bin/bash
# Read temperature from a hardware sensor

TEMP=$(cat /sys/class/thermal/thermal_zone0/temp 2>/dev/null)
if [ -n "$TEMP" ]; then
    # Convert millidegrees to degrees
    TEMP_C=$(echo "scale=3; $TEMP / 1000" | bc)
    
    {
        echo "# HELP hardware_temperature_celsius Hardware temperature in celsius"
        echo "# TYPE hardware_temperature_celsius gauge"
        echo "hardware_temperature_celsius{sensor=\"thermal_zone0\"} $TEMP_C"
    } > /var/lib/node_exporter/textfile/temp.prom.$$"
    
    mv "/var/lib/node_exporter/textfile/temp.prom.$$" "/var/lib/node_exporter/textfile/temp.prom"
fi
```

---

## Key Takeaways

1. **The textfile collector reads `.prom` files** — Any script can write metrics to a text file for Prometheus to scrape.

2. **Use atomic writes** — Write to a temp file, then rename. Prevents partial reads.

3. **Common use cases** — Cron job monitoring, SSL cert expiry, custom hardware, batch jobs.

4. **Metrics format** — Standard Prometheus text exposition format with `# HELP` and `# TYPE` lines.

5. **Configure with `--collector.textfile.directory`** — Node Exporter reads all `.prom` files from this directory.

6. **A simple but powerful integration pattern** — Bridges any script or tool with Prometheus.

---

## Further Reading

- [Node Exporter Textfile Collector README](https://github.com/prometheus/node_exporter#textfile-collector)
- [Prometheus Exposition Formats](https://prometheus.io/docs/instrumenting/exposition_formats/)
- [promtool Documentation](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)

### Next Video in Series
- [Video 12: Relabeling in Prometheus](../12-relabeling-in-prometheus.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
