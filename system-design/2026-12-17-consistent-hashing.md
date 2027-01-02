# Consistent Hashing

**Date:** 2026-12-17 · **Category:** System Design

## What it is
Consistent hashing is a way to spread keys (users, cache entries, files) across a
set of servers so that adding or removing a server moves only a small share of the
keys, roughly `1/N` of them, instead of almost all of them.

## Why it matters
The naive approach is `server = hash(key) % N`. It works until N changes: going from
3 to 4 servers changes the result for about three quarters of the keys. For a cache
cluster, that means a sudden flood of cache misses hitting the database. Consistent
hashing is used in distributed caches, sharded databases, load balancers and CDNs
to make scaling and failures much less painful.

## How it works
- Imagine a ring of hash values (e.g. 0 to 2^32 − 1).
- Each server is hashed onto the ring. Each key is also hashed onto the ring.
- A key belongs to the **first server found clockwise** from its position
  (wrapping around at the end).
- Add a server: it only takes keys from its clockwise neighbour.
  Remove one: only its keys move, to the next server.
- **Virtual nodes:** with only a few points, the ring is uneven and one server can
  own a huge arc. Placing each server at many points (`node#0`, `node#1`, …)
  evens out the load, and lets a bigger machine get more virtual nodes.
- Lookups are a binary search over the sorted ring positions: `O(log V)`.

## Example: ring vs. modulo, in Python
```python
import bisect
import hashlib


def h(key: str) -> int:
    """Stable hash -> position on a ring of size 2**32."""
    return int(hashlib.md5(key.encode()).hexdigest()[:8], 16)


class HashRing:
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes = vnodes
        self.ring = []        # sorted list of (position, node)
        for node in nodes:
            self.add(node)

    def add(self, node):
        for i in range(self.vnodes):
            bisect.insort(self.ring, (h(f"{node}#{i}"), node))

    def remove(self, node):
        self.ring = [(p, n) for p, n in self.ring if n != node]

    def get(self, key):
        pos = h(key)
        i = bisect.bisect(self.ring, (pos, ""))   # first point clockwise
        return self.ring[i % len(self.ring)][1]   # wrap around the ring


keys = [f"user:{i}" for i in range(10_000)]

ring = HashRing(["cache-a", "cache-b", "cache-c"])
before = {k: ring.get(k) for k in keys}
ring.add("cache-d")
after = {k: ring.get(k) for k in keys}
moved = sum(before[k] != after[k] for k in keys)
print(f"consistent hashing: {moved / len(keys):.0%} of keys moved")

naive_before = {k: h(k) % 3 for k in keys}
naive_after = {k: h(k) % 4 for k in keys}
moved = sum(naive_before[k] != naive_after[k] for k in keys)
print(f"hash % N:           {moved / len(keys):.0%} of keys moved")
```
Output on my run: `consistent hashing: 27% of keys moved` vs. `hash % N: 74% of keys moved`.
The ideal for going from 3 to 4 servers is 25%, and the ring gets close to it.

(MD5 is fine here because we only need an even spread, not security.)

## Common mistakes
- **Using a per-process hash.** Python's built-in `hash()` on strings is
  randomised per process (`PYTHONHASHSEED`), so two app servers would build
  different rings and send the same key to different caches. Use a stable hash
  such as MD5, SHA-1 or MurmurHash.
- **Too few virtual nodes.** With one point per server the arcs are very uneven,
  and one node can own a large share of the keys. Use many virtual nodes per server
  and check the actual key distribution.
- **Clients with different server lists.** If one client has `cache-d` in its ring
  and another doesn't, they disagree about key owners. Distribute the membership
  list from one source (config service, service discovery) and update it together.
- **Forgetting that moved keys start cold.** Consistent hashing reduces how many
  keys move, but the moved keys still miss on their new server. Add capacity before
  peak traffic, not during it.
- **Ignoring hot keys.** The ring balances *key counts*, not *traffic*. A single
  very popular key still lands on one server; handle it with replication or a
  local cache in front.

## Takeaway
If the number of servers can change, don't use `hash % N`. Put servers and keys on a
hash ring, give each server many virtual nodes, and only about `1/N` of keys move
when the cluster grows or shrinks.
