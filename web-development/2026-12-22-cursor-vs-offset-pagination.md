# API Pagination: Offset vs. Cursor (Keyset)

**Date:** 2026-12-22 · **Category:** Web Development

## What it is
When an API endpoint can return thousands of rows, it returns them in **pages**. There are
two common styles:
- **Offset pagination:** `GET /posts?limit=20&offset=40` → SQL `LIMIT 20 OFFSET 40`.
- **Cursor (keyset) pagination:** `GET /posts?limit=20&cursor=abc123`, where the cursor
  encodes "the last item you saw", and the next query asks for rows strictly after it.

## Why it matters
Offset is simple but gets slower on deep pages and shows duplicates or skips rows when
data changes between requests. Cursor pagination stays fast and stable, which is why feeds,
timelines and most large public APIs use it.

## Key points
- **Offset cost:** the database still reads and throws away all `offset` rows, so page
  5,000 is much slower than page 1.
- **Offset drift:** if a new row is inserted at the top while a user pages, every item
  shifts by one and the user sees a duplicate.
- **Keyset query:** `WHERE (created_at, id) < (:last_created_at, :last_id)
  ORDER BY created_at DESC, id DESC LIMIT n`. With a matching index it is fast at any depth.
- **Include a unique tie-breaker** (usually `id`) in the sort, otherwise rows with equal
  timestamps can be skipped.
- **Make the cursor opaque** (for example base64 JSON) so clients don't build it
  themselves and you can change its contents later.
- **Fetch `limit + 1` rows** to know if there is a next page without a `COUNT(*)`.
- Trade-off: cursors cannot jump to "page 37". Use offset for small admin tables where page
  numbers matter; use cursors for feeds, infinite scroll and exports.

## Example
Python + SQLite (row-value comparison also works in PostgreSQL and MySQL):
```python
import base64, json, sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE posts (id INTEGER PRIMARY KEY, created_at TEXT, title TEXT)")
db.execute("CREATE INDEX idx_posts_created_id ON posts (created_at DESC, id DESC)")
db.executemany("INSERT INTO posts VALUES (?, ?, ?)",
               [(i, f"2026-12-{10 + i // 3:02d}", f"post {i}") for i in range(1, 11)])

def encode(created_at, id_):
    return base64.urlsafe_b64encode(json.dumps([created_at, id_]).encode()).decode()

def list_posts(limit=4, cursor=None):
    sql, params = "SELECT id, created_at FROM posts", []
    if cursor:
        sql += " WHERE (created_at, id) < (?, ?)"
        params += json.loads(base64.urlsafe_b64decode(cursor))
    sql += " ORDER BY created_at DESC, id DESC LIMIT ?"
    items = db.execute(sql, params + [limit + 1]).fetchall()
    has_more, items = len(items) > limit, items[:limit]
    nxt = encode(items[-1][1], items[-1][0]) if has_more else None
    return {"items": [r[0] for r in items], "next_cursor": nxt}

page = list_posts(); print(page)
while page["next_cursor"]:
    page = list_posts(cursor=page["next_cursor"]); print(page)
```
Output:
```
{'items': [10, 9, 8, 7], 'next_cursor': 'WyIyMDI2LTEyLTEyIiwgN10='}
{'items': [6, 5, 4, 3], 'next_cursor': 'WyIyMDI2LTEyLTExIiwgM10='}
{'items': [2, 1], 'next_cursor': None}
```

## Takeaway
Use offset pagination only for small lists that need page numbers. For anything large or
changing, use an opaque cursor over a unique, indexed sort key.
