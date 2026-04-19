# Video 13: Grafana Heatmaps for Prometheus Histograms

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 3:38  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=0yjKp6iQHjk

---

## Table of Contents

1. [Overview](#overview)
2. [What Is a Heatmap?](#what-is-a-heatmap)
3. [Why Heatmaps for Histograms?](#why-heatmaps-for-histograms)
4. [Grafana Heatmap Panel Configuration](#grafana-heatmap-panel-configuration)
5. [The PromQL Query](#the-promql-query)
6. [Y-Axis Bucket Formatting](#y-axis-bucket-formatting)
7. [Interpreting the Heatmap](#interpreting-the-heatmap)
8. [Best Practices](#best-practices)
9. [Key Takeaways](#key-takeaways)
10. [Further Reading](#further-reading)

---

## Overview

This short video demonstrates how to visualize Prometheus histograms as **heatmaps** in Grafana. A heatmap is the most effective way to understand how a distribution changes over time — far more informative than looking at individual percentile lines.

**What you will learn:**
- What a heatmap visualization is
- Why heatmaps are ideal for histogram data
- How to configure Grafana's heatmap panel
- The exact PromQL query needed
- How to read and interpret a latency heatmap

---

## What Is a Heatmap?

### Definition

A **heatmap** is a 2D visualization where:
- **X-axis** represents time
- **Y-axis** represents buckets (e.g., latency ranges)
- **Color intensity** represents the value (e.g., number of requests)

```
Time ──▶
      │
   10s│                          ▓▓▓▓
      │                     ░░░░▓▓▓▓▓▓▓▓
   1s │                ░░░░░░░░▓▓▓▓▓▓▓▓▓▓░░░░
      │           ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
100ms │      ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
      │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
  10ms│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
      │
      ▼
   Latency

Legend: ░░=low count  ▓▓=high count
```

---

## Why Heatmaps for Histograms?

### The Problem with Percentile Lines

Percentile lines (p50, p95, p99) hide the full distribution:

```
Time ──▶
      │
   1s │          ════════════════════════════════════  p99
      │     ═══════════════════════════════════════    p95
      │═════════════════════════════════════════       p50
      └─────────────────────────────────────────────────

You can see percentiles but NOT the shape of the distribution!
```

### What Heatmaps Reveal

Heatmaps show you:
- **Multiple modes** — Are there two distinct latency groups?
- **Outliers** — A small number of very slow requests
- **Distribution shifts** — Is the whole distribution moving or just the tail?
- **Bimodal patterns** — Cache hits (fast) vs cache misses (slow)
- **Regression analysis** — When did latency start degrading?

```
Time ──▶
      │
   1s │                          ▓▓▓▓          ◄── Slow tail visible
      │                     ░░░░▓▓▓▓▓▓▓▓
      │                ░░░░░░░░▓▓▓▓▓▓▓▓▓▓░░░░   ◄── Main distribution
      │           ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
100ms │      ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
      │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ ◄── Fast requests
      │
      ▼

The heatmap reveals the FULL distribution shape over time!
```

---

## Grafana Heatmap Panel Configuration

### Step-by-Step Setup

1. **Add a new panel** to your Grafana dashboard
2. Change visualization type to **"Heatmap"**
3. Enter the PromQL query (see below)
4. Configure the heatmap-specific settings

### Panel Settings

| Setting | Value | Description |
|---------|-------|-------------|
| **Query format** | Time series | Standard time series format |
| **Legend mode** | Hidden | Heatmaps don't need traditional legends |
| **Calculation** | Count | How bucket counts are aggregated |
| **Y Axis** | Value | Bucket boundaries |
| **Bucket bound** | Upper | `le` (less than or equal) |
| **Bucket size** | Auto or custom | How to group buckets |
| **Colors** | Spectrum | Choose a color scheme (e.g., "Yellow to Red") |
| **Tooltip** | Show all | Display all bucket values on hover |

### Data Format Configuration

In the heatmap panel options:

| Setting | Value |
|---------|-------|
| **Data format** | **Time series buckets** |
| **Y Axis** | **Value** |

This tells Grafana that each time series represents a bucket, and the series name contains the bucket boundary.

---

## The PromQL Query

### The Query

```promql
sum by (le) (
  rate(http_request_duration_seconds_bucket[$__rate_interval])
)
```

### Breakdown

| Part | Purpose |
|------|---------|
| `http_request_duration_seconds_bucket` | The histogram bucket metric |
| `[$__rate_interval]` | Grafana variable for the optimal range |
| `rate(...)` | Convert cumulative buckets to per-second rate |
| `sum by (le) (...)` | Sum across all instances, keep the `le` label |

### Why This Query?

Grafana's heatmap panel expects each time series to represent one bucket. The `le` label becomes the Y-axis bucket boundary:

```
Series name: http_request_duration_seconds_bucket{le="0.1"}
             http_request_duration_seconds_bucket{le="0.5"}
             http_request_duration_seconds_bucket{le="1.0"}

The heatmap panel extracts the le value and uses it for the Y-axis position.
```

### Using a Fixed Time Range

If you prefer a fixed range instead of `$__rate_interval`:

```promql
sum by (le) (
  rate(http_request_duration_seconds_bucket[5m])
)
```

### Filtering by Job or Endpoint

```promql
# For a specific job
sum by (le) (
  rate(http_request_duration_seconds_bucket{job="api"}[$__rate_interval])
)

# For a specific endpoint
sum by (le) (
  rate(http_request_duration_seconds_bucket{endpoint="/api/users"}[$__rate_interval])
)
```

---

## Y-Axis Bucket Formatting

### Bucket Scale Options

Grafana supports different Y-axis scales for buckets:

| Scale Type | When to Use | Example |
|------------|-------------|---------|
| **Linear** | Evenly spaced buckets | `[10ms, 20ms, 30ms, ...]` |
| **Logarithmic (base 2)** | Exponentially spaced | `[1ms, 2ms, 4ms, 8ms, ...]` |
| **Logarithmic (base 10)** | Wide range of values | `[1ms, 10ms, 100ms, 1s, ...]` |

### Logarithmic Scale (Recommended)

For latency data, **logarithmic scale** is usually best because:
- Latency buckets are typically exponentially spaced
- It reveals detail at both fast and slow ends
- It matches how Prometheus histogram buckets are typically defined

**Configuration in Grafana:**
- Y Axis → Scale → **Logarithmic (base 2)** or **Logarithmic (base 10)**

### Unit Configuration

Set the unit to **seconds** or **milliseconds** for proper formatting:

| Panel Setting | Value |
|---------------|-------|
| Standard options → Unit | `seconds (s)` |
| Standard options → Min | `0` |

Grafana will automatically format as `ms` or `μs` where appropriate.

---

## Interpreting the Heatmap

### Reading the Patterns

| Pattern | What It Means |
|---------|--------------|
| **Horizontal band** | Consistent latency over time |
| **Vertical band** | All latencies affected at once (e.g., GC pause) |
| **Upward shift** | Latencies increasing (degradation) |
| **Downward shift** | Latencies improving (optimization) |
| **Split bands** | Bimodal distribution (cache hits vs misses) |
| **Gradual spread** | Increasing variance in latency |
| **New hot spot at top** | New source of slow requests |

### Example Interpretations

```
Case 1: Healthy service
      │
  1s  │
      │
100ms │     ░░░░░░░░░░░░░░░░░░░░░░░░
      │ ░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
 10ms │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
      └───────────────────────────────────▶
Most requests are fast (bottom). Small tail of slow requests. Normal.

Case 2: Latency degradation
      │
  1s  │                          ▓▓▓▓▓▓
      │                     ░░░░▓▓▓▓▓▓▓▓▓▓
100ms │                ░░░░░░░░▓▓▓▓▓▓▓▓▓▓░░░░
      │           ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
 10ms │      ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
      └───────────────────────────────────▶
Distribution shifted upward. Something is slowing down requests.

Case 3: Bimodal (cache)
      │
  1s  │
      │
100ms │          ▓▓▓▓▓▓▓▓▓▓
      │     ░░░░░░░░░░░░░░░░░░░░
 10ms │▓▓▓▓▓▓▓▓▓▓
      └───────────────────────────────────▶
Two distinct bands: fast cache hits (bottom) and slow cache misses (top).
```

### Comparing with Percentile Lines

Use both visualizations together:

```
Row 1: Heatmap (distribution shape)
Row 2: p50, p95, p99 lines (specific thresholds)
```

The heatmap shows **why** percentiles changed; the percentile lines show **what** the values are.

---

## Best Practices

1. **Use `$__rate_interval`** — Grafana's automatic range adapts to zoom level.

2. **Logarithmic Y-axis** — Use log scale for latency data to reveal detail across ranges.

3. **Filter when possible** — Don't aggregate all endpoints; filter to specific services.

4. **Combine with percentile lines** — Use a separate panel for p50/p95/p99 lines.

5. **Use appropriate colors** — "Yellow to Red" or "Blue to Red" work well.

6. **Set min to 0** — Always start the Y-axis at 0 for latency data.

7. **Show tooltip** — Enable the tooltip to see exact bucket values on hover.

8. **Name buckets clearly** — The `le` label should be in base units (seconds).

---

## Key Takeaways

1. **Heatmaps show the full distribution** — Percentile lines only show single points; heatmaps reveal the entire shape.

2. **Query pattern:** `sum by (le) (rate(histogram_bucket[$__rate_interval]))` — This is the standard query for all histogram heatmaps.

3. **Grafana extracts `le` for Y-axis** — The `le` label becomes the bucket boundary on the vertical axis.

4. **Use logarithmic Y-axis** — Best for exponentially-spaced latency buckets.

5. **Patterns tell stories** — Horizontal bands, shifts, splits, and spreads all indicate different performance characteristics.

6. **Combine with percentile panels** — Heatmaps for shape, percentiles for specific thresholds.

---

## Further Reading

- [Grafana Heatmap Panel Documentation](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/heatmap/)
- [Prometheus Histogram Heatmaps Blog Post](https://promlabs.com/blog/)
- [Histogram Visualization Best Practices](https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/heatmap/#histograms-in-heatmap)
- [PromQL Histogram Queries](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile)

---

## Complete Series Summary

This was the final video in the **Prometheus Fundamentals** series. You now have a comprehensive understanding of:

| Video | Topic | Key Skill |
|-------|-------|-----------|
| 1 | Introduction | Understanding Prometheus architecture |
| 2 | Getting Started | Installing and configuring Prometheus |
| 3 | Metric Types | Choosing the right metric type |
| 4 | PromQL Data Selection | Selectors, lookback, offsets, timestamps |
| 5 | Counter Rates | `rate()`, `irate()`, `increase()` |
| 6 | Synthetic Metrics | Using `up` and scrape metrics |
| 7 | Histograms | Instrumentation and querying |
| 8 | Grafana Dashboards | Building dashboards |
| 9 | Node Exporter | Linux host monitoring |
| 10 | Common Mistakes | Avoiding pitfalls |
| 11 | Textfile Collector | Custom host metrics |
| 12 | Relabeling | Label manipulation |
| 13 | Grafana Heatmaps | Visualizing distributions |

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
