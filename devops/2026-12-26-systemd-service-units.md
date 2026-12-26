# Running an App as a systemd Service

**Date:** 2026-12-26 · **Category:** DevOps

## What it is
**systemd** is the init system and service manager on most modern Linux distributions
(Ubuntu, Debian, Fedora, RHEL). A **unit file** describes a service: what command to run,
as which user, when to start it and what to do if it crashes. `systemctl` controls
services and `journalctl` reads their logs.

## Why it matters
- Running `python app.py &` in an SSH session dies when you log out and never restarts
  after a crash or reboot.
- systemd gives you auto-start on boot, automatic restarts, central logging and resource
  limits with a few lines of config: no extra process manager needed on a plain VM.
- It is what you meet on any cloud VM, and the same ideas (restart policies, health,
  env vars) carry over to containers.

## Key points
- Custom units go in `/etc/systemd/system/<name>.service`.
- `[Unit]`: description and ordering (`After=network-online.target`).
- `[Service]`: `ExecStart` (absolute path!), `User`, `WorkingDirectory`, `Environment` or
  `EnvironmentFile`, `Restart=on-failure`, `RestartSec`.
- `[Install]`: `WantedBy=multi-user.target` makes `enable` start it at boot.
- After editing a unit, run `systemctl daemon-reload` so systemd re-reads it.
- `enable` = start at boot; `start` = start now; `enable --now` does both.
- Output written to stdout/stderr goes to the journal automatically; no log files to rotate.
- Hardening options such as `NoNewPrivileges=true` and `ProtectSystem=full` cut what a
  compromised service can do.

## Example: a FastAPI app on a VM
`/etc/systemd/system/myapi.service`:
```ini
[Unit]
Description=My FastAPI service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapi
Group=myapi
WorkingDirectory=/opt/myapi
EnvironmentFile=/etc/myapi/env
ExecStart=/opt/myapi/.venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```
Commands:
```bash
sudo useradd --system --no-create-home myapi         # dedicated non-root user
sudo systemctl daemon-reload                          # pick up the new unit
sudo systemctl enable --now myapi                     # start now and at every boot
systemctl status myapi                                # state, PID, last log lines
journalctl -u myapi -f                                # follow logs
journalctl -u myapi --since "1 hour ago"              # recent logs only
sudo systemctl restart myapi                          # after deploying new code
systemd-analyze verify /etc/systemd/system/myapi.service   # check the unit for errors
```
`/etc/myapi/env` holds lines like `DATABASE_URL=...`; make it readable only by root and the
service user (`chmod 640`) so secrets stay out of the unit file.

## Takeaway
On a plain Linux server, don't babysit processes by hand: write a unit file with a
dedicated user, `Restart=on-failure` and an `EnvironmentFile`, then manage it with
`systemctl` and read logs with `journalctl -u`.
