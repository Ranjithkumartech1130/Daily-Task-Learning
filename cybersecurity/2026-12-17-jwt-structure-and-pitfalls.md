# JSON Web Tokens (JWT): Structure and Common Pitfalls

**Date:** 2026-12-17 · **Category:** Cybersecurity

## What it is
A JWT is a compact, signed token often used to prove "who is calling" to an API.
It has three Base64URL-encoded parts joined by dots: `header.payload.signature`.
- **Header:** the algorithm, e.g. `{"alg": "HS256", "typ": "JWT"}`
- **Payload (claims):** data like `sub` (user id), `exp` (expiry time), `role`
- **Signature:** proves the header and payload were not changed

## Why it matters
JWTs are everywhere: login sessions in SPAs and mobile apps, OAuth/OpenID Connect
ID tokens, service-to-service auth. They are easy to use wrongly, and a mistake
usually means attackers can impersonate users.

## Key points
- **Signed is not encrypted.** Anyone holding the token can decode the payload.
  Never put passwords, secrets or sensitive personal data in it.
- **Always verify the signature** before trusting any claim, and **pin the expected
  algorithm** on the server. Don't let the token's header decide; rejecting
  `alg: none` and unexpected algorithms blocks classic attacks.
- **Check `exp`** (and `iss`/`aud` if you use them). Keep access tokens short-lived
  and use refresh tokens for longer sessions.
- **HS256** uses one shared secret (sign and verify with the same key), so it must be
  long and random. **RS256/ES256** use a private key to sign and a public key to
  verify, which is better when many services only need to verify.
- JWTs are hard to revoke before they expire. That's another reason for short
  lifetimes, plus a deny-list or token version check for logouts and bans.
- In the browser, prefer an `HttpOnly`, `Secure`, `SameSite` cookie over
  `localStorage`, which any injected script (XSS) can read.
- In real projects, use a maintained library (e.g. PyJWT) instead of hand-rolling.

## Example: HS256 sign and verify with only the standard library
This is for understanding the mechanics, not for production.
```python
import base64, hashlib, hmac, json, time

SECRET = b"change-me-to-a-long-random-secret"

def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

def b64url_decode(s: str) -> bytes:
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def sign(payload: dict) -> str:
    h = b64url(json.dumps({"alg": "HS256", "typ": "JWT"}, separators=(",", ":")).encode())
    p = b64url(json.dumps(payload, separators=(",", ":")).encode())
    sig = hmac.new(SECRET, f"{h}.{p}".encode(), hashlib.sha256).digest()
    return f"{h}.{p}.{b64url(sig)}"

def verify(token: str) -> dict:
    h, p, s = token.split(".")
    if json.loads(b64url_decode(h)).get("alg") != "HS256":    # pin the algorithm
        raise ValueError("unexpected alg")
    expected = hmac.new(SECRET, f"{h}.{p}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(expected, b64url_decode(s)):   # constant-time compare
        raise ValueError("bad signature")
    claims = json.loads(b64url_decode(p))
    if claims["exp"] < time.time():
        raise ValueError("token expired")
    return claims

token = sign({"sub": "user-42", "role": "student", "exp": int(time.time()) + 900})
print(verify(token))                                  # {'sub': 'user-42', ...}
print(json.loads(b64url_decode(token.split(".")[1]))) # readable WITHOUT the secret

# Tampering: change role to admin but keep the old signature
h, p, s = token.split(".")
evil = json.loads(b64url_decode(p)); evil["role"] = "admin"
forged = f"{h}.{b64url(json.dumps(evil, separators=(',', ':')).encode())}.{s}"
try:
    verify(forged)
except ValueError as e:
    print("forged token rejected:", e)                # bad signature
```

## Takeaway
A JWT is a signed, readable claim, not a secret box. Verify the signature with a
pinned algorithm, check expiry, keep tokens short-lived, keep secrets out of the
payload, and use a well-maintained library.
