# Video 5: Understanding Counter Rates and Increases in PromQL

> **Source:** Prometheus Fundamentals by Julius Volz (PromLabs)  
> **Duration:** 10:53  
> **Instructor:** Julius Volz — Co-founder of Prometheus  
> **Video URL:** https://www.youtube.com/watch?v=7uy_yovtyqw

---

## Table of Contents

1. [Overview](#overview)
2. [Chapter 1: Why We Need Rate Functions](#chapter-1-why-we-need-rate-functions)
3. [Chapter 2: The `rate()` Function](#chapter-2-the-rate-function)
4. [Chapter 3: The `irate()` Function](#chapter-3-the-irate-function)
5. [Chapter 5: The `increase()` Function](#chapter-5-the-increase-function)
6. [Chapter 6: Counter Reset Handling](#chapter-6-counter-reset-handling)
7. [Chapter 7: Extrapolation Explained](#chapter-7-extrapolation-explained)
8. [Chapter 8: Edge Cases and Gotchas](#chapter-8-edge-cases-and-gotchas)
9. [Comparison: rate vs irate vs increase](#comparison-rate-vs-irate-vs-increase)
10. [Best Practices](#best-practices)
11. [Key Takeaways](#key-takeaways)
12. [Further Reading](#further-reading)

---

## Overview

This video provides a **deep technical explanation** of how PromQL calculates rates and increases for counter metrics. Understanding these functions is essential because counters are the most commonly used metric type, and querying them incorrectly leads to wrong monitoring data and broken alerts.

**What you will learn:**
- Why rate functions are necessary for counters
- How `rate()`, `irate()`, and `increase()` work internally
- How counter resets are detected and handled
- What extrapolation is and why it happens
- Edge cases that can produce surprising results
- When to use each function

---

## Chapter 1: Why We Need Rate Functions

### The Problem with Counter Raw Values

Counters only go up (or reset). Their absolute value is almost meaningless:

```
Time:     13:00   13:01   13:02   13:03   13:04   13:05
Counter:  15420   15480   15540   15600   15670   15730
                 ↑       ↑       ↑       ↑       ↑
              What you actually care about is the SPEED of increase
```

What you want to know: **"How many requests per second am I handling?"**  
What a counter gives you: **"I have handled 15,730 requests since the process started."**

### The Solution: Rate Functions

Rate functions convert a counter's cumulative value into a **per-second rate of change**:

```promql
# "How many requests per second, on average, over the last 5 minutes?"
rate(http_requests_total[5m])
```

This is the most common operation you'll perform on counter metrics.

---

## Chapter 2: The `rate()` Function

### What `rate()` Does

`rate(v range-vector)` calculates the **per-second average rate of increase** over the provided time window.

```promql
rate(http_requests_total[5m])
```

**Input:** A range vector (counter samples over time)  
**Output:** An instant vector (per-second rate for each series)

### How It Works (Step by Step)

Given these samples under a 1-minute window:

```
Time:     13:59:00   13:59:15   13:59:30   13:59:45   14:00:00
Counter:  1000       1005       1010       1015       1020
```

1. **Find first and last samples** within the window: 1000 (at 13:59:00) and 1020 (at 13:59:45)
2. **Calculate raw increase:** 1020 - 1000 = 20
3. **Detect and handle any counter resets** (none in this case)
4. **Calculate time span between samples:** 13:59:45 - 13:59:00 = 45 seconds
5. **Extrapolate** to the full window boundary
6. **Return per-second rate:** result / 60 seconds

### Extrapolation in Detail

This is where things get interesting. `rate()` doesn't just divide by the time between samples — it **extrapolates** to the full window boundaries:

```
Window: [13:59:00 ---- 14:00:00] (60 seconds)

Samples:  1000 @ 13:59:00                    1020 @ 13:59:45
          ↑                                    ↑
          └── First sample                     └── Last sample

Extrapolation:
  The slope between samples is 20/45s = 0.444/s
  Extrapolate this slope to the full 60-second window:
  Result = 0.444 * 60 = 26.67 (total extrapolated increase)
  rate() = 26.67 / 60 = 0.444 per second
```

**Why extrapolate?** To provide the most correct answer on average. The first and last samples rarely align perfectly with window boundaries.

### Non-Integer Results

Because of extrapolation, `rate()` and `increase()` can return **non-integer values** even for integer counters:

```promql
# A counter that only increments by whole numbers
# can produce a rate like:
rate(requests_total[5m])  # 3.73 (perfectly normal!)
```

---

## Chapter 3: The `irate()` Function

### What `irate()` Does

`irate(v range-vector)` calculates the **per-second instant rate** using **only the last two samples** in the window.

```promql
irate(http_requests_total[5m])
```

### How It Differs from `rate()`

| Aspect | `rate()` | `irate()` |
|--------|----------|-----------|
| Samples used | All samples in window | Only last 2 samples |
| Smoothing | High (averaged) | Low (spiky) |
| Extrapolation | Yes | No |
| Responsiveness to changes | Slow | Fast |
| Best for | Trends, alerts | Zoomed-in graphs, debugging |

### Example

```
All samples in 5m window:    100, 105, 110, 115, 120, 250, 260
                                      ↑           ↑
                                  Older       irate only looks
                                              at these two!

rate() uses all: (260 - 100) / 5m = 0.533/s (smoothed)
irate() uses last 2: (260 - 250) / time_between = fast response
```

### When to Use `irate()`

- **Debugging** — When you want to see rapid changes in a rate
- **Short time windows** — When the window is already small
- **Zoomed-in graphs** — When viewing a short time range where you want responsiveness

### When NOT to Use `irate()`

- **Alerting** — Too spiky; can cause false positives
- **Long-term trends** — Doesn't smooth out noise
- **Rate comparisons** — Inconsistent smoothing makes comparisons misleading

---

## Chapter 5: The `increase()` Function

### What `increase()` Does

`increase(v range-vector)` calculates the **total increase over the time window**, without converting to per-second.

```promql
increase(http_requests_total[1h])
```

### Relationship to `rate()`

`increase()` is **exactly equivalent** to `rate()` multiplied by the window duration:

```promql
increase(http_requests_total[5m])       # Total increase over 5 minutes
# Is identical to:
rate(http_requests_total[5m]) * (5 * 60)  # rate * 300 seconds
```

### Use Cases

```promql
# "How many requests in the last hour?"
increase(http_requests_total[1h])

# "How many errors since midnight?"
increase(http_errors_total[1d])

# "Total bytes transferred in the last 5 minutes"
increase(bytes_sent_total[5m])
```

---

## Chapter 6: Counter Reset Handling

### What Is a Counter Reset?

When a process restarts, its counters reset to 0:

```
Before restart:    1000, 1005, 1010, 1015, ...
*PROCESS RESTARTS*
After restart:     0, 5, 10, 15, ...
```

Without reset handling, this would appear as a massive decrease, producing a negative rate.

### How Rate Functions Handle Resets

1. When iterating through samples, check if any sample is **less than** the previous one
2. If so, treat it as a reset
3. Add the new sample value to the running total (compensating for the reset)

```
Raw samples:    1000, 1005, 1010, 3, 8, 12
                ────────────────  ↑  ↑  ↑
                Normal increase   Reset! Counter started at 0

Virtual samples: 1000, 1005, 1010, 1013, 1018, 1022
                               ↑
                    1010 + 3 = 1013 (compensated)

Total increase: 1022 - 1000 = 22
```

### Important Caveat

When a counter resets, **increments that happen between the last scrape and the reset are lost forever**:

```
Scrape 1:   Counter = 1010
*Counter increments to 1015*
*Process restarts, counter = 0*
Scrape 2:   Counter = 5

Lost: 5 increments (1010→1015) are never recorded!
```

**Minimization strategy:** Ensure processes restart much less frequently than the scrape interval.

---

## Chapter 7: Extrapolation Explained

### Why Extrapolation Happens

The first and last samples under a window rarely align perfectly with the window boundaries:

```
Window:        [========= 5 minutes =========]
                ↑                           ↑
             14:00:00                    14:05:00

Samples:           ●────●────●────●────●
                  14:00:15              14:04:45

The samples don't cover the full window!
```

### How Extrapolation Works

```
Slope = (last_value - first_value) / (last_time - first_time)
Extrapolated increase = Slope * window_duration
rate() = Extrapolated increase / window_duration = Slope
```

### Extrapolation Limits

Prometheus is smart about not extrapolating too far:

| Scenario | Behavior |
|----------|----------|
| Series starts mid-window | Only extrapolate half an interval toward the start |
| Series ends mid-window | Only extrapolate half an interval toward the end |
| Would extrapolate below 0 | Stop at 0 (counters can't be negative) |
| Gap > 1.1x average scrape interval | Conservative extrapolation |

---

## Chapter 8: Edge Cases and Gotchas

### Edge Case 1: Counter Reset Under the Window

```
Window:     [================================]
Counter:    100, 105, 110, 3, 8, 12
                          ↑
                       Reset here

Result: rate() handles it correctly, but the lost increments
        between last pre-reset scrape and the reset are gone forever
```

### Edge Case 2: Only One Sample Under the Window

```
Window:     [================================]
Samples:    ●                                    (only one sample!)

Result:     Series is DROPPED from the result!
            rate() requires at least 2 samples.
```

**Fix:** Use a larger window or a shorter scrape interval.

### Edge Case 3: Process Starts and Ends Within the Window

```
Window:     [================================]
Counter:        0, 5, 10
                ↑        ↑
            Starts    Stops

Result:     Conservative extrapolation applies
            (only half-interval extrapolation)
```

### Edge Case 4: Irregular Scraping

```
Window:     [================================]
Scrapes:    ●                        ●                  ● (outside)
            14:00                   14:04                14:06

Result:     The gap is larger than 1.1x the average interval
            → Conservative extrapolation is used
```

### Edge Case 5: Very Short Windows

```promql
rate(counter[1m])
```

With a 15s scrape interval, a 1m window only contains ~4 samples. The rate will be very sensitive to any timing jitter.

**Recommendation:** Use a window that is at least **4x the scrape interval**:

```promql
# If scrape interval is 15s
rate(counter[1m])    # Marginal — only 4 samples
rate(counter[2m])    # Better — 8 samples
rate(counter[5m])    # Good default for most cases
```

---

## Comparison: rate vs irate vs increase

| Function | Calculation | Output Unit | Smoothing | Use For |
|----------|-------------|-------------|-----------|---------|
| `rate()` | Per-second rate, averaged | per second (`/s`) | High | Trends, alerts, dashboards |
| `irate()` | Per-second rate, instant | per second (`/s`) | None | Debugging, zoomed views |
| `increase()` | Total increase | per window (`/5m`, `/1h`) | High | "How many in this period?" |

### Quick Decision Guide

```
Do you want a per-second rate?
├─ Yes, averaged and smooth → rate()
└─ Yes, instant and responsive → irate()

Do you want a total count over a period?
└─ Yes → increase()
```

---

## Best Practices

### 1. Always Use Rate Functions on Counters

```promql
# WRONG — meaningless absolute value
http_requests_total

# CORRECT — per-second rate
rate(http_requests_total[5m])
```

### 2. Choose Appropriate Window Sizes

```promql
# Rule of thumb: window >= 4x scrape interval
# For 15s scrape interval:
rate(counter[1m])   # Minimum acceptable
rate(counter[5m])   # Good default
rate(counter[15m])  # Very smooth, slow to react
```

### 3. Be Consistent with Windows

```promql
# These have different smoothing — don't mix in the same expression!
rate(http_requests_total[5m]) / rate(http_requests_total[1h])  # BAD

# Use the same window:
rate(http_requests_total[5m]) / rate(http_errors_total[5m])     # GOOD
```

### 4. Don't Use `rate()` on Gauges

```promql
# WRONG — rate() is for counters only
rate(temperature_celsius[5m])

# CORRECT — use delta() or deriv() for gauges
delta(temperature_celsius[5m])
deriv(temperature_celsius[5m])
```

### 5. Account for Counter Resets in Architecture

- Design services to restart infrequently
- If frequent restarts are expected, consider using a Pushgateway for short-lived jobs
- Monitor for unexpectedly high reset rates

---

## Key Takeaways

1. **Counters need rate functions** — Never use raw counter values; always wrap in `rate()`, `irate()`, or `increase()`.

2. **`rate()`** = smoothed per-second rate. Best for dashboards and alerts. Uses all samples and extrapolates.

3. **`irate()`** = instant per-second rate. Best for debugging. Uses only last 2 samples, no extrapolation, very spiky.

4. **`increase()`** = total increase over window. Equivalent to `rate() * window_duration`.

5. **Counter resets are handled automatically** — But increments between last scrape and reset are lost.

6. **Extrapolation can produce non-integer results** — Even for integer counters. This is expected and correct.

7. **Window size matters** — At least 4x your scrape interval. 5m is a good default for 15s scraping.

8. **Never `rate()` a gauge** — Use `delta()` or `deriv()` instead.

---

## Further Reading

- [How Exactly Does PromQL Calculate Rates? (PromLabs Blog)](https://promlabs.com/blog/2021/01/29/how-exactly-does-promql-calculate-rates/)
- [rate() Function (Official Docs)](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate)
- [irate() Function (Official Docs)](https://prometheus.io/docs/prometheus/latest/querying/functions/#irate)
- [increase() Function (Official Docs)](https://prometheus.io/docs/prometheus/latest/querying/functions/#increase)
- [Counter Reset Blog Post](https://www.robustperception.io/how-does-a-prometheus-counter-work/)

### Next Video in Series
- [Video 6: Understanding "up" and Friends in Prometheus](../06-understanding-up-and-friends.md)

---

*Report generated from: "Prometheus Fundamentals" playlist by PromLabs*  
*Instructor: Julius Volz (Co-founder of Prometheus)*
