# Regions and Availability Zones: Designing for High Availability

**Date:** 2026-12-29 · **Category:** Cloud

## What it is
Cloud providers split their infrastructure into two levels:
- **Region**: a geographic area (for example, Mumbai or Frankfurt) with its own set of
  services and data centres.
- **Availability Zone (AZ)**: one or more data centres inside a region with separate
  power, cooling and networking, connected to the other AZs by fast, low-latency links.

A failure in one AZ (power cut, flood, network fault) should not take down the others.
AWS, Azure and Google Cloud all use this model, though Google Cloud calls them "zones".

## Why it matters
- Putting everything in one AZ means one data-centre problem is a full outage.
- Spreading across AZs is the cheapest big jump in availability you can make.
- Choosing the region affects latency for users, which services are available, price,
  and data-residency rules (some data must stay in a country).

## Key points
- **Multi-AZ** protects against data-centre failures and is the normal default for
  production. **Multi-region** protects against a whole region failing, but costs much
  more in complexity (data replication, failover, DNS).
- Stateless app servers are easy to spread: run them in an auto scaling group or
  deployment across 2+ AZs behind a load balancer.
- Databases need a managed multi-AZ option or replicas in another AZ, otherwise the
  database is still the single point of failure.
- Run **enough capacity to survive losing one AZ**. With 3 AZs, each needs to handle
  about half of peak load, not a third.
- Traffic between AZs is often billed and adds a little latency, so chatty services
  benefit from staying zone-aware.
- Some resources are zonal (a VM disk lives in one AZ) and some are regional (object
  storage buckets). Know which is which before planning a failover.

## Example
A worked availability estimate. Components that must all work are in **series**
(multiply). Redundant copies are in **parallel** (the system is down only if all copies
are down).
```python
def series(*parts):
    """All parts must be up: multiply availabilities."""
    total = 1.0
    for a in parts:
        total *= a
    return total

def parallel(a, copies):
    """At least one copy up: 1 - P(all down). Assumes independent failures."""
    return 1 - (1 - a) ** copies

MIN_PER_YEAR = 365 * 24 * 60
def downtime(a):
    return (1 - a) * MIN_PER_YEAR

one_az = series(0.999, 0.999)                 # app server + database in one AZ
two_az = series(parallel(0.999, 2), parallel(0.999, 2))
for label, a in [("single AZ", one_az), ("two AZs", two_az)]:
    print(f"{label:10} {a:.6%}  ~{downtime(a):,.0f} min/year down")
```
Output:
```
single AZ  99.800100%  ~1,051 min/year down
two AZs    99.999800%  ~1 min/year down
```
This is an idealised upper bound: real AZ failures are not fully independent, and the
load balancer, failover time and your own deploys add downtime. The direction is what
matters: two zones turn about 17 hours of downtime a year into minutes.

## Takeaway
Treat a single AZ as something that will fail. Spread every tier, including the
database, across at least two AZs with spare capacity, and go multi-region only when
the business really needs to survive a regional outage.
