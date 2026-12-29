# Path Traversal: Keeping File Access Inside Its Folder

**Date:** 2026-12-29 · **Category:** Cybersecurity

## What it is
Path traversal (also called directory traversal) happens when an app builds a file path
from user input and the input escapes the folder it was meant to stay in. Typical
payloads:
- `../../../etc/passwd`: climbs up with `..` segments.
- `/etc/passwd`: an absolute path that replaces the base folder entirely.
- Encoded forms such as `..%2f..%2f` that only become `../` after URL decoding.

## Why it matters
- Attackers can read config files, source code, SSH keys or `.env` files with secrets.
- If the same bug exists in an **upload** or **extract** feature, they can *write*
  files, such as overwriting a script that later runs.
- "Zip Slip" is the archive version: a zip entry named `../../app/run.sh` extracts
  outside the target folder.

## Key points
- **Best fix: don't use user input as a path at all.** Store files under random IDs
  and keep the original name in the database.
- If you must accept a name, **resolve first, then check**: turn the path into its
  final absolute form (collapsing `..` and following symlinks), then confirm it is
  still inside the base folder.
- Checking the string for `..` is not enough: encodings, absolute paths and symlinks
  slip past it.
- Do the check *after* all decoding, right before opening the file.
- In Python, `Path.resolve()` plus `Path.is_relative_to()` (3.9+) is a clear way to do
  it. Note that `base / "/etc/passwd"` returns `/etc/passwd`: an absolute right-hand
  side throws the base away.
- Defence in depth: run the app as a user that can't read sensitive files, and mount
  upload folders without execute permission.

## Example
```python
from pathlib import Path

BASE = Path("/srv/app/uploads").resolve()

def unsafe_path(name):
    return BASE / name            # "../secret" walks right out of BASE

def safe_path(name):
    candidate = (BASE / name).resolve()   # collapses .. and follows symlinks
    if not candidate.is_relative_to(BASE):
        raise PermissionError(f"blocked: {name!r}")
    return candidate

for name in ["report.txt", "../../../etc/passwd", "/etc/passwd", "sub/../report.txt"]:
    print(f"{name!r:24} unsafe -> {unsafe_path(name).resolve()}")
    try:
        print(f"{'':24} safe   -> {safe_path(name).relative_to(BASE)}")
    except PermissionError as e:
        print(f"{'':24} safe   -> {e}")
```
Output:
```
'report.txt'             unsafe -> /srv/app/uploads/report.txt
                         safe   -> report.txt
'../../../etc/passwd'    unsafe -> /etc/passwd
                         safe   -> blocked: '../../../etc/passwd'
'/etc/passwd'            unsafe -> /etc/passwd
                         safe   -> blocked: '/etc/passwd'
'sub/../report.txt'      unsafe -> /srv/app/uploads/report.txt
                         safe   -> report.txt
```
The harmless `sub/../report.txt` is still allowed because it resolves to a file inside
the folder; the check is about where the path ends up, not which characters it has.

## Takeaway
Never trust a filename from a user. Prefer server-generated IDs; otherwise resolve the
full path and verify it is still under the base directory before you read or write.
