# Bloom Filters: Fast "Definitely Not Here" Checks

**Date:** 2026-12-29 · **Category:** System Design

## What it is
A Bloom filter is a compact data structure that answers "is this item in the set?"
with one of two answers:
- **"Definitely not"**: always correct.
- **"Probably yes"**: usually correct, but can be a **false positive**.

It never gives a false negative. It stores no items, only a bit array, so it uses far
less memory than a hash set of the same items.

## Why it matters
Many systems use it to skip expensive work for items that don't exist:
- Databases built on LSM trees (such as Cassandra and RocksDB) keep a Bloom filter per
  data file so a lookup can skip files that cannot contain the key.
- A signup form can check "is this username taken?" in memory before hitting the
  database.
- A cache layer can avoid querying the database for keys that were never stored, which
  helps against floods of requests for random missing keys.

## How it works
1. Start with an array of `m` bits, all 0, and pick `k` hash functions.
2. **Add** an item: hash it `k` times to get `k` positions and set those bits to 1.
3. **Check** an item: compute the same `k` positions. If any bit is 0, the item was
   never added. If all are 1, it was probably added (or other items happened to set
   those bits).
4. Size it from the expected number of items `n` and the false-positive rate `p` you
   can accept:
   - `m = -n * ln(p) / (ln 2)^2`
   - `k = (m / n) * ln 2`
   About 9.6 bits per item gives roughly a 1% false-positive rate.
5. Limits: a plain Bloom filter **can't delete** items (clearing a bit might remove
   others too), and the false-positive rate rises if you add more than `n` items.
   Counting Bloom filters or cuckoo filters address deletion.

## Example
```python
import hashlib, math

class BloomFilter:
    def __init__(self, n_items, fp_rate):
        # Standard sizing formulas for m bits and k hash functions.
        self.m = math.ceil(-n_items * math.log(fp_rate) / (math.log(2) ** 2))
        self.k = max(1, round(self.m / n_items * math.log(2)))
        self.bits = bytearray((self.m + 7) // 8)

    def _positions(self, item):
        # Double hashing: derive k positions from two 64-bit hashes.
        d = hashlib.sha256(item.encode()).digest()
        h1 = int.from_bytes(d[:8], "big")
        h2 = int.from_bytes(d[8:16], "big") | 1
        return [(h1 + i * h2) % self.m for i in range(self.k)]

    def add(self, item):
        for p in self._positions(item):
            self.bits[p // 8] |= 1 << (p % 8)

    def might_contain(self, item):
        return all(self.bits[p // 8] & (1 << (p % 8)) for p in self._positions(item))

bf = BloomFilter(n_items=10_000, fp_rate=0.01)
print("bits:", bf.m, "hashes:", bf.k, "bytes:", len(bf.bits))
for i in range(10_000):
    bf.add(f"user{i}")

print(all(bf.might_contain(f"user{i}") for i in range(10_000)))  # no false negatives
false_pos = sum(bf.might_contain(f"other{i}") for i in range(100_000))
print(f"false positive rate: {false_pos / 100_000:.3%}")
```
Output:
```
bits: 95851 hashes: 7 bytes: 11982
True
false positive rate: 0.989%
```
10,000 usernames fit in about 12 KB, and the measured false-positive rate matches the
1% target.

## Takeaway
Use a Bloom filter in front of a slow lookup when "definitely not" answers save real
work and an occasional false "maybe" is cheap to double-check. Size it for the item
count you expect, and remember it can't delete.
