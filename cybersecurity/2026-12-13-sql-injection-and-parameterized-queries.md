# SQL Injection and Parameterized Queries

**Date:** 2026-12-13 · **Category:** Cybersecurity

## What it is
**SQL injection** happens when user input is pasted directly into a SQL string,
so the input can change the *structure* of the query instead of just being a
value. An attacker can then log in without a password, read other users' data or
delete tables.

## Why it matters
- Injection has been on the OWASP Top 10 list of web risks since the list began.
- It is easy to introduce by accident with string formatting (`f"... {name}"`).
- It is also one of the easiest bugs to prevent completely, once you know the fix.

## How it works
Vulnerable code builds the query as text:
```
SELECT * FROM users WHERE name = '<input>' AND password = '<input>'
```
If the name is `admin' --`, the query becomes
`... WHERE name = 'admin' --' AND password = '...'`. Everything after `--` is a
comment, so the password check disappears.

**The fix: parameterized queries (prepared statements).** The SQL text and the
values are sent separately. The database parses the query first, then treats each
value strictly as data, so quotes and `--` in the input have no special meaning.

## Example (Python + SQLite)
```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT, password TEXT)")
db.execute("INSERT INTO users VALUES ('admin', 's3cret!')")

name, password = "admin' --", "wrong"

# VULNERABLE: string formatting
query = f"SELECT * FROM users WHERE name = '{name}' AND password = '{password}'"
print("unsafe:", db.execute(query).fetchall())     # [('admin', 's3cret!')] -> logged in!

# SAFE: placeholders, values passed separately
safe = "SELECT * FROM users WHERE name = ? AND password = ?"
print("safe:  ", db.execute(safe, (name, password)).fetchall())   # []
```
Other drivers use different placeholder styles (`%s` in psycopg, `:name` in
SQLAlchemy `text()`), but the rule is the same: never build SQL with `+`, `%` or f-strings.

## Defence in depth
- Use an ORM or query builder; they parameterize for you (but raw-SQL escape hatches can still be unsafe).
- Placeholders work for **values** only. For dynamic table/column names or `ORDER BY`, check the input against an allow-list.
- Give the app's database user the least privilege it needs (no `DROP` rights).
- Validate input type and length, and never show raw database errors to users.
- Store passwords as slow salted hashes (bcrypt, Argon2), never plain text as in this demo.

## Takeaway
If user input ever touches SQL, it goes in as a bound parameter. That single habit
removes the whole class of SQL injection bugs.

## Practice questions
1. A developer escapes single quotes by doubling them before building the SQL string. Is that a safe alternative to parameters?
2. Can you pass a column name for `ORDER BY` as a `?` placeholder?
3. An endpoint uses `WHERE id = {user_id}` with no quotes, and the input is meant to be a number. Is it still injectable?
4. The app uses an ORM everywhere. Can SQL injection still happen?

<details>
<summary>Answers</summary>

1. **No.** Hand-written escaping misses edge cases (different quote characters, encodings, database-specific syntax). Bound parameters keep values out of the query structure entirely.
2. **No.** Placeholders bind *values*, not identifiers. Map the user's choice to a fixed allow-list, e.g. `{"name": "name", "date": "created_at"}[sort]`, and reject anything else.
3. **Yes**, and more easily, because no quote is needed: `1 OR 1=1` returns every row. Convert to `int` first, and still use a parameter.
4. **Yes**, wherever raw SQL is used (`raw()`, `text()`, string-built filters). ORMs only protect the queries they build themselves.
</details>
