
## Overview

Framer introduced **Traffic-aware Pre-Rendering (TPR)** to replace the traditional **Static Site Generation (SSG)** workflow.

Instead of pre-rendering every page during every publish, Framer now renders pages **on their first visit**, significantly reducing publish times while maintaining the same performance and SEO benefits.

---

# The Problem

Previously, Framer optimized every page when a site was published (SSG).

```
Publish
    ↓
Render Page 1
Render Page 2
Render Page 3
...
Render Every Page
```

This worked well for static websites but became inefficient as Framer introduced dynamic features such as:

- Localization
- A/B Testing
- Future personalization
- Dynamic page variations

A single page could generate many possible versions, making it impractical to pre-render every variation during publish.

---

# Traffic-aware Pre-Rendering (TPR)

TPR changes **when** pages are rendered.

Instead of rendering every page during deployment:

```
Publish
    ↓
Deploy Immediately
    ↓
First Visitor
    ↓
Render Page
    ↓
Store in Cache
    ↓
Future Visitors Receive Cached Version
```

Each page is rendered only when it is actually visited for the first time after a publish.

---

# Popular Pages

Framer uses analytics to identify the most frequently visited pages.

During every publish it automatically:

- Pre-renders popular pages.
- Caches them before visitors arrive.

Less frequently visited pages are rendered on demand.

This approach balances fast deployments with excellent user experience.

---

# Performance Improvements

Before TPR:

- Large sites could spend up to **one minute** optimizing every page during publish.

After TPR:

- Publish time is typically **one second or less**, regardless of site size.
- Rendering work is distributed over actual traffic instead of deployment time.

---

# Rendering Performance

To make on-demand rendering practical, Framer optimized its rendering pipeline by:

- Redesigning how pages are rendered.
- Adopting **Rolldown**, a modern JavaScript bundler.
- Making single-page rendering extremely fast.

Even the first visitor experiences minimal delay.

---

# Caching Strategy

```
First Visit
    ↓
Page Rendered
    ↓
Stored in Cache
    ↓
Subsequent Visits
    ↓
Served Directly from Cache
```

The cached version remains valid until the next site publish.

---

# SEO Considerations

TPR does **not** negatively impact SEO.

If a search engine or social media crawler requests a page that has not yet been optimized:

- Framer serves the latest available optimized version.
- Crawlers still receive fully rendered HTML.

This keeps search indexing and link previews working correctly.

---

# Rollout

TPR was gradually rolled out across all Framer sites during **October 2025**.

New deployment states:

- **Pre-Optimizing** – Preparing dynamic optimization and pre-rendering popular pages.
- **Ready** – Popular pages are optimized; remaining pages will be rendered on demand.

---

# Engineering Principles

- Don't perform expensive work unless it is needed.
- Use analytics to prioritize optimization.
- Shift computation from deployment time to request time.
- Cache expensive results for future requests.
- Preserve SEO while supporting dynamic content.

---

# Key Takeaways

- Traditional SSG becomes inefficient as websites become more dynamic.
- TPR renders pages on first visit instead of during every publish.
- Popular pages are pre-rendered using real traffic analytics.
- On-demand rendering dramatically reduces publish times.
- Cached pages provide the same performance as traditional SSG.
- SEO remains unaffected because crawlers receive pre-rendered HTML.
- Framer combines lazy rendering, intelligent caching, and traffic analytics to optimize both deployment speed and user experience.

---

# Related Concepts

- Static Site Generation (SSG)
- Server-Side Rendering (SSR)
- On-Demand Rendering
- Cache Hit / Cache Miss
- Edge Caching
- Traffic-aware Optimization
- Lazy Computation
- Progressive Rendering
- Rolldown Bundler