# DNS Records and TTL: A, AAAA, CNAME, MX, TXT and Alias

**Date:** 2026-12-25 · **Category:** Cloud

## What it is
DNS (Domain Name System) turns names like `api.example.com` into the information clients
need: IP addresses, mail servers, verification strings. Each piece of information is a
**record** stored in a **hosted zone** (Route 53, Cloud DNS, Azure DNS, Cloudflare). Every
record has a **TTL** (time to live): how many seconds resolvers may cache the answer.

## Why it matters
- Almost every deployment ends with "point the domain at it". Picking the wrong record
  type, or a long TTL right before a migration, is a classic cause of outages.
- Email deliverability, domain verification for SaaS tools and TLS certificate issuance
  all depend on DNS records.

## Key points
| Record | Maps a name to | Typical use |
|---|---|---|
| `A` | IPv4 address | `app.example.com → 203.0.113.10` |
| `AAAA` | IPv6 address | same, for IPv6 clients |
| `CNAME` | another name | `www → myapp.herokudns.com`, `shop → shops.myshopify.com` |
| `MX` | mail server + priority | `10 mx1.mailprovider.com` |
| `TXT` | free text | SPF, DKIM, DMARC, domain ownership checks |
| `NS` | the zone's name servers | delegation from the registrar |

- **CNAME rules:** a name that has a CNAME can't have any other record, so you can't put a
  CNAME on the zone apex (`example.com`), which must also hold NS and SOA records.
- **Alias / ANAME / CNAME flattening:** provider features that solve the apex problem.
  Route 53 *alias* records point `example.com` at a load balancer, CloudFront distribution
  or S3 website; the provider resolves the target and answers with its IPs.
- **TTL trade-off:** long TTLs (hours) mean fewer lookups and faster responses; short TTLs
  (60–300 s) let changes take effect quickly. Before a migration, lower the TTL a day
  ahead (wait at least the *old* TTL), switch the record, then raise it again.
- "DNS propagation" is mostly caches expiring at different times, not records travelling.
- Resolution path: browser/OS cache → recursive resolver (ISP, 8.8.8.8, 1.1.1.1) → root
  servers → TLD servers (`.com`) → your authoritative name servers.

## Example
Inspecting records with `dig`:
```bash
dig example.com A +short              # just the IPv4 addresses
dig www.github.com CNAME +short       # follow a CNAME
dig gmail.com MX +short               # mail servers and their priorities
dig example.com TXT +short            # SPF / verification strings
dig example.com A +noall +answer      # answer section incl. remaining TTL in seconds
dig @1.1.1.1 example.com A +short     # ask a specific resolver
dig +trace example.com                # walk root -> TLD -> authoritative
```
A typical small-app zone:
```
example.com.        300  IN  A      203.0.113.10        ; or an alias to the load balancer
www.example.com.    300  IN  CNAME  example.com.
api.example.com.    60   IN  CNAME  my-alb-123.ap-south-1.elb.amazonaws.com.
example.com.        3600 IN  MX     10 mx1.mailprovider.com.
example.com.        3600 IN  TXT    "v=spf1 include:_spf.mailprovider.com ~all"
```
Running `dig` twice in a row against the same resolver shows the TTL counting down,
which is the cache at work.

## Takeaway
Use A/AAAA for IPs, CNAME for names (never at the apex; use your provider's alias
instead), TXT for verification and email auth, and lower TTLs before any planned change.
