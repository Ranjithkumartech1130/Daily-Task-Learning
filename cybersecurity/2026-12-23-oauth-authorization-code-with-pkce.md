# OAuth 2.0 Authorization Code Flow with PKCE

**Date:** 2026-12-23 · **Category:** Cybersecurity

## What it is
**OAuth 2.0** lets an app get limited access to a user's account on another service
("Sign in with...", "Allow this app to read your calendar") without ever seeing the
user's password. The **authorization code flow** is the standard way to do it, and
**PKCE** (Proof Key for Code Exchange, RFC 7636, said "pixie") is an add-on that proves
the app redeeming the code is the same app that started the login.

## Why it matters
The authorization code comes back to the app through a browser redirect, where it can
leak: a malicious app registered for the same custom URL scheme on a phone, browser
history, logs, or a referrer header. Mobile apps and single-page apps can't keep a client
secret, so without PKCE a stolen code can be swapped for tokens. The IETF's OAuth security
best practice (RFC 9700, January 2025) recommends PKCE for public clients and also
recommends it for confidential (server-side) clients. The older **implicit flow**, which
returned tokens straight in the URL, should no longer be used.

## How it works
1. The app generates a random **code_verifier** (43–128 characters) and keeps it secret.
2. It computes **code_challenge** = BASE64URL(SHA-256(code_verifier)) and redirects the
   user to the authorization server with `response_type=code`, `client_id`,
   `redirect_uri`, `scope`, a random `state`, `code_challenge` and
   `code_challenge_method=S256`.
3. The user signs in and consents. The server stores the challenge and redirects back
   with `?code=...&state=...`.
4. The app checks that `state` matches what it sent (stops login CSRF), then POSTs to the
   token endpoint with `grant_type=authorization_code`, the `code`, `redirect_uri` and
   the original **code_verifier**.
5. The server hashes the verifier, compares it with the stored challenge, and only then
   returns an access token (and maybe a refresh token).

An attacker who steals the code doesn't have the verifier, and can't reverse the
SHA-256 challenge to get it, so the code is useless to them.

Key points:
- Always use `S256`; the `plain` method gives no protection if the challenge leaks.
- Register exact redirect URIs; no wildcards.
- Keep access tokens short-lived and scopes minimal.
- Prefer a well-tested library (your identity provider's SDK, Authlib, oauth4webapi, AppAuth)
  over hand-rolling the protocol.

## Example
Generating and verifying a PKCE pair in Python:
```python
import base64, hashlib, secrets

def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")

code_verifier = b64url(secrets.token_bytes(32))       # 43 chars
code_challenge = b64url(hashlib.sha256(code_verifier.encode("ascii")).digest())

def verify(verifier: str, stored_challenge: str) -> bool:   # server side
    computed = b64url(hashlib.sha256(verifier.encode("ascii")).digest())
    return secrets.compare_digest(computed, stored_challenge)

print(verify(code_verifier, code_challenge))     # True  - real client
print(verify("attacker-guess", code_challenge))  # False - stolen code only

# RFC 7636 Appendix B test vector
v = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
print(b64url(hashlib.sha256(v.encode()).digest()))
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
```
The authorization request then looks like:
```
GET /authorize?response_type=code&client_id=my-app
    &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
    &scope=openid%20profile&state=Xy7...&code_challenge=E9Mel...&code_challenge_method=S256
```

## Takeaway
Authorization code + PKCE is the default OAuth flow for web, mobile and SPA clients:
the verifier stays with the app, only its hash travels through the browser, and a stolen
code can't be redeemed. Always check `state`, always use `S256`.
