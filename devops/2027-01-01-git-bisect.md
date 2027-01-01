# git bisect: Finding the Commit That Broke Things

**Date:** 2027-01-01 · **Category:** DevOps

## What it is
`git bisect` finds the first commit that introduced a bug by **binary search**
through history. You mark one commit as **good** (bug absent) and one as **bad**
(bug present); Git checks out the middle commit, you test it, and it halves the range
each time until one commit is left.

## Why it matters
- Searching 1,000 commits takes about 10 tests instead of reading every diff.
- It answers "when did this start?" with a specific commit, author and diff, which
  is usually the fastest path to the fix.
- With `git bisect run`, a script does the testing for you.

## How it works
1. `git bisect start`
2. `git bisect bad` (current commit has the bug) and `git bisect good <commit-or-tag>`
   (an older commit that worked), or in one line: `git bisect start <bad> <good>`.
3. Git checks out a commit in the middle. Test it, then type `git bisect good` or
   `git bisect bad`. Use `git bisect skip` if that commit can't be tested (e.g. it
   doesn't build).
4. Repeat until Git prints `<sha> is the first bad commit`.
5. `git bisect reset` returns you to the branch you started from.

Automated: `git bisect run <command>`. Exit code `0` = good, `1`–`127` = bad
(except `125`, which means skip).

## Example: automating the search
A test script that fails when `add()` is wrong:
```bash
#!/usr/bin/env bash
# test_add.sh  (keep it outside the history being tested, or untracked)
python3 -B -c "from calc import add; assert add(2, 3) == 5"
```
Run the search across the last 15 commits:
```bash
chmod +x test_add.sh
git bisect start HEAD HEAD~15     # bad = HEAD, good = 15 commits back
git bisect run ./test_add.sh
git bisect reset
```
Output (shortened):
```
Bisecting: 7 revisions left to test after this (roughly 3 steps)
Bisecting: 3 revisions left to test after this (roughly 2 steps)
Bisecting: 1 revision left to test after this (roughly 1 step)
Bisecting: 0 revisions left to test after this (roughly 0 steps)
3b380be... is the first bad commit
    commit 11
```
Note the `-B` flag: it stops Python writing `.pyc` cache files. In a quick test
without it, a stale cached `calc.pyc` made every commit look the same and bisect
blamed the wrong one. The test must really reflect each checked-out commit.

Useful extras: `git bisect log` shows the decisions so far, and
`git bisect visualize` (or `view`) shows the remaining range.

## Takeaway
When a bug appeared "sometime recently", don't read diffs one by one: find one good
and one bad commit, write a small script that exits non-zero on the bug, and let
`git bisect run` pinpoint the culprit in a handful of steps.
