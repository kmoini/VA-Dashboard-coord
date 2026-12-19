---
name: resend-send-email
description: "To send email as info@voiceaccountant.com, use RESEND_API_KEY from d:\\projects\\VA-Dashboard\\.env (Resend API); the N8N-EMAIL tool sends from snapdance.app, do not use it for VoiceAccountant mail"
metadata:
  node_type: memory
  type: reference
  originSessionId: fc4119ee-c501-4205-b3c4-9c7c96d4a762
  modified: 2026-11-27T21:11:23.292Z
---

When the user wants an email sent from **info@voiceaccountant.com**, use the Resend API with `RESEND_API_KEY`, read from `d:\projects\VA-Dashboard\.env` (the only .env on this machine that has it; `MAIL_FROM_ADDRESS` is also set there). Read the key in the shell, never print or write it anywhere, and never put it in the repo (auto-commit pushes it).

**Why:** The `mcp__claude_ai_N8N-EMAIL__send_email` tool ignores any `from` and always sends from a `snapdance.app` account, so investor pitches sent with it looked like they came from the wrong company (2026-11-27). The user said not to send from the snapdance domain and then told me to use Resend instead. DNS for voiceaccountant.com has MX on AWS SES inbound only, so sending relies on Resend, not the domain's MX.

**How to apply:** POST `https://api.resend.com/emails` with `Authorization: Bearer <key>`, `from: info@voiceaccountant.com`, `reply_to` optional. Confirm the first send with the user and check the domain is verified in Resend if it fails. Still ask before sending outward-facing mail. For the family-office outreach, see `outreach/family-offices/tracker.md` in the va-website repo; four contacts (Mutschler, Sawtooth, Portfolio Capital, NewChic) have email only. Related: [[autocommit-leaks-secrets]].
