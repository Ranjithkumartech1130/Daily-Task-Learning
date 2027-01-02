# HTTP Caching: Cache-Control, ETag and 304 Not Modified

**Date:** 2026-12-16 · **Category:** Web Development

## What it is
HTTP caching lets browsers and CDNs keep a copy of a response and reuse it
instead of downloading it again. The server controls this with response headers:

- **`Cache-Control`**: how long and where a response may be stored.
- **`ETag`**: a fingerprint (version ID) of the response body.
- **`Last-Modified`**: when the resource last changed (older, date-based option).

## Why it matters
Good caching makes pages load faster, cuts bandwidth and server load, and
improves Core Web Vitals. Bad caching either serves stale files after a deploy
or makes every visit download everything again.

## Key directives
| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N seconds; reuse without asking the server |
| `s-maxage=N` | Like `max-age`, but only for shared caches (CDNs) |
| `no-cache` | May store, but **must revalidate** with the server before each use |
| `no-store` | Do not store at all (use for sensitive data) |
| `private` | Only the user's browser may store it, not a CDN |
| `public` | Shared caches may store it |
| `immutable` | Content will never change at this URL; skip revalidation |

`no-cache` does **not** mean "don't cache". That is `no-store`.

## How revalidation works
1. First request → `200 OK` with `ETag: "abc123"`.
2. When the cached copy needs checking, the browser sends
   `If-None-Match: "abc123"`.
3. If nothing changed, the server replies `304 Not Modified` with **no body**,
   and the browser uses its stored copy. Otherwise it sends a new `200`.

## Common recipes
- **Fingerprinted static files** (`app.3f9a1c.js`):
  `Cache-Control: public, max-age=31536000, immutable`; a new build gets a new filename.
- **HTML pages**: `Cache-Control: no-cache` plus an `ETag`, so users get new
  deploys right away but unchanged pages cost only a tiny 304.
- **Logged-in API data**: `Cache-Control: private, no-cache` or `no-store`.

## Example: ETag + 304 with Python's standard library
```python
import hashlib
from http.server import BaseHTTPRequestHandler, HTTPServer

BODY = b'{"products": ["pen", "notebook"]}'
ETAG = '"' + hashlib.sha256(BODY).hexdigest()[:16] + '"'

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.headers.get("If-None-Match") == ETAG:
            self.send_response(304)               # Not Modified: no body
            self.send_header("ETag", ETAG)
            self.send_header("Cache-Control", "no-cache")
            self.end_headers()
            return
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("ETag", ETAG)
        self.send_header("Cache-Control", "no-cache")   # store, but revalidate
        self.send_header("Content-Length", str(len(BODY)))
        self.end_headers()
        self.wfile.write(BODY)

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```
Try it:
```bash
curl -i http://127.0.0.1:8000/                                 # 200 + ETag header
curl -i -H 'If-None-Match: "<etag-from-above>"' http://127.0.0.1:8000/   # 304
```

## Common mistakes
- **Long `max-age` on un-fingerprinted files.** Serving `/app.js` with
  `max-age=31536000` means users keep the old file after a deploy, and you can't
  recall it. Only cache for a long time when the URL changes with the content.
- **Long cache on HTML.** If `index.html` is cached for a day, it keeps pointing at
  old asset filenames, so the fingerprinting trick never kicks in.
- **Using `no-cache` for secrets.** `no-cache` still lets the response be stored on
  disk. Bank statements, tokens and other private data need `no-store`.
- **Letting a CDN cache personalised responses.** A logged-in page without
  `private` (or with `public`) can be served to the next visitor. Mark user-specific
  responses `private`, and make the CDN vary on anything that changes the body.
- **ETags that change on every request.** An ETag built from a timestamp or a
  random value means `If-None-Match` never matches, so you pay for revalidation
  and still send the full body every time. Derive it from the content or version.

## Takeaway
Cache fingerprinted assets for a year with `immutable`, make HTML `no-cache` with
an `ETag`, use `no-store` for sensitive data, and remember that `no-cache` means
"revalidate", not "never store".
