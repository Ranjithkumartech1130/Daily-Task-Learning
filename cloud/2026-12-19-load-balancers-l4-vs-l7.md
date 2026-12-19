# Load Balancers: Layer 4 vs. Layer 7

**Date:** 2026-12-19 · **Category:** Cloud

## What it is
A load balancer sits in front of several servers and spreads incoming traffic across
them. The "layer" refers to how much of the request it looks at:
- **Layer 4 (transport)** balances TCP/UDP connections using only IP addresses and
  ports. It never reads the HTTP request inside.
- **Layer 7 (application)** understands HTTP(S): it can read the path, host name,
  headers and cookies, and route based on them.

## Why it matters
Picking the wrong one costs you either features or performance. Cloud providers
offer both as separate products, e.g. on AWS the Application Load Balancer is L7 and
the Network Load Balancer is L4; on Azure, Application Gateway is L7 and Azure Load
Balancer is L4. Knowing the difference helps you read architecture diagrams and pick
the right service.

## Key points
| | Layer 4 | Layer 7 |
|---|---|---|
| Sees | IP, port, protocol | Full HTTP request (path, host, headers, cookies) |
| Routing | Per connection | Per request: `/api/*` to one group, `/images/*` to another |
| TLS | Usually passed through to servers (can terminate on some services) | Usually terminated at the LB, which then reads the HTTP |
| Extras | Very high throughput, low latency, any TCP/UDP protocol | Host/path routing, redirects, header rewrites, auth, WAF integration |
| Good for | Databases, game servers, MQTT, raw TCP, very high volume | Websites, REST APIs, microservices behind one domain |

Things that apply to both:
- **Health checks**: the LB regularly probes each server (a TCP connect for L4, an
  HTTP `GET /health` expecting `200` for L7) and stops sending traffic to failing ones.
- **Algorithms**: round robin, least connections, or hashing on client IP.
- **Sticky sessions** keep a user on one server. They hurt even load spreading;
  storing sessions in Redis or a database is usually better.
- **Client IP**: an L7 proxy opens its own connection to the server, so your app sees
  the LB's IP. The original IP arrives in the `X-Forwarded-For` header. Only trust it
  when it was set by your own load balancer.

## Example: L7 path routing with nginx
```nginx
upstream api_servers {
    least_conn;                        # send to the server with fewest active connections
    server 10.0.1.10:8000;
    server 10.0.1.11:8000;
}
upstream web_servers {
    server 10.0.2.10:3000;
    server 10.0.2.11:3000;
}
server {
    listen 80;
    server_name shop.example.com;

    location /api/ {                   # L7 decision: based on the URL path
        proxy_pass http://api_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    location / {
        proxy_pass http://web_servers;
    }
}
```
The same balancing at L4 (nginx `stream` module, top level of `nginx.conf`), for
example for a PostgreSQL cluster where HTTP rules make no sense:
```nginx
stream {
    upstream pg_read_replicas {
        server 10.0.3.10:5432;
        server 10.0.3.11:5432;
    }
    server {
        listen 5432;
        proxy_pass pg_read_replicas;   # forwards raw TCP, never inspects the bytes
    }
}
```

## Takeaway
Use **L7** when routing depends on what's in the HTTP request (most web apps and
APIs). Use **L4** for non-HTTP protocols or when you need raw speed and don't care
about request contents. Either way, configure health checks and make sure your app
reads the real client IP correctly.
