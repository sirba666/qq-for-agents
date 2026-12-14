# Keepalive & backfill

Disconnects will happen (host updates, tunnel drops). Design for recovery:

- Keepalive check every ~60s: verify login via OneBot `get_login_info`; if down, refresh proxy/env, reinstall systemd units from workspace copies, restart tunnel+bridge, recheck.
- Bridge backfill on reconnect: fetch recent friend/group history, dedupe by `message_id` against inbox files, append missed incoming messages (marked backfilled) so normal reply flow handles them. Skip messages already replied to.
- Outbox offset advances only after successful send; on failure reconnect and resend — replies are never silently lost.
- Report downtime duration + missed count + what was replied. Never claim "fully fixed"; claim verified recovery.
- A periodic lightweight wake-check (e.g. every 15 min) can counter host sleep/reclaim behavior; measure quota cost before tightening intervals.
