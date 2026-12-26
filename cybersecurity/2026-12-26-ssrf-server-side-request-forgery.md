# SSRF: Server-Side Request Forgery

**Date:** 2026-12-26 · **Category:** Cybersecurity

## What it is
**SSRF** happens when an application fetches a URL that the user controls (a webhook
target, "import from URL", an image preview, a PDF generator) and an attacker points that
URL at something only the **server** can reach: `localhost`, internal services on a
private network, or the cloud **instance metadata service** at `169.254.169.254`.

The server becomes the attacker's proxy into the internal network.

## Why it matters
- Internal admin panels, databases with HTTP interfaces and metadata endpoints are often
  unauthenticated because "only internal traffic can reach them".
- On cloud VMs, the metadata service can hand out **temporary credentials** for the
  instance's role. Stealing them turns an SSRF bug into access to cloud resources.
- Server-Side Request Forgery has its own category in the OWASP Top 10 (2021 edition).

## How it works
1. The app has a feature like `POST /preview {"url": "https://example.com/pic.png"}`.
2. The attacker sends `{"url": "http://169.254.169.254/latest/meta-data/"}` or
   `http://localhost:8080/admin`.
3. The server makes the request from inside the network and returns (or leaks through
   errors and timing) the response.

Simple blocklists on the URL string fail, because the same address can be written many
ways: `127.1`, `0x7f000001`, `[::1]`, or a public-looking domain whose DNS record points
to `10.0.0.5`.

## Defences
- **Allow-list** destinations when you can (only your partner's API domain, only your CDN).
- Allow only `http`/`https` schemes and expected ports.
- **Resolve the hostname yourself, check every resulting IP**, and reject loopback,
  private, link-local and reserved ranges. Then connect to the IP you checked, so a second
  DNS lookup can't return a different address (DNS rebinding).
- **Disable automatic redirects**, or re-check each redirect target; otherwise
  `https://evil.example/redirect` → `http://127.0.0.1/` slips through.
- On AWS, require **IMDSv2** (session-token metadata requests), which blocks most simple
  SSRF reads of credentials. Give instance roles the least privilege they need.
- Run URL-fetching features in an isolated network segment with egress firewall rules.

## Example: validating a URL before fetching it
```python
import ipaddress, socket
from urllib.parse import urlparse

ALLOWED_SCHEMES, ALLOWED_PORTS = {"http", "https"}, {80, 443}

def check_url(url: str) -> str:
    """Return the IP to connect to, or raise ValueError if the URL is unsafe."""
    parts = urlparse(url)
    if parts.scheme not in ALLOWED_SCHEMES or not parts.hostname:
        raise ValueError("only http(s) URLs with a host are allowed")
    port = parts.port or (443 if parts.scheme == "https" else 80)
    if port not in ALLOWED_PORTS:
        raise ValueError(f"port {port} not allowed")
    infos = socket.getaddrinfo(parts.hostname, port, proto=socket.IPPROTO_TCP)
    ips = {ipaddress.ip_address(info[4][0]) for info in infos}
    for ip in ips:
        if not ip.is_global:   # loopback, private, link-local (169.254.x.x), reserved...
            raise ValueError(f"{parts.hostname} resolves to non-public address {ip}")
    return str(next(iter(ips)))

for url in ["http://169.254.169.254/latest/meta-data/", "http://127.1/",
            "http://[::1]/", "file:///etc/passwd", "https://8.8.8.8:8443/", "https://1.1.1.1/"]:
    try:
        print("ALLOW", url, "->", check_url(url))
    except (ValueError, socket.gaierror) as e:
        print("BLOCK", url, "|", e)
# Only https://1.1.1.1/ is allowed; 127.1 is correctly recognised as 127.0.0.1
```

## Takeaway
Any feature that fetches a user-supplied URL is an SSRF risk. Allow-list where possible;
otherwise resolve, check every IP, pin the connection to it, block redirects and lock
down the metadata service.
