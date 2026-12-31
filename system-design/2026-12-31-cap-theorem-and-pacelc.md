# CAP Theorem and PACELC: Consistency vs. Availability

**Date:** 2026-12-31 · **Category:** System Design

## What it is
The **CAP theorem** says that when a distributed data store has a **network
partition** (some nodes can't talk to others), it must choose between:
- **Consistency (C)**: every read sees the latest successful write (or gets an error).
- **Availability (A)**: every request to a working node gets a non-error answer,
  even if it might be stale.

**P** is not really optional: networks do fail, so the real choice is C or A
*during* a partition. **PACELC** adds the everyday case: **E**lse (no partition),
you still trade **L**atency against **C**onsistency, because waiting for more
replicas to confirm takes time.

## Why it matters
It explains why databases behave differently under failure, and it gives you the
right question in design interviews and real projects: "When replicas disagree or
can't reach each other, is a stale answer or an error worse for this feature?"

## Key points
- **Choose C (refuse or wait)** for things where a wrong answer costs money or
  trust: account balances, stock reservation, unique usernames, leader election.
- **Choose A (answer, fix later)** where stale is acceptable: product reviews, like
  counts, social feeds, shopping-cart contents that can be merged.
- The choice can be **per operation**, not per system: many stores let you pick a
  consistency level on each read or write.
- Leader-based replication with synchronous replicas leans C; multi-leader or
  leaderless systems with async replication lean A and need conflict resolution
  (last-write-wins, version vectors, CRDTs).
- "Consistency" in CAP means linearizability, which is not the same as the "C" in
  ACID (keeping constraints valid inside a transaction).

## Example: quorum reads and writes
In a leaderless store with **N** replicas, a write waits for **W** acknowledgements
and a read asks **R** replicas. If `W + R > N`, every read set overlaps the latest
write set, so a read can see the newest value.
```python
def quorum_check(n, w, r):
    overlap = w + r > n          # every read set meets the latest write set
    writes_survive = n - w       # replicas that can be down and writes still succeed
    reads_survive = n - r
    return overlap, writes_survive, reads_survive

for n, w, r in [(3, 2, 2), (3, 1, 1), (3, 3, 1), (5, 3, 3)]:
    ok, ws, rs = quorum_check(n, w, r)
    print(f"N={n} W={w} R={r}: read sees latest write={ok}, "
          f"writes tolerate {ws} down, reads tolerate {rs} down")
```
Output:
```
N=3 W=2 R=2: read sees latest write=True, writes tolerate 1 down, reads tolerate 1 down
N=3 W=1 R=1: read sees latest write=False, writes tolerate 2 down, reads tolerate 2 down
N=3 W=3 R=1: read sees latest write=True, writes tolerate 0 down, reads tolerate 2 down
N=5 W=3 R=3: read sees latest write=True, writes tolerate 2 down, reads tolerate 2 down
```
Reading it: `W=1, R=1` is fast and highly available but can return stale data (the
A and L side of PACELC). `W=3, R=1` gives fast consistent reads but any single down
replica blocks writes. `N=3, W=2, R=2` is the common middle ground. (Quorums alone
are not full linearizability, since concurrent writes and failed partial writes
still need care, but they show the trade-off clearly.)

## Takeaway
During a partition you pick between an error and a possibly stale answer; the rest
of the time you pick between speed and freshness. Decide per feature, based on
what a stale answer would cost.
