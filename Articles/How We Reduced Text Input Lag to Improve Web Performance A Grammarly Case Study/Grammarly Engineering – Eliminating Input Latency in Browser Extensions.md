
https://www.grammarly.com/blog/engineering/reducing-text-input-lag/
## Overview

This article describes how Grammarly significantly reduced typing latency in its browser extension by adopting a **measure-first, optimize-second** engineering approach.

Instead of blindly optimizing code, the team first established reliable performance metrics, identified the actual bottlenecks through profiling, implemented targeted optimizations, and finally built a long-term performance monitoring infrastructure to prevent future regressions.

The result was a **91% reduction in input latency**, a better user experience, and a more maintainable performance strategy.

---

# The Problem

Grammarly continuously analyzes text while users type.

Every keystroke originally triggered multiple expensive operations:

- Processing text changes
- Updating grammar suggestions
- Repositioning underlines (highlights)
- Checking Grammarly button overlap
- Updating the DOM

For small documents this overhead was barely noticeable.

However, for long documents with hundreds of grammar suggestions, these computations blocked the browser's **Main Thread**, causing visible typing lag.

```
User types
      │
      ▼
Expensive computations
      │
      ▼
Main Thread blocked
      │
      ▼
Delayed rendering
      │
      ▼
Typing feels slow
```

---

# Measuring Performance

Rather than relying on user complaints, Grammarly built two complementary performance measurement systems.

## 1. Lab Benchmarking

An isolated environment using **Playwright** and **Chrome Performance Profiling** compared typing performance:

```
Website
        │
        ├── Without Grammarly
        │
        └── With Grammarly
```

The difference represented the extension's performance overhead.

This benchmark became part of their CI process to detect regressions before deployment.

---

## 2. Field Monitoring

Lab data doesn't represent real users.

To capture production performance, Grammarly measured input latency directly from user sessions using:

- Session sampling
- Reservoir Sampling
- Production telemetry

This allowed them to understand performance across different browsers, devices, CPUs, and document sizes while minimizing telemetry costs.

---

# Root Causes

Performance profiling revealed three primary bottlenecks executed on every keypress.

### 1. Grammarly Button Overlap Detection

Every keystroke checked whether the floating Grammarly button overlapped the user's text.

This required expensive DOM calculations.

---

### 2. Highlight (Underline) Updates

Every text modification forced Grammarly to recalculate underline positions.

For long documents with hundreds of highlights, this became one of the largest performance costs.

---

### 3. Suggestion Processing

Grammar suggestions were recomputed immediately after every text change.

This triggered additional DOM updates and expensive synchronous work.

---

# Optimizations

## 1. Delay Non-Critical UI Work

Instead of checking button overlap after every keystroke:

```
Old

Typing
   │
   ▼
Check overlap
```

They changed it to:

```
Typing
   │
   ▼
User stops typing
   │
   ▼
Check overlap
```

Besides improving performance, users actually preferred this less distracting behavior.

---

## 2. Break Long Tasks into Small Chunks

Updating hundreds of underlines in a single frame blocked rendering.

Instead, Grammarly processed highlights incrementally using:

- requestAnimationFrame()
- Time slicing
- Chunked rendering

```
Frame 1
Update 50 highlights

↓

Frame 2
Update next 50

↓

Frame 3
Continue...
```

This kept the browser responsive while completing the work over multiple animation frames.

---

## 3. Asynchronous Suggestion Processing

Originally:

```
Typing

↓

Update suggestions

↓

DOM updates

↓

Render
```

New approach:

```
Typing

↓

Buffer text changes

↓

User stops typing

↓

Process suggestions asynchronously
```

Suggestions became asynchronous while maintaining synchronous behavior only where absolutely necessary.

---

# Engineering Principles

The article highlights several important frontend performance principles.

### Measure Before Optimizing

Never optimize based on assumptions.

Build reliable benchmarks first.

---

### Profile Before Refactoring

Use performance profiling tools to identify the real bottlenecks.

Optimize what actually consumes CPU time.

---

### Delay Non-Critical Work

If users don't need immediate results, execute expensive work later.

---

### Keep the Main Thread Free

Large synchronous JavaScript tasks block rendering and user interactions.

Whenever possible:

- Break work into smaller chunks.
- Schedule tasks across animation frames.
- Use asynchronous processing.

---

### Validate with Real Users

Lab benchmarks provide consistency.

Production metrics provide reality.

Both are necessary.

---

# Results

- **91% reduction** in overall typing latency.
- Up to **50% faster underline processing**.
- **9% decrease** in users disabling the extension.
- Positive feedback from users previously experiencing lag.
- Long-term performance monitoring integrated into development workflows.

---

# Key Engineering Lessons

- Performance work starts with measurement, not optimization.
- Every keystroke is performance-critical.
- Expensive synchronous work should be minimized.
- Long tasks should be divided into smaller units.
- Non-critical computations should be deferred.
- Production telemetry is as important as local benchmarks.
- Better performance often improves user satisfaction without adding new features.

---

# Big Tech Takeaways

This article demonstrates several engineering patterns commonly used at companies such as:

- Google Docs
- Notion
- Figma
- Meta
- Grammarly
- Framer

Common optimization strategies include:

- Time Slicing
- requestAnimationFrame Scheduling
- Main Thread Optimization
- Incremental Rendering
- Asynchronous Processing
- Performance Profiling
- Production Observability
- Sampling & Telemetry
- Continuous Performance Monitoring

---

# Interview Takeaways

A senior frontend engineer should be able to explain:

- Why typing lag occurs.
- How JavaScript blocks the Main Thread.
- Why requestAnimationFrame improves responsiveness.
- Why asynchronous processing reduces input latency.
- Why Web Workers couldn't solve Grammarly's underline problem (DOM access limitation).
- The difference between lab benchmarks and production observability.
- How sampling strategies (e.g., Reservoir Sampling) reduce telemetry costs while maintaining statistically meaningful data.

---

# One Sentence Summary

> **The fastest code is often not code that runs faster—it is code that runs later, runs less frequently, or doesn't run at all.**