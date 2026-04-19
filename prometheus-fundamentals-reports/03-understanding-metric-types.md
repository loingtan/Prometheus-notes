# Video 3: Understanding Prometheus Metric Types

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 11:19  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=fhx0ehppMGM

---

## Table of Contents

1. [Overview](#overview)
2. [Why Metric Types Matter](#why-metric-types-matter)
3. [The Four Metric Types](#the-four-metric-types)
4. [Type 1: Counter](#type-1-counter)
5. [Type 2: Gauge](#type-2-gauge)
6. [Type 3: Summary](#type-3-summary)
7. [Type 4: Histogram](#type-4-histogram)
8. [Comparison Table](#comparison-table)
9. [Choosing the Right Metric Type](#choosing-the-right-metric-type)
10. [Best Practices](#best-practices)
11. [Key Takeaways](#key-takeaways)
12. [Further Reading](#further-reading)

---

## Overview

This video explains the **four metric types** in Prometheus: **Counter**, **Gauge**, **Summary**, and **Histogram**. Understanding these types is fundamental because each type is designed for specific use cases, has different behavior in instrumentation, and must be queried differently in PromQL. Choosing the wrong type will lead to incorrect monitoring data.

**What you will learn:**
- The meaning and purpose of each metric type
- How to instrument code with each type (in Go, Python, etc.)
- How each type appears in the exposition format (`/metrics`)
- How to query each type correctly in PromQL
- Common pitfalls to avoid with each type

---

## Why Metric Types Matter

Prometheus metric types are not just labels — they carry semantic meaning that affects:

1. **How clients expose the metric** — The structure of data in `/metrics`
2. **How Prometheus stores the data** — Internal representation
3. **How you query the metric** — Each type requires different PromQL functions
4. **What operations are valid** — You can't (shouldn't) calculate a rate on a gauge

> **Important:** The metric type is declared by the instrumented application. Prometheus itself does not enforce type constraints — it's up to you to use the right type and query it correctly.

---

## The Four Metric Types

```
┌─────────────────────────────────────────────────────────────┐
│                  PROMETHEUS METRIC TYPES                     │
├─────────────────┬─────────────────┬─────────────────────────┤
│    COUNTER      │     GAUGE       │    SUMMARY/HISTOGRAM    │
│                 │                 │    (Complex Types)      │
├─────────────────┼─────────────────┼─────────────────────────┤
│ • Only goes up  │ • Goes up/down  │ • Track distributions   │
│ • Never decreases│ • Current value │ • Quantiles/Percentiles │
│ • Total counts  │ • Point-in-time │ • Request latencies     │
│ • Requests,     │ • Temperature,  │ • Response sizes        │
│   errors, bytes │   memory, queue │ • Bucket-based          │
│   processed     │   depth         │                         │
└─────────────────┴─────────────────┴─────────────────────────┘
```

---

## Type 1: Counter

### What Is a Counter?

A **Counter** is a cumulative metric whose value **only ever increases** or resets to zero on process restart. It represents a monotonically increasing count.

### Use Cases

| Use Case | Example Metric Name |
|----------|---------------------|
| Total requests served | `http_requests_total` |
| Total errors encountered | `http_errors_total` |
| Total bytes transferred | `http_response_size_bytes_total` |
| Total CPU seconds consumed | `process_cpu_seconds_total` |
| Tasks completed | `batch_jobs_completed_total` |

### Instrumentation Example (Python)

```python
from prometheus_client import Counter

# Create a counter
requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'status']
)

# Increment the counter
requests_total.labels(method='GET', status='200').inc()

# Increment by a specific amount
requests_total.labels(method='POST', status='201').inc(5)
```

### Instrumentation Example (Go)

```go
import "github.com/prometheus/client_golang/prometheus"

var requestsTotal = prometheus.NewCounterVec(
    prometheus.CounterOpts{
        Name: "http_requests_total",
        Help: "Total HTTP requests",
    },
    []string{"method", "status"},
)

func handleRequest(w http.ResponseWriter, r *http.Request) {
    requestsTotal.WithLabelValues(r.Method, "200").Inc()
}
```

### Exposition Format

```prometheus
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1027
http_requests_total{method="POST",status="201"} 35
```

### Querying Counters in PromQL

**NEVER** use a counter's raw value directly. Always use a rate function:

| Function | Purpose | Example |
|----------|---------|---------|
| `rate()` | Per-second rate over time window | `rate(http_requests_total[5m])` |
| `irate()` | Instant rate (last 2 samples) | `irate(http_requests_total[5m])` |
| `increase()` | Total increase over time window | `increase(http_requests_total[1h])` |
| `resets()` | Count of counter resets | `resets(process_cpu_seconds_total[1h])` |

**Example queries:**
```promql
# Requests per second, averaged over 5 minutes
rate(http_requests_total[5m])

# Error rate per second
rate(http_errors_total[5m])

# Total requests in the last hour
increase(http_requests_total[1h])

# Top 5 highest-traffic endpoints
topk(5, rate(http_requests_total[5m]))
```

### Counter Pitfalls

1. **Decreasing a counter** — Don't do it. Use a gauge if values go down.
2. **Using raw counter values** — The absolute value is meaningless; always use `rate()` or `increase()`.
3. **Counter resets** — When a process restarts, counters reset to 0. `rate()` and `increase()` handle this automatically.
4. **Missing time series** — A counter time series only appears after the first increment. Pre-initialize if needed.

---

## Type 2: Gauge

### What Is a Gauge?

A **Gauge** is a metric that represents a **single numerical value that can arbitrarily go up and down**. It measures a value at a specific point in time.

### Use Cases

| Use Case | Example Metric Name |
|----------|---------------------|
| Current temperature | `room_temperature_celsius` |
| Memory usage | `node_memory_used_bytes` |
| Number of items in a queue | `queue_items_pending` |
| Active connections | `active_connections` |
| CPU utilization percentage | `cpu_usage_percent` |
| Disk space available | `node_filesystem_avail_bytes` |

### Instrumentation Example (Python)

```python
from prometheus_client import Gauge

# Create a gauge
temperature = Gauge('room_temperature_celsius', 'Current room temperature')
queue_size = Gauge('queue_items_pending', 'Items waiting in queue')

# Set a specific value
temperature.set(23.5)
queue_size.set(42)

# Increment/decrement
temperature.inc(0.5)    # Increase by 0.5
queue_size.dec()        # Decrease by 1

# Use as a context manager (tracks function execution time)
with queue_size.track_inprogress():
    process_item()
```

### Instrumentation Example (Go)

```go
import "github.com/prometheus/client_golang/prometheus"

var temperature = prometheus.NewGauge(prometheus.GaugeOpts{
    Name: "room_temperature_celsius",
    Help: "Current room temperature",
})

func updateTemperature() {
    temp := readSensor()
    temperature.Set(temp)
}
```

### Exposition Format

```prometheus
# HELP room_temperature_celsius Current room temperature
# TYPE room_temperature_celsius gauge
room_temperature_celsius 23.5

# HELP queue_items_pending Items waiting in queue
# TYPE queue_items_pending gauge
queue_items_pending 42
```

### Querying Gauges in PromQL

Unlike counters, gauges can be used directly:

| Operation | Purpose | Example |
|-----------|---------|---------|
| Direct value | Current value | `room_temperature_celsius` |
| Threshold alert | Alert when out of range | `queue_items_pending > 100` |
| Change over time | Delta between start and end | `delta(memory_used_bytes[1h])` |
| Rate of change | Derivative | `deriv(memory_used_bytes[1h])` |

**Example queries:**
```promql
# Current temperature
room_temperature_celsius

# Alert: queue depth too high
queue_items_pending > 100

# Memory change in last hour
delta(node_memory_used_bytes[1h])

# Predict when disk fills (4 hours)
predict_linear(node_filesystem_avail_bytes[6h], 4 * 3600) < 0
```

### Gauge Pitfalls

1. **Using `rate()` on a gauge** — This is semantically wrong. Use `delta()` or `deriv()` instead.
2. **Averaging gauges** — The average of a gauge over time may hide spikes. Consider also tracking max/min.
3. **Missing data** — A gauge only reports the current value. If the process crashes, you lose the last value (no cumulative history).

---

## Type 3: Summary

### What Is a Summary?

A **Summary** samples observations (typically things like request durations or response sizes) and calculates **streaming quantiles** (percentiles) on the client side.

### Key Characteristics

- Calculates quantiles **inside the application** (client-side)
- Uses a sliding time window algorithm
- Typically tracks a configurable number of quantiles (e.g., 0.5, 0.9, 0.99)
- **Cannot be aggregated across instances** — This is the biggest limitation

### What a Summary Exposes

A Summary exposes these time series:

```prometheus
# HELP http_request_duration_seconds Request latency
# TYPE http_request_duration_seconds summary
http_request_duration_seconds_sum   1.7560473e+07    # Total sum of all observations
http_request_duration_seconds_count 2693              # Total count of observations
http_request_duration_seconds{quantile="0.5"} 0.0032   # 50th percentile
http_request_duration_seconds{quantile="0.9"} 0.0056   # 90th percentile
http_request_duration_seconds{quantile="0.99"} 0.0123  # 99th percentile
```

### Instrumentation Example (Python)

```python
from prometheus_client import Summary

# Create a summary
request_duration = Summary(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint']
)

# Time a function (decorator)
@request_duration.labels('GET', '/home').time()
def handle_home():
    return render_page()

# Or manually observe
request_duration.labels('POST', '/api').observe(0.0045)  # 4.5ms
```

### Instrumentation Example (Go)

```go
var requestDuration = prometheus.NewSummaryVec(prometheus.SummaryOpts{
    Name:       "http_request_duration_seconds",
    Help:       "HTTP request latency",
    Objectives: map[float64]float64{
        0.5:  0.05,   // 50th percentile with 5% error margin
        0.9:  0.01,   // 90th percentile with 1% error margin
        0.99: 0.001,  // 99th percentile with 0.1% error margin
    },
}, []string{"method", "endpoint"})
```

### Querying Summaries in PromQL

```promql
# 99th percentile latency (per instance — NOT aggregatable!)
http_request_duration_seconds{quantile="0.99"}

# Total requests (count is aggregatable)
sum(rate(http_request_duration_seconds_count[5m]))

# Average latency (sum/count is aggregatable!)
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])
```

### Summary Limitations

| Limitation | Explanation |
|------------|-------------|
| **Not aggregatable** | You can't calculate a global 99th percentile from multiple instances |
| **Client-side computation** | Uses more client resources; different clients may compute differently |
| **Configured at startup** | The quantiles to track must be decided when creating the summary |
| **Error margins** | Quantiles are approximations with configurable error bounds |

> **When to use Summary:** When you only need per-instance quantiles and don't need to aggregate across instances. For most use cases, **Histogram is preferred**.

---

## Type 4: Histogram

### What Is a Histogram?

A **Histogram** samples observations and counts them in **configurable buckets**. It is the most powerful and flexible metric type for tracking distributions.

### Key Characteristics

- Observations are placed into **cumulative buckets**
- Bucket boundaries are defined at instrumentation time
- **Aggregatable across instances** — The biggest advantage over Summary
- Used with `histogram_quantile()` in PromQL to calculate percentiles

### What a Histogram Exposes

```prometheus
# HELP http_request_duration_seconds Request latency
# TYPE http_request_duration_seconds histogram

# Cumulative bucket counters
http_request_duration_seconds_bucket{le="0.005"} 24054
http_request_duration_seconds_bucket{le="0.01"} 33444
http_request_duration_seconds_bucket{le="0.025"} 39273
http_request_duration_seconds_bucket{le="0.05"} 42865
http_request_duration_seconds_bucket{le="0.1"} 44790
http_request_duration_seconds_bucket{le="0.25"} 46042
http_request_duration_seconds_bucket{le="0.5"} 46625
http_request_duration_seconds_bucket{le="1"} 46812
http_request_duration_seconds_bucket{le="2.5"} 46854
http_request_duration_seconds_bucket{le="5"} 46872
http_request_duration_seconds_bucket{le="10"} 46890
http_request_duration_seconds_bucket{le="+Inf"} 46890    # Catch-all bucket

# Total sum of all observations
http_request_duration_seconds_sum 23492.13

# Total count of observations
http_request_duration_seconds_count 46890
```

### Understanding the `le` Label

The `le` label stands for **"less than or equal to"**. Each bucket count is **cumulative**:

- `le="0.005"`: 24054 requests took ≤ 5ms
- `le="0.01"`: 33444 requests took ≤ 10ms
- `le="+Inf"`: 46890 requests took ≤ infinity (= all requests = count)

### Instrumentation Example (Python)

```python
from prometheus_client import Histogram

# Create a histogram with custom buckets
request_duration = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
)

# Observe a value
request_duration.labels('GET', '/api').observe(0.023)  # 23ms

# Or use as a decorator
@request_duration.labels('POST', '/upload').time()
def handle_upload():
    process_upload()
```

### Instrumentation Example (Go)

```go
var requestDuration = prometheus.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "HTTP request latency",
    Buckets: prometheus.DefBuckets, // Default: .005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10
}, []string{"method", "endpoint"})
```

### Querying Histograms in PromQL

```promql
# 95th percentile latency (aggregatable across instances!)
histogram_quantile(0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# 99th percentile per endpoint
histogram_quantile(0.99,
  sum by (endpoint, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
)

# Requests per second
rate(http_request_duration_seconds_count[5m])

# Average latency
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])
```

### Choosing Bucket Boundaries

**Critical:** Choose buckets based on your **Service Level Objectives (SLOs)**:

```python
# If your SLO is "99% of requests under 200ms"
# Make sure you have a bucket at or near 0.2!

buckets=[0.01, 0.05, 0.1, 0.15, 0.2, 0.3, 0.5, 1, 2.5, 5, 10]
#                              ^^^^ SLO boundary
```

**Default buckets** (Go client): `[.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10]`  
These are designed for **seconds** and may not be appropriate for your use case.

### Histogram vs Summary

| Feature | Histogram | Summary |
|---------|-----------|---------|
| Aggregatable across instances | Yes | No |
| Quantile accuracy | Configurable via buckets | Configurable via objectives |
| Server-side computation | Yes (using histogram_quantile) | No (pre-computed) |
| Error bound | Depends on bucket size | Configurable |
| Rate of change calculable | Yes | Yes |
| Avg/sum/count aggregatable | Yes | Yes |
| Recommended for | Most use cases | Specific per-instance needs |

---

## Comparison Table

| Aspect | Counter | Gauge | Summary | Histogram |
|--------|---------|-------|---------|-----------|
| **Value behavior** | Only increases | Up and down | Observations | Observations in buckets |
| **Use for** | Totals, counts | Current values | Distributions | Distributions |
| **Query with** | `rate()`, `increase()` | Direct, `delta()` | `sum/count`, quantile | `histogram_quantile()` |
| **Aggregatable** | Yes (after rate) | Yes | Partially (sum/count only) | Yes (all) |
| **Can calculate percentiles** | No | No | Yes (client-side, not aggregatable) | Yes (server-side, aggregatable) |
| **Can calculate rate** | Yes | No (use deriv) | Yes (on count) | Yes (on count) |
| **Example** | `requests_total` | `memory_bytes` | `latency_seconds` | `latency_seconds_bucket` |

---

## Choosing the Right Metric Type

### Decision Flowchart

```
What are you measuring?
│
├─► A cumulative count that only increases?
│   └─► Use COUNTER
│       Examples: requests, errors, bytes processed
│
├─► A value that can go up and down?
│   └─► Use GAUGE
│       Examples: temperature, memory, queue depth, connections
│
├─► A distribution of values (latency, sizes)?
│   ├─► Need to aggregate across instances?
│   │   └─► Use HISTOGRAM (recommended for most cases)
│   │
│   └─► Only need per-instance percentiles?
│       └─► Use SUMMARY (rarely needed)
```

### Real-World Examples

| What to Measure | Type | Metric Name |
|-----------------|------|-------------|
| HTTP requests | Counter | `http_requests_total` |
| Request latency | Histogram | `http_request_duration_seconds` |
| Active connections | Gauge | `active_connections` |
| Queue depth | Gauge | `queue_length` |
| CPU usage % | Gauge | `cpu_usage_percent` |
| Bytes sent | Counter | `bytes_sent_total` |
| Response size | Histogram | `response_size_bytes` |
| In-flight requests | Gauge | `http_requests_in_flight` |
| Failed logins | Counter | `failed_login_attempts_total` |
| Cache hit ratio | Counter (hits, misses) | `cache_hits_total`, `cache_misses_total` |

---

## Best Practices

### Naming Conventions

- Use **snake_case** for metric names
- End counters with `_total` (e.g., `http_requests_total`)
- Use base units: `seconds`, `bytes`, `ratio` (not `milliseconds`, `megabytes`, `percent`)
- Include the unit in the name: `http_request_duration_seconds`

### Label Design

- Use labels for dimensions with **low cardinality**
- Don't put dynamic values (user IDs, session IDs) in labels
- Be consistent with label names across metrics

### Instrumentation Tips

1. **Pre-initialize counters** — Increment all expected label combinations at startup to avoid missing series
2. **Choose histogram buckets wisely** — Align with your SLOs
3. **Use default registry** — Or create a custom one for testing
4. **Avoid too many buckets** — Each bucket is a time series; balance precision with cardinality

---

## Key Takeaways

1. **Counters** = "How many?" (monotonically increasing) — Always use with `rate()` or `increase()`
2. **Gauges** = "What's the current value?" (goes up/down) — Use directly or with `delta()`
3. **Summaries** = Client-side percentiles — Use sparingly, not aggregatable
4. **Histograms** = Server-side percentiles — **Preferred** for latency distributions, aggregatable
5. **Choosing the right type matters** — Wrong type = incorrect data and misleading alerts
6. **Histograms over Summaries** — For 95% of distribution use cases, histograms are the better choice
7. **All complex types expose `_sum` and `_count`** — You can always calculate averages

---

## Further Reading

- [Prometheus Metric Types (Official)](https://prometheus.io/docs/concepts/metric_types/)
- [Histograms and Summaries (Official Best Practices)](https://prometheus.io/docs/practices/histograms/)
- [Instrumenting a Web Application](https://prometheus.io/docs/guides/go-application/)
- [Prometheus Naming Best Practices](https://prometheus.io/docs/practices/naming/)

### Next Video in Series
- [Video 4: PromQL Data Selection Explained](../04-promql-data-selection.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
