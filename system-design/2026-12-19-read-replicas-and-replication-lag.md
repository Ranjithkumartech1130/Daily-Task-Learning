# Database Read Replicas and Replication Lag

**Date:** 2026-12-19 · **Category:** System Design

## What it is
A **read replica** is a copy of your main (primary) database that receives every
change from the primary and serves read-only queries. Writes go to the primary;
reads can be spread across one or more replicas. **Replication lag** is the delay
between a write being committed on the primary and that write being visible on a
replica.

## Why it matters
Most apps read far more than they write (think product pages vs. orders). One
database server eventually runs out of CPU or connections serving all those reads.
Replicas let you scale reads horizontally and also give you a warm standby that can
be promoted if the primary fails. The cost is that replicas can return slightly
stale data, and your design has to deal with that.

## How it works
- The primary records every change in a log (PostgreSQL's write-ahead log, MySQL's
  binary log) and streams it to replicas, which replay it.
- **Asynchronous** replication: the primary doesn't wait for replicas. Fast writes,
  but replicas lag and a crash can lose the last few un-shipped changes.
- **Synchronous** replication: the primary waits until at least one replica confirms.
  Safer, but every write is slower and a slow replica can stall writes.
- Lag is normally milliseconds, but can grow to seconds or minutes under heavy
  writes, long-running queries on the replica, or network trouble.

## Key points: living with lag
- **Read-your-own-writes**: after a user updates their profile, read *their* data from
  the primary for a short window (e.g. a few seconds), or until the replica has
  caught up to the write's log position.
- **Monotonic reads**: pin a user's session to one replica so they never see data
  "go back in time" by bouncing between replicas with different lag.
- **Never read from a replica to decide a write** (checking stock, balances,
  uniqueness). Do those reads on the primary, inside the transaction.
- **Monitor lag** and take a replica out of rotation when it falls too far behind.
- Replicas are not backups: a bad `DELETE` replicates instantly.

## Example: routing reads and writes
```python
import time
import zlib

class Router:
    """Send writes to the primary, reads to replicas, except right after a user wrote."""
    def __init__(self, primary, replicas, sticky_seconds=5):
        self.primary, self.replicas = primary, replicas
        self.sticky_seconds = sticky_seconds
        self.last_write = {}                     # user_id -> time of last write

    def for_write(self, user_id):
        self.last_write[user_id] = time.monotonic()
        return self.primary

    def for_read(self, user_id):
        wrote_at = self.last_write.get(user_id)
        if wrote_at and time.monotonic() - wrote_at < self.sticky_seconds:
            return self.primary                  # read-your-own-writes
        return self.replicas[zlib.crc32(user_id.encode()) % len(self.replicas)]  # same replica per user

r = Router("primary", ["replica-1", "replica-2"])
print(r.for_read("u42"))    # a replica
r.for_write("u42")
print(r.for_read("u42"))    # primary, because u42 just wrote
```
Checking lag on a PostgreSQL replica:
```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;
```
(If the primary is idle, this number keeps growing even when the replica is fully
caught up, because no new transactions arrive to replay. Read it alongside write activity.)

## Takeaway
Read replicas are the first, simplest way to scale a read-heavy database. Send
writes and "must be correct" reads to the primary, everything else to replicas,
handle read-your-own-writes explicitly, and watch replication lag like any other
health metric.
