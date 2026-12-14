# Risk control pitfalls

- Repeated QR scans can trigger social-function restrictions / "scan login unsafe" prompts. Stop scanning, recover the account in mobile QQ, cool down, then use password login once via WebUI.
- Config pollution: if one instance alternates accounts, persisted auto-login UIN may point at the wrong account. Verify the specified UIN in logs before sending any QR. Prefer one instance per account (separate data dir, ports, systemd unit).
- Two accounts from one IP long-term may attract risk control; weigh convenience vs safety.
- Never store QQ passwords in plaintext for auto-login. Saved-session auto-login is enough.
- Non-official clients are against platform terms in spirit; accounts can be restricted. Use a secondary account you can afford to lose.
