
## Overview

Framer improved how quickly websites become **interactive** by optimizing React hydration. Instead of changing how pages are rendered, they focused on reducing the amount of JavaScript work that blocks the browser's main thread during hydration.

---

## The Problem

A typical React SSR page follows this process:

1. Server renders HTML.
2. Browser displays the HTML.
3. JavaScript downloads.
4. React hydrates the page.
5. Event listeners are attached.
6. The page becomes interactive.

Although the page is visible immediately, users cannot interact with it until hydration finishes.

On large pages with many components, hydration becomes CPU-intensive and blocks the browser's main thread.

---

## Root Cause

Hydration wasn't only attaching event listeners.

Many Framer components also executed additional work during hydration, such as:

- Measuring DOM elements
- Running animations
- Initializing effects
- Reading layout information
- Executing component-specific JavaScript

This unnecessary work delayed interactivity.

---

## Framer's Solution

Instead of performing all initialization during hydration, Framer separated hydration from non-critical work.

Their strategy included:

### 1. Hydrate only what is necessary

React first attaches event listeners and restores interactivity.

Expensive initialization is postponed.

---

### 2. Defer non-essential work

Operations that are not required immediately are scheduled **after the page becomes interactive**.

Examples include:

- Layout measurements
- Animation setup
- Visual calculations

This prevents blocking the main thread.

---

### 3. Reduce work during hydration

Components were redesigned so that hydration performs as little JavaScript as possible.

The goal became:

> Hydration should only make the page interactive—not perform expensive computations.

---

## Results

- ~50% faster interactivity on average.
- Up to 80% improvement on some mobile pages.
- Reduced main-thread blocking.
- Faster response to user input.
- Better perceived performance.

---

## Engineering Principles

- Hydration should be lightweight.
- Delay expensive work until after the page is interactive.
- Prioritize responsiveness over completing all initialization immediately.
- Minimize JavaScript running on the browser's main thread.
- Separate critical work from non-critical work.

---

## Key Takeaways

- Rendering and interactivity are different phases.
- Hydration can become a major performance bottleneck.
- Not every component needs full initialization immediately.
- Deferring expensive work improves user experience without changing visual output.
- The best optimization is often reducing unnecessary work rather than making existing work faster.

[[Solution.canvas]]