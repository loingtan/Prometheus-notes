# Video 10: Don't Make These 6 Prometheus Monitoring Mistakes

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 10:43  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=NEMsO1qeI1s

---

## Table of Contents

1. [Overview](#overview)
2. [Mistake 1: Using `rate()` on Gauges](#mistake-1-using-rate-on-gauges)
3. [Mistake 2: Missing `rate()` on Counters](#mistake-2-missing-rate-on-counters)
4. [Mistake 3: Averaging Percentiles](#mistake-3-averaging-percentiles)
5. [Mistake 4: Using the Wrong Bucket Layout for Histograms](#mistake-4-using-the-wrong-bucket-layout-for-histograms)
6. [Mistake 5: High-Cardinality Labels](#mistake-5-high-cardinality-labels)
7. [Mistake 6: Missing the `up` Metric Alert](#mistake-6-missing-the-up-metric-alert)
8. [Additional Best Practices](#additional-best-practices)
9. [Key Takeaways](#key-takeaways)
10. [Further Reading](#further-reading)

---

## Overview

This video covers the **six most common mistakes** people make when using Prometheus. These pitfalls are encountered frequently in production deployments and can lead to incorrect data, broken alerts, and even system outages. Learning to avoid these mistakes early will save you significant debugging time.

**What you will learn:**
- Why `rate()` should only be used on counters (not gauges)
- Why you must always use `rate()` (or similar) on counters
- Why averaging percentiles produces meaningless results
- How bucket layout affects histogram accuracy
- Why high-cardinality labels can crash your Prometheus server
- Why you must always alert on the `up` metric

---

## Mistake 1: Using `rate()` on Gauges

### The Mistake

```promql
# WRONG: Using rate() on a gauge
cpu_temperature_rate = rate(cpu_temperature_celsius[5m])
```

### Why It's Wrong

`rate()` is designed for **counters** — values that only ever increase (or reset). A gauge's value can go up and down arbitrarily. When you apply `rate()` to a gauge:

- A decrease in gauge value is interpreted as a counter reset
- This produces incorrect, meaningless values
- The result will be wrong or missing

### Example of the Problem

```
Time:        T1    T2    T3    T4    T5
Temperature: 45°C  48°C  44°C  42°C  47°C
                    ↑     ↑
                    │     │
               rate() sees this decrease as a "reset" and produces garbage
```

### The Correct Approach

For gauges, use gauge-appropriate functions:

```promql
# For change over time
delta(cpu_temperature_celsius[5m])    # Raw change

# For rate of change
deriv(cpu_temperature_celsius[5m])    # Per-second derivative

# For threshold alerting
cpu_temperature_celsius > 80         # Direct threshold

# For average over time
avg_over_time(cpu_temperature_celsius[5m])

# For min/max over time
min_over_time(cpu_temperature_celsius[5m])
max_over_time(cpu_temperature_celsius[5m])
```

### Quick Reference

| Metric Type | Correct Functions | Wrong Functions |
|-------------|-------------------|-----------------|
| Counter | `rate()`, `irate()`, `increase()`, `resets()` | `delta()`, `deriv()` |
| Gauge | `delta()`, `deriv()`, `avg_over_time()`, direct value | `rate()`, `irate()`, `increase()` |

---

## Mistake 2: Missing `rate()` on Counters

### The Mistake

```promql
# WRONG: Using raw counter value
http_requests_total  # Meaningless — just keeps growing!

# WRONG: Comparing raw counter values
http_requests_total > 1000000  # Will eventually always be true
```

### Why It's Wrong

Counter values only increase over time. Their absolute value is almost never useful:

```
Time:    T1      T2      T3      T4      T5
Counter: 10000   10015   10030   10045   10060
         ↑       ↑       ↑       ↑       ↑
         These absolute values tell you nothing useful!
         The interesting part is the RATE of increase.
```

### The Correct Approach

Always wrap counters in a rate function:

```promql
# Request rate (per second)
rate(http_requests_total[5m])

# Error rate
rate(http_errors_total[5m])

# For alerts: rate of errors
rate(http_errors_total[5m]) > 10  # More than 10 errors/sec

# For dashboards: smooth rate
rate(http_requests_total[5m])
```

### The One Exception

There's exactly **one** case where raw counter values are useful:

```promql
# Find missing time series (series that exist in one set but not another)
counter_a unless counter_b

# Check if a target was scraped
timestamp(http_requests_total) > 0
```

---

## Mistake 3: Averaging Percentiles

### The Mistake

```promql
# WRONG: Averaging percentiles across instances
avg(
  histogram_quantile(0.99,
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Why It's Wrong

**Percentiles cannot be averaged.** Mathematically, this produces a meaningless number:

```
Instance A: p99 = 100ms  (serving fast requests)
Instance B: p99 = 500ms  (serving slow requests)

Average: 300ms  ← MEANINGLESS!

The actual p99 across both instances might be 450ms or 150ms —
you can't know without aggregating the histogram buckets first.
```

### The Correct Approach

**Aggregate buckets first, then calculate the percentile:**

```promql
# CORRECT: Aggregate histograms, then calculate percentile
histogram_quantile(0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Why This Works

1. `sum by (le)` adds up the cumulative bucket counts across all instances
2. This gives you the **true global** cumulative distribution
3. `histogram_quantile()` then calculates the correct global percentile

### Another Example: Per-Job Percentiles

```promql
# WRONG
avg by (job) (
  histogram_quantile(0.95, ...)
)

# CORRECT
histogram_quantile(0.95,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Summary

| Wrong | Correct |
|-------|---------|
| `avg(histogram_quantile(0.99, ...))` | `histogram_quantile(0.99, sum by (le) (...))` |
| `avg by (x) (histogram_quantile(...))` | `histogram_quantile(..., sum by (x, le) (...))` |

---

## Mistake 4: Using the Wrong Bucket Layout for Histograms

### The Mistake

```python
# BAD: Using default buckets for a fast API
REQUEST_DURATION = Histogram(
    'api_request_duration_seconds',
    'API request latency',
    # Default buckets: [.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10]
)
```

If your API responds in 2-5ms but your first bucket is at 5ms, **all requests fall into the first bucket** — you have no visibility into the distribution.

### Another Mistake

```python
# BAD: Buckets too far apart around SLO boundary
buckets = [0.1, 1.0, 10.0]  # Too coarse!
```

If your SLO is 200ms, you can't tell if requests are 150ms or 950ms — they all fall in the 0.1-1.0 bucket.

### The Correct Approach

**Align buckets with your SLOs and expected value range:**

```python
# GOOD: Buckets aligned with "95% under 200ms" SLO
REQUEST_DURATION = Histogram(
    'api_request_duration_seconds',
    'API request latency',
    buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.15, 0.2, 0.25, 0.5, 1.0]
    #       1ms    5ms    10ms  25ms   50ms  75ms   100ms 150ms ↑SLO  250ms 500ms 1s
)
```

### Bucket Design Rules

1. **First bucket should be below your fastest expected value**
2. **Put fine-grained buckets around your SLO boundaries**
3. **Use exponential spacing for wide ranges**
4. **Don't use too many buckets** (cardinality!)
5. **Never rely only on `+Inf`**

### Guidelines

| Scenario | Bucket Strategy |
|----------|----------------|
| Fast API (< 50ms) | Start at 1ms, fine-grained to 100ms |
| Web service (50-500ms) | Start at 10ms, fine-grained around 200-500ms |
| Slow service (> 1s) | Start at 100ms, exponential spacing |
| Batch jobs (minutes) | Start at 1s, coarse buckets |

---

## Mistake 5: High-Cardinality Labels

### The Mistake

```python
# DISASTER: User ID in labels!
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint', 'user_id']  # user_id has millions of values!
)
```

With 1 million users, each request creates ~13 (buckets) × 3 (methods) × 1M (users) = **39 million time series**!

### Why It's Dangerous

Every unique combination of label values creates a **new time series** in Prometheus:

| Label Combination | Creates |
|-------------------|---------|
| `method="GET", endpoint="/home", user_id="123"` | New time series |
| `method="GET", endpoint="/home", user_id="124"` | Another new time series |
| ... | ... |

**Consequences:**
- Memory usage explodes
- Prometheus may OOM (Out of Memory)
- Scrapes slow down
- Queries become slow
- Database compaction takes forever

### Cardinality Guidelines

| Cardinality | Assessment |
|-------------|------------|
| < 100 | Low — Safe |
| 100 - 1000 | Moderate — Monitor |
| 1000 - 10000 | High — Careful |
| > 10000 | Very High — Danger! |
| > 100000 | Extreme — Will likely crash |

### The Correct Approach

Use labels only for **low-cardinality, bounded dimensions**:

```python
# GOOD: Low cardinality labels
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint', 'status_code']  # Each has < 20 values
)
```

### High-Cardinality Values to NEVER Use as Labels

| Bad Value | Why | Alternative |
|-----------|-----|-------------|
| User ID | Millions of users | Aggregate in application, export percentiles |
| Session ID | Ephemeral, unbounded | Don't track per-session |
| Request ID | Unique per request | Use tracing (Jaeger/Zipkin) |
| Timestamp | Changes every ms | Not a dimension |
| Email address | Unbounded | Aggregate in app |
| IP address | Potentially millions | Aggregate by subnet or don't use |
| Order ID | Unbounded | Aggregate in app |

### What If You Need Per-User Metrics?

**Option 1: Aggregate in your application**

Track per-user metrics in your application code, then export summaries.

**Option 2: Use tracing**

For per-request analysis, use distributed tracing (Jaeger, Zipkin, Tempo).

**Option 3: Use logs**

For detailed per-request data, use structured logging.

---

## Mistake 6: Missing the `up` Metric Alert

### The Mistake

Not having an alert rule for `up == 0` — or having it as a low-priority alert.

### Why It's Dangerous

If a target goes down:
- You stop receiving metrics from it
- Other alerts based on those metrics will **go silent** (no data = no alert)
- You may not notice the target is missing
- The `up` alert is your **last line of defense**

### Example Scenario

```
1. Web server crashes
2. Prometheus can't scrape it
3. `up{job="web"} == 0` ← This should fire!
4. Without it: No metrics, no alerts, nobody knows it's down
5. Users start complaining before ops knows
```

### The Correct Approach

Always have a high-priority `InstanceDown` alert:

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
          description: |
            {{ $labels.job }} at {{ $labels.instance }} 
            has been down for more than 5 minutes.
```

### Meta-Monitoring Checklist

| Alert | Purpose |
|-------|---------|
| `up == 0` | Target is unreachable |
| `scrape_duration_seconds > threshold` | Scrapes are too slow |
| `prometheus_tsdb_head_series > threshold` | Too many time series (cardinality) |
| `prometheus_tsdb_reloads_failures_total` | TSDB reload failures |

---

## Additional Best Practices

### 1. Use Recording Rules for Complex Queries

```yaml
# Recording rule: Pre-compute common percentiles
groups:
  - name: latency_rules
    interval: 30s
    rules:
      - record: job:http_request_duration_seconds:p99
        expr: |
          histogram_quantile(0.99,
            sum by (job, le) (
              rate(http_request_duration_seconds_bucket[5m])
            )
          )
```

### 2. Keep Alert Rules Simple

```promql
# Good: Simple, clear alert condition
rate(http_errors_total[5m]) / rate(http_requests_total[5m]) > 0.05

# Bad: Overly complex
rate(http_errors_total{status=~"5..", endpoint!~"/health|/metrics"}[5m]) / 
  rate(http_requests_total{endpoint!~"/health|/metrics"}[5m]) > 0.05
  and on (job) up == 1
```

### 3. Use `for` to Prevent Flapping

```yaml
# Good: 5-minute duration prevents flapping
for: 5m

# Bad: Fires on every transient issue
# (no "for" or too short)
```

### 4. Test Your Alerts

Use promtool to validate alert rules:

```bash
./promtool check rules alerts.yml
```

### 5. Document Your Metrics

Always include a `HELP` string when creating metrics:

```python
# Good: Clear documentation
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency in seconds, measured from request arrival to response sent.',
    ['method', 'endpoint', 'status_code']
)
```

---

## Key Takeaways

1. **`rate()` is for counters only** — Never use on gauges. Use `delta()`, `deriv()`, or `avg_over_time()` for gauges.

2. **Always use `rate()` on counters** — Raw counter values are meaningless; they only grow.

3. **Never average percentiles** — Aggregate histogram buckets first, then calculate percentiles with `histogram_quantile()`.

4. **Design histogram buckets around your SLOs** — Put fine-grained buckets where your latency targets are.

5. **Avoid high-cardinality labels** — Never put user IDs, session IDs, or request IDs in labels. It will crash Prometheus.

6. **Always alert on `up == 0`** — It's your most critical alert; without it, silent failures go unnoticed.

---

## Further Reading

- [Prometheus Best Practices (Official)](https://prometheus.io/docs/practices/)
- [Metric Naming Best Practices](https://prometheus.io/docs/practices/naming/)
- [Histogram Best Practices](https://prometheus.io/docs/practices/histograms/)
- [Cardinality Explosion Blog Post](https://www.robustperception.io/cardinality-is-key/)
- [Understanding Machine Count in Prometheus](https://www.robustperception.io/understanding-machine-count/)

### Next Video in Series
- [Video 11: Exposing Custom Host Metrics Using the Prometheus Node Exporter Textfile Collector](../11-textfile-collector.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
