---
name: pr-staging-box
description: "pr.voiceaccountant.com staging: since 2026-12-17 runs main with Stripe TEST keys (VA sandbox), own DB, NO cron/worker; QA helper scripts in ~/bin (incl. signed QA text/call helpers, D1); parked mobile-directory jobs. READ before using pr."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-18T03:30:22.877Z
---

`pr.voiceaccountant.com` = staging on the same cPanel box as production (user `hlrihub`), app root = docroot
`~/websites/pr.voiceaccountant.com` (root `.htaccess` rewrites into `public/`). Own Postgres DB `va_dashboard_pr`
(safe to migrate). `.env` uses CRLF line endings. SSH: `pwsh ~/.ssh/claude/connect.ps1 "<cmd>"` (plink; stdin is
forwarded, so a secret can be piped in without appearing in any command line).

**State since 2026-12-17 (Stripe staging QA run, owner's request):**
- Branch **main** (was dev). Deploy = `git fetch && git checkout main && git pull && composer install --no-dev
  --optimize-autoloader --no-interaction && npm ci && npm run build && php artisan migrate --force && optimize:clear &&
  config:cache && queue:restart`, long steps under nohup. Never `route:cache`.
- Migration trap seen: the DB was months behind and old `AiPrompt` activity_logs rows broke an old fixed-list CHECK
  migration; fix = rename those rows to `User`, migrate, rename back (see [[activity-log-entity-type-trap]]).
- Stripe TEST keys of the VA **sandbox** `acct_1UjwlFGmimoxyRhg` (full-access "Secret key" row), webhook
  `we_1UnVv3GmimoxyRhgMviI4SlV` -> pr `/stripe/webhook`, 19 events. Test prices made by `plans:sync-stripe`.
  `billing:check-stripe` = ready in test mode. Switches set to match prod: BILLING_PLAN_VERSIONS, BILLING_PLAN_GATES,
  BILLING_CARD_TRIAL, AI_CREDITS_GRANTS = true; AI_CREDITS_ENFORCE off. `.env` backups in `~/env-backups/`.
- **No cron and no queue worker for pr.** Run jobs by hand with `~/bin/pr-qa-queue.sh` (runs only mail + sample-data
  jobs; parks everything else on queue `parked-qa`, incl. RegisterFirmInMobileDirectoryJob, which would reach the REAL
  mobile directory). MAIL_HOST is empty, so mail to real addresses cannot leave pr; QA mail (example.com) is kept in
  table `qa_mail_log`.
- Helpers: `~/bin/pr-qa-state.php firm <uuid> [tables]|mail <id>|events`, `~/bin/pr-stripe.php '<php code>'`
  ($s = StripeClient with the test key, refuses a non-test key), `~/bin/set-stripe-test-env.php` (writes the 3 Stripe
  test values from stdin, never prints them), `~/bin/pr-qa-mkfirms.php` (QA firms C-G + Stripe test clocks).
- QA accounts from `qa:test-accounts` (passwords only in the session). QA Firm A billing exempt was turned OFF for
  payment tests; extra firms C, D, E, F, G and a referred firm R exist; Stripe test clocks attach to D/E, F/G, B, R.
- Results: va-dashboard2 `docs/qa/live-run/results/slice-stripe-staging.jsonl` (26 STRIPE_TEST ids, done 2026-12-17);
  retests after fixes in `staging-retest.jsonl` (by local-staging, 12 passed 2026-12-17, shots `shots/<tid>.png`).
- The web AI Assistant chat is a QUEUED turn (`App\Jobs\RunAssistantTurn` on queue `mobile-sync`): on pr it only answers
  after `~/bin/pr-qa-turns.sh` (runs only those turns, parks the rest of mobile-sync). MOBILE_INBOUND_SECRET is NOT set
  on pr, so `/webhook/bookkeeper/*` answers 503 there (T078-01 was run through the controller in-process).
- Browser profiles: one profile = one pr session, shared by every session using it. Before signing in or out on pr,
  run `listTaskSpaces()`: other QA sessions use Profile 54 and 63 on pr (spaces `local27-*`, 2026-12-17); signing in
  there logs them out. Use a profile nobody else is on (Profile 57 was free and clean for pr). Profile 54 is also
  the owner's platform-admin session on production: never sign a QA account into production there.
- A firm on hold (dunning day 15+ or cancelled for non-payment) gets /notifications/recent redirected to /billing,
  so its bell never loads (seen in the T025-02 retest, 2026-12-17).
- Since 2026-12-17 evening `FEATURES_SAMEBOOKS=true` on pr (as prod; `SAMEBOOKS_STRIPE_TAX` unset). Switch flags with
  `php ~/bin/pr-set-flag.php KEY true|false|unset` (allow-list, .env backup) + `config:cache`.
- Other sessions' mail jobs sit in `default` too: `~/bin/pr-qa-runjob.sh <job ids>` runs only the named mail jobs
  (pr-qa-queue.sh runs everyone's). mail driver = smtp, empty host; website-form copy to info@ and Teams do not leave.
- QA data added 2026-12-17: no-email user 31 'QA Phone Only' in Firm A (users.email is NOT NULL + unique, so only ONE
  '' user can exist); SameBooks workspace 'QA SameBooks (QA)' (qa-sb-owner@example.com, user 32) with seeded payments,
  credit requests, trials; a finished practice migration; test call + SMS 176 in Firm A. A practice SameBooks run can
  be driven end to end on pr from `tests/Fixtures/SameBooks/basic/plan.json` (no Intuit).
- Platform-admin tests: give qa-b-admin the role only for the batch, then `php artisan platform:admin
  qa-b-admin@example.com --revoke` (restores super_admin). "View as" queues a SupportAccessStartedMail to the firm owner.

- **QA text log (D1, 2026-12-17)**: `QA_TEXT_INBOUND_SECRET` is set in pr's .env only (made on the server, never
  printed). Helpers: `php ~/bin/pr-qa-inbound.php '<json>'` (signs from .env, hides turn URLs), `pr-qa-turn.php <log id>
  '<words>'` (`@code`/`@wrongcode` read the texted code server-side), `pr-qa-texts.php [since] [digits]`, `pr-qa-code.php
  <digits>` (code only, for browser scripts; never log it), `pr-qa-runvoice.sh` (runs only QA Firm A/C voice+SMS jobs).
  Test data: ONLY the shared pool number +16045550100 (QA Firm A's fictional own number +16045550111 was removed
  2026-12-18, production has no firm numbers; since 2691e044 the shared number works with purchase off,
  SMS_SHARED_NUMBER_ALWAYS default on). A bare "yes" on the shared number is a consent keyword, so the AI's own
  "say yes or no" cannot be answered there (C013-03 open). Phones: QA Portal A now +16045550129 (earlier 0123, 0128),
  qa-a-admin +16045550124, qa-c-admin +16045550126, QA Phone Only +16045550133, qa-pt-portal +16045550152,
  +16045550127 and 0128 sit on the call DNC list (a number put on calls_only blocks the code text of a call: use a
  fresh number for call tests). QA Firm A billing exempt is ON (/qa/texts needs it); its calling hours 08:00-21:00.
  /auth/phone allows 5 code requests a minute per IP: space them. `/qa/texts/{id}` shows a call's turn URL (token):
  never screenshot it. The signed inbound text takes `media` samples (receipt.jpg, statement.pdf, big.pdf, program.exe..).
- **New UI + credits on pr (2026-12-18)**: pr now runs the new UI like prod (`FEATURES_NEW_UI=true`, `NEW_UI_FIRMS=*`;
  before that I tested the OLD UI by mistake) and `AI_CREDITS_ENFORCE=true` (prod true since 2026-12-14; with it off a
  zero-credit book keeps working). ego in the new UI: a welcome tour dialog (Skip) and a setup dialog (Finish later) cover
  pages on first visit; guest code boxes are `input[aria-label="Digit N"]`; the credit banner is cached 60 s per viewer
  and follows the DEFAULT book (set one on Billing) unless a client is picked; Documents has two "Batch upload" buttons.
  No cron/worker: `ai:credits-reconcile` = the hourly catch-up, `billing:daily --only=reminders|late-cancels`, queued
  reading jobs (ExtractDocumentTransactionsJob, CheckBookCredits) and RunAssistantTurn must be run by hand on isolated queues.
  Stripe test clocks do not move the app's own clock (BillingReminders::run($now) takes a date; a cancelled trial stays
  "live" in the app until its period end).
