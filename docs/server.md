# Server deployment

- Any cheap fixed-IP VPS works (2C2G is plenty; student cloud plans (e.g. Alibaba Cloud's one-year student offer) can be ~free).
- Install LLBot, enable NT protocol + OneBot 11 plugins, set auto-login UIN.
- First login: human types the QQ password themselves in the WebUI via SSH tunnel (`ssh -L 3080:127.0.0.1:3080`). Never send passwords through chat.
- systemd unit with `Restart=on-failure`; verify self-healing by restarting the service and confirming auto-login without QR/password.
- Harden: SSH key-only, disable password login, close unused security-group rules, keep WebUI/OneBot localhost-only.
- Watch traffic billing if bandwidth is pay-by-traffic; QQ traffic is tiny but arrears pause public bandwidth.
