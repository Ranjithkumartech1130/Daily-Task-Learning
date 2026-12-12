# Core Web Vitals: LCP, INP and CLS

**Date:** 2026-12-13 · **Category:** Web Development

## What they are
Google's three user-experience metrics for page loading, responsiveness and visual stability.

| Metric | Measures | "Good" threshold |
|---|---|---|
| **LCP** (Largest Contentful Paint) | When the main content appears | ≤ 2.5 s |
| **INP** (Interaction to Next Paint) | How quickly the page responds to clicks/taps/keys | ≤ 200 ms |
| **CLS** (Cumulative Layout Shift) | How much content jumps around | ≤ 0.1 |

A page passes when the **75th percentile** of real user visits meets each threshold.
(INP replaced FID as the responsiveness metric in March 2024.)

## How to improve each

**LCP**
- Serve the hero image in a modern format (AVIF/WebP), at the right size.
- Add `fetchpriority="high"` to the LCP image; never lazy-load it.
- Cut server response time (caching, CDN) and render-blocking CSS/JS.

**INP**
- Break up long JavaScript tasks (> 50 ms); yield to the main thread.
- Defer non-critical third-party scripts.
- Keep event handlers light; move heavy work to a Web Worker.

**CLS**
- Always set `width`/`height` (or `aspect-ratio`) on images and video.
- Reserve space for ads, embeds and banners.
- Use `font-display: optional` or preload fonts to avoid text reflow.

## Example: measuring real users
```html
<script type="module">
  import { onLCP, onINP, onCLS } from 'https://unpkg.com/web-vitals@4?module';
  const send = (m) => navigator.sendBeacon('/analytics', JSON.stringify(m));
  onLCP(send); onINP(send); onCLS(send);
</script>
```

## Tools
Lighthouse / Chrome DevTools (lab data), PageSpeed Insights and Search Console (field data).

## Takeaway
Lab scores help you debug, but field data from real users is what counts. Measure both.