- QA Pay firms (billing ON, not exempt, 2026-12-18): qa-p{h,i,j,k,l,m,n,o,p,s,t,u}-admin@example.com (trial / late cancel /
  prepaid-card / Starter 1 book / Starter 2 books + qa-pt-portal@example.com / trial already used). Passwords only in
  the session. Prepaid test card 5105 1051 0510 5100. pr is on main 03258830b (2026-12-18 02:05): a refused prepaid trial
  now stays cancelled, gets no credits (held in trial_credit_holds until the card check passes) and loses access;
  `php artisan billing:settle-refused-trials [--dry-run]` was run once (fixed firm M). Texted (MMS) files show in the
  staff thread (/messages/{id}/media/{n}); since deploy 19 (owner, 2026-12-18, commit 3dd44b2f2) a refused file also gets a line under the message saying it was refused and why (C285-02 closed, nothing left to ask).

Wired 2026-12-18: QuickBooks connect on pr works (the pr callback is in the VoiceAccountant Intuit app's Development redirect URIs; sandbox companies only) and SameBooks has its Development keys in pr's .env (set through ~/bin/pr-set-samebooks-env.php, never printed; callback registered in the SameBooks Intuit app). QA Firm B on pr is on Pro now (was Starter). Run SameBooks jobs by hand: `php artisan queue:work database --queue=samebooks --stop-when-empty --tries=1` (check the job is yours first). Still not wired on pr: Facebook OAuth, SMS invite links (hardcoded prod), Community.
Related: [[deploy-process]], [[go-live-stripe-telnyx-2026-12]], [[secret-transfer-browser-to-server]].
