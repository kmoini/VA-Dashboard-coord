---
name: secret-transfer-browser-to-server
description: "How to move an API key from a signed-in web dashboard to a server .env without it ever being printed or written to a file (ego Node script + SSH stdin). Used for the Stripe test keys on pr, 2026-12-17."
metadata:
  node_type: memory
  type: reference
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-17T05:16:27.213Z
---

Owner rule for keys: never print or write a key into any file, log, commit or chat; only into the server's `.env`.
Working method (2026-12-17, Stripe test keys -> pr):
1. In an `ego-browser nodejs` round (Node runtime, can `await import('node:child_process')`), on the dashboard page
   install a hook in the page that captures what the page copies (override `navigator.clipboard.writeText/write` and
   `DataTransfer.prototype.setData`), then click the page's own "Copy" buttons. Read the captured values back into Node
   variables; print only `ok, length N`. Every snapshot printed goes through a redaction regex
   (`(sk|pk|rk)_(test|live)_...`, `whsec_...`, `secret=`).
2. Create anything that returns a one-time secret (e.g. a Stripe webhook endpoint's `whsec_`) through the provider API
   from the same Node round, using the key held in memory.
3. Spawn `C:/Program Files/PowerShell/7/pwsh.exe -NoProfile -File ~/.ssh/claude/connect.ps1 "<remote cmd>"` and write
   `KEY=value` lines to its stdin; the remote updater script validates prefixes, backs `.env` up (0600) and prints names
   and lengths only. Then clear the clipboard.
4. Verify with a read-only check that masks values (e.g. `billing:check-stripe` piped through sed for "ends …").
Do not read `~/.ssh/claude/ssh.env` (only connect.ps1 does). Related: [[pr-staging-box]], [[autocommit-leaks-secrets]].
