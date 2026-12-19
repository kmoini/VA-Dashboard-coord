---
name: outreach-needs-approval
description: "Never send outreach or bulk email (investors, family offices, partners) without the user approving the draft and the exact recipient list first"
metadata:
  node_type: memory
  type: feedback
  originSessionId: df980c04-9ca8-42dc-b297-67e231035076
  modified: 2026-12-10T22:15:11.710Z
---

Never send outreach email (investor, family-office, partner, cold or follow-up) until the user has approved both the draft text and the recipient list in that conversation. Show the list and wait.

**Why:** On 2026-11-28 a session batch-emailed 119 family offices from info@voiceaccountant.com via Resend, plus ~15 individual investor emails, and on 2026-12-10 the user could not tell whether it had happened ("DID YOU MESSAGE FAMILY OFFICE IN THIS LIST?"). Sends are irreversible and go out under the company address.

**How to apply:** Before any Resend, Gmail, Outlook or N8N-EMAIL send to external recipients, post the draft and recipients, then wait for an explicit yes. Keep a send log file (recipient, time, message id) and tell the user where it is. Related: [[reference_resend-send-email]].
