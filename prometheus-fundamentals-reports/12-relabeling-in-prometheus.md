# Video 12: Relabeling in Prometheus

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 10:52  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=mXvuKAb6ZwY

---

## Table of Contents

1. [Overview](#overview)
2. [What Is Relabeling?](#what-is-relabeling)
3. [The Relabeling Architecture and Flow](#the-relabeling-architecture-and-flow)
4. [Configuration Format](#configuration-format)
5. [Relabeling Actions](#relabeling-actions)
6. [Common Use Cases](#common-use-cases)
7. [Target Relabeling](#target-relabeling)
8. [Metric Relabeling](#metric-relabeling)
9. [Drop Unwanted Metrics](#drop-unwanted-metrics)
10. [Debugging Relabeling](#debugging-relabeling)
11. [Best Practices](#best-practices)
12. [Key Takeaways](#key-takeaways)
13. [Further Reading](#further-reading)

---

## Overview

Relabeling is one of the most powerful and flexible features of Prometheus — and one of the most confusing for newcomers. This video explains the relabeling architecture, how it fits into the scraping pipeline, and walks through practical examples you can use in your own deployments.

**What you will learn:**
- What relabeling is and why it exists
- The two relabeling stages: target relabeling and metric relabeling
- All available relabeling actions (`replace`, `keep`, `drop`, `labeldrop`, etc.)
- How to rewrite labels, filter targets, and drop unwanted metrics
- Common real-world use cases
- How to debug relabeling rules

---

## What Is Relabeling?

### Definition

**Relabeling** is Prometheus's mechanism for **modifying labels** on targets or metrics before they are scraped or stored. It uses a set of rules that are applied sequentially.

### Why Relabeling Exists

1. **Targets expose labels you don't want** — Clean up, rename, or drop them
2. **Targets are missing labels you need** — Add environment, team, or service labels
3. **Service discovery returns too many targets** — Filter to only the ones you care about
4. **Metrics expose too much data** — Drop expensive metrics before storage
5. **Internal labels need to become external** — Convert SD metadata to regular labels

### Two Stages of Relabeling

```
┌──────────────────────────────────────────────────────────────────┐
│                    SCRAPING PIPELINE                              │
├──────────────────┬──────────────────────┬────────────────────────┤
│                  │                      │                        │
│  Service Discovery│  TARGET RELABELING   │  METRIC RELABELING     │
│                  │                      │                        │
│  ┌──────────┐    │   ┌──────────┐       │   ┌──────────┐        │
│  │ K8s API  │───▶│──▶│ Rules    │──────▶│──▶│ Rules    │───────▶│──▶ TSDB
│  │ Consul   │    │   │          │       │   │          │        │
│  │ Files    │    │   │ • keep   │       │   │ • drop   │        │
│  │ Static   │    │   │ • drop   │       │   │ • replace│        │
│  └──────────┘    │   │ • replace│       │   │ • label* │        │
│                  │   │ • label* │       │   └──────────┘        │
│                  │   └──────────┘       │                        │
│                  │                      │                        │
│                  │  Controls WHICH      │  Controls WHAT         │
│                  │  targets to scrape   │  metrics to store      │
└──────────────────┴──────────────────────┴────────────────────────┘
```

| Stage | Configuration Key | Controls |
|-------|------------------|----------|
| **Target relabeling** | `relabel_configs` | Which targets to scrape |
| **Metric relabeling** | `metric_relabel_configs` | Which metrics to store |

---

## The Relabeling Architecture and Flow

### How Relabeling Rules Are Processed

Each relabeling rule is processed **in order** for each target/metric:

```
For each target:
  For each relabeling rule (in order):
    1. Check if the rule's regex matches the source labels
    2. If matched, apply the action
    3. If not matched, pass through unchanged
    4. If a 'keep' rule doesn't match → DROP the target
    5. If a 'drop' rule matches → DROP the target
```

---

## Configuration Format

### Basic Structure

```yaml
scrape_configs:
  - job_name: 'my-job'
    
    # TARGET relabeling (before scraping)
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
        action: replace
      
    # METRIC relabeling (after scraping, before storage)
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: 'expensive_metric.*'
        action: drop
```

### Rule Fields

| Field | Required | Description |
|-------|----------|-------------|
| `source_labels` | No | Labels to read from (defaults to `[]`) |
| `separator` | No | Separator between source labels (default: `;`) |
| `target_label` | Depends on action | Label to write to |
| `regex` | No | Regular expression to match (default: `(.*)`) |
| `replacement` | No | Value to write (default: `$1`) |
| `action` | No | The action to perform (default: `replace`) |

---

## Relabeling Actions

### `replace` — Set or Replace a Label

The most common action. Sets `target_label` to a value based on a regex match.

```yaml
# Example: Extract app name from __meta_kubernetes_pod_label_app
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_label_app]
    target_label: app
    action: replace

# Result: __meta_kubernetes_pod_label_app="myapp" → app="myapp"
```

```yaml
# Example: Set environment from a regex capture
relabel_configs:
  - source_labels: [__meta_ec2_tag_environment]
    target_label: env
    regex: '(.+)'
    replacement: '${1}'
    action: replace
```

### `keep` — Keep Only Matching Targets

Drop targets that DON'T match the regex.

```yaml
# Example: Only scrape pods with label "monitoring=true"
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_label_monitoring]
    regex: 'true'
    action: keep

# Non-matching targets are dropped entirely
```

### `drop` — Drop Matching Targets

Drop targets that DO match the regex.

```yaml
# Example: Don't scrape pods labeled "monitoring=skip"
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_label_monitoring]
    regex: 'skip'
    action: drop
```

### `labelkeep` — Keep Only Specified Labels

Drop all labels EXCEPT the ones listed.

```yaml
# Example: Keep only these labels
metric_relabel_configs:
  - regex: 'job|instance|__name__|env|app'
    action: labelkeep
```

### `labeldrop` — Drop Specified Labels

Drop labels that match the regex.

```yaml
# Example: Drop all temporary labels
metric_relabel_configs:
  - regex: 'temp_.*'
    action: labeldrop
```

### `labelmap` — Map Prefix Labels

Copy labels matching a regex, removing the prefix.

```yaml
# Example: Convert __meta_kubernetes_pod_label_* to just label_*
relabel_configs:
  - regex: '__meta_kubernetes_pod_label_(.+)'
    replacement: 'pod_label_${1}'
    action: labelmap

# __meta_kubernetes_pod_label_app="myapp" → pod_label_app="myapp"
```

### `hashmod` — Sharding

Calculate a hash modulo for horizontal sharding.

```yaml
# Example: Shard targets across 3 Prometheus instances
relabel_configs:
  - source_labels: [__address__]
    modulus: 3
    target_label: __tmp_hash
    action: hashmod
  - source_labels: [__tmp_hash]
    regex: '^1$'  # Only keep hash == 1 (second shard)
    action: keep
```

---

## Common Use Cases

### Use Case 1: Rename a Label

```yaml
# Rename 'environment' to 'env'
metric_relabel_configs:
  - source_labels: [environment]
    target_label: env
    action: replace
```

### Use Case 2: Add a Static Label

```yaml
# Add 'team=backend' to all targets in this job
relabel_configs:
  - target_label: team
    replacement: 'backend'
```

### Use Case 3: Extract Part of a Value

```yaml
# Extract region from availability zone (us-east-1a → us-east-1)
relabel_configs:
  - source_labels: [__meta_ec2_availability_zone]
    regex: '([a-z]+-[a-z]+-[0-9]+)[a-z]'
    target_label: region
    replacement: '${1}'
```

### Use Case 4: Filter by Multiple Labels

```yaml
# Only keep pods with specific label AND in specific namespace
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_label_app, __meta_kubernetes_namespace]
    separator: ';'
    regex: 'myapp;production'
    action: keep
```

### Use Case 5: Rewrite Instance Address

```yaml
# Use pod IP instead of service endpoint (Kubernetes)
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_ip]
    regex: '(.+)'
    target_label: __address__
    replacement: '${1}:8080'
```

---

## Target Relabeling

### What It Controls

**Target relabeling** (`relabel_configs`) determines:
- Which discovered targets to actually scrape
- What labels to attach to targets
- How to construct the scrape URL

### Important Internal Labels

| Label | Description |
|-------|-------------|
| `__address__` | Host:port to scrape (default: target address) |
| `__scheme__` | HTTP scheme (`http` or `https`) |
| `__metrics_path__` | URL path to scrape (default: `/metrics`) |
| `__param_*` | URL query parameters |
| `__scrape_interval__` | Override scrape interval |
| `__scrape_timeout__` | Override scrape timeout |

### Example: Override Scrape Path

```yaml
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    target_label: __metrics_path__
    action: replace
    regex: '(.+)'
```

### Example: Kubernetes Service Discovery

```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # Only scrape pods with prometheus.io/scrape: "true" annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        regex: 'true'
        action: keep
      
      # Use custom port if specified
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        target_label: __address__
        regex: '(.+)'
        replacement: '${1}'
        action: replace
      
      # Set metrics path
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        target_label: __metrics_path__
        regex: '(.+)'
        action: replace
      
      # Copy pod labels
      - regex: '__meta_kubernetes_pod_label_(.+)'
        action: labelmap
      
      # Set namespace and pod name
      - source_labels: [__meta_kubernetes_namespace]
        target_label: kubernetes_namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: kubernetes_pod_name
```

---

## Metric Relabeling

### What It Controls

**Metric relabeling** (`metric_relabel_configs`) determines:
- Which scraped metrics to keep or drop
- How to modify metric labels before storage

### Common Use: Drop Expensive Metrics

```yaml
metric_relabel_configs:
  # Drop go_* metrics (Go runtime internals — often not needed)
  - source_labels: [__name__]
    regex: 'go_.*'
    action: drop
  
  # Drop process_* metrics
  - source_labels: [__name__]
    regex: 'process_.*'
    action: drop
  
  # Drop a specific high-cardinality metric
  - source_labels: [__name__]
    regex: 'http_request_duration_seconds_bucket'
    action: drop
```

### Drop Metrics by Label

```yaml
# Drop all metrics for the /health endpoint
metric_relabel_configs:
  - source_labels: [endpoint]
    regex: '/health'
    action: drop
```

### Keep Only Specific Metrics

```yaml
# Keep only these metrics (drop everything else)
metric_relabel_configs:
  - source_labels: [__name__]
    regex: 'up|http_requests_total|http_request_duration_seconds.*'
    action: keep
```

---

## Drop Unwanted Metrics

### The Cost of Unwanted Metrics

Every time series stored in Prometheus has a cost:
- Memory (active series)
- Disk (TSDB blocks)
- CPU (compaction, querying)

Dropping metrics at ingestion time saves all of these.

### Identifying Expensive Metrics

```promql
# Top 10 metrics by series count
topk(10, count by (__name__) ({__name__=~"."}))

# Total active series
prometheus_tsdb_head_series

# Series added per scrape
scrape_series_added
```

### Common Metrics to Consider Dropping

| Metric Pattern | Reason |
|----------------|--------|
| `go_.*` | Go runtime internals — rarely useful in production |
| `process_.*` | Process-level metrics — may duplicate node_exporter data |
| `.*_bucket{le="\+Inf"}` | Redundant — same as `_count` |
| `prometheus_.*` | Prometheus self-monitoring — may not need all |
| `.*_created` | Gauge for creation timestamps — often not needed |

---

## Debugging Relabeling

### Method 1: Use the Prometheus UI

1. Go to **Status** → **Targets**
2. Click on a target to see:
   - Before relabeling labels
   - After relabeling labels
   - Which relabeling rules were applied

### Method 2: Use promtool

```bash
# Test relabeling rules against sample data
promtool test rules relabeling_test.yml
```

### Method 3: Enable Debug Logging

```yaml
global:
  scrape_configs:
    - job_name: 'debug'
      relabel_configs:
        - ...
```

Look at Prometheus logs for relabeling output.

### Common Debugging Query

```promql
# Check what labels a target actually has
up{job="my-job"}

# Check metric names being stored
{__name__=~"http_.*", job="my-job"}
```

---

## Best Practices

1. **Order matters** — Rules are applied sequentially; place `keep`/`drop` rules strategically.

2. **Be explicit** — Always specify `source_labels` and `action` for clarity.

3. **Test before applying** — Use `promtool` or the Prometheus UI to test rules.

4. **Document your rules** — Add comments explaining why each rule exists.

5. **Don't drop `up`** — Never drop the `up` metric; it's essential for monitoring.

6. **Use metric relabeling for cost control** — Drop expensive metrics before storage.

7. **Keep target relabeling simple** — Complex rules are hard to debug.

8. **Monitor relabeling** — Watch `prometheus_tsdb_head_series` after changes.

---

## Key Takeaways

1. **Two stages:** Target relabeling (`relabel_configs`) controls what to scrape; metric relabeling (`metric_relabel_configs`) controls what to store.

2. **Actions:** `replace`, `keep`, `drop`, `labelkeep`, `labeldrop`, `labelmap`, `hashmod`.

3. **Regex is powerful** — Use capture groups for flexible label manipulation.

4. **Target relabeling** — Filter targets from service discovery, set labels, modify scrape parameters.

5. **Metric relabeling** — Drop expensive metrics, rename labels, filter what gets stored.

6. **Internal labels** (`__*`) — Used during relabeling; removed before storage (unless preserved).

7. **Order matters** — Rules are processed sequentially from top to bottom.

8. **Debug via the Targets page** — See before/after labels for each target.

---

## Further Reading

- [Prometheus Relabeling Documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config)
- [Relabeling Blog Post (Brian Brazil)](https://www.robustperception.io/life-of-a-label/)
- [Relabeling Tricks](https://prometheus.io/docs/practices/relabeling/)
- [promtool Documentation](https://prometheus.io/docs/prometheus/latest/command-line/promtool/)

### Next Video in Series
- [Video 13: Grafana Heatmaps for Prometheus Histograms](../13-grafana-heatmaps.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
