# Optimistic vs. Pessimistic Locking

**Date:** 2026-12-28 · **Category:** System Design

## What it is
Two ways to stop concurrent requests from overwriting each other's changes (the
**lost update** problem):

- **Pessimistic locking**: lock the row *before* changing it, so others must wait.
  In SQL this is usually `SELECT ... FOR UPDATE` inside a transaction.
- **Optimistic locking**: don't lock; instead keep a **version** number (or
  `updated_at` timestamp) on the row and only write if it hasn't changed since you read it.
  If it has, the write affects 0 rows and you retry or tell the user.

## Why it matters
- Classic bug: two users read a stock count of 1, both buy, both write 0. You sold
  two items you didn't have.
- Seat booking, inventory, wallet balances, editing the same document or form: all
  have the same "read, decide, write" shape.
- Picking the wrong strategy hurts either correctness (no locking) or throughput
  (too much locking).

## How they compare
| | Pessimistic | Optimistic |
|---|---|---|
| When conflict is checked | Before the change (wait for lock) | At write time (version check) |
| Best when | Conflicts are frequent, retries are expensive | Conflicts are rare, reads dominate |
| Cost | Blocked requests, possible deadlocks, locks held across slow code | Failed writes must be retried or shown to the user |
| Works across HTTP requests? | No, locks belong to one DB transaction | Yes, send the version to the client and back |

## Key points
- Keep pessimistic transactions **short**: never hold a row lock while calling an
  external API or waiting for user input.
- Always lock rows in the **same order** (for example by id) to reduce deadlocks.
- For optimistic locking, the check and the write must be **one atomic statement**:
  `UPDATE ... WHERE id = ? AND version = ?`. Reading the version in code and then
  writing in a second step is still a race.
- HTTP has this built in: an `ETag` on GET plus `If-Match` on PUT, answered with
  `412 Precondition Failed` when the resource changed (ETags themselves are in the HTTP caching note).
- ORMs support it: JPA/Hibernate `@Version`, Django via a conditional `filter().update()`.

## Example: optimistic seat booking (SQLite via Python)
```python
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE seats (id INTEGER PRIMARY KEY, holder TEXT, version INTEGER)")
con.execute("INSERT INTO seats VALUES (7, NULL, 1)")

def read_seat(seat_id):
    return con.execute("SELECT holder, version FROM seats WHERE id = ?", (seat_id,)).fetchone()

def book(seat_id, user, seen_version):
    cur = con.execute(
        "UPDATE seats SET holder = ?, version = version + 1 "
        "WHERE id = ? AND version = ? AND holder IS NULL",
        (user, seat_id, seen_version),
    )
    con.commit()
    return cur.rowcount == 1          # 0 rows -> someone changed it first

# Two users load the seat page at the same moment
_, v_asha = read_seat(7)
_, v_ravi = read_seat(7)

print("asha booked:", book(7, "asha", v_asha))   # True
print("ravi booked:", book(7, "ravi", v_ravi))   # False: version is now 2
print("seat 7:", read_seat(7))                   # ('asha', 2)
```
The pessimistic version in PostgreSQL would look like:
```sql
BEGIN;
SELECT holder FROM seats WHERE id = 7 FOR UPDATE;   -- second user waits here
UPDATE seats SET holder = 'asha' WHERE id = 7 AND holder IS NULL;
COMMIT;                                              -- lock released
```

## Takeaway
Default to optimistic locking with a version column for typical web apps where
conflicts are rare; switch to short `SELECT ... FOR UPDATE` transactions for hot rows
where many writers collide. Either way, never do "read, decide, write" without one.
