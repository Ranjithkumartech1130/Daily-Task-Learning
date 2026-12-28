# Choosing HTTP Status Codes for REST APIs

**Date:** 2026-12-28 · **Category:** Web Development

## What it is
Every HTTP response starts with a three-digit **status code** that tells the client
what happened before it even reads the body. The first digit gives the class:

| Class | Meaning |
|---|---|
| 1xx | Informational (rare in APIs) |
| 2xx | Success |
| 3xx | Redirection / use a cached copy |
| 4xx | **Client** error: the request is wrong, retrying the same request won't help |
| 5xx | **Server** error: the server failed, a retry later might work |

## Why it matters
- Clients, proxies, retry libraries and monitoring all branch on the code. Returning
  `200 OK` with `{"error": "..."}` in the body hides failures from all of them.
- The 4xx/5xx split decides whether a client should retry and whether your on-call
  alert should fire.
- Consistent codes make an API much easier to learn and debug.

## Key points: the codes you'll use most
- **200 OK**: successful GET, or an update that returns the resource.
- **201 Created**: a POST created something; include a `Location` header with its URL.
- **204 No Content**: success with no body (common for DELETE).
- **304 Not Modified**: conditional GET, client's cached copy is still fresh (see the HTTP caching note).
- **400 Bad Request**: malformed request (invalid JSON, wrong types).
- **401 Unauthorized**: not authenticated (missing/expired token). Despite the name, it means "who are you?".
- **403 Forbidden**: authenticated but not allowed. (Some APIs return 404 instead to
  avoid revealing that a resource exists; see the IDOR note.)
- **404 Not Found**: no such resource.
- **409 Conflict**: clashes with current state (duplicate email, version mismatch).
- **422 Unprocessable Content**: well-formed but fails validation (FastAPI's default for body errors).
- **429 Too Many Requests**: rate limited; send `Retry-After` (see the token bucket note).
- **500 Internal Server Error**: unhandled bug. **502/503/504**: problems with an
  upstream or overload; `503` can also carry `Retry-After`.

For error bodies, a common standard is **Problem Details** (RFC 9457, which replaced
RFC 7807): JSON with `type`, `title`, `status` and `detail` fields.

## Example: a small FastAPI resource with correct codes
```python
from fastapi import FastAPI, HTTPException, Response, status
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field

app = FastAPI()
users = {1: {"id": 1, "email": "asha@example.com"}}

class NewUser(BaseModel):
    email: str = Field(pattern=r".+@.+")

@app.get("/users/{user_id}")
def get_user(user_id: int):
    if user_id not in users:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "user not found")
    return users[user_id]

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user(body: NewUser, response: Response):
    if any(u["email"] == body.email for u in users.values()):
        raise HTTPException(status.HTTP_409_CONFLICT, "email already registered")
    new_id = max(users) + 1
    users[new_id] = {"id": new_id, "email": body.email}
    response.headers["Location"] = f"/users/{new_id}"
    return users[new_id]

@app.delete("/users/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_user(user_id: int):
    users.pop(user_id, None)   # deleting twice is still 204: idempotent

c = TestClient(app)
print(c.get("/users/1").status_code)                                   # 200
print(c.get("/users/99").status_code)                                  # 404
r = c.post("/users", json={"email": "ravi@example.com"})
print(r.status_code, r.headers["location"])                            # 201 /users/2
print(c.post("/users", json={"email": "ravi@example.com"}).status_code) # 409
print(c.post("/users", json={"email": "not-an-email"}).status_code)    # 422
print(c.delete("/users/2").status_code, c.delete("/users/2").status_code)  # 204 204
```
(`pip install fastapi httpx` to run it; `TestClient` needs `httpx`.)

## Takeaway
Let the status code tell the truth: 2xx for success, 4xx when the client must change
the request, 5xx when the server failed. Learn the dozen codes above, pair errors with
a consistent JSON body, and never wrap a failure in `200 OK`.
