# Storing Passwords Safely: Hashing, Salts and Slow Algorithms

**Date:** 2026-12-15 · **Category:** Cybersecurity

## What it is
Applications should never store passwords in plain text or with reversible
encryption. Instead they store a **password hash**: the output of a deliberately
slow, one-way function, combined with a random **salt** that is unique per user.
At login you hash the typed password the same way and compare.

## Why it matters
Databases leak. If passwords are stored with a fast hash like plain SHA-256 or MD5,
attackers with GPUs can try billions of guesses per second and crack most of them.
A slow, salted hash makes each guess expensive and stops precomputed (rainbow table)
attacks, buying users time to change passwords.

## Key points
- **Salt**: random bytes (16 is common) generated per password and stored next to
  the hash. Same password → different hash for every user.
- **Use a password hashing algorithm, not a general hash.** The OWASP Password
  Storage Cheat Sheet recommends, in order: **Argon2id**, then **scrypt**, then
  **bcrypt** (legacy systems), and **PBKDF2** where FIPS compliance is needed.
- OWASP's minimum settings (as of the current cheat sheet):
  - Argon2id: 19 MiB memory, 2 iterations, parallelism 1
  - scrypt: N=2^17 (128 MiB), r=8, p=1
  - bcrypt: work factor of at least 10; most implementations only use the first 72 bytes
  - PBKDF2-HMAC-SHA256: 600,000 iterations
- Store the **algorithm and parameters with the hash**, so you can raise the cost
  later and re-hash each user's password at their next successful login.
- Compare hashes in **constant time** (`hmac.compare_digest`) to avoid timing leaks.
- A **pepper** (a secret kept outside the database, e.g. in a vault) is optional
  defence in depth, not a replacement for salts.

## Example: scrypt with only the Python standard library
```python
import hashlib, hmac, os

N, R, P = 2**17, 8, 1
MAXMEM = 256 * 1024 * 1024   # default limit (32 MiB) is too small for N=2**17

def hash_password(password: str) -> str:
    salt = os.urandom(16)
    key = hashlib.scrypt(password.encode(), salt=salt, n=N, r=R, p=P,
                         maxmem=MAXMEM, dklen=32)
    return f"scrypt${N}${R}${P}${salt.hex()}${key.hex()}"

def verify_password(password: str, stored: str) -> bool:
    _, n, r, p, salt_hex, key_hex = stored.split("$")
    key = hashlib.scrypt(password.encode(), salt=bytes.fromhex(salt_hex),
                         n=int(n), r=int(r), p=int(p), maxmem=MAXMEM, dklen=32)
    return hmac.compare_digest(key, bytes.fromhex(key_hex))

h = hash_password("correct horse battery staple")
print(h != hash_password("correct horse battery staple"))  # True: salts differ
print(verify_password("correct horse battery staple", h))  # True
print(verify_password("Password123", h))                   # False
```
In real projects prefer a maintained library such as `argon2-cffi` (Argon2id) or
your framework's built-in password hasher (Django, Spring Security, ASP.NET Identity).

## Takeaway
Salt every password, use a slow algorithm (Argon2id first choice), store the
parameters with the hash so you can upgrade, and never roll your own crypto beyond
learning exercises.

## Common mistakes
- **Using a fast hash "with a salt".** `sha256(salt + password)` still allows billions
  of guesses per second on a GPU. The salt stops rainbow tables, not brute force; you
  also need a slow algorithm such as Argon2id, scrypt or bcrypt.
- **One salt for every user.** A global salt is really a pepper stored in the wrong
  place: identical passwords still produce identical hashes, so attackers crack them
  all at once. Generate a new random salt per password.
- **Comparing hashes with `==`.** Ordinary comparison can return early on the first
  different byte. Use `hmac.compare_digest` (or the library's `verify` function).
- **Forgetting bcrypt's 72-byte limit.** Many bcrypt implementations silently cut
  long passphrases off at 72 bytes, so two passwords that share the first 72 bytes
  match. Prefer Argon2id for new systems, or check the length before hashing.
- **Logging or emailing the plain password.** Request logs, error trackers and "welcome,
  here is your password" emails leak it no matter how well the database is protected.
  Strip password fields from logs and send reset links instead.
