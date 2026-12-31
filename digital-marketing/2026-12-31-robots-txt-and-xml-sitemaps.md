# robots.txt and XML Sitemaps: Guiding Search Engine Crawlers

**Date:** 2026-12-31 · **Category:** Digital Marketing

## What it is
- **robots.txt** is a plain-text file at the root of a site
  (`https://example.com/robots.txt`) that tells crawlers which paths they may
  **crawl**.
- An **XML sitemap** is a list of the URLs you **want** search engines to find,
  optionally with the date each one last changed.

One says "don't go here", the other says "please look at these".

## Why it matters
- Crawlers spend limited time on each site. Blocking endless filter, search and
  cart URLs points that time at the pages that matter.
- New or deep pages (with few internal links) get discovered faster via a sitemap.
- A single wrong line (`Disallow: /`) can drop a whole site out of search, so
  marketers need to read these files confidently.

## Key points
- **robots.txt controls crawling, not indexing.** A blocked URL can still appear in
  results if other sites link to it. To keep a page out of the index, allow crawling
  and add `<meta name="robots" content="noindex">` (or an `X-Robots-Tag` header);
  Google has to crawl the page to see `noindex`.
- robots.txt is public and only a request. Never use it to hide private pages; use
  authentication.
- Google applies the **most specific (longest) matching rule**, so
  `Allow: /search/help` beats `Disallow: /search` for that path.
- Don't block CSS and JS files the page needs to render.
- **Sitemap rules (Google Search Central)**: up to **50,000 URLs or 50 MB
  uncompressed** per file; split bigger sites with a sitemap index file. Use full
  absolute URLs and only canonical, indexable pages (status 200, no `noindex`).
- Google **ignores `<priority>` and `<changefreq>`** and uses `<lastmod>` only when
  it is consistently accurate, so set it to the real date of the last meaningful change.
- Point to sitemaps from robots.txt with `Sitemap:` lines and submit them in
  Google Search Console to see indexing errors.

## Example: an online shop
`robots.txt`:
```
User-agent: *
Disallow: /cart/
Disallow: /search
Allow: /search/help

Sitemap: https://shop.example.com/sitemap_index.xml
```
`sitemap-products.xml` (one of the files listed in the index):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://shop.example.com/products/blue-mug</loc>
    <lastmod>2026-12-20</lastmod>
  </url>
  <url>
    <loc>https://shop.example.com/products/steel-bottle</loc>
    <lastmod>2026-12-28</lastmod>
  </url>
</urlset>
```
Test the rules before deploying, with Python's standard library:
```python
from urllib.robotparser import RobotFileParser

robots_txt = """
User-agent: *
Disallow: /cart/
Disallow: /search
Allow: /search/help

Sitemap: https://shop.example.com/sitemap_index.xml
"""
rp = RobotFileParser()
rp.parse(robots_txt.splitlines())
for path in ["/products/blue-mug", "/cart/checkout", "/search?q=mug", "/search/help"]:
    ok = rp.can_fetch("Googlebot", "https://shop.example.com" + path)
    print(f"{path:22} {'crawl' if ok else 'blocked'}")
print("sitemaps:", rp.site_maps())
```
Output (Python 3.13):
```
/products/blue-mug     crawl
/cart/checkout         blocked
/search?q=mug          blocked
/search/help           crawl
sitemaps: ['https://shop.example.com/sitemap_index.xml']
```
Older Python versions apply rules in file order rather than longest match, so for
overlapping Allow/Disallow rules confirm with the robots.txt report in Search Console.

## Takeaway
robots.txt decides where crawlers may go; `noindex` decides what stays out of
results; the sitemap lists what you want found. Keep sitemaps to canonical,
indexable URLs with honest `lastmod` dates, and test robots rules before shipping.
