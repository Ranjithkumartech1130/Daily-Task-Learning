# Safer Bash Scripts: `set -euo pipefail` and `trap`

**Date:** 2026-12-18 · **Category:** DevOps

## What it is
By default Bash keeps going after a command fails, treats unset variables as empty strings
and hides failures inside pipelines. "Strict mode" is a few lines at the top of a script
that make it stop on errors instead:
```bash
set -euo pipefail
```
`trap` lets you run cleanup code when the script exits, whether it succeeded or failed.

## Why it matters
Deploy scripts, CI steps and cron jobs often run unattended. A script that silently
continues after `cd /wrong/dir` failed, or that runs `rm -rf "$DIR/"` with an empty `$DIR`,
can do real damage. Strict mode turns those into loud, early failures.

## Key points
- `set -e`: exit as soon as a command returns non-zero. It is *not* applied to commands in
  `if` conditions or parts of `&&`/`||` lists, which is how you handle expected failures.
- `set -u`: using an unset variable is an error. Use `${VAR:-default}` for optional values
  and `${1:?message}` for required arguments.
- `set -o pipefail`: a pipeline fails if any command in it fails, not just the last one.
  Without it, `false | true` counts as success.
- Commands that "fail" normally (like `grep` finding no match, which returns 1) need
  `|| true` or an `if` so they don't stop the script.
- `trap cleanup EXIT` runs `cleanup` on every exit: normal end, `exit 1` or an error.
  Perfect for deleting temp files or releasing locks.
- `trap '...' ERR` can print where a failure happened using `$LINENO` and `$BASH_COMMAND`.
- Always quote variables (`"$src"`) and run `shellcheck` on scripts; it catches most mistakes.

## Example: a small backup script
```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage: ./backup.sh <source-dir> <dest-dir>
src="${1:?usage: backup.sh <source-dir> <dest-dir>}"
dest="${2:?usage: backup.sh <source-dir> <dest-dir>}"
log_level="${LOG_LEVEL:-info}"        # optional env var with a default

tmp="$(mktemp -d)"
cleanup() { rm -rf "$tmp"; }
trap cleanup EXIT                       # runs on success AND on failure
trap 'echo "error on line $LINENO: $BASH_COMMAND" >&2' ERR

[[ -d "$src" ]] || { echo "source not found: $src" >&2; exit 1; }
mkdir -p "$dest"

archive="$tmp/backup-$(date +%Y%m%d-%H%M%S).tar.gz"
tar -czf "$archive" -C "$src" .
count="$(tar -tzf "$archive" | grep -vc '/$' || true)"   # grep -c exits 1 on zero matches
mv "$archive" "$dest/"
echo "[$log_level] backed up $count files to $dest"
```
Running it:
```
$ ./backup.sh demo/src demo/out
[info] backed up 2 files to demo/out
$ ./backup.sh demo/missing demo/out      # exit code 1, temp dir still cleaned up
source not found: demo/missing
$ ./backup.sh                            # exit code 1
./backup.sh: line 5: 1: usage: backup.sh <source-dir> <dest-dir>
```
Quick check of `pipefail`:
```
$ bash -c 'false | true; echo $?'                   # 0
$ bash -c 'set -o pipefail; false | true; echo $?'  # 1
```

## Takeaway
Start every non-trivial Bash script with `set -euo pipefail`, quote your variables, give
optional values defaults, and use `trap ... EXIT` for cleanup. Handle expected failures
explicitly with `if` or `|| true` instead of letting errors pass silently.
