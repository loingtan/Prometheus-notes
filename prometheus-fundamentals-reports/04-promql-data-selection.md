# Video 4: PromQL Data Selection Explained

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 13:58  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=xIAEEQwUBXQ

---

## Table of Contents

1. [Overview](#overview)
2. [Chapter 1: Instant Vectors vs Range Vectors](#chapter-1-instant-vectors-vs-range-vectors)
3. [Chapter 2: Selectors — Filtering by Labels](#chapter-2-selectors--filtering-by-labels)
4. [Chapter 3: The Lookback Delta (or "Staleness")](#chapter-3-the-lookback-delta-or-staleness)
5. [Chapter 4: Offset Modifier](#chapter-4-offset-modifier)
6. [Chapter 5: The @ Modifier (Absolute Timestamps)](#chapter-5-the--modifier-absolute-timestamps)
7. [Chapter 6: Combining Modifiers](#chapter-6-combining-modifiers)
8. [Practical Examples](#practical-examples)
9. [Common Pitfalls](#common-pitfalls)
10. [Key Takeaways](#key-takeaways)
11. [Further Reading](#further-reading)

---

## Overview

This video is a **deep dive into how PromQL selects data** — the foundational mechanism that underlies every query you write. Understanding selectors, the lookback delta, offsets, and the `@` modifier is critical for writing correct PromQL and interpreting query results accurately.

**What you will learn:**
- The difference between instant vectors and range vectors
- How to filter time series using label selectors
- How the lookback delta (staleness) works
- How to query historical data with the `offset` modifier
- How to query data at absolute timestamps with the `@` modifier
- How to combine these features for advanced queries

---

## Chapter 1: Instant Vectors vs Range Vectors

### Instant Vector

An **instant vector** is a set of time series, each with a **single most recent sample**.

```promql
http_requests_total
```

This returns the latest value of `http_requests_total` for every combination of labels.

**When evaluated:** Prometheus looks back from the evaluation timestamp and finds the most recent sample for each series.

```
Timestamp: 14:00:00
                          Lookback window (default: 5m)
                          ├─────────────────────────────┤
                          │                             │
    Series A: ─────●─────────────●─────────────●───────X────▶
                   13:55        13:57        13:59    14:00
                                                    ↑
                                              Returns this
                                              (latest sample)
```

### Range Vector

A **range vector** is a set of time series, each with a **range of samples** over a specified time window.

```promql
http_requests_total[5m]
```

This returns all samples of `http_requests_total` from the last 5 minutes for each series.

```
Timestamp: 14:00:00
                          5-minute range
                          ├─────────────────────────────┤
                          │                             │
    Series A: ─────●─────────────●─────────────●───────X────▶
                   13:55        13:57        13:59    14:00
                          ↑         ↑         ↑
                          └─────────┴─────────┘
                            All these samples
                            are returned
```

**Range vectors are only valid as input to functions** — you cannot display them directly in the graph (only in the console table).

### Key Difference

| Feature | Instant Vector | Range Vector |
|---------|---------------|--------------|
| Syntax | `metric_name` | `metric_name[duration]` |
| Output | One sample per series | Multiple samples per series |
| Can graph? | Yes | No (input to functions only) |
| Use case | Direct value, thresholds | Rate calculations, aggregations over time |
| Examples | `up`, `memory_bytes` | `rate(counter[5m])`, `avg_over_time(gauge[1h])` |

### Common Range Durations

```promql
http_requests_total[5m]     # Last 5 minutes
http_requests_total[1h]     # Last hour
http_requests_total[1d]     # Last day
http_requests_total[1w]     # Last week
```

Valid time units: `ms` (milliseconds), `s` (seconds), `m` (minutes), `h` (hours), `d` (days), `w` (weeks), `y` (years).

---

## Chapter 2: Selectors — Filtering by Labels

Prometheus selectors allow you to filter which time series to include in your query.

### Basic Selector

```promql
http_requests_total                    # All series for this metric
http_requests_total{status="200"}      # Only 200 status codes
http_requests_total{status!="200"}     # All except 200 status codes
```

### Match Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equal | `{status="200"}` |
| `!=` | Not equal | `{status!="200"}` |
| `=~` | Regex match | `{status=~"2.."}` |
| `!~` | Negative regex match | `{status!~"4.."}` |

### Examples

```promql
# Exact match
http_requests_total{method="GET", status="200"}

# Not equal
http_requests_total{status!="200"}

# Regex match — all 2xx and 3xx status codes
http_requests_total{status=~"2..|3.."}

# Negative regex — exclude specific paths
http_requests_total{path!~"/health|/metrics"}

# Match any value (presence check)
http_requests_total{job=~".+"}

# Empty label selector matches series WITHOUT that label
http_requests_total{special_label=""}
```

### Combining Selectors

Multiple matchers are ANDed together:

```promql
# Must be GET AND status 200
http_requests_total{method="GET", status="200"}

# Must be in production AND (2xx OR 3xx)
http_requests_total{env="prod", status=~"2..|3.."}
```

### Selecting by Internal Labels

Prometheus adds two internal labels that you can filter by:

| Label | Description | Example |
|-------|-------------|---------|
| `__name__` | The metric name | `{__name__=~"http_.*"}` |
| `__address__` | The target address (scraping) | Used in relabeling |

```promql
# Match all metrics starting with "http_"
{__name__=~"http_.*"}

# Match multiple specific metrics
{__name__=~"http_requests_total|http_errors_total"}
```

---

## Chapter 3: The Lookback Delta (or "Staleness")

This is one of the most important (and most confusing) concepts in PromQL.

### What Is the Lookback Delta?

When evaluating an instant vector at time `T`, Prometheus doesn't require a sample exactly at time `T`. Instead, it looks back for a sample within the **lookback delta** window.

**Default lookback delta: 5 minutes**

```
Evaluation at 14:00:00
                    Lookback delta (5m)
                    ├─────────────────┤
                    │                 │
    Series: ─────────────●─────────────────────X────▶
                        13:58               14:00
                        ↑                    ↑
                    Sample found        Evaluation time
                    Returns 13:58 value
```

If there's no sample within 5 minutes, the series is excluded from the result.

### Why Does This Exist?

1. **Scrapes aren't perfectly aligned** — Different targets scrape at different times
2. **Gaps happen** — Temporary network issues may cause missed scrapes
3. **Irregular scraping** — Some jobs may scrape less frequently than others

### Practical Implications

```promql
# If your scrape interval is 15s, a 5m lookback means
# you can miss up to 19 consecutive scrapes and still have data!

# If your scrape interval is 2m, you only have ~2 samples
# within the lookback window
```

### Customizing the Lookback Delta

The lookback delta can be set via the `--query.lookback-delta` flag when starting Prometheus:

```bash
./prometheus --query.lookback-delta=2m
```

Or set in the configuration file. In Grafana, you can also set it per data source.

### Staleness Handling

Prometheus has a **staleness detection** mechanism:

1. If a target is scraped successfully, its series are marked as fresh
2. If a target disappears or a series is no longer exposed, it becomes stale
3. Stale samples are excluded from queries (with some grace period)

**When does staleness kick in?**
- If a target is removed from service discovery
- If a series is no longer present in `/metrics` output
- If scraping fails consistently

**The `timestamp()` function:**

```promql
# See the timestamp of the last sample for each series
timestamp(http_requests_total)

# Check how old your data is
time() - timestamp(http_requests_total)
```

---

## Chapter 4: Offset Modifier

The `offset` modifier allows you to query data from a **relative time in the past**.

### Syntax

```promql
metric_name offset duration
```

### Examples

```promql
# Current CPU usage
cpu_usage_percent

# CPU usage 1 hour ago
cpu_usage_percent offset 1h

# Request rate from yesterday
rate(http_requests_total[5m]) offset 1d

# Memory usage from last week
node_memory_used_bytes offset 7d
```

### How Offset Works

```
Query evaluated at: 14:00:00, March 15

Normal query:        Returns data from ~14:00:00, March 15
offset 1d:           Returns data from ~14:00:00, March 14
offset 1w:           Returns data from ~14:00:00, March 8
```

### Common Use Cases

| Use Case | Query |
|----------|-------|
| Compare now vs 1 hour ago | `cpu_usage_percent / cpu_usage_percent offset 1h` |
| Compare today vs yesterday | `rate(requests[5m]) - rate(requests[5m]) offset 1d` |
| Weekly comparison | `rate(requests[5m]) / rate(requests[5m]) offset 1w` |
| Check if a value changed | `some_gauge != some_gauge offset 1h` |

### Offset with Range Vectors

```promql
# Request rate calculated from data 1 day ago
rate(http_requests_total[5m] offset 1d)

# NOT the same as — this calculates rate from current data, then shifts it
rate(http_requests_total[5m]) offset 1d
```

**Important:** The offset goes INSIDE the range vector selector when you want to calculate from historical data.

---

## Chapter 5: The @ Modifier (Absolute Timestamps)

The `@` modifier allows you to query data at a **specific absolute timestamp**. This is a more advanced and recently added feature.

### Syntax

```promql
metric_name @ timestamp()
metric_name @ start()
metric_name @ end()
```

### Examples

```promql
# Value at exactly 1609459200 (Unix timestamp: Jan 1, 2021 00:00:00 UTC)
http_requests_total @ 1609459200

# Value at the start of the current query range
http_requests_total @ start()

# Value at the end of the current query range
http_requests_total @ end()
```

### Use Cases for @ Modifier

#### 1. Consistent Snapshot Queries

When you want all metrics from exactly the same point in time:

```promql
# Get multiple metrics at the exact same timestamp
metric_a @ 1609459200
metric_b @ 1609459200
metric_c @ 1609459200
```

#### 2. Grafana Annotations and Alerts

```promql
# Alert based on a specific evaluation boundary
up @ end() == 0
```

#### 3. Historical Analysis

```promql
# Compare multiple specific points in time
http_requests_total @ 1609459200  # Jan 1
http_requests_total @ 1612137600  # Feb 1
http_requests_total @ 1614556800  # Mar 1
```

### Enabling the @ Modifier

The `@` modifier must be enabled via a command-line flag:

```bash
./prometheus --enable-feature=promql-at-modifier
```

Or in Prometheus 2.33+, it's enabled by default.

---

## Chapter 6: Combining Modifiers

You can combine `offset` and `@` for advanced queries.

### Offset + @

```promql
# Data from 1 hour before a specific timestamp
http_requests_total @ 1609459200 offset 1h
# Equivalent to:
http_requests_total @ 1609455600
```

### Range Vectors with Modifiers

```promql
# 5-minute rate ending 1 hour before a specific timestamp
rate(http_requests_total[5m] @ 1609459200 offset 1h)

# Request data from the start of the query range, 1 day before
http_requests_total[5m] @ start() offset 1d
```

---

## Practical Examples

### Example 1: Day-over-Day Comparison

```promql
# Current request rate
sum(rate(http_requests_total[5m]))

# Request rate at the same time yesterday
sum(rate(http_requests_total[5m]) offset 1d)

# Percentage change day-over-day
(
  sum(rate(http_requests_total[5m]))
  /
  sum(rate(http_requests_total[5m]) offset 1d)
  - 1
) * 100
```

### Example 2: Detecting Missing Data

```promql
# Find series where the last sample is older than 2 minutes
time() - timestamp(http_requests_total) > 120

# Or check if a target was up at a specific time
up @ 1609459200
```

### Example 3: Consistent Multi-Metric Dashboard

```promql
# All these metrics are evaluated at the exact same timestamp
http_requests_total @ start()
http_errors_total @ start()
http_request_duration_seconds_count @ start()
```

### Example 4: Finding Recently Started Series

```promql
# Series that have data now but didn't 1 hour ago
http_requests_total unless http_requests_total offset 1h
```

---

## Common Pitfalls

### Pitfall 1: Forgetting Range Vectors Need Functions

```promql
# WRONG — can't graph a range vector directly
http_requests_total[5m]

# CORRECT — wrap in a function
rate(http_requests_total[5m])
```

### Pitfall 2: Offset Placement

```promql
# These are DIFFERENT!
rate(http_requests_total[5m] offset 1h)   # Rate from historical data
rate(http_requests_total[5m]) offset 1h   # Current rate, shifted back
```

### Pitfall 3: Lookback Delta Too Short

If you set `--query.lookback-delta` too short for your scrape interval, you'll get missing data:

```bash
# Bad: scrape interval is 2m, but lookback is only 30s
./prometheus --query.lookback-delta=30s
# Result: Most queries will return empty!
```

### Pitfall 4: @ Modifier Not Enabled

```promql
# If you get a parse error, the @ modifier may not be enabled
# Check your Prometheus startup flags
```

### Pitfall 5: Comparing Incompatible Ranges

```promql
# Be careful comparing data from different time windows
rate(http_requests_total[5m]) / rate(http_requests_total[1h])
# These have different smoothing — the comparison may be misleading
```

---

## Key Takeaways

1. **Instant vectors** = latest sample per series. **Range vectors** = window of samples (input to functions only).

2. **Label selectors** use `=`, `!=`, `=~`, `!~` to filter. Multiple matchers are ANDed.

3. **Lookback delta (default 5m)** determines how far back Prometheus looks for the latest sample. Crucial for understanding query results.

4. **`offset`** shifts the query to a relative time in the past. Great for comparisons.

5. **`@`** evaluates at an absolute timestamp. Great for consistent snapshots.

6. **Modifiers can be combined** for complex historical analysis.

7. **Range vectors must be wrapped in functions** — you can't graph them directly.

---

## Further Reading

- [PromQL Querying Basics (Official)](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [PromQL Operators](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [PromQL Functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Understanding the Lookback Delta (PromLabs Blog)](https://promlabs.com/blog/)

### Next Video in Series
- [Video 5: Understanding Counter Rates and Increases in PromQL](../05-counter-rates-increases.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
