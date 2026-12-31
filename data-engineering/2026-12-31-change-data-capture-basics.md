# Change Data Capture (CDC): Streaming Database Changes

**Date:** 2026-12-31 · **Category:** Data Engineering

## What it is
**Change Data Capture** reads every insert, update and delete from a source
database and sends them as a stream of **change events** to other systems (a
warehouse, a search index, a cache). Log-based CDC tools such as Debezium read the
database's own transaction log (Postgres WAL, MySQL binlog) instead of querying
the tables.

## Why it matters
- Nightly full copies get slow as tables grow and are always hours out of date.
- A high-water-mark query (`WHERE updated_at > last_run`) misses **hard deletes**
  and any update that forgets to touch `updated_at`.
- Log-based CDC captures every change, including deletes, in commit order, with
  little extra load on the source database.

## How it works / key points
- **Initial snapshot** first (copy the current rows), then switch to streaming
  the log from the position where the snapshot ended.
- Each event usually carries: the operation (`c` create, `u` update, `d` delete,
  `r` snapshot read in Debezium), the row **before** and **after**, and a log
  position (LSN/offset) plus commit timestamp.
- Delivery is normally **at least once**, so the consumer must be **idempotent**:
  replaying an event must not change the result. Track the last applied position.
- Keep events for one primary key **in order** (e.g. Kafka partitioned by key).
- **Schema changes** (new or renamed columns) flow through too; plan how the
  target handles them.
- Postgres needs `wal_level=logical` and a replication slot. An unused slot makes
  the database keep WAL forever, so monitor slot lag and disk.

## Example: applying change events idempotently
```python
# Change events in the shape Debezium uses: op = c (create), u (update),
# d (delete), r (snapshot read); "before"/"after" hold the row images.
events = [
    {"op": "r", "lsn": 100, "before": None, "after": {"id": 1, "email": "a@x.com", "plan": "free"}},
    {"op": "c", "lsn": 101, "before": None, "after": {"id": 2, "email": "b@x.com", "plan": "free"}},
    {"op": "u", "lsn": 102, "before": {"id": 1, "email": "a@x.com", "plan": "free"},
                            "after":  {"id": 1, "email": "a@x.com", "plan": "pro"}},
    {"op": "d", "lsn": 103, "before": {"id": 2, "email": "b@x.com", "plan": "free"}, "after": None},
    {"op": "u", "lsn": 102, "before": {"id": 1, "email": "a@x.com", "plan": "free"},   # duplicate
                            "after":  {"id": 1, "email": "a@x.com", "plan": "pro"}},   # delivery
]

replica = {}          # target table keyed by primary key
last_lsn = {}         # last position applied per key, makes replays harmless

def apply(event):
    row = event["after"] or event["before"]
    key = row["id"]
    if event["lsn"] <= last_lsn.get(key, -1):
        return "skipped (already applied)"
    if event["op"] == "d":
        replica.pop(key, None)
    else:                                   # c, r and u are all upserts
        replica[key] = event["after"]
    last_lsn[key] = event["lsn"]
    return "applied"

for e in events:
    print(e["op"], e["lsn"], apply(e))
print(replica)
```
Output:
```
r 100 applied
c 101 applied
u 102 applied
d 103 applied
u 102 skipped (already applied)
{1: {'id': 1, 'email': 'a@x.com', 'plan': 'pro'}}
```
The delete of user 2 reached the replica (a timestamp-based incremental load would
have missed it), and the duplicate event was ignored. In a warehouse the same logic
is a `MERGE` keyed on `id`, with a "keep latest LSN" rule and delete handling.

## Takeaway
CDC turns a database's transaction log into a stream of row changes, deletes
included. Snapshot first, then stream, keep per-key order, and make the consumer
idempotent because events can arrive more than once.
