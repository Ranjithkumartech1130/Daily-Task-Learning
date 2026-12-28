# Nginx as a Reverse Proxy

**Date:** 2026-12-28 · **Category:** DevOps

## What it is
A **reverse proxy** sits in front of your application servers and receives every
request from the internet first. It then forwards ("proxies") the request to one of
the backend apps and passes the response back. **Nginx** is one of the most common
tools for this job, alongside load balancers like HAProxy, Traefik or cloud ALBs.

## Why it matters
- Your Python/Node app listens on `127.0.0.1:8000`; Nginx exposes ports 80/443 and
  handles TLS, so the app doesn't have to.
- It can serve static files directly, much faster than the app framework.
- It spreads traffic across several app instances and can limit request size and timeouts.
- Most "deploy to a VPS" guides (Gunicorn/Uvicorn + Nginx, Node + Nginx) use this pattern.

## Key points
- `upstream` defines a named group of backend servers; the default balancing is round-robin.
- `proxy_pass` inside a `location` sends matching requests to the upstream.
- The app only sees Nginx's IP unless you forward the original details:
  `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`. Configure your
  framework to trust these headers **only** from the proxy.
- **Trailing slash matters**: with `location /api/` and `proxy_pass http://app/;`
  the `/api/` prefix is stripped (`/api/users` → `/users`). Without the slash on
  `proxy_pass`, the full path is passed through unchanged.
- `client_max_body_size` defaults to 1 MB; larger uploads get `413 Request Entity Too Large`.
- A `502 Bad Gateway` usually means Nginx couldn't reach the app (not running, wrong
  port); `504 Gateway Timeout` means the app was too slow for `proxy_read_timeout`.
- Always run `sudo nginx -t` before `sudo systemctl reload nginx`. Reload applies the
  new config without dropping existing connections.

## Example: two app instances behind one site
`/etc/nginx/conf.d/app.conf`:
```nginx
upstream app_backend {
    server 127.0.0.1:8000;
    server 127.0.0.1:8001;   # second instance; requests are shared round-robin
    keepalive 16;
}

server {
    listen 80;
    server_name example.com;

    client_max_body_size 10m;            # default is 1m: bigger uploads get 413

    location /static/ {
        alias /srv/app/static/;          # served by Nginx, never reaches the app
        expires 7d;
    }

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";  # needed for upstream keepalive
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
    }
}
```
Apply and check:
```bash
sudo nginx -t && sudo systemctl reload nginx
curl -i http://example.com/            # repeat: responses alternate between :8000 and :8001
sudo tail -f /var/log/nginx/error.log  # first place to look for 502/504
```
For HTTPS, add a `listen 443 ssl;` server block with your certificate (for example
from Let's Encrypt via Certbot) and redirect port 80 to it.

## Takeaway
Put Nginx in front, keep the app on localhost, forward the client headers, and test
the config before every reload. Most proxy problems are a wrong port (502), a slow
app (504) or a trailing slash in `proxy_pass`.
