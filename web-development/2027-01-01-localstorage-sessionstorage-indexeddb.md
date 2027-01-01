# localStorage, sessionStorage and IndexedDB: Choosing Browser Storage

**Date:** 2027-01-01 · **Category:** Web Development

## What it is
Browsers give a web page several ways to keep data on the user's device:
- **localStorage**: simple key–value strings, kept until cleared, shared by all tabs
  of the same origin.
- **sessionStorage**: same API, but scoped to **one tab** and cleared when it closes.
- **IndexedDB**: an asynchronous, transactional database for larger, structured data
  (objects, dates, blobs) with indexes.

All three are **per origin** (scheme + host + port), so `https://app.example.com`
can't read data saved by `https://example.com`.

## Why it matters
- Saving drafts, preferences or an offline cache makes an app feel faster and more
  reliable.
- Picking the wrong one causes bugs: storing objects in localStorage without JSON,
  freezing the page with big synchronous writes, or losing data when a tab closes.

## Key points
| | localStorage | sessionStorage | IndexedDB |
|---|---|---|---|
| Lifetime | until cleared | until tab closes | until cleared |
| Scope | origin, all tabs | origin, one tab | origin, all tabs |
| Values | strings only | strings only | most JS values, blobs |
| API | synchronous | synchronous | asynchronous |

- localStorage/sessionStorage **convert everything to strings**: `setItem("n", 5)`
  stores `"5"`. Use `JSON.stringify` / `JSON.parse` for objects.
- Their synchronous API blocks the main thread, so keep them for small values.
- `getItem` returns `null` for a missing key; guard `JSON.parse` with a fallback.
- Any script on the page can read these stores, so an XSS bug exposes them. Don't
  keep access tokens or secrets there; `HttpOnly` cookies are safer for sessions.
- Browsers can evict stored data under storage pressure, and private modes may
  clear it, so treat it as a cache unless you request persistence.

## Example
```js
// localStorage: small preferences as JSON
localStorage.setItem("prefs", JSON.stringify({ theme: "dark", fontSize: 16 }));
const prefs = JSON.parse(localStorage.getItem("prefs") ?? "{}");

// IndexedDB: structured records with an index
function openDb() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open("notes-app", 1);
    req.onupgradeneeded = () => {           // runs on first open or version bump
      const store = req.result.createObjectStore("notes", { keyPath: "id" });
      store.createIndex("byTag", "tag");
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

function run(db, mode, fn) {
  return new Promise((resolve, reject) => {
    const tx = db.transaction("notes", mode);
    const request = fn(tx.objectStore("notes"));
    tx.oncomplete = () => resolve(request.result);
    tx.onerror = () => reject(tx.error);
  });
}

const db = await openDb();
await run(db, "readwrite", s => s.put({ id: 1, tag: "ml", text: "leakage", saved: new Date() }));
const note = await run(db, "readonly", s => s.get(1));          // note.saved is a real Date
const mlNotes = await run(db, "readonly", s => s.index("byTag").getAll("ml"));
```
Tested in Chromium: `note.text` is `"leakage"`, `note.saved instanceof Date` is
`true`, and `mlNotes.length` is `1`. Small wrapper libraries such as `idb` give the
same API with promises built in.

## Takeaway
Use localStorage for small, non-sensitive settings, sessionStorage for per-tab state,
and IndexedDB for anything large, structured or offline. Never store secrets in any of
them, and always handle "nothing saved yet".
