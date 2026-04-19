# Prometheus Fundamentals — Complete Learning Notes

> **Source:** [Prometheus Fundamentals](https://www.youtube.com/playlist?list=PLyBW7UHmEXgylLwxdVbrBQJ-fJ_jMvh8h) by Julius Volz (PromLabs)  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Total Duration:** ~2 hours 20 minutes  
> **Videos:** 13  
> **Last Updated:** 2026-04-19

---

## About This Course

This is a **comprehensive video course** on Prometheus monitoring, taught by **Julius Volz**, one of the original creators of Prometheus. Unlike many tutorials that come from users of the technology, this course provides deep insights from the person who built it — explaining not just *how* things work, but *why* they were designed that way.

### Why Learn Prometheus?

Prometheus is the **de facto standard** for metrics-based monitoring in cloud-native environments:
- Graduated CNCF project (2nd project hosted, after Kubernetes)
- Used by thousands of companies worldwide
- Native integration with Kubernetes, Docker, Grafana
- Powerful query language (PromQL) designed for time-series data
- Single binary, zero dependencies — incredibly easy to deploy

---

## Video Reports

### Core Concepts

| # | Video | Duration | Report | Topics |
|---|-------|----------|--------|--------|
| 1 | **Introduction to the Prometheus Monitoring System** | 10:38 | [01-introduction-to-prometheus.md](01-introduction-to-prometheus.md) | Architecture, data model, PromQL basics, alerting, service discovery |
| 2 | **Getting Started with Prometheus** | 8:08 | [02-getting-started-with-prometheus.md](02-getting-started-with-prometheus.md) | Download, config, run, web UI, first queries |
| 3 | **Understanding Prometheus Metric Types** | 11:19 | [03-understanding-metric-types.md](03-understanding-metric-types.md) | Counter, Gauge, Summary, Histogram — when and how to use each |
| 4 | **PromQL Data Selection Explained** | 13:58 | [04-promql-data-selection.md](04-promql-data-selection.md) | Instant/range vectors, selectors, lookback delta, offset, @ modifier |
| 5 | **Understanding Counter Rates and Increases in PromQL** | 10:53 | [05-counter-rates-increases.md](05-counter-rates-increases.md) | `rate()`, `irate()`, `increase()`, counter resets, extrapolation |
| 6 | **Understanding "up" and Friends in Prometheus** | 5:49 | [06-understanding-up-and-friends.md](06-understanding-up-and-friends.md) | Synthetic metrics, target health monitoring, scrape metrics |
| 7 | **Understanding Prometheus Histograms** | 22:05 | [07-understanding-histograms.md](07-understanding-histograms.md) | Distributions, bucket design, `histogram_quantile()`, aggregation, heatmaps |

### Practical Application

| # | Video | Duration | Report | Topics |
|---|-------|----------|--------|--------|
| 8 | **Creating Grafana Dashboards for Prometheus** | 13:51 | [08-creating-grafana-dashboards.md](08-creating-grafana-dashboards.md) | Grafana setup, data source, time series, gauges, tables, golden signals |
| 9 | **Monitoring Linux Host Metrics with Prometheus** | 10:21 | [09-monitoring-linux-hosts.md](09-monitoring-linux-hosts.md) | Node Exporter, CPU/memory/disk/network queries, host dashboards |
| 10 | **Don't Make These 6 Prometheus Monitoring Mistakes** | 10:43 | [10-monitoring-mistakes.md](10-monitoring-mistakes.md) | `rate()` on gauges, missing `rate()`, averaging percentiles, bad buckets, high cardinality, missing `up` alert |
| 11 | **Exposing Custom Host Metrics Using the Node Exporter Textfile Collector** | 4:12 | [11-textfile-collector.md](11-textfile-collector.md) | Textfile collector, cron job monitoring, custom metrics from scripts |
| 12 | **Relabeling in Prometheus** | 10:52 | [12-relabeling-in-prometheus.md](12-relabeling-in-prometheus.md) | Target/metric relabeling, all actions, Kubernetes SD, debugging |
| 13 | **Grafana Heatmaps for Prometheus Histograms** | 3:38 | [13-grafana-heatmaps.md](13-grafana-heatmaps.md) | Heatmap visualization, PromQL query, Y-axis configuration, pattern interpretation |

---

## Quick Start Guide

### If You're New to Prometheus

Follow this order for the best learning experience:

```
1. Video 1  → Understand what Prometheus is and why it exists
2. Video 2  → Get your first Prometheus server running
3. Video 3  → Learn the 4 metric types
4. Video 6  → Understand how target monitoring works
5. Video 9  → Set up Node Exporter for host monitoring
6. Video 8  → Build your first Grafana dashboard
7. Video 10 → Learn what NOT to do
```

### If You Want Deep PromQL Knowledge

```
4. Video 4  → Master data selection (vectors, selectors, timestamps)
5. Video 5  → Understand rate functions in depth
7. Video 7  → Deep dive into histograms
13. Video 13 → Visualize distributions with heatmaps
```

### If You're Running Prometheus in Production

```
10. Video 10 → Avoid the most common mistakes
11. Video 11 → Monitor cron jobs and custom metrics
12. Video 12 → Master relabeling for complex deployments
9. Video 9   → Comprehensive host monitoring
8. Video 8   → Build production-ready dashboards
```

---

## Key Concepts Cheat Sheet

### Metric Types

| Type | Behavior | Use For | Query With |
|------|----------|---------|-----------|
| **Counter** | Only increases | Totals, counts | `rate()`, `increase()` |
| **Gauge** | Up and down | Current values | Direct, `delta()`, `deriv()` |
| **Summary** | Client-side percentiles | Per-instance percentiles | `sum/count` |
| **Histogram** | Server-side buckets | Latency distributions | `histogram_quantile()` |

### Essential PromQL Patterns

```promql
# Request rate per second
rate(http_requests_total[5m])

# Error rate percentage
rate(http_errors_total[5m]) / rate(http_requests_total[5m]) * 100

# 95th percentile latency
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Average latency
rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])

# CPU usage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

# Target down (most critical alert!)
up == 0
```

### The 6 Mistakes to Avoid

| # | Mistake | Correct Approach |
|---|---------|-----------------|
| 1 | `rate()` on gauges | Use `delta()`, `deriv()`, or direct value |
| 2 | Missing `rate()` on counters | Always use `rate()` or `increase()` |
| 3 | Averaging percentiles | Aggregate buckets first, then `histogram_quantile()` |
| 4 | Wrong histogram buckets | Align buckets with your SLOs |
| 5 | High-cardinality labels | Never put user IDs, session IDs in labels |
| 6 | Missing `up` alert | Always have `up == 0` alert |

---

## Additional Resources

### Official Documentation
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [PromQL Querying](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Best Practices](https://prometheus.io/docs/practices/)

### Books
- **"Prometheus: Up & Running"** by Brian Brazil (O'Reilly) — The definitive guide
- **"Monitoring with Prometheus"** by James Turnbull

### Training
- [PromLabs Training Courses](https://training.promlabs.com/) — By Julius Volz himself
- [PromLabs Blog](https://promlabs.com/blog/) — Deep technical articles

### Community
- [Prometheus GitHub](https://github.com/prometheus/prometheus)
- [Prometheus Discourse](https://discuss.prometheus.io/)
- [Prometheus Slack](https://slack.cncf.io/) — #prometheus channel

### Pre-built Dashboards
- [Node Exporter Full](https://grafana.com/grafana/dashboards/1860)
- [Prometheus 2.0 Overview](https://grafana.com/grafana/dashboards/3662)
- [Kubernetes Cluster](https://grafana.com/grafana/dashboards/7249)

---

## About the Instructor

**Julius Volz** is the co-founder of Prometheus. He started the project at SoundCloud in 2012 together with Matt Proud, inspired by Google's internal Borgmon monitoring system. Since then, Prometheus has become the standard for cloud-native monitoring.

Julius now runs **PromLabs**, a company focused on Prometheus education and consulting, offering training courses, certification programs, and expert consulting services.

---

*These notes were created to provide a comprehensive, text-based learning resource alongside the video course. Each report includes detailed explanations, code examples, query patterns, and best practices derived from the video content.*
