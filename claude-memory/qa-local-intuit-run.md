---
name: qa-local-intuit-run
description: "How the owner's local QA run did Intuit-sandbox and platform-admin tests on production (ego profile 54, View-as), and what must NOT be done on production (live Stripe, sign-ups, SameBooks env)"
metadata:
  node_type: memory
  type: reference
  originSessionId: b687252b-dc17-455c-9162-ae7aa83e7eb5
  modified: 2026-12-17T19:56:19.041Z
---

Done 2026-12-17 (slices admin-local 59 tests, local-27 27 tests; results in the dashboard repo `docs/qa/live-run/results/slice-*.jsonl`, logs `docs/ops/progress/qa-live-admin-local.md` / `qa-live-local-27.md`).

**Technique that worked (Intuit + app session in one browser):** ego profile 54 (the owner's Gmail profile) is already signed in to Intuit's sandbox and is the platform-admin session on my.voiceaccountant.com. From it: operator chip -> Firms -> "View as" QA Firm A, then a throwaway client of that firm (own "QA Local<N> ..." client) for firm-side Intuit tests (Connect, Disconnect, link a QuickBooks company to an owner company, send, resend). For owner-side tests use the chip's Clients tab -> "Workspace" (logs in as that client's own login, even an "invited" one; no password needed). Exit impersonation when done. Intuit pages: company chooser lists only "Sandbox Company ..." names; to revoke the app inside QuickBooks: App Store account menu -> My integrations -> VoiceAccountant -> Disconnect. QuickBooks Online expenses open at `sandbox.qbo.intuit.com/app/expense?txnId=<id>` (attachments list under the form); the company chooser is `accounts.intuit.com/app/sign-in?...SELECT_QBO_REALM`.

**Do not, on production:**
- Stripe keys are LIVE: a discount code or plan made in the admin is mirrored into the live Stripe account (DiscountStripeSync, PlanStripeSync) and checkout makes live sessions; the live account is the City Design entity. Tests T012-01, T026-01, T120-01 (codes, free-plan link, trial codes with throwaway sign-ups) belong on the staging box (pr, Stripe test mode).
- No throwaway firm sign-ups on production without the owner's yes (T060-01 refused by the auto-mode classifier; same for T012/T026/T120).
- SameBooks on production uses Intuit PRODUCTION (config samebooks.intuit.environment); a sandbox company cannot be connected there (T139-02 blocked).
- Do not re-authorize the GB (da3d) and AU (313b) sandbox companies: they are the team's personal test workspaces' connections (no free UK/AU sandbox company exists; the Intuit developer sandbox page does not open for this login).

**Facts that cost time:** ego `page.evaluate` times out after 15 s (start long fetches without awaiting, poll later); uploads from this PC to production run 75-400 KB/s (a 21 MB attach takes 1-2 min before the 422 'must not be greater than 20480 kilobytes'); unauthenticated POSTs over ~2 MB get 413 on /login (harmless, the attachment route takes 19 MB); the watcher `quickbooks:watch-deletions` runs every 15 minutes; server clock runs ~35 s behind the PC; a company/header filter set in Record Keeping persists in the session and hides other companies' entries (reset to "All companies" before approving).

Related: [[qa-two-roles-ego]], [[go-live-stripe-telnyx-2026-12]].

