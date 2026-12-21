# Git Merge vs. Rebase

**Date:** 2026-12-21 · **Category:** DevOps

## What it is
Both commands bring changes from one branch into another, but they record history
differently:
- **`git merge main`** (while on `feature`) creates a new *merge commit* with two parents.
  The history shows exactly when the branches split and joined.
- **`git rebase main`** (while on `feature`) takes your feature commits and *replays* them
  on top of the latest `main`, creating new commits with new hashes. The history becomes a
  straight line, as if you had started the work from today's `main`.

## Why it matters
Every team project and CI/CD workflow depends on clean, understandable history. Knowing
when to merge and when to rebase avoids messy graphs, confusing conflicts and, worst of all,
rewritten history that breaks your teammates' branches.

## Key points
- **Golden rule:** never rebase commits that others have already pulled (shared branches
  like `main`). Rebase rewrites hashes; anyone building on the old ones gets duplicates.
- Rebase your own local/feature branch to update it with `main` and keep a linear history.
- Merge (or use the PR "merge" button) to integrate a finished feature into `main`.
- **Fast-forward:** if `main` has no new commits, `git merge --ff-only feature` simply moves
  the pointer; no merge commit is created.
- **Interactive rebase** (`git rebase -i HEAD~3`) lets you squash, reword, reorder or drop
  your own commits before opening a PR.
- During a rebase conflict: fix the files, `git add` them, then `git rebase --continue`.
  `git rebase --abort` returns you to where you started.
- If you must update a rebased branch on the remote, use
  `git push --force-with-lease`, which refuses if someone else pushed in the meantime.
  Plain `--force` can silently delete their work.
- `git pull --rebase` (or `git config pull.rebase true`) avoids pointless
  "Merge branch 'main' of ..." commits when you pull.
- Platform "squash and merge" collapses a whole PR into one commit on `main`.

## Example
```bash
# start a feature from main
git switch -c feature
# ...edit, commit twice...
git commit -am "feat: add search box"
git commit -am "fix typo"

# meanwhile main moved ahead; update your branch on top of it
git fetch origin
git rebase origin/main          # replay your 2 commits onto the new main
# on conflict: fix files, then
git add <file> && git rebase --continue

# tidy up before review: squash "fix typo" into the feature commit
git rebase -i origin/main       # change "pick" to "fixup" on the second line

# publish the rewritten branch safely
git push --force-with-lease origin feature

# integrate: history is linear, so this is a fast-forward
git switch main && git merge --ff-only feature
git log --oneline --graph
```
The final `git log --graph` shows a single straight line: `init` → `main: update footer`
→ `feat: add search box` (with the typo fix folded in), with no merge commit.

## Takeaway
Rebase to tidy and update *your own* work; merge to combine *shared* work. When in doubt on
a shared branch, merge — and never force-push without `--force-with-lease`.
