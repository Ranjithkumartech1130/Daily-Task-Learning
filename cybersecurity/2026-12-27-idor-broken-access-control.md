# IDOR: Insecure Direct Object References and Broken Access Control

**Date:** 2026-12-27 · **Category:** Cybersecurity

## What it is
An **IDOR** happens when an app uses an ID supplied by the user (in a URL, form field or
JSON body) to fetch a record, but never checks that the user is allowed to see or change
that record. Logging in proves *who you are*; it does not prove you may open
`/invoices/102`.

IDOR is one form of **broken access control**, which is A01, the top category, in the
OWASP Top 10:2025.

## Why it matters
- It is easy to exploit: change `?id=101` to `?id=102` and see someone else's data.
  Scripts can walk through thousands of IDs in minutes.
- It often leaks personal data such as orders, addresses, medical records or invoices,
  and the same bug on an update or delete endpoint lets attackers change other
  people's data.
- Scanners struggle to find it, because the response looks like a normal success.

## Key points
- **Check ownership on every request** on the server, for every read, update and delete,
  not only on the page that lists "my" items.
- The safest pattern is to scope the query to the user:
  `SELECT ... FROM invoices WHERE id = %s AND owner_id = %s`. A missing row then means
  "not found" whether the invoice doesn't exist or belongs to someone else.
- Return the same `404` for "not yours" and "doesn't exist" so attackers can't probe
  which IDs are real.
- Random IDs (UUIDs) make guessing harder but are **not** a fix: IDs leak in logs, emails
  and shared links. The ownership check is still required.
- Hiding a button in the frontend is not access control. Attackers call the API directly.
- Watch nested routes (`/teams/7/projects/42`): check that project 42 belongs to team 7
  **and** that the user belongs to team 7.
- Test it: log in as user A, capture a request, replay it with user B's ID and confirm
  it fails. Add this as an automated test for sensitive endpoints.

## Example
```python
INVOICES = {
    101: {"owner_id": 1, "amount": 4999},
    102: {"owner_id": 2, "amount": 129900},
}

class Forbidden(Exception):
    pass

# Vulnerable: trusts the ID from the URL, never checks who is asking.
def get_invoice_vulnerable(current_user_id, invoice_id):
    return INVOICES[invoice_id]

# Fixed: authorise every object access against the logged-in user.
def get_invoice(current_user_id, invoice_id):
    invoice = INVOICES.get(invoice_id)
    if invoice is None or invoice["owner_id"] != current_user_id:
        # Same answer for "doesn't exist" and "not yours" so IDs can't be probed.
        raise Forbidden("invoice not found")
    return invoice

print(get_invoice_vulnerable(1, 102))  # {'owner_id': 2, 'amount': 129900}  <- leak
print(get_invoice(1, 101))             # {'owner_id': 1, 'amount': 4999}
try:
    get_invoice(1, 102)
except Forbidden as e:
    print("blocked:", e)               # blocked: invoice not found
```
In a real web app, `current_user_id` must come from the server-side session or a
verified token, never from a request parameter, and the handler maps `Forbidden` to a 404.

## Takeaway
Never trust an ID from the client on its own. Every request that touches a record must
check, on the server, that the logged-in user owns or may access it.
