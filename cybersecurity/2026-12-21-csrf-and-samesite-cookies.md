# CSRF (Cross-Site Request Forgery) and SameSite Cookies

**Date:** 2026-12-21 · **Category:** Cybersecurity

## What it is
**CSRF** tricks a logged-in user's browser into sending a request your site did not
intend. The attacker's page (say `evil.example`) contains a hidden form that posts to
`bank.example/transfer`. If the browser attaches the user's session cookie, the bank sees
a valid, authenticated request and performs the action.

The attacker never sees the response or the cookie. They only need the *side effect*:
a transfer, an email change, a password reset, a deleted account.

## Why it matters
Any app that authenticates with cookies (most server-rendered apps and many SPAs) is
exposed unless it adds a defence. It is still part of the OWASP guidance and a common
finding in student projects and internal tools.

## Key points
- **SameSite cookie attribute** controls when the browser sends a cookie on cross-site requests:
  - `Strict`: never sent from another site, even when clicking a link (safest, can annoy users).
  - `Lax`: sent on top-level GET navigations (clicking a link) but not on cross-site POSTs,
    iframes or `fetch`. A good default for session cookies.
  - `None`: always sent; must be combined with `Secure`. Only for real cross-site needs.
- Chrome treats cookies with no `SameSite` attribute as `Lax`, but other browsers and
  edge cases differ, so **set it explicitly** instead of relying on defaults.
- `Lax` still allows GET, so **GET requests must never change state**.
- SameSite is defence in depth, not the whole fix. Add a **CSRF token** (synchronizer
  token): a random value stored in the session and embedded in every form; the server
  rejects state-changing requests where it is missing or wrong. Most frameworks (Django,
  Rails, Laravel, Spring Security) do this for you — don't disable it.
- Extra checks: verify the `Origin` header on POST/PUT/DELETE, and require custom headers
  for JSON APIs (cross-site forms cannot set them without a CORS preflight).
- Pure token-in-header auth (e.g. `Authorization: Bearer`) isn't vulnerable to CSRF in the
  same way, because the browser doesn't attach it automatically.

## Example
A safe session cookie:
```
Set-Cookie: session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```
Synchronizer-token check in plain Python:
```python
import hmac
import secrets

SESSIONS = {}  # session_id -> data (stand-in for a real session store)

def login(user):
    session_id = secrets.token_urlsafe(32)
    SESSIONS[session_id] = {"user": user, "csrf": secrets.token_urlsafe(32)}
    return session_id

def handle_transfer(session_id, form):
    session = SESSIONS.get(session_id)
    if session is None:
        return "401 not logged in"
    sent = form.get("csrf_token", "")
    if not hmac.compare_digest(sent, session["csrf"]):   # constant-time compare
        return "403 CSRF token missing or wrong"
    return f"200 transfer done for {session['user']}"

sid = login("ranjith")
print(handle_transfer(sid, {"csrf_token": SESSIONS[sid]["csrf"], "amount": "100"}))
print(handle_transfer(sid, {"amount": "100000"}))   # forged: attacker lacks the token
```
Output:
```
200 transfer done for ranjith
403 CSRF token missing or wrong
```

## Takeaway
Cookies are sent automatically, so the server must prove a request came from its own page.
Use `SameSite=Lax` (or `Strict`) plus framework CSRF tokens, keep GET side-effect free, and
check `Origin` on state-changing requests.
