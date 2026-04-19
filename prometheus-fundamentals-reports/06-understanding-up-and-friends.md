# Video 6: Understanding "up" and Friends in Prometheus

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 5:49  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=ap_Ms9GtK_U

---

## Table of Contents

1. [Overview](#overview)
2. [What Are Synthetic (Auto-Generated) Metrics?](#what-are-synthetic-auto-generated-metrics)
3. [The `up` Metric](#the-up-metric)
4. [Scrape Duration Metric](#scrape-duration-metric)
5. [Sample Limit and Size Metrics](#sample-limit-and-size-metrics)
6. [How Synthetic Metrics Are Generated](#how-synthetic-metrics-are-generated)
7. [Practical Queries Using Synthetic Metrics](#practical-queries-using-synthetic-metrics)
8. [Alerting on `up`](#alerting-on-up)
9. [Key Takeaways](#key-takeaways)
10. [Further Reading](#further-reading)

---

## Overview

This short but important video explains the **synthetic (auto-generated) metrics** that Prometheus creates automatically during every scrape. These metrics — most notably `up` — are fundamental to monitoring your monitoring system and detecting target failures.

**What you will learn:**
- What synthetic metrics are and why they exist
- How the `up` metric works and what it tells you
- Other synthetic metrics Prometheus generates
- How to use these metrics in practical queries and alerts
- Best practices for target health monitoring

---

## What Are Synthetic (Auto-Generated) Metrics?

### Definition

**Synthetic metrics** are metrics that Prometheus generates automatically during the scraping process. They are **not** exposed by the target application — Prometheus creates them based on the scrape result.

### Why They Exist

Prometheus needs a way to communicate metadata about the scraping process itself:
- Did the scrape succeed?
- How long did it take?
- How many samples were ingested?

These metrics are essential for meta-monitoring (monitoring your monitoring).

### Complete List of Synthetic Scrape Metrics

| Metric Name | Type | Description |
|-------------|------|-------------|
| `up` | Gauge | `1` if target was reachable, `0` if scrape failed |
| `scrape_duration_seconds` | Gauge | Duration of the scrape in seconds |
| `scrape_samples_scraped` | Gauge | Number of samples exposed by the target |
| `scrape_samples_post_metric_relabeling` | Gauge | Samples remaining after metric relabeling |
| `scrape_series_added` | Gauge | Number of new series added in this scrape |
| `scrape_timeout_seconds` | Gauge | The configured timeout for this scrape job |
| `scrape_sample_limit` | Gauge | The configured sample limit for this target |

**Note:** All these metrics automatically have the same labels as the scraped target (`job`, `instance`, etc.).

---

## The `up` Metric

### What Is `up`?

The `up` metric is a gauge that indicates whether Prometheus was able to successfully scrape a target:

| Value | Meaning |
|-------|---------|
| `up == 1` | The target was successfully scraped |
| `up == 0` | The scrape failed (target down, timeout, error, etc.) |

### Example

```promql
# Show up status for all targets
up

# Result:
up{instance="localhost:9090", job="prometheus"}       1
up{instance="localhost:9100", job="node-exporter"}    0   # DOWN!
up{instance="localhost:3000", job="grafana"}          1
```

### How `up` Is Determined

```
Scrape attempt:
│
├─► HTTP request succeeds AND response is valid?
│   ├─► Yes → up = 1
│   └─► No  → up = 0
│
Possible failure reasons:
• Target is not running
• Network connectivity issue
• Timeout (target too slow to respond)
• Invalid response format (not Prometheus exposition format)
• HTTP error status (4xx, 5xx)
• DNS resolution failure
• TLS/SSL certificate error
```

### Why `up` Is Critical

`up` is the foundation of **target health monitoring**. Without it, you wouldn't know if your targets are alive and being scraped successfully.

---

## Scrape Duration Metric

### `scrape_duration_seconds`

This metric tracks how long each scrape takes:

```promql
# Scrape duration for all targets
scrape_duration_seconds

# Average scrape duration per job
avg by (job) (scrape_duration_seconds)

# Targets with slow scrapes (> 5 seconds)
scrape_duration_seconds > 5
```

### Use Cases

| Use Case | Query |
|----------|-------|
| Identify slow targets | `topk(5, scrape_duration_seconds)` |
| Compare scrape durations | `scrape_duration_seconds / scrape_timeout_seconds` |
| Alert on slow scrapes | `scrape_duration_seconds > 10` |
| Track scrape duration trend | `avg(scrape_duration_seconds[1h])` |

---

## Sample Limit and Size Metrics

### `scrape_samples_scraped`

Number of samples the target exposed:

```promql
# Total samples scraped across all targets
sum(scrape_samples_scraped)

# Top targets by sample count
topk(10, scrape_samples_scraped)
```

### `scrape_samples_post_metric_relabeling`

Samples remaining after metric relabeling rules are applied:

```promql
# Difference shows how many samples were dropped by relabeling
scrape_samples_scraped - scrape_samples_post_metric_relabeling
```

### `scrape_series_added`

New series created in each scrape (indicator of cardinality churn):

```promql
# High series addition may indicate cardinality explosion
scrape_series_added > 1000

# Total new series per job
sum by (job) (scrape_series_added)
```

### `scrape_timeout_seconds`

The configured timeout for each scrape job:

```promql
# Compare actual duration to timeout
scrape_duration_seconds / scrape_timeout_seconds > 0.8
# Alert when scrapes are close to timing out
```

---

## How Synthetic Metrics Are Generated

### Timing

Synthetic metrics are generated **per scrape** and share the same timestamp as the scraped data:

```
Scrape at 14:00:00:
  1. Send HTTP GET to target
  2. Receive response
  3. Parse metrics
  4. Generate synthetic metrics (same timestamp: 14:00:00)
  5. Store everything in TSDB
```

### Label Attachment

All synthetic metrics automatically inherit the target's identifying labels:

```
Target: http://webserver:8080/metrics
Job:    web-service
Instance: webserver:8080

Synthetic metrics get:
  up{job="web-service", instance="webserver:8080"}
  scrape_duration_seconds{job="web-service", instance="webserver:8080"}
  ...
```

---

## Practical Queries Using Synthetic Metrics

### Query 1: Find All Down Targets

```promql
# Simple — all down targets
up == 0

# Down targets for more than 5 minutes (more reliable)
up == 0 unless up offset 5m == 1
```

### Query 2: Scrape Success Rate

```promql
# Percentage of successful scrapes per job
avg by (job) (up) * 100

# Overall scrape success rate
avg(up) * 100
```

### Query 3: Scrape Duration Analysis

```promql
# Top 5 slowest scrapes
topk(5, scrape_duration_seconds)

# Scrapes using > 80% of their timeout
scrape_duration_seconds / scrape_timeout_seconds > 0.8

# Average scrape duration per job over last hour
avg by (job) (scrape_duration_seconds[1h])
```

### Query 4: Cardinality Monitoring

```promql
# Total samples scraped
sum(scrape_samples_scraped)

# Samples dropped by relabeling
sum(scrape_samples_scraped - scrape_samples_post_metric_relabeling)

# New series churn (high values indicate problems)
sum(scrape_series_added)
```

### Query 5: Comprehensive Target Health Dashboard

```promql
# Target count per job
count by (job) (up)

# Down target count per job
count by (job) (up == 0)

# Target availability % per job
avg by (job) (up) * 100
```

---

## Alerting on `up`

### The Classic "InstanceDown" Alert

This is the most important alert in any Prometheus setup:

```yaml
groups:
  - name: target-health
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Target {{ $labels.instance }} is down"
          description: "{{ $labels.job }} at {{ $labels.instance }} has been down for more than 5 minutes."
```

### Best Practices for `up` Alerts

#### 1. Use a `for` Duration

Don't alert immediately on every failed scrape — a single failed scrape can happen due to network hiccups:

```yaml
# Good: Wait 5 minutes before alerting
for: 5m

# Bad: Alerts on every transient failure
# (no "for" or for: 0m)
```

#### 2. Exclude Maintenance Windows

```yaml
# Don't alert during known maintenance windows
expr: |
  up == 0
  unless on (instance)
  label_replace(maintenance_windows, "instance", "$1", "target", "(.*)")
```

#### 3. Alert on Scrape Duration

```yaml
- alert: SlowScrape
  expr: scrape_duration_seconds > 30
  for: 10m
  labels:
    severity: warning
  annotations:
    summary: "Slow scrape detected for {{ $labels.instance }}"
```

#### 4. Alert on High Cardinality Churn

```yaml
- alert: HighCardinalityChurn
  expr: sum by (job) (scrape_series_added) > 10000
  for: 15m
  labels:
    severity: warning
  annotations:
    summary: "High cardinality churn detected for {{ $labels.job }}"
```

### Common Mistake: Querying `up` with `rate()`

```promql
# WRONG — up is a gauge, not a counter!
rate(up[5m])

# CORRECT — use up directly, or avg_over_time for smoothing
avg_over_time(up[5m])
up == 0
```

---

## Key Takeaways

1. **Synthetic metrics are auto-generated** — Prometheus creates them during every scrape; they're not from the target.

2. **`up` is the most important synthetic metric** — `1` = target reachable, `0` = scrape failed. Foundation of all health monitoring.

3. **Other useful synthetic metrics:**
   - `scrape_duration_seconds` — How long scrapes take
   - `scrape_samples_scraped` — How many samples per target
   - `scrape_series_added` — Cardinality churn indicator
   - `scrape_timeout_seconds` — Configured timeout

4. **Always alert on `up == 0`** — The `InstanceDown` alert is essential for any Prometheus deployment.

5. **Use a `for` duration** — Don't alert on transient failures; wait at least 5 minutes.

6. **`up` is a gauge** — Never use `rate()` on it.

7. **These metrics have the same labels as the scraped target** — Makes it easy to correlate with application metrics.

---

## Further Reading

- [Prometheus Scraping Documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)
- [Synthetic Metrics Reference](https://prometheus.io/docs/concepts/jobs_instances/)
- [Alerting Best Practices](https://prometheus.io/docs/practices/alerting/)

### Next Video in Series
- [Video 7: Understanding Prometheus Histograms](../07-understanding-histograms.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
