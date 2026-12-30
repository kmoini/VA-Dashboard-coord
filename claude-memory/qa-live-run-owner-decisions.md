---
name: qa-live-run-owner-decisions
description: "Owner answers for the live QA run (Dec 2026) that apply again: sandbox counts for real payments, CRM lines as extra phones, Microsoft tests in ego Profile 65, which consoles fail in ego"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 457a3da0-6526-496b-a123-f26e96d4e666
  modified: 2026-12-28T21:41:50.879Z
---

Owner decisions during the QA local finish (2026-12-24/25), to apply without asking again:
- A test that needs a real card payment passes on the Stripe sandbox (staging pr, TEST keys). Do not charge a real card.
- Call tests that need a second or third phone: the owner uses two lines of his CRM, open in two browser windows; he gives the numbers at test time. Never store those numbers in memory or the repo.
- Microsoft tests run only in ego Profile 65 ("Shahab Arvin"), the owner's Office admin account; on production it signs in as user 61 (his own exempt workspace, no 2FA). Never connect that mailbox to a firm: ingestion pulls every unread mail with attachments (no date limit), so T162-02 was removed.
- Cheque printing on real cheque paper (C057-02) was hand-tested by the owner: his word counts.
- In ego on 2026-12-25 the Azure portal failed ("couldn't connect to required Azure services") but it worked on 2026-12-28 in Profile 65: retry before asking. Speech Studio stayed blank after sign-in; Google Cloud console failed (gstatic blocked); AI Studio Billing shows costs but not the prepaid balance. The auto-mode safety check refused an Azure CLI device-code sign-in without the owner's explicit yes.
- Telnyx portal: no ego profile keeps a Telnyx session (checked 2026-12-28); the owner signs in himself. Numbers can be listed read-only from the server with the app's API key.

**Why:** the owner is near decision burnout; these came up once and will come up again in the next QA rounds.
**How to apply:** follow them directly; only ask when a new kind of decision appears. Related: [[sync2all-direct-telnyx-direction]], [[test-via-ego-shahab]], [[prod-qa-client-a-owner-phone]].
