# Linux Operations Runbook

The pre-check command sheet I ran at the start of maintenance windows on
production and non-production Linux servers, before the team proceeded
with patching. One question per server: is it healthy and ready for the
window? Anything outside the normal range was reported to the team lead
and that server did not proceed until it was looked at.

## Group 1: Right server, right time?

| Command | Why | Good | Bad |
|---|---|---|---|
| `hostname` | Confirm you are on the correct server. The most dangerous mistake is working on prod instead of non-prod. | Matches the window list | Mismatch: stop, do not proceed |
| `date` | Every check goes in the ticket with a time. A wrong clock means logs and schedules cannot be trusted. | Matches window time | Wrong time: flag it |
| `uptime` | How long the server has been up, plus load average. | Long uptime, low load | Minutes only (just rebooted) or sustained high load: flag it |

## Group 2: Room and strength?

| Command | Why | Good | Bad |
|---|---|---|---|
| `df -h` | Disk space, human-readable. Patching needs free space; a full disk also stops applications and logs. | Root filesystem well below 85–90% | 95–100%: stop and report. Never patch a full disk |
| `free -m` | Memory in MB, used vs available. | Healthy available memory | Almost zero available: flag it |
| `top` | Live CPU/memory view and the top processes. | CPU mostly idle | One process pinned at very high CPU: note name/PID, escalate |

## Group 3: Is everything running that should be?

| Command | Why | Good | Bad |
|---|---|---|---|
| `ps -ef` | Every running process, full detail. Confirms application processes are up. Snapshot; `top` is the live view. | Expected processes present | Missing application process: report |
| `systemctl --failed` | Lists only failed services. | `0 loaded units listed` | Any failed service: investigate, escalate if app/database |
| `systemctl status <service>` | Detail on one service, including recent log lines. | `active (running)` | `failed` / `inactive (dead)`: report with log detail |

## Group 4: What has already gone wrong?

| Command | Why | Bad signs |
|---|---|---|
| `dmesg \| tail` | Last kernel messages: hardware-level problems normal checks hide. | I/O errors, OOM kills, filesystem errors |
| `tail -100 /var/log/messages` | Recent system log: service starts/stops, errors, warnings. | Repeated errors for the same service: copy into ticket, escalate before patching |

## Escalation rules I worked to

- Wrong hostname: stop immediately, touch nothing.
- Disk above threshold: no patching on that server; cleanup or expansion
  is a separate task.
- Unexpected reboot (uptime in minutes): flag it, check `dmesg` and
  `/var/log/messages` for the reason before any window work.
- Runaway process: note PID and name from `ps -ef`, escalate. Never kill
  a production process on your own call.
- Every check and its output recorded in the change ticket.

## Linux notes

Day-to-day operations notes from my own practice: file operations,
users and groups, permissions (`chmod` numeric modes), package
management with `yum`, and service management. See
[linux-basics.md](linux-basics.md).
