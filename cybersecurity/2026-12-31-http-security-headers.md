# HTTP Security Headers: HSTS, nosniff, Referrer-Policy and Friends

**Date:** 2026-12-31 · **Category:** Cybersecurity

## What it is
Security headers are HTTP response headers that tell the browser to switch on
extra protections for your site. They cost one config line each and close whole
classes of attacks. (CSP itself is covered in the XSS note; here it appears only
for `frame-ancestors`.)

## Why it matters
Scanners and security reviews check these first. Missing HSTS allows SSL-stripping
on public Wi-Fi, missing `nosniff` can turn an uploaded file into a script, and a
site that can be framed is open to clickjacking.

## Key points
| Header | Recommended value | Protects against |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Downgrade to HTTP, SSL stripping |
| `X-Content-Type-Options` | `nosniff` | Browser guessing a file is HTML/JS |
| `Content-Security-Policy` | `frame-ancestors 'self'` (plus your CSP) | Clickjacking (modern replacement for `X-Frame-Options`) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` or `no-referrer` | Leaking full URLs (tokens, IDs) to other sites |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Embedded scripts using powerful APIs |

- **HSTS** only works when sent over HTTPS. Start with a short `max-age`, confirm
  every subdomain works on HTTPS, then raise it.
- **HSTS preload** (built into browsers) requires, per hstspreload.org: a valid
  certificate, HTTP → HTTPS redirect, all subdomains on HTTPS, and a header with
  `max-age` of at least 31536000, `includeSubDomains` and `preload`. Removal from the
  list can take months to reach users, so only submit when you are sure.
- `X-XSS-Protection` is obsolete; modern browsers removed the filter. Don't rely on it.
- Hide version banners (`Server`, `X-Powered-By`) to give attackers less to go on.

## Example: Nginx config and a quick audit script
```nginx
server {
    listen 443 ssl;
    server_name app.example.com;
    # "always" adds headers to error responses (4xx/5xx) too
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
    add_header Content-Security-Policy "frame-ancestors 'self'" always;
    server_tokens off;    # hide the Nginx version
}
```
Check a live site with `curl -sI https://app.example.com`, or audit headers in Python:
```python
RECOMMENDED = {
    "strict-transport-security": lambda v: "max-age=" in v,
    "x-content-type-options": lambda v: v.strip().lower() == "nosniff",
    "referrer-policy": lambda v: v != "unsafe-url",
    "content-security-policy": lambda v: "frame-ancestors" in v,
    "permissions-policy": lambda v: True,
}

def audit(headers: dict) -> None:
    h = {k.lower(): v for k, v in headers.items()}
    for name, check in RECOMMENDED.items():
        if name not in h:
            print(f"MISSING  {name}")
        elif not check(h[name]):
            print(f"WEAK     {name}: {h[name]}")
        else:
            print(f"OK       {name}")
    for leaky in ("server", "x-powered-by"):
        if leaky in h:
            print(f"INFO     {leaky} reveals '{h[leaky]}'")

audit({   # e.g. dict(requests.get(url).headers)
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "X-Content-Type-Options": "nosniff",
    "Referrer-Policy": "unsafe-url",
    "X-Powered-By": "Express",
})
```
Output:
```
OK       strict-transport-security
OK       x-content-type-options
WEAK     referrer-policy: unsafe-url
MISSING  content-security-policy
MISSING  permissions-policy
INFO     x-powered-by reveals 'Express'
```
Nginx gotcha: `add_header` in a `location` block **replaces** all headers set at
the `server` level, so repeat them (or use an `include` file) in every location
that adds its own.

## Takeaway
Five headers (HSTS, nosniff, frame-ancestors, Referrer-Policy, Permissions-Policy)
give a solid browser-side baseline. Add them with `always`, roll HSTS out
gradually, and check them in CI or with a quick script.
