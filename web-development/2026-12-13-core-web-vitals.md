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

## Practice questions
1. Lighthouse gives your page a perfect score, but Search Console reports poor LCP. Who is right?
2. Your hero image has `loading="lazy"`. Which metric does this hurt and why?
3. A cookie banner slides in and pushes the page content down after load. Which metric suffers, and how do you fix it?
4. Clicking "Add to cart" freezes the page for 400 ms while a large JSON object is processed. Which metric is affected, and what are two fixes?

<details>
<summary>Answers</summary>

1. Both measure different things. Lighthouse is **lab** data from one simulated device; Search Console uses **field** data from real users (75th percentile). Real users on slower phones and networks are what count, so treat the field data as the target.
2. **LCP.** The browser delays fetching lazy images until layout shows they're in view, so the largest element starts loading late. Remove lazy loading from the LCP image and add `fetchpriority="high"`.
3. **CLS.** Reserve the space up front (fixed-height container) or show the banner as an overlay that doesn't move existing content.
4. **INP.** Split the work into smaller chunks and yield to the main thread between them, or move the processing to a Web Worker; show visual feedback immediately before the heavy work.
</details>
