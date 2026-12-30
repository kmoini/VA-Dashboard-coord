---
name: recheck-provider-before-paid-submit
description: "Several local Claude sessions run at once and share ego-browser spaces and provider accounts: re-read the provider's live list right before any paid submit; never resume another session's agent-owned ego space."
metadata:
  node_type: memory
  type: feedback
  originSessionId: b4ffd817-f275-427f-ba82-328aca8b3164
  modified: 2026-12-08T02:51:23.268Z
---

2026-12-08: a cloud handover asked this session to register Twilio + Telnyx 10DLC. Another local session (shown idle in ListAgents) had registered the Twilio brand and campaign about 10 minutes earlier, in ego space 75, which this session had also resumed (ownership "agent" lets any session resume it; the other session then closed it). A first page read missed the table rows and looked empty. A second read right before submitting showed the existing brand and campaign, so no duplicate fee was paid.

**Why:** paid registrations (10DLC fees, Stripe, phone numbers) cannot be undone, and handover notes go stale within minutes when two sessions work on the same list.

**How to apply:** immediately before any paid or outward-facing submit, list the provider's current records (API, or a full table read after it has loaded) and `git fetch` the notes; check `ListAgents` for other local sessions; open your own ego space in the same profile instead of resuming one another session created; afterwards record the result in the repo and send a short FYI to the other local sessions. Related: [[go-live-stripe-telnyx-2026-12]], [[relayed-approval-needs-user-words]].
