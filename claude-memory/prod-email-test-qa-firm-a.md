---
name: prod-email-test-qa-firm-a
description: "Production QA Firm A email tests (C211, 2026-12-18): which 'QA Client A' is safe to email, how a connected test mailbox behaves, what the 'Email sending' card really does."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-18T03:22:59.660Z
---

Done 2026-12-18 on production (my.voiceaccountant.com, QA Firm A, owner signed in himself): C211-01 and C211-03 both pass
(logged in `staging-retest.jsonl` with note "production", commit 4718f8a02). Mailbox connected for the test and disconnected
again (the disconnect also revokes the grant at Google).

- **Two clients are named "QA Client A" on production.** id 101 = `qa-client-a@example.com` (reserved test domain, safe).
  id 124 = a real-looking Gmail plus-address of someone else: never send anything to it. In the New invoice dialog the
  first "QA Client A" option is 101 (select value `101`).
- A recipient on a reserved domain is never delivered: with a connected account `ConnectedEmailService::captureForQa`
  writes the copy to `/qa/mail` (From = the connected mailbox, Mail type ConnectedEmailService) and sends nothing. So the
  invoice-email test needs only Settings > Integrations > **Email account** (person's own account), not the firm sender.
- **Settings > Integrations > "Email sending / Send emails from"**: clicking a radio only switches the panel and never
  persists (that is why it snapped back to VoiceAccountant). It saves only through that panel's own "Connect Google"
  (separate OAuth, also asks for calendar access, route `/settings/email-sending/connect/google`). Not needed for C211.
- "Send by email" is disabled until a mailbox is connected (the 2026-12-16 "blocked" result) and ALSO disabled for a client
  without an email (new UI shows "No client email on file."); the sentence "This client has no email address on file."
  is only reachable by a direct POST `/invoices/{id}/send-email` (flash error, invoice stays draft).
- New UI labels a sent, unpaid invoice "Unpaid" (tests.json says "Sent").
- Test mailbox = the owner's own Google test account (he picked it; ask again, do not use his main mailbox). The coord
  memory repo is public, so the address is not stored here.

**Why:** the next production email test should not re-discover the duplicate client or the card's behaviour.
**How to apply:** before emailing from production QA Firm A, read the client's email in the /clients list (must be example.com);
connect the mailbox only for the test and disconnect after. Related: [[pr-staging-box]], [[qa-local-intuit-run]].
