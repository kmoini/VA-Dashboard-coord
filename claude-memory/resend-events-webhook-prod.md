---
name: resend-events-webhook-prod
description: "Production Resend bounce/complaint webhook (TQ8) is already set up: endpoint + secret verified 2026-12-18; do not add a second endpoint. How it was checked without printing the secret."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-25T16:08:09.466Z
---

Checked 2026-12-18 (owner asked to "add the endpoint and copy its secret"): in the Resend dashboard (team
`homeleaderrealty`, the owner signs in himself, I never type the password) the endpoint
`https://my.voiceaccountant.com/webhooks/resend/events` ALREADY existed (enabled, ~4 months old, listening for exactly
`email.bounced` and `email.complained`, recent deliveries all "Success"). Its signing secret equals production
`RESEND_EVENTS_WEBHOOK_SECRET` (compared in memory over SSH stdin: MATCH) and differs from `RESEND_WEBHOOK_SECRET`
(the inbound endpoint's). `MAIL_MAILER=resend` on production. So nothing was changed and no `config:clear` was run;
a second endpoint to the same URL would double-deliver and bring a second secret.

**Plan (owner, 2026-12-25):** this team is on Resend's basic paid plan. Do not raise "upgrade the plan" again. The "daily
email sending quota" refusals of 2026-12-15..17 (QA burst) have not recurred; queued mail now waits out a quota refusal
(`QuotaAwareSendQueuedMailable`, alert `mail_quota_reached`).

**Why:** the TQ8 text in docs/ops/OWNER-DECISIONS-PENDING.md reads as a to-do, but the setup was done earlier.
**How to apply:** before creating any provider endpoint/secret, list what exists first. Compare secrets with the
method of [[secret-transfer-browser-to-server]] (page's own Copy button, clipboard hook, SSH stdin to a remote PHP that
prints only MATCH/DIFFERENT). Production app = `~/websites/my.voiceaccountant.com`, config IS cached there (run
`config:cache` again after any `config:clear`). PHP `-r` via `php -r "$(echo B64 | base64 -d)"` works, but use `#` as the
regex delimiter (a `/…\/…/` pattern gave "Internal error" through that path).
