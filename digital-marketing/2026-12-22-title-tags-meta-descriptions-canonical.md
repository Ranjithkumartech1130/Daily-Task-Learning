# On-Page SEO Basics: Title Tags, Meta Descriptions and Canonical URLs

**Date:** 2026-12-22 · **Category:** Digital Marketing

## What it is
Three small pieces of HTML in a page's `<head>` shape how it appears in search results:
- **`<title>`**: the main source for the clickable blue headline (Google calls it the
  *title link*).
- **`<meta name="description">`**: a summary that search engines may show as the snippet
  under the title.
- **`<link rel="canonical">`**: tells search engines which URL is the "main" one when the
  same content is reachable at several URLs.

## Why it matters
The title and snippet are your ad copy in organic search: they decide whether people
click. Canonical tags stop duplicate URLs (tracking parameters, sorting options, http vs.
https) from splitting signals across many versions of one page.

## Key points
- **Titles:** unique per page, describe the page's actual content, put the main topic near
  the start, and add the brand at the end. Avoid keyword stuffing and generic titles like
  "Home".
- Google may rewrite a title if it thinks it doesn't describe the page well, so a clear,
  honest title is the best way to keep yours.
- Long titles get cut off in results. Google does not publish a fixed character limit; keep
  the important words first so truncation doesn't hide them.
- **Meta descriptions:** not a ranking factor, but they influence clicks. Write a unique,
  specific summary for important pages. Google often shows text from the page instead when
  it better matches the search.
- **Canonical:** put an absolute URL to the preferred version on every duplicate and on the
  page itself (self-referencing). Search engines treat it as a strong hint, not a command.
- Don't point canonicals at pages with different content, and don't canonicalize page 2 of
  a list to page 1.
- UTM-tagged links (see the UTM note) create duplicate URLs; a self-referencing canonical
  on the clean URL handles them.

## Example
Product page reachable as `/shoes/trail-runner`, `/shoes/trail-runner?utm_source=ig` and
`/shoes/trail-runner?color=blue`:
```html
<head>
  <title>Trail Runner X2 Waterproof Running Shoes | StrideCo</title>
  <meta name="description"
        content="Lightweight waterproof trail shoes with a 6 mm drop and grippy lugs.
                 Free returns within 30 days. Sizes 6-13.">
  <link rel="canonical" href="https://www.strideco.example/shoes/trail-runner">
</head>
```
Quick audit with the command line:
```bash
curl -s https://www.example.com/ | grep -iE '<title>|name="description"|rel="canonical"'
```
Checklist for a page:
1. Is the title unique and does it say what the page is about?
2. Does the description give a concrete reason to click?
3. Does the canonical point to the clean, https, preferred URL?

## Takeaway
Write a unique, descriptive title and meta description for every important page, and add a
self-referencing canonical so all duplicate URLs point to one version.