**Owner decisions 2026-12-17 (follow without asking again):**
- Tests that touch Stripe or need throwaway sign-ups (T012-01, T026-01, T120-01, T060-01) run on staging pr (Stripe TEST), never on production. On pr no QA account is platform admin: for those four tests the owner said yes (2026-12-17) to `php artisan platform:admin qa-b-admin@example.com` on pr, revoked with `--revoke` right after (done, platform_admin back to 0 users). He said yes again the same evening for the T012-01/T120-01 retests (same grant, revoke after). Any other use: ask him again.
- T120-01 product rule (owner 2026-12-17): a trial code's extra days DO lengthen the card trial (built in be99e607, CardTrial::daysFor). va_restore_test on the production Postgres: the owner drops it himself; do not drop it or ask again.
- Staging tricks that worked: throwaway sign-ups in ego profile 63 with @example.com addresses, verification link read from the `qa_mail_log` table into a temp file the browser script opens and deletes; Stripe embedded checkout (TEST MODE) filled through a subtree snapshot of its iframe (test card 4242...). A private offer link `/offer/<token>` is a key: pass it inside ONE ego script from the admin space to the sign-up space, never print it, delete any screenshot that shows it.
- Never publish the QA catalog artifact from this kind of session: commit results only; the catalog is published from the other session.
- T163-02 is checked the morning after the nightly history run (03:00 read, 03:40 report).
- If a login page appears in the browser: hand the space to the owner (task.handOff), ask him to sign in, then continue.
- Postgres on the production server is NOT managed by cPanel (UAPI: 'This server does not support this functionality'); roles are only postgres (superuser) and the app role (no CREATEDB). A scratch DB needs root: `sudo -u postgres createdb -O <app role> va_restore_test` (as was done for va_dashboard_gate, docs/CI-GATE-STAGING.md).

**Update 2026-12-18 (local-e run, TRIAGE-3 section E):**
- The Intuit sign-in expires about daily: a password page appeared ~00:30Z. Do not type it: open a separate ego space on Profile 54 at the Intuit company chooser (`accounts.intuit.com/app/sign-in?...SELECT_QBO_REALM`), `task.handOff()` it, tell the owner; he signs in and hands it back. The chooser then lists every sandbox company; `Sandbox Company US bc37` is connected to nothing (the spare).
- A production View-as (support session) cannot invite team members or change sign-in/security: 403 "Not available in a support session". A real second member needs the firm admin's own login or a new firm.
- pr: QuickBooks connect ends at Intuit "VoiceAccountant didn't connect" (pr's redirect URI is not registered in the Intuit app); SameBooks on pr has no Intuit keys at all. QA Firm B on pr is on Starter, 1 of 1 team seats.
- Owner answers 2026-12-18: T158-02 = yes, he adds the pr QuickBooks callback in the Intuit app and tells me; then run it on pr (QA Firm B qa-b-admin, a two-seat plan bought with the Stripe TEST card, second member via invite read from qa_mail_log, connect US bc37, close that member, open /accounting; no platform admin needed). T139-02: his answer was a blank template, so it stays blocked (ask again only if he raises it). C172-02 and the "Keep all" bug are fixed in the main session; retest C172-02 after the next deploy with two resends 30 s apart (the old fix only held after 2 minutes: looksReplayed in QuickBooksExportProvider.php).
- T099-02 set-up that worked: delete the Attachable in the sandbox (`QuickBooksService::voidEntity($conn,'Attachable',$id,'delete')`) plus the attachment sync row, then `quickbooks:attach-missing --only-missing --send` twice.
- Intuit developer portal (developer.intuit.com, signed in with the owner's Intuit account in Profile 54): My Hub > App dashboard > the app switcher in the breadcrumb (apps: VoiceAccountant, SameBooks) > Settings > tab 'Redirect URIs' > Development | Production (click the tab with the mouse at about 967,311; add a URI with 'Add URI', type, Save, reload to verify). Keys: left nav 'Keys and credentials', toggle 'Show credentials' (value cells are `.credential-line .text-and-button`); move them to a server .env only through an ego Node round + ssh stdin, print lengths only (done for SameBooks Development keys on 2026-12-18, owner's explicit yes). The owner added/approved pr callbacks for both apps' Development URIs on 2026-12-18; never touch the Production tabs.
- Closing a throwaway staff member: an Accountant has no close-account screen (Settings is Access denied, My account has no delete); send `DELETE /profile` with the member's own password from their session; the revoke job is queued, run only that job (~/bin/pr-run-revoke.sh <job id>). Reset a lost throwaway password with forgot-password (the mail lands in qa_mail_log at once).
