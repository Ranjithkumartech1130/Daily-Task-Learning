# CORS (Cross-Origin Resource Sharing) Explained

**Date:** 2026-12-14 · **Category:** Web Development

## What it is
Browsers follow the **same-origin policy**: JavaScript on one origin (scheme + host +
port, e.g. `https://app.example.com`) cannot read responses from another origin.
**CORS** is how a server opts in, using response headers that tell the browser
"this other origin is allowed to read me".

## Why it matters
The classic error "blocked by CORS policy" shows up as soon as a frontend on
`localhost:5173` calls an API on `localhost:8000`. Fixing it properly (not with a
blanket `*` everywhere) is a basic web skill, and getting it wrong can leak
private data to other sites.

## How it works
1. **Simple requests** (GET/HEAD/POST with basic headers): the browser sends the
   request with an `Origin` header. If the response has a matching
   `Access-Control-Allow-Origin`, JS can read it; otherwise the browser hides it.
2. **Preflighted requests** (PUT/DELETE, JSON `Content-Type`, custom headers like
   `Authorization`): the browser first sends an `OPTIONS` request asking permission.
   The server answers with:
   - `Access-Control-Allow-Origin` – which origin may call
   - `Access-Control-Allow-Methods` – which methods
   - `Access-Control-Allow-Headers` – which request headers
   - `Access-Control-Max-Age` – how long the browser may cache this answer
3. For cookies, the server must also send `Access-Control-Allow-Credentials: true`
   and a **specific** origin; `*` is not allowed with credentials.

## Key points
- CORS is enforced by the **browser**. curl, Postman and server-to-server calls ignore it.
- CORS is not authentication. It does not stop anyone from calling your API directly.
- Keep an allowlist of origins and echo back only matching ones; add `Vary: Origin`
  so caches don't serve one origin's response to another.

## Example: a small Python API with an origin allowlist
```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

ALLOWED = {"http://localhost:5173", "https://app.example.com"}

class Handler(BaseHTTPRequestHandler):
    def cors(self):
        origin = self.headers.get("Origin")
        if origin in ALLOWED:
            self.send_header("Access-Control-Allow-Origin", origin)
            self.send_header("Vary", "Origin")

    def do_OPTIONS(self):                      # preflight
        self.send_response(204)
        self.cors()
        self.send_header("Access-Control-Allow-Methods", "GET, POST, PUT")
        self.send_header("Access-Control-Allow-Headers", "Content-Type, Authorization")
        self.send_header("Access-Control-Max-Age", "600")
        self.end_headers()

    def do_GET(self):
        body = json.dumps({"status": "ok"}).encode()
        self.send_response(200)
        self.cors()
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```
Test the preflight from the terminal:
```bash
curl -i -X OPTIONS http://127.0.0.1:8000/ \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: PUT"
# HTTP/1.0 204 No Content
# Access-Control-Allow-Origin: http://localhost:5173
# Vary: Origin
# Access-Control-Allow-Methods: GET, POST, PUT ...
# A request with Origin: http://evil.com gets no Allow-Origin header,
# so the browser refuses to hand the response to that page's JS.
```

## Takeaway
CORS is the server telling the browser which other origins may read its responses.
Allowlist specific origins, handle the `OPTIONS` preflight, and remember it is a
browser safety rule, not API security.

## Common mistakes
- **Fixing CORS in the frontend.** Adding `Access-Control-Allow-Origin` to the
  *request* (or to `fetch` options) does nothing. The header must come from the
  server's *response*. For local dev, a dev-server proxy (e.g. Vite's `server.proxy`)
  avoids the cross-origin call entirely.
- **Reflecting any `Origin` with credentials.** Echoing back whatever `Origin` the
  request sends, plus `Access-Control-Allow-Credentials: true`, lets every website
  read your logged-in users' data. Compare against an allowlist.
- **Forgetting the preflight route.** Auth middleware or a router that only handles
  `GET`/`POST` returns 401/404/405 to the `OPTIONS` request, and the browser blocks
  the real call. Let `OPTIONS` through without auth and answer it with 204.
- **No CORS headers on error responses.** If a 500 or 401 response lacks
  `Access-Control-Allow-Origin`, the browser hides the real error and shows a CORS
  message instead, which sends you debugging the wrong thing.
- **Treating "null" as safe.** Sandboxed iframes and `file://` pages send
  `Origin: null`; never put `null` on the allowlist.
