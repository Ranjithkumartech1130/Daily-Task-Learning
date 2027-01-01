# Timing Attacks and Constant-Time Comparison

**Date:** 2027-01-01 · **Category:** Cybersecurity

## What it is
A **timing attack** learns a secret by measuring **how long** an operation takes.
The classic case is checking a secret value (API key, HMAC signature, reset token)
with a normal `==`. Many string comparisons stop at the **first character that
differs**, so a guess with a correct prefix takes slightly longer to reject. An
attacker who sends many guesses and measures response times can recover the secret
piece by piece.

A **constant-time comparison** takes the same time no matter where (or whether) the
inputs differ, so timing reveals nothing about the content.

## Why it matters
- Webhook signatures, API keys, password-reset and magic-link tokens are all
  compared against a secret on every request.
- The difference per request is tiny, but with enough requests and statistics it can
  be measurable, especially on a fast local network.
- The fix is one function call, so there is no reason to skip it.

## Key points
- In Python use `hmac.compare_digest(a, b)` (or `secrets.compare_digest`, the same
  function). Pass two `bytes` values, or two `str` values containing only ASCII.
- Its running time can still depend on **length**, so compare fixed-length values
  such as hex digests rather than raw user input of any length.
- Generate secrets and tokens with the `secrets` module, not `random`, which is
  predictable.
- Store **hashes** of long-lived tokens in the database and compare the hashes, so a
  database leak doesn't expose usable tokens.
- Other languages have equivalents: `crypto.timingSafeEqual` in Node.js,
  `subtle.ConstantTimeCompare` in Go.

## Example
Why `==` style comparison leaks (a toy that counts steps instead of timing them):
```python
def naive_equal(a: str, b: str) -> tuple[bool, int]:
    steps = 0
    if len(a) != len(b):
        return False, steps
    for x, y in zip(a, b):
        steps += 1
        if x != y:
            return False, steps        # early exit leaks how far we got
    return True, steps

secret = "7f3a9c"
for guess in ["000000", "700000", "7f0000", "7f3a00"]:
    print(guess, naive_equal(secret, guess))
# 000000 (False, 1) / 700000 (False, 2) / 7f0000 (False, 3) / 7f3a00 (False, 5)
```
More work means a longer correct prefix. Verifying a signed webhook safely:
```python
import hmac, hashlib, secrets

SECRET = secrets.token_bytes(32)

def sign(message: bytes) -> str:
    return hmac.new(SECRET, message, hashlib.sha256).hexdigest()

def verify(message: bytes, signature: str) -> bool:
    return hmac.compare_digest(sign(message), signature)

body = b'{"order": 42, "status": "paid"}'
sig = sign(body)
print(verify(body, sig))                                     # True
print(verify(body, "0" * 64))                                # False
print(verify(b'{"order": 42, "status": "refunded"}', sig))   # False
```

## Takeaway
Whenever you compare something secret to something a user sent, use a constant-time
function like `hmac.compare_digest`, compare fixed-length digests, and create the
secrets themselves with `secrets`.
