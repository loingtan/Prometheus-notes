# Video 1: Introduction to the Prometheus Monitoring System

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 10:38  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=STVMGrYIlfg

---

## Table of Contents

1. [Overview](#overview)
2. [Chapter 1: What is Prometheus?](#chapter-1-what-is-prometheus)
3. [Chapter 2: System Architecture](#chapter-2-system-architecture)
4. [Chapter 3: Core Features Overview](#chapter-3-core-features-overview)
5. [Chapter 4: Prometheus Data Model](#chapter-4-prometheus-data-model)
6. [Chapter 5: Metrics Transfer Format](#chapter-5-metrics-transfer-format)
7. [Chapter 6: Query Language (PromQL)](#chapter-6-query-language-promql)
8. [Chapter 7: Integrated Alerting](#chapter-7-integrated-alerting)
9. [Chapter 8: Service Discovery Support](#chapter-8-service-discovery-support)
10. [Key Takeaways](#key-takeaways)
11. [Further Reading & Resources](#further-reading--resources)

---

## Overview

This video provides a **high-level introduction** to the Prometheus monitoring system, presented by **Julius Volz**, the co-founder of Prometheus itself. Unlike many tutorial series that come from users of the technology, this course offers insights directly from one of the original creators — explaining not just *how* things work, but *why* they were designed that way.

**What you will learn in this video:**
- What Prometheus is and what problems it solves
- The overall system architecture and how components interact
- The four core features that make Prometheus powerful
- The dimensional data model that underpins everything
- The text-based metrics exposition format
- The basics of PromQL (Prometheus Query Language)
- How alerting works in Prometheus
- How service discovery enables dynamic monitoring

**Chapters in this video:**
| Timestamp | Chapter |
|-----------|---------|
| 0:00 | Introduction |
| 0:16 | What is Prometheus? |
| 0:47 | System Architecture |
| 2:44 | Core Features Overview |
| 2:56 | Prometheus Data Model |
| 5:11 | Metrics Transfer Format |
| 6:24 | Query Language (PromQL) |
| 8:30 | Integrated Alerting |
| 9:10 | Service Discovery Support |
| 10:00 | Outro & PromLabs Prometheus Trainings |

---

## Chapter 1: What is Prometheus?

**Timestamp: 0:16**

### Definition

Prometheus is an **open-source systems monitoring and alerting toolkit** originally built at **SoundCloud** in 2012. Since then, it has grown into the de facto standard for metrics-based monitoring in cloud-native environments.

### Key Facts

- **Creator:** Julius Volz and Matt Proud at SoundCloud (inspired by Google's internal Borgmon monitoring system)
- **CNCF Status:** Joined the Cloud Native Computing Foundation in 2016 as its **second hosted project** (after Kubernetes)
- **Current Status:** Graduated CNCF project with a very active developer and user community
- **Written in:** Go (Golang)
- **License:** Apache 2.0

### What Prometheus Is NOT

Understanding the boundaries of Prometheus is just as important:

| What Prometheus Is | What Prometheus Is NOT |
|--------------------|------------------------|
| A metrics collection and monitoring system | A logging system (use ELK, Loki, etc.) |
| A time-series database (TSDB) | A distributed tracing system (use Jaeger, Zipkin) |
| An alerting system | An automatic anomaly detection system |
| A visualization tool (basic built-in, or Grafana) | A durable long-term storage solution by default |

### Why Was Prometheus Built?

SoundCloud in 2012 faced a challenge that is now common:
- They had an **early dynamic cluster scheduler**
- **Hundreds of microservices**
- **Thousands of service instances**

Traditional monitoring tools like StatsD/Graphite struggled with these dynamic, ephemeral workloads. Existing tools were designed for more static environments where service instances had long lifetimes and fixed addresses. SoundCloud needed something that could handle a world where instances come and go constantly — and thus Prometheus was born.

---

## Chapter 2: System Architecture

**Timestamp: 0:47**

The Prometheus architecture consists of several key components that work together. Understanding this architecture is essential for deploying and operating Prometheus effectively.

### Architecture Diagram (Conceptual)

```
    ┌─────────────────────────────────────────────────────────────┐
    │                    PROMETHEUS SERVER                         │
    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
    │  │   Retrieval   │  │     TSDB      │  │   HTTP Server    │  │
    │  │  (Scraper)    │  │ (Time-Series  │  │  (Web UI/API)    │  │
    │  │               │  │   Database)   │  │                  │  │
    │  └──────┬───────┘  └──────────────┘  └──────────────────┘  │
    │         │                                                   │
    │  ┌─────────────────────────────────────────────────────┐    │
    │  │              Service Discovery                       │    │
    │  │  (Kubernetes, Consul, DNS, EC2, File-based, etc.)   │    │
    │  └─────────────────────────────────────────────────────┘    │
    └─────────────────────────────────────────────────────────────┘
              │
              ▼ Pull (HTTP GET /metrics)
    ┌─────────────────────────────────────────────────────────────┐
    │                      TARGETS                                │
    │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐ │
    │  │Instrumented│  │  Node    │  │  Push    │  │  Third-Party│ │
    │  │  Apps      │  │ Exporter │  │ Gateway  │  │  Exporters  │ │
    │  └──────────┘  └──────────┘  └──────────┘  └────────────┘ │
    └─────────────────────────────────────────────────────────────┘
              │
              ▼ Alerts
    ┌─────────────────┐         ┌─────────────────────────────────┐
    │  ALERTMANAGER   │────────▶│  Notification Channels          │
    │                 │         │  (Email, Slack, PagerDuty, etc.)│
    └─────────────────┘         └─────────────────────────────────┘
              │
              ▼ Query/Visualize
    ┌─────────────────────────────────────────────────────────────┐
    │              VISUALIZATION & DASHBOARDING                   │
    │         (Grafana, Prometheus Expression Browser)            │
    └─────────────────────────────────────────────────────────────┘
```

### Core Components Explained

#### 1. Prometheus Server

The heart of the system. A single Go binary that handles everything:

| Component | Responsibility |
|-----------|---------------|
| **Retrieval** | Pulls (scrapes) metrics from configured targets via HTTP |
| **TSDB** | Stores scraped metrics in a local time-series database |
| **HTTP Server** | Provides the web UI (port 9090), API, and serves queries |

**Key characteristics:**
- **Single binary** — no dependencies, easy to deploy
- **Autonomous** — each server node is independent
- **Local storage** — uses its own optimized TSDB (not dependent on external storage)
- **Default port:** 9090

#### 2. Targets

Anything that exposes metrics in the Prometheus format. Targets include:

- **Instrumented applications** — Your own code with Prometheus client libraries
- **Exporters** — Sidecar processes that expose metrics from third-party systems (databases, hardware, etc.)
- **Pushgateway** — An intermediary for short-lived/batch jobs that can't be scraped directly

#### 3. Alertmanager

A separate component that:
- Receives alerts from the Prometheus server
- Handles deduplication, grouping, and routing
- Sends notifications via email, Slack, PagerDuty, webhooks, etc.
- Supports silence and inhibition of alerts

#### 4. Visualization Layer

While Prometheus has a basic built-in expression browser and graphing, production setups typically use:
- **Grafana** — The most popular dashboarding solution for Prometheus
- **Prometheus Web UI** — Built-in at `:9090`, good for ad-hoc queries

### The Pull Model

Prometheus uses a **pull-based** architecture, which means:

1. Prometheus reaches out to targets at configured intervals
2. Targets expose an HTTP endpoint (usually `/metrics`)
3. Prometheus scrapes the metrics from this endpoint

**Advantages of pull:**
- You can run Prometheus on your laptop and test against production targets
- Easier to determine whether a target is up (failed scrape = target down)
- Multiple Prometheus instances can scrape the same targets without coordination
- Targets can be ephemeral — they just need to exist at scrape time

**When to use Push (Pushgateway):**
- Short-lived batch jobs that may not exist when Prometheus scrapes
- Jobs behind firewalls that can't be reached by Prometheus
- Serverless functions with very short lifetimes

---

## Chapter 3: Core Features Overview

**Timestamp: 2:44**

Prometheus's power comes from four main features:

1. **Dimensional Data Model** — Metrics identified by name AND key-value labels
2. **PromQL** — A powerful query language designed specifically for time-series data
3. **Integrated Alerting** — Alerting rules built on top of the query language
4. **Service Discovery Support** — Automatic discovery of monitoring targets

Let's explore each in detail.

---

## Chapter 4: Prometheus Data Model

**Timestamp: 2:56**

This is arguably the most important concept in Prometheus. The data model is what makes Prometheus so powerful compared to older monitoring systems.

### Time Series

At its core, Prometheus stores **time series** — streams of timestamped values belonging to the same metric and the same set of labeled dimensions.

**Conceptually:**
```
<identifier> → [(t0, v0), (t1, v1), (t2, v2), ...]
```

Where:
- `identifier` uniquely identifies the time series
- Each pair `(t, v)` is a **sample** — a timestamp (`t`) and a value (`v`)
- Values are 64-bit floating point numbers
- Timestamps have millisecond precision

### Metric Names and Labels

Every time series is uniquely identified by:

#### 1. Metric Name

Describes the general feature being measured:

```
http_requests_total
cpu_usage_seconds
disk_io_bytes
```

**Best practices:**
- Should specify what is being measured
- Should use snake_case
- Must match regex: `[a-zA-Z_:][a-zA-Z0-9_:]*`
- Colons (`:`) are reserved for recording rules

#### 2. Labels (Key-Value Pairs)

This is where the **dimensional data model** shines. Labels capture different dimensions of a metric:

```
http_requests_total{method="POST", handler="/api/users", status="200"}
http_requests_total{method="GET", handler="/api/users", status="404"}
```

Both have the same metric name (`http_requests_total`) but represent different time series because their labels differ.

**Why this is powerful:**
- You can aggregate across dimensions (e.g., total requests regardless of method)
- You can filter by specific dimensions (e.g., only error status codes)
- You can slice and dice data in any way at query time
- Labels enable the multi-dimensional analysis that makes Prometheus so flexible

### Cardinality Warning

With great power comes great responsibility:

> **Cardinality** = the number of unique time series a metric produces.

If you use labels with high-cardinality values (like user IDs, request UUIDs, or timestamps), you can create millions of time series, which can overwhelm your Prometheus server.

**Best practice:** Only use labels for values with a **low, bounded number of possible values**.

| Good Label Values | Bad Label Values |
|-------------------|------------------|
| `status="200"`, `status="404"`, `status="500"` | `user_id="12345"` (millions of users) |
| `method="GET"`, `method="POST"` | `request_uuid="abc-123-..."` (unique per request) |
| `environment="prod"`, `environment="dev"` | `timestamp="2024-01-01T00:00:00Z"` |

### Example: Why the Dimensional Model Matters

**Old approach (Graphite/StatsD):**
```
stats.api.prod.user-service.http.post.200.requests
stats.api.prod.user-service.http.post.404.requests
```

Rigid hierarchy. Want to see all 404s across all services? Hard. Want to see all POST requests regardless of status? Hard.

**Prometheus approach:**
```
http_requests_total{service="user-service", method="POST", status="200"}
http_requests_total{service="user-service", method="POST", status="404"}
```

Flexible! You can query:
- All requests: `http_requests_total`
- All 404s: `http_requests_total{status="404"}`
- All POSTs: `http_requests_total{method="POST"}`
- Just user-service: `http_requests_total{service="user-service"}`
- Rate of errors per service: `sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))`

---

## Chapter 5: Metrics Transfer Format

**Timestamp: 5:11**

Prometheus uses a **simple text-based format** for exposing metrics. This is one of its key design decisions — human-readable, easy to debug, and universally accessible.

### The Exposition Format

When you visit a metrics endpoint (e.g., `http://localhost:9090/metrics`), you get plain text that looks like this:

```prometheus
# HELP http_requests_total The total number of HTTP requests.
# TYPE http_requests_total counter
http_requests_total{method="post",code="200"} 1027 1395066363000
http_requests_total{method="post",code="400"}    3 1395066363000

# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 123.45

# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 9.95328e+07
```

### Format Structure

| Element | Purpose |
|---------|---------|
| `# HELP <name> <description>` | Human-readable description of the metric |
| `# TYPE <name> <type>` | The metric type (counter, gauge, histogram, summary) |
| `<name>{<labels>} <value> [timestamp]` | The actual metric sample |

### Why Text-Based?

1. **Human-readable** — You can `curl` a metrics endpoint and understand what you see
2. **Easy to debug** — No special tools needed
3. **Universal** — Any language can produce plain text
4. **Self-documenting** — HELP and TYPE lines explain the metrics

### Content Negotiation

While the text format is most common, Prometheus also supports a **protocol buffer** format for better performance at scale. The client requests the format via HTTP `Accept` header.

---

## Chapter 6: Query Language (PromQL)

**Timestamp: 6:24**

**PromQL** (Prometheus Query Language) is a functional query language designed specifically for time-series data. It is one of Prometheus's most powerful features.

### What Can You Do With PromQL?

- **Select and filter** time series by name and labels
- **Aggregate** over label dimensions (sum, average, count, etc.)
- **Calculate rates** and derivatives from counters
- **Do arithmetic** between time series
- **Compare values** and create boolean results
- **Predict future values** based on historical trends

### Query Types

PromQL has two main types of queries:

#### 1. Instant Vector Queries

Return the most recent sample for each matching time series:

```promql
http_requests_total
```

Returns the latest value of `http_requests_total` for every combination of labels.

#### 2. Range Vector Queries

Return a range of samples over time for each matching time series:

```promql
http_requests_total[5m]
```

Returns all samples of `http_requests_total` over the last 5 minutes.

### Common PromQL Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `rate()` | Per-second rate of counter increase | `rate(http_requests_total[5m])` |
| `irate()` | Instant rate (last two samples only) | `irate(http_requests_total[5m])` |
| `increase()` | Total increase over time window | `increase(http_requests_total[1h])` |
| `histogram_quantile()` | Calculate quantiles from histograms | `histogram_quantile(0.95, ...)` |
| `sum()` | Aggregate by summing | `sum by (method) (http_requests_total)` |
| `avg()` | Aggregate by averaging | `avg (cpu_usage)` |
| `count()` | Count number of series | `count(up)` |
| `topk()` | Top k series by value | `topk(5, http_requests_total)` |
| `delta()` | Difference between first and last value | `delta(gauge_metric[1h])` |

### Example Queries

```promql
# Rate of HTTP requests per second, averaged over 5 minutes
rate(http_requests_total[5m])

# 95th percentile request latency
histogram_quantile(0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# Error rate by service
sum by (service) (
  rate(http_requests_total{status=~"5.."}[5m])
)

# CPU usage percentage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Disk space running out in less than 4 hours (predictive!)
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600) < 0
```

### Vector Matching

A unique PromQL feature: binary operations between sets of time series automatically match up series with the same label sets:

```promql
# Memory usage percentage
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100
```

Prometheus automatically divides each matching pair of series (same `instance` label, etc.).

---

## Chapter 7: Integrated Alerting

**Timestamp: 8:30**

Prometheus has a powerful alerting system that is tightly integrated with PromQL.

### How Alerting Works

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  PromQL Rule  │─────▶│  Prometheus   │─────▶│ Alertmanager │
│  (expr)       │      │  (evaluates)  │      │ (routes &    │
│               │      │               │      │  notifies)   │
└──────────────┘      └──────────────┘      └──────────────┘
```

### Alerting Rules

You define alerting rules in YAML:

```yaml
groups:
  - name: example
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) 
          / 
          sum(rate(http_requests_total[5m])) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} for the last 5 minutes"
```

Key components:

| Element | Description |
|---------|-------------|
| `alert` | Name of the alert |
| `expr` | PromQL expression that triggers the alert when true |
| `for` | How long the condition must be true before firing |
| `labels` | Labels attached to the alert (for routing) |
| `annotations` | Human-readable description with templating |

### Alert Lifecycle

1. **Inactive** — The alert condition is not met
2. **Pending** — The condition is met, but not yet for the required duration (`for`)
3. **Firing** — The condition has been true for the required duration; sent to Alertmanager

### Alertmanager Features

- **Grouping** — Combine related alerts into a single notification
- **Inhibition** — Suppress notifications for certain alerts if others are firing
- **Silencing** — Mute alerts for a specified time
- **Routing** — Send different alerts to different receivers based on labels

---

## Chapter 8: Service Discovery Support

**Timestamp: 9:10**

In dynamic environments (Kubernetes, cloud auto-scaling), targets come and go constantly. You can't manually maintain a static list of targets.

### Service Discovery Mechanisms

Prometheus can automatically discover targets from:

| Mechanism | Description |
|-----------|-------------|
| **Kubernetes** | Discover pods, services, nodes, endpoints |
| **Consul** | HashiCorp Consul service catalog |
| **DNS** | DNS SRV records |
| **EC2/GCE/Azure** | Cloud instance metadata |
| **File-based** | Read targets from files (useful with config management) |
| **Static config** | Manual list (good for small/static setups) |

### Why This Matters

Without service discovery, every time you:
- Deploy a new service instance
- Scale up/down
- Have a pod reschedule to a different node

...you would need to manually reconfigure Prometheus. Service discovery eliminates this operational burden.

### How It Works

1. Prometheus queries the service discovery mechanism (e.g., Kubernetes API)
2. Gets back a list of targets with metadata labels
3. Uses **relabeling** to filter and modify targets before scraping
4. Scrapes the resulting targets

---

## Key Takeaways

1. **Prometheus was built for dynamic environments** — If you have microservices, containers, or Kubernetes, Prometheus is designed for your use case.

2. **The dimensional data model is the killer feature** — Labels enable multi-dimensional analysis that rigid hierarchical systems (Graphite, StatsD) cannot match.

3. **Pull-based architecture** — Gives you more control, makes it easier to debug, and naturally handles ephemeral targets.

4. **Everything is built around PromQL** — The same query language powers dashboards, alerts, and ad-hoc exploration.

5. **Single binary, no dependencies** — Extremely easy to get started with; operational simplicity is a core design goal.

6. **Not just a tool, an ecosystem** — Exporters, client libraries, Alertmanager, Grafana integration, and a huge community.

---

## Further Reading & Resources

### Official Documentation
- [Prometheus Official Docs](https://prometheus.io/docs/introduction/overview/)
- [Prometheus Data Model](https://prometheus.io/docs/concepts/data_model/)
- [PromQL Querying](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Alerting Overview](https://prometheus.io/docs/alerting/latest/overview/)

### PromLabs Training (By Julius Volz)
- [PromLabs Training Courses](https://training.promlabs.com/)
- [PromLabs YouTube Channel](https://www.youtube.com/@PromLabs)

### Books
- **"Prometheus: Up & Running"** by Brian Brazil (O'Reilly)
- **"Monitoring with Prometheus"** by James Turnbull

### Next Video in Series
- [Video 2: Getting Started with Prometheus — Minimal Setup (Download, Config & Run)](../02-getting-started-with-prometheus.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
