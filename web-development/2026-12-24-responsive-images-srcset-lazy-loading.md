# Responsive Images: srcset, sizes and Lazy Loading

**Date:** 2026-12-24 · **Category:** Web Development

## What it is
Plain HTML features that let the browser download the *right* image for each screen and
only when it is needed:
- `srcset` lists several versions of the same image with their pixel widths;
- `sizes` tells the browser how wide the image will be shown in the layout;
- `loading="lazy"` delays off-screen images until the user scrolls near them;
- `<picture>` lets you switch formats (AVIF/WebP with a JPEG fallback) or crops.

## Why it matters
Images are often the heaviest part of a page. Sending a 2400px photo to a 360px phone
wastes data and slows Largest Contentful Paint (LCP). Lazy loading below-the-fold images
frees bandwidth for what the user sees first. No JavaScript library is needed.

## Key points
- **`w` descriptors**: `hero-800.jpg 800w` means "this file is 800 pixels wide". The
  browser combines `sizes` with the device pixel ratio and picks the smallest file that is
  sharp enough.
- **`sizes` is about the layout**, e.g. `(max-width: 600px) 100vw, 50vw` = full width on
  small screens, half width otherwise. Without it the browser assumes `100vw`.
- **Always set `width` and `height`** (the intrinsic ratio). The browser reserves space
  before the image loads, which prevents layout shift (CLS).
- **Do not lazy-load the LCP image** (usually the hero). Load it eagerly and consider
  `fetchpriority="high"` so it starts downloading early.
- **`decoding="async"`** lets the browser decode images off the main rendering path.
- **Generate the variants at build time** or with an image CDN; do not resize by hand.

## Example
```html
<!-- Hero image: above the fold, eager, high priority -->
<img
  src="/img/hero-1200.jpg"
  srcset="/img/hero-600.jpg 600w, /img/hero-1200.jpg 1200w, /img/hero-2000.jpg 2000w"
  sizes="100vw"
  width="2000" height="900"
  fetchpriority="high"
  alt="Students working together in a library">

<!-- Card image further down: modern formats + lazy loading -->
<picture>
  <source type="image/avif" srcset="/img/card-400.avif 400w, /img/card-800.avif 800w">
  <source type="image/webp" srcset="/img/card-400.webp 400w, /img/card-800.webp 800w">
  <img
    src="/img/card-800.jpg"
    srcset="/img/card-400.jpg 400w, /img/card-800.jpg 800w"
    sizes="(max-width: 600px) 100vw, 33vw"
    width="800" height="533"
    loading="lazy" decoding="async"
    alt="Laptop showing a sales dashboard">
</picture>
```
Making the variants with ImageMagick:
```bash
for w in 400 800; do
  magick card.jpg -resize ${w}x card-${w}.jpg
done
```
Check the result in DevTools → Network: on a narrow phone view, only `card-400.*` should
download, and only after you scroll near it.

## Takeaway
Give the browser choices (`srcset`), tell it the display size (`sizes`), reserve space
(`width`/`height`), lazy-load what is below the fold and prioritise the hero image.
