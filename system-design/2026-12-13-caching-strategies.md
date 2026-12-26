# Caching Strategies: Cache-Aside, Write-Through and Eviction

**Date:** 2026-12-13 · **Category:** System Design

## What it is
A **cache** is a small, fast store (often in memory, e.g. Redis or Memcached)
that keeps copies of data that is expensive to fetch or compute. A caching
**strategy** decides when data goes into the cache, when it is updated, and what
gets thrown out when the cache is full.

## Why it matters
- Reads from memory take microseconds; a database query or API call can take milliseconds or more.
- Fewer requests reach the database, so it scales further on the same hardware.
- Caching is one of the first answers in almost every system design interview ("the read path is slow, what do you do?").

## Key points
**Read/write patterns**
| Pattern | How it works | Good for | Watch out for |
|---|---|---|---|
| Cache-aside (lazy loading) | App checks cache; on a miss it reads the DB and stores the result | Read-heavy data, simple to add | First request is always slow; stale data until TTL expires |
| Write-through | Every write goes to cache and DB together | Data read right after it is written | Slower writes; cache fills with data nobody reads |
| Write-back (write-behind) | Write to cache now, flush to DB later | Very write-heavy workloads | Data loss if the cache dies before flushing |

**Eviction policies** (what to drop when full)
- **LRU**: least recently used. The usual default.
- **LFU**: least frequently used. Better when some keys stay popular for a long time.
- **TTL**: every entry expires after a set time, which bounds how stale data can get.

**Invalidation**: on update, either delete the cache key (next read reloads it)
or overwrite it. Deleting is simpler and avoids races between two writers.

## Example: cache-aside with LRU + TTL in plain Python
```python
import time
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity=2, ttl=60):
        self.data, self.capacity, self.ttl = OrderedDict(), capacity, ttl

    def get(self, key):
        item = self.data.get(key)
        if item is None or item[1] < time.time():   # missing or expired
            self.data.pop(key, None)
            return None
        self.data.move_to_end(key)                  # mark as recently used
        return item[0]

    def set(self, key, value):
        self.data[key] = (value, time.time() + self.ttl)
        self.data.move_to_end(key)
        if len(self.data) > self.capacity:
            self.data.popitem(last=False)           # evict least recently used

DB = {1: "Asha", 2: "Ravi", 3: "Meena"}
cache, db_hits = LRUCache(capacity=2), 0

def get_user(user_id):
    global db_hits
    user = cache.get(user_id)
    if user is None:                 # cache miss -> go to the database
        db_hits += 1
        user = DB[user_id]
        cache.set(user_id, user)
    return user

for uid in [1, 2, 1, 3, 2, 1]:
    get_user(uid)
print("DB hits:", db_hits)   # 5: only the second request for user 1 is a cache hit
```
Raise `capacity` to 3 and DB hits drop to 3: the hit rate depends heavily on cache size.

## Takeaway
Start with cache-aside plus a TTL, delete the key on writes, and measure the hit
rate. Only move to write-through or write-back when the workload clearly needs it.

## Common mistakes
- **Cache stampede.** A popular key expires and hundreds of requests miss at once, all hitting the database together. Fix with a lock so only one request rebuilds the value, serve slightly stale data while refreshing, or add random jitter to TTLs so keys don't expire together.
- **Updating the cache before the database.** If the DB write then fails, the cache holds data that never existed. Write to the database first, then delete the cache key.
- **Not caching "not found".** Requests for IDs that don't exist always miss and always reach the database, which attackers can exploit. Cache a short-lived "missing" marker.
- **No TTL at all.** If any invalidation path is forgotten, stale data lives forever. A TTL is a safety net even when you also invalidate on writes.
- **Caching per-user data under a shared key.** A key like `profile_page` instead of `profile_page:{user_id}` can show one user's data to another, which is a privacy bug, not just a stale-data bug.
