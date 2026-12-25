# Database Sharding and Choosing a Shard Key

**Date:** 2026-12-25 · **Category:** System Design

## What it is
**Sharding** splits one large dataset across several independent databases (shards), each
holding a subset of the rows. A **shard key** (e.g. `user_id`) decides which shard a row
lives on. Unlike read replicas, which copy *all* data to scale reads, sharding divides the
data to scale **writes and storage**.

## Why it matters
- A single primary database eventually hits limits: disk size, write throughput, or how
  big a machine you can buy. Sharding is the usual next step after indexing, caching and
  read replicas.
- The shard key is very hard to change later; a bad choice creates hot shards and
  expensive cross-shard queries for years.

## Key points
- **Strategies:**
  - **Range sharding:** `user_id 1–1M → shard A, 1M–2M → shard B`. Range scans are easy,
    but new, active users all land on the newest shard (a hotspot).
  - **Hash sharding:** `hash(key) % N`. Spreads load evenly, but range queries must hit
    every shard, and changing `N` with plain modulo moves most keys. Consistent hashing
    or a fixed number of virtual buckets mapped to shards fixes that.
  - **Directory/lookup sharding:** a table maps each tenant to a shard. Flexible (move a
    big tenant to its own shard) but the lookup service becomes critical.
- **Good shard key:** high cardinality, evenly distributed, and present in most queries
  so a request touches one shard (`tenant_id` in a SaaS app, `user_id` in a social app).
- **Bad shard key:** low cardinality or skewed values (`country`, `status`, `created_date`),
  which produce hot shards.
- **Costs:** cross-shard joins and transactions become application problems, global
  unique IDs need a scheme (UUIDs, Snowflake-style IDs), and rebalancing needs tooling.
  Managed options (Vitess, Citus, MongoDB sharding, DynamoDB/Cassandra partition keys)
  handle much of the routing for you.

## Example
A quick simulation of hash routing, resharding cost and a skewed key:
```python
import hashlib
from collections import Counter

def shard_for(key: str, num_shards: int) -> int:
    # stable hash (Python's built-in hash() is randomised per process)
    digest = hashlib.md5(key.encode()).hexdigest()
    return int(digest, 16) % num_shards

users = [f"user-{i}" for i in range(10_000)]

# Hash sharding spreads keys evenly
print("4 shards:", sorted(Counter(shard_for(u, 4) for u in users).items()))

# ...but changing the shard count with plain modulo moves most keys
moved = sum(shard_for(u, 4) != shard_for(u, 5) for u in users)
print(f"4 -> 5 shards: {moved / len(users):.0%} of keys move")

# A poor shard key: country. One big country makes a hot shard.
countries = ["IN"] * 7000 + ["US"] * 2000 + ["DE"] * 600 + ["BR"] * 400
print("by country:", sorted(Counter(shard_for(c, 4) for c in countries).items()))
```
Output:
```
4 shards: [(0, 2378), (1, 2539), (2, 2553), (3, 2530)]
4 -> 5 shards: 80% of keys move
by country: [(2, 2000), (3, 8000)]
```
With `country` as the key, two shards sit empty and one holds 80% of the rows: exactly
the hotspot you want to avoid.

## Takeaway
Shard only after simpler options run out. Pick a high-cardinality key that most queries
include, prefer hashing (with consistent hashing or virtual buckets) for even load, and
accept that cross-shard queries and transactions become your responsibility.
