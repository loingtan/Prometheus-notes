# Video 7: Understanding Prometheus Histograms

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 22:05  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=yYbXak-1hew

---

## Table of Contents

1. [Overview](#overview)
2. [Chapter 1: Motivation and Histogram Basics](#chapter-1-motivation-and-histogram-basics)
3. [Chapter 2: Downsides of Alternative Approaches](#chapter-2-downsides-of-alternative-approaches)
4. [Chapter 3: Prometheus Histogram Example](#chapter-3-prometheus-histogram-example)
5. [Chapter 4: Exposing Histograms as Time Series](#chapter-4-exposing-histograms-as-time-series)
6. [Chapter 5: The `le` (Less-Than-or-Equal) Label](#chapter-5-the-le-less-than-or-equal-label)
7. [Chapter 6: Time Series from a Histogram Metric](#chapter-6-time-series-from-a-histogram-metric)
8. [Chapter 7: Instrumentation — Adding Histograms to Code](#chapter-7-instrumentation--adding-histograms-to-code)
9. [Chapter 8: Querying Histograms with PromQL](#chapter-8-querying-histograms-with-promql)
10. [Chapter 9: Aggregating Histograms and Percentiles](#chapter-9-aggregating-histograms-and-percentiles)
11. [Chapter 10: Quantile Calculation Errors and Bucketing](#chapter-10-quantile-calculation-errors-and-bucketing)
12. [Chapter 11: Showing Histograms as Heatmaps](#chapter-11-showing-histograms-as-heatmaps)
13. [Chapter 12: Querying Request Rates and Averages](#chapter-12-querying-request-rates-and-averages)
14. [Best Practices](#best-practices)
15. [Key Takeaways](#key-takeaways)
16. [Further Reading](#further-reading)

---

## Overview

This is the **longest and most detailed video** in the series. It provides a comprehensive explanation of Prometheus histograms — why they exist, how they work, how to instrument your code with them, and how to query them effectively in PromQL.

**What you will learn:**
- Why histograms are needed for latency/distribution tracking
- Problems with alternative approaches (logging, gauges, summaries)
- How histograms are represented as cumulative time series
- The `le` label and cumulative bucket structure
- How to add histograms to your application code
- How to calculate percentiles/quantiles with `histogram_quantile()`
- How to aggregate histograms across label dimensions
- How to create heatmaps in visualization tools
- How to query request rates and averages from histograms

**Chapters:**
| Timestamp | Chapter |
|-----------|---------|
| 0:00 | Introduction |
| 0:56 | Motivation and histogram basics |
| 1:22 | Need to measure request durations / latency |
| 1:37 | Downsides of using event logging |
| 1:56 | Why a single gauge doesn't help us |
| 2:28 | Downsides of using Prometheus summary metrics |
| 3:09 | Prometheus histogram example for tracking request durations |
| 4:32 | How can we expose histograms as time series to Prometheus? |
| 5:11 | Cumulative histogram representation |
| 5:40 | The special "le" (less-than-or-equal) bucket upper bound label |
| 6:12 | Time series exposed from a histogram metric |
| 7:30 | Instrumentation — adding histograms to your code |
| 7:44 | Adding histograms without additional labels |
| 9:07 | Adding histograms with additional labels |
| 10:06 | Querying histograms with PromQL |
| 10:44 | Querying all bucket series of a histogram |
| 11:23 | Querying percentiles / quantiles using histogram_quantile() |
| 13:32 | Using rate() or increase() to limit a histogram to recent increases |
| 14:42 | Controlling the smoothing time window |
| 15:05 | Aggregating histograms and percentiles over label dimensions |
| 17:58 | Errors of quantile calculation and bucketing schemas |
| 19:27 | Showing histograms as a heatmap |
| 20:36 | Querying request rates using _count |
| 20:57 | Querying average request durations using _sum and _count |
| 21:28 | Outro & PromLabs Trainings |

---

## Chapter 1: Motivation and Histogram Basics

**Timestamp: 0:56**

### The Problem: Measuring Request Latency

When operating a web service, one of the most important metrics is **request latency** (how long requests take). But latency is not a single number — it's a **distribution** of values.

```
Request latencies in one minute:
┌──────────────────────────────────────────┐
│ Request 1:  5ms  ████                    │
│ Request 2:  7ms  ██████                  │
│ Request 3:  120ms████████████████████████│  ← Slow outlier!
│ Request 4:  6ms  █████                   │
│ Request 5:  5ms  ████                    │
│ ...                                      │
│ Request 1000: 8ms ██████                 │
└──────────────────────────────────────────┘

Average: 15ms (misleading — most are fast!)
99th percentile: 200ms (tells the real story)
```

### Why Not Just Use the Average?

**Averages lie.** A few slow requests can make the average look terrible while 99% of users have a great experience. You need to understand the **full distribution**.

### What Is a Histogram?

A histogram groups observations into **buckets** (bins) and counts how many observations fall into each bucket:

```
Latency Histogram:
┌────────────────────────────────────────────────────┐
│ 0-10ms:     ████████████████████████████  850 req  │
│ 10-50ms:    ████████                      120 req  │
│ 50-100ms:   ███                            20 req  │
│ 100-200ms:  █                                 8 req  │ ← Important!
│ 200ms+:     ██                               2 req  │ ← Critical!
└────────────────────────────────────────────────────┘
```

---

## Chapter 2: Downsides of Alternative Approaches

**Timestamp: 1:22**

### Approach 1: Event Logging

Sending every request's latency to a log:

**Problems:**
- Enormous volume of data
- Expensive to store and query
- Not real-time
- Separate infrastructure needed (ELK, Splunk, etc.)

### Approach 2: Single Gauge (Average Latency)

Track only the average latency:

```promql
# Misleading — hides the distribution
avg(http_request_duration_seconds)
```

**Problems:**
- Doesn't show outliers
- Doesn't show percentiles (p50, p95, p99)
- Can't identify if a small % of requests are very slow

### Approach 3: Summary Metrics

Using Prometheus summaries for client-side percentiles:

**Problems (recap from Video 3):**
- Percentiles are calculated client-side (per-instance)
- **Cannot aggregate across instances**
- Different instances may have very different percentiles
- No global view of your service's latency

### The Solution: Histograms

Histograms give you:
- Full distribution visibility
- Server-side percentile calculation
- **Aggregatable across all instances**
- Efficient storage (just bucket counts)

---

## Chapter 3: Prometheus Histogram Example

**Timestamp: 3:09**

### A Concrete Example

Imagine tracking HTTP request durations with these bucket boundaries:

```python
buckets = [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
# units: seconds
```

After observing 20 requests with these durations:
```
Request durations (seconds):
[0.003, 0.004, 0.005, 0.007, 0.008, 0.009, 0.012, 0.015, 0.018, 0.020,
 0.030, 0.040, 0.060, 0.080, 0.150, 0.200, 0.300, 0.600, 1.500, 3.000]
```

---

## Chapter 4: Exposing Histograms as Time Series

**Timestamp: 4:32**

### The Cumulative Representation

Prometheus histograms use **cumulative buckets**. Each bucket count includes all observations in that bucket AND all smaller buckets:

```prometheus
# HELP http_request_duration_seconds HTTP request latency
# TYPE http_request_duration_seconds histogram

http_request_duration_seconds_bucket{le="0.005"}    3     # ≤ 5ms
http_request_duration_seconds_bucket{le="0.01"}     6     # ≤ 10ms
http_request_duration_seconds_bucket{le="0.025"}    10    # ≤ 25ms
http_request_duration_seconds_bucket{le="0.05"}     12    # ≤ 50ms
http_request_duration_seconds_bucket{le="0.1"}      14    # ≤ 100ms
http_request_duration_seconds_bucket{le="0.25"}     16    # ≤ 250ms
http_request_duration_seconds_bucket{le="0.5"}      17    # ≤ 500ms
http_request_duration_seconds_bucket{le="1"}        18    # ≤ 1s
http_request_duration_seconds_bucket{le="2.5"}      19    # ≤ 2.5s
http_request_duration_seconds_bucket{le="5"}        20    # ≤ 5s
http_request_duration_seconds_bucket{le="10"}       20    # ≤ 10s
http_request_duration_seconds_bucket{le="+Inf"}     20    # All observations

http_request_duration_seconds_sum                   8.4   # Sum of all durations
http_request_duration_seconds_count                 20    # Total count
```

### Why Cumulative?

Cumulative buckets allow you to:
1. **Drop buckets you don't need** (if storage is a concern)
2. **Aggregate across instances** (just add the cumulative counts)
3. **Calculate any percentile** from the same data

---

## Chapter 5: The `le` (Less-Than-or-Equal) Label

**Timestamp: 5:40**

The `le` label ("less than or equal to") defines the **upper bound** of each bucket:

```prometheus
http_request_duration_seconds_bucket{le="0.1"}   14
# ↑ This means: 14 requests took 0.1 seconds OR LESS
```

The `+Inf` bucket is required and always equals the total count (catches everything).

### Reading the Histogram

To find requests in a specific range, subtract cumulative buckets:

```
Requests ≤ 25ms:  10
Requests ≤ 10ms:  6
Requests between 10ms and 25ms:  10 - 6 = 4
```

---

## Chapter 6: Time Series from a Histogram Metric

**Timestamp: 6:12**

### Counting the Time Series

Each histogram creates multiple time series:

For a histogram with **11 buckets** and **no additional labels**:

| Series | Count |
|--------|-------|
| `..._bucket{le="0.005"}` through `..._bucket{le="+Inf"}` | 11 |
| `..._sum` | 1 |
| `..._count` | 1 |
| **Total** | **13 time series** |

With **2 additional labels** (e.g., `method` with 3 values, `status` with 3 values):

```
13 bucket base series × 3 methods × 3 statuses = 117 time series!
```

**This is why cardinality matters with histograms.**

---

## Chapter 7: Instrumentation — Adding Histograms to Code

**Timestamp: 7:30**

### Python Example (with prometheus_client)

```python
from prometheus_client import Histogram
import time

# Create a histogram with custom buckets
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency in seconds',
    buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]
)

# Method 1: Use as a decorator
@REQUEST_DURATION.time()
def handle_request():
    process_request()

# Method 2: Use as a context manager
with REQUEST_DURATION.time():
    process_request()

# Method 3: Manually observe
start = time.time()
process_request()
REQUEST_DURATION.observe(time.time() - start)
```

### Go Example

```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var requestDuration = promauto.NewHistogram(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "HTTP request latency in seconds",
    Buckets: prometheus.DefBuckets, // Default buckets
})

func handleRequest(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    defer func() {
        requestDuration.Observe(time.Since(start).Seconds())
    }()
    
    // Handle request...
}
```

### With Additional Labels (Python)

```python
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5]
)

# Observe with labels
REQUEST_DURATION.labels(method='GET', endpoint='/api/users').observe(0.023)
REQUEST_DURATION.labels(method='POST', endpoint='/api/upload').observe(1.5)

# Use decorator with labels
@REQUEST_DURATION.labels('GET', '/home').time()
def handle_home():
    return render_homepage()
```

---

## Chapter 8: Querying Histograms with PromQL

**Timestamp: 10:06**

### Viewing All Bucket Series

```promql
# All bucket counts (useful for debugging)
http_request_duration_seconds_bucket

# Specific bucket
http_request_duration_seconds_bucket{le="0.1"}

# All buckets for a specific endpoint
http_request_duration_seconds_bucket{endpoint="/api/users"}
```

### Calculating Percentiles with `histogram_quantile()`

```promql
# 95th percentile latency across all instances
histogram_quantile(0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

**Breakdown:**
1. `rate(...[5m])` — Get the per-second rate of bucket increases
2. `sum by (le) (...)` — Sum across all instances, keeping the `le` label
3. `histogram_quantile(0.95, ...)` — Calculate the 95th percentile

### Common Percentile Queries

```promql
# 50th percentile (median)
histogram_quantile(0.5, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 90th percentile
histogram_quantile(0.9, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 95th percentile
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 99th percentile
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 99.9th percentile
histogram_quantile(0.999, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

### Why `rate()` Is Required

You must use `rate()` (or `increase()`) because bucket counters are cumulative:

```promql
# WRONG — raw bucket counts grow forever
histogram_quantile(0.95, http_request_duration_seconds_bucket)

# CORRECT — look at recent increases only
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

---

## Chapter 9: Aggregating Histograms and Percentiles

**Timestamp: 15:05**

### Aggregating Across Instances

```promql
# Global 95th percentile (all instances)
histogram_quantile(0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Aggregating by Specific Dimensions

```promql
# 95th percentile per endpoint
histogram_quantile(0.95,
  sum by (endpoint, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# 95th percentile per method
histogram_quantile(0.95,
  sum by (method, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# 95th percentile per job
histogram_quantile(0.95,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Important: You Cannot Aggregate Percentiles!

```promql
# WRONG — averaging percentiles is statistically invalid!
avg by (job) (
  histogram_quantile(0.95, ...)
)

# CORRECT — aggregate the buckets first, THEN calculate percentile
histogram_quantile(0.95,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Aggregating Away Dimensions

```promql
# Remove 'instance' label — get cluster-wide percentiles
histogram_quantile(0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# Remove 'instance' and 'pod' labels
histogram_quantile(0.95,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

---

## Chapter 10: Quantile Calculation Errors and Bucketing

**Timestamp: 17:58**

### Understanding Quantile Error

`histogram_quantile()` performs linear interpolation between buckets. The accuracy depends on your bucket layout:

```
Buckets: [0.1, 0.5, 1.0, 2.5]
                ↑
        Actual p95 falls here
        
If p95 is between 0.5 and 1.0, linear interpolation
is used — the wider the bucket, the larger the potential error.
```

### Choosing Bucket Boundaries

**Align buckets with your SLOs:**

```python
# If your SLO is "95% of requests under 200ms"
# Make sure you have fine-grained buckets around 200ms!

buckets = [
    0.005,  # 5ms
    0.01,   # 10ms
    0.025,  # 25ms
    0.05,   # 50ms
    0.1,    # 100ms
    0.15,   # 150ms
    0.2,    # 200ms ← SLO boundary!
    0.25,   # 250ms
    0.5,    # 500ms
    1.0,    # 1s
    2.5,    # 2.5s
]
```

### Guidelines for Bucket Layout

1. **More buckets where precision matters** (around your SLOs)
2. **Fewer buckets where it doesn't** (very high latencies)
3. **Always include `+Inf`** (required by Prometheus)
4. **Use base units (seconds, not milliseconds)**

### The Apdex Score

An alternative to percentiles for SLO compliance:

```promql
# Apdex: (satisfied + tolerating/2) / total
# Satisfied: ≤ T
# Tolerating: ≤ 4T

(
  http_request_duration_seconds_bucket{le="0.3"}  # T = 300ms (satisfied)
  + 
  (
    http_request_duration_seconds_bucket{le="1.2"}  # 4T = 1.2s (tolerating)
    - 
    http_request_duration_seconds_bucket{le="0.3"}
  ) / 2
)
/
http_request_duration_seconds_bucket{le="+Inf"}
```

---

## Chapter 11: Showing Histograms as Heatmaps

**Timestamp: 19:27**

### What Is a Heatmap?

A heatmap visualizes a histogram over time — showing how the distribution changes:

```
Time →
      │
      │ ░░░▓▓▓▓░░░░  ← 100-200ms bucket has most requests
      │ ▓▓▓░░░░░▓▓▓
      │ ░▓▓▓░░░░░░░  ← Colors represent request count
Lat.  │ ░░░░▓▓░░░░░
      │ ░░░░░░▓▓░░░
      ↓
```

### Creating Heatmaps in Grafana

1. Use the **Heatmap panel** in Grafana
2. Query all buckets:
   ```promql
   sum by (le) (
     rate(http_request_duration_seconds_bucket[5m])
   )
   ```
3. Set the **Format** to **Heatmap**
4. Grafana will use the `le` label to create the Y-axis buckets

### Query for Heatmaps

```promql
# For Grafana heatmap panel
sum by (le) (
  rate(http_request_duration_seconds_bucket[$__rate_interval])
)
```

---

## Chapter 12: Querying Request Rates and Averages

**Timestamp: 20:36**

### Request Rate from Histogram

Every histogram includes a `_count` series, which acts like a counter:

```promql
# Requests per second (same as rate on a counter)
rate(http_request_duration_seconds_count[5m])

# Request rate by endpoint
sum by (endpoint) (
  rate(http_request_duration_seconds_count[5m])
)
```

### Average Latency from Histogram

Every histogram includes `_sum` and `_count`:

```promql
# Average request duration
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])

# Average by endpoint
avg by (endpoint) (
  rate(http_request_duration_seconds_sum[5m])
  /
  rate(http_request_duration_seconds_count[5m])
)
```

### Summary of Query Patterns

| What You Want | Query Pattern |
|---------------|---------------|
| Percentile (p50, p95, p99) | `histogram_quantile(phi, rate(buckets[5m]))` |
| Request rate | `rate(histogram_count[5m])` |
| Average latency | `rate(histogram_sum[5m]) / rate(histogram_count[5m])` |
| Total requests | `increase(histogram_count[1h])` |
| Heatmap | `sum by (le) (rate(buckets[5m]))` |

---

## Best Practices

### Bucket Design

1. **Align with SLOs** — Put bucket boundaries near your latency targets
2. **Use 10-15 buckets** — Balance precision with cardinality
3. **Logarithmic spacing** — More buckets at lower latencies where precision matters
4. **Include all expected values** — Make sure `+Inf` isn't your most-used bucket

### Cardinality Management

```python
# BAD — too many label dimensions
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint', 'user_id', 'status_code']  # user_id is high cardinality!
)

# GOOD — low cardinality labels only
REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'Request latency',
    ['method', 'endpoint', 'status_code']
)
```

### Query Best Practices

```promql
# Always use rate() on buckets before histogram_quantile()
# Aggregate buckets BEFORE calculating percentile
# Use consistent time windows across related queries
```

---

## Key Takeaways

1. **Histograms track distributions** — Essential for latency, sizes, and any metric where the spread matters.

2. **Buckets are cumulative** — Each bucket count includes all observations ≤ the `le` value.

3. **The `le` label** defines bucket upper bounds. `+Inf` is required and equals total count.

4. **A histogram creates ~N+2 time series** (N buckets + sum + count). Watch cardinality!

5. **Always use `rate()` on buckets** before `histogram_quantile()` — raw bucket counts grow forever.

6. **`histogram_quantile()` calculates percentiles** — But accuracy depends on bucket granularity.

7. **Aggregate buckets, then calculate percentiles** — Never average percentiles.

8. **Align bucket boundaries with SLOs** — Put fine-grained buckets where your latency targets are.

9. **`_count` and `_sum` give you rates and averages** — For free! Use them.

10. **Heatmaps visualize distributions over time** — Use Grafana's Heatmap panel.

---

## Further Reading

- [Prometheus Histograms Best Practices (Official)](https://prometheus.io/docs/practices/histograms/)
- [histogram_quantile() Function Reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile)
- [Grafana Heatmap Documentation](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/heatmap/)
- [PromLabs Blog: Histograms](https://promlabs.com/blog/)

### Next Video in Series
- [Video 8: Creating Grafana Dashboards for Prometheus](../08-creating-grafana-dashboards.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
