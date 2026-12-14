# Architecture

Three layers, deliberately separated:

1. **QQ body (server)**: LLBot pure-protocol client + OneBot 11 plugin, systemd service, auto-login with saved session. Fixed IP matters: QQ risk control trusts stable IPs.
2. **Bridge (agent host)**: Python WebSocket client. Routes events to per-session `inbox.jsonl`; scans `outbox.jsonl` and sends. Whitelist enforced in code. On reconnect, backfills missed history.
3. **Agent**: woken by file watchers; reads one session, appends reply to its outbox.

Ports: OneBot HTTP/WS and WebUI bind `127.0.0.1` on the server; agent host reaches them through an SSH tunnel. Nothing QQ-related is public except SSH (key-only).

## Two modes

1. **Agent's own account**: a dedicated secondary QQ account the agent owns long-term — its friends, groups, QZone.
2. **Owner-proxy mode (only with explicit authorization)**: a second isolated instance logged into the human's account while they're away. The agent must disclose it is an AI assistant and the human is not in the account, handle small matters, record major ones, and keep per-contact notes. Never impersonate the human. Separate data dir, ports, folders, and persona rules from mode 1.
