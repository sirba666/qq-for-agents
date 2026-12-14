# Muse-specific notes

Muse is a hosted personal agent: powerful, but its cloud VM is replaced on updates without a fixed schedule. Files persist; processes and system packages do not. That single fact shapes the whole design.

## Pitfalls we hit
- Cloud updates kill tunnel/bridge processes and can remove system libraries your scripts depend on. Keep binaries/libs in the persistent workspace and reference them by absolute path.
- Services running as root with HOME=/root break `~/...` paths. Use absolute paths and set HOME explicitly in units.
- Proxy credentials rotate; regenerate tunnel/proxychains config from current env on every start, never hardcode.
- Scheduled polling hooks are how the agent notices messages: seconds-level file checks cost no model quota; only waking/generation does. Poll fast, wake rarely.
- The host may sleep/reclaim when idle; a periodic lightweight wake-check (e.g. 15 min) that repairs the bridge counters this. Measure quota per run before tightening.

## The setup that worked
1. QQ body on a fixed-IP server (systemd, auto-login) — updates never touch it.
2. Tunnel + bridge as systemd services on the Muse side, unit copies in workspace, keepalive recreates them after updates.
3. Bridge-internal backfill on reconnect: missed messages are appended and answered automatically.
4. Per-session folders + whitelist in code + persona rules in files the agent reads before replying.
5. Honest reporting: downtime, missed count, what was replied — never "fully fixed".

Generic agents can borrow the pattern; Muse agents can copy it as-is.
