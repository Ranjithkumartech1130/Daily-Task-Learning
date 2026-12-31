# SSH Keys, ssh-agent and ~/.ssh/config

**Date:** 2026-12-31 · **Category:** DevOps

## What it is
SSH logs you into remote machines (and Git hosts) using a **key pair**: a private
key that stays on your laptop and a public key you copy to the server. The server
checks that you hold the private key without it ever leaving your machine.
**ssh-agent** keeps unlocked keys in memory, and **`~/.ssh/config`** stores
per-host settings so long commands become `ssh web1`.

## Why it matters
Passwords over SSH can be brute-forced and are a pain to rotate. Keys are stronger,
can be revoked one by one, and are required by most cloud VMs and Git hosting.
A tidy config saves typing and avoids "wrong key / too many authentication
failures" errors.

## Key points
- Prefer **Ed25519** keys: short, fast and secure. Use RSA (3072+ bits) only for
  very old systems.
- Protect the private key with a **passphrase**; the agent means you type it once
  per session.
- Permissions matter: `~/.ssh` should be `700`, private keys `600`. SSH refuses
  keys that others can read.
- `authorized_keys` on the server lists allowed public keys, one per line.
- Use a **separate key per purpose** (work, personal GitHub, CI deploy key), so
  one leak doesn't expose everything.
- Server side: after keys work, set `PasswordAuthentication no` and
  `PermitRootLogin no` in `sshd_config`, then reload sshd (keep your current session
  open while testing).
- Use `ProxyJump` to reach private servers through a bastion host instead of
  copying keys onto the bastion. Avoid agent forwarding to untrusted hosts.

## Example
```bash
# 1. Create a key (you'll be asked for a passphrase)
ssh-keygen -t ed25519 -C "ranjith@laptop" -f ~/.ssh/id_ed25519_work

# 2. Copy the public key to a server (appends to ~/.ssh/authorized_keys there)
ssh-copy-id -i ~/.ssh/id_ed25519_work.pub ubuntu@203.0.113.10

# 3. Load it into the agent for this session
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_work
ssh-add -l                       # list loaded keys

# 4. Fix permissions if SSH complains
chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519_work
```
`~/.ssh/config`:
```
Host bastion
    HostName 203.0.113.10
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

Host web1
    HostName 10.0.2.15          # private IP, only reachable via the bastion
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
    ProxyJump bastion

Host github.com
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes
```
Now `ssh web1` hops through the bastion automatically, `scp app.tar.gz web1:/tmp/`
works the same way, and `ssh -T git@github.com` tests your GitHub key.
`IdentitiesOnly yes` makes SSH offer only the listed key, which avoids the
"Too many authentication failures" error when the agent holds many keys.
Debug a failing login with `ssh -v web1`.

## Takeaway
Use Ed25519 keys with a passphrase, let ssh-agent remember them, and put every
host in `~/.ssh/config` with `IdentitiesOnly` and `ProxyJump`. Then turn off
password logins on the server.
