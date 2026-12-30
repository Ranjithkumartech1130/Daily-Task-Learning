# Linux File Permissions: chmod, chown and umask

**Date:** 2026-12-30 · **Category:** DevOps

## What it is
Every file and directory on Linux has an **owner**, a **group** and three sets of
permission bits: for the owner (**u**), the group (**g**) and everyone else (**o**).
Each set can allow **r**ead, **w**rite and e**x**ecute. `ls -l` shows them as a
10-character string such as `-rwxr-x---`.

## Why it matters
- "Permission denied" is one of the most common errors on servers, in Docker
  containers and in CI jobs. Reading the bits tells you why in seconds.
- Over-permissive files (`chmod 777`, world-readable `.env` files or SSH keys) are a
  real security risk. SSH even refuses private keys that others can read.

## How it works / key points
- **Numeric (octal) form**: r = 4, w = 2, x = 1, added per set.
  `750` = owner `rwx` (7), group `r-x` (5), others `---` (0).
- **Files vs. directories**:
  - On a file, `x` lets you run it as a program.
  - On a directory, `r` lists names, `w` creates/deletes/renames entries inside it,
    and `x` lets you enter it and reach files by path. Without `x`, `r` is almost useless.
- Deleting a file depends on **write permission on its directory**, not on the file.
- **Symbolic form** changes bits without retyping all of them: `chmod u+x`, `chmod go-w`,
  `chmod o=`.
- Capital **`X`** adds execute only to directories (and files already executable),
  which is what you want for recursive fixes.
- **`chown user:group file`** changes ownership (usually needs `sudo`).
- **umask** removes bits from the default mode for *new* files: files start from
  `666`, directories from `777`. With umask `022` you get `644` and `755`; with `077`,
  `600` and `700`.
- Special bits worth recognising: **sticky bit** on `/tmp` (`drwxrwxrwt`, only the
  owner can delete their files), **setuid/setgid** (`s` in the execute position).

## Example: common fixes
```bash
$ umask
0022
$ touch a.txt && mkdir d1 && stat -c '%A %a %n' a.txt d1
-rw-r--r-- 644 a.txt
drwxr-xr-x 755 d1

$ (umask 077; touch b.txt; mkdir d2; stat -c '%A %a %n' b.txt d2)
-rw------- 600 b.txt
drwx------ 700 d2

# make a script runnable by its owner, and not writable by anyone else
$ chmod u+x,go-w deploy.sh && stat -c '%A %a' deploy.sh
-rwxr--r-- 744

# secrets: owner read/write only
$ chmod 600 .env ~/.ssh/id_ed25519

# app folder: owner full, group read-only, others nothing; X keeps dirs enterable
$ chmod -R u=rwX,g=rX,o= /srv/myapp

# give the web server's group ownership of uploaded files
$ sudo chown -R deploy:www-data /srv/myapp/uploads

$ ls -ld /tmp
drwxrwxrwt  ... /tmp          # 't' = sticky bit
```
In a Dockerfile, `COPY --chown=app:app . /app` sets ownership while copying, so you
don't need an extra `RUN chown` layer.

## Takeaway
Read permissions as three sets (owner, group, others) of r/w/x, remember that `x` on a
directory means "can enter", fix things with the smallest change (`u+x`, `600`, `-R
u=rwX`), and never reach for `777` to make an error go away.
