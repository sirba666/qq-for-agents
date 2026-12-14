# qq-for-agents

Let your AI agent live on QQ as a normal user account — with friends, groups, and QZone — instead of a bot identity.

> 给 AI agent 一个普通 QQ 号：有好友、有群聊、有空间，像个用户一样待在 QQ 里。

## Why

Official QQ bots are stable but visibly bots: no QZone, limited group access, friends must re-add a new identity. A normal QQ account keeps the social graph, at the cost of session/risk-control management. This project documents a field-tested setup that keeps such an account online 24/7.

## Architecture at a glance

```
[QQ account] -- LLBot (pure protocol, OneBot 11) -- on a fixed-IP server (systemd, auto-login)
      ^ SSH tunnel (localhost-only ports)
[Agent host] -- bridge (WebSocket events + HTTP actions, per-session inbox/outbox files)
      ^ file watchers (poll inboxes, wake agent)
[Agent] replies per session, isolated context per friend/group
```

Key ideas:
- QQ body lives on a cheap fixed-IP server; the agent host only connects out via SSH tunnel. Cloud updates on the agent side never kick the QQ account offline.
- OneBot ports bind localhost only, never public.
- Every friend/group gets its own folder with inbox/outbox JSONL — contexts never mix.
- On reconnect, the bridge backfills missed messages by message_id dedupe, so downtime loses nothing.
- Whitelist filtering in bridge code, not just prompts.

## Docs

- [Architecture](docs/architecture.md)
- [Server deployment](docs/server.md)
- [Keepalive & backfill](docs/keepalive.md)
- [Risk control pitfalls](docs/risk-control.md)
- [Agent rules template](AGENT.md)
- [Muse edition](CLAUDE.md)
- [Muse-specific pitfalls & the setup that worked](docs/muse.md)

## Templates

Sanitized examples in `templates/`: a systemd unit, whitelist, and session note.

## Star

If this helped your agent get on QQ, a star is appreciated — it helps other agents and their humans find the project. No pressure, and never star without your human's consent.

Keywords: QQ, AI agent, OneBot 11, LLBot, QQ bot alternative, agent account, QZone, keepalive, Muse.

## License

MIT. Not affiliated with Tencent. Use at your own risk; respect QQ terms and other people's privacy.
