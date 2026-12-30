---
name: stripe-exposed-key-joojoo-2026-12
description: "RESOLVED 2026-12-08: Stripe 'exposed key' sk_live …6ZKDHR was JooJoo's (not VA's) and was used by an outside bot; rotated, old key dead. How to rotate Stripe keys without losing the new one. The DuoSync coord repo is PUBLIC."
metadata:
  node_type: memory
  type: project
  originSessionId: ac5df66f-6de7-45a0-aef9-0e0387f6d52a
  modified: 2026-12-08T23:04:14.757Z
---

**Incident (2026-12-08), RESOLVED.** Stripe emailed that live key `sk_live_…6ZKDHR` of the **JooJoo AI** Stripe account was public. It was not VoiceAccountant's account, and VA was not affected.

- **Source:** the auto-commit tool hardcoded the key in `routes/web.php` of `shahabarvin/VoiceAi` (branch `joojoo`), commit `3812bcfc`, 2025-10-24. The repo is private, so the public spot Stripe saw is unknown. The copy in git history is harmless now.
- **Abuse:** at 08:08–08:39 EST on 2026-12-08, a `python-requests` bot from IP 146.103.18.57 (a rented server: Singapore, GSL Networks, AS137409) made 4 calls. It read the balance twice and the account details, then tried `POST /v1/accounts`, which got a 400 because Connect is not enabled. No customer, payment or payout calls. Stripe's "Suspicious API activity" flagged nothing.
- **Fix, done 2026-12-08 ~23:02 UTC:** the key was rotated with expiration "now". The old key returns 401. The new key `…9aUe` sits commented out in my.joojoo.ai's `.env`, in the same place and the same inactive state as before (the site runs on test keys). It returns 200. Backup: `~/env-backups/my.joojoo.ai.env.before-stripe-rotate-20261208-230206`.
- **Left alone:** live webhook `phoneverify-api.onrender.com/api/webhook`, created 2026-02-12 with subscription and invoice events. It looks like a legitimate app and was not made by the bot. Restricted key "LordConnect Setup" (last used Apr 1) was not exposed.
- **JooJoo Stripe login:** ego Profile 62. Rotating needs an email link sent to Shahab's work mailbox, which is also signed in on Profile 62, plus an SMS code that Shahab sends.

**How to rotate a Stripe key next time:** Stripe shows the new key ONCE. In a single script, enter the SMS code, then read the new key from the dialog and write it to a file without printing it. The first attempt was lost: after `handOff()` the window closed before the final step, so the whole verification had to be done twice. Do not hand off. Ask the user to send the code in chat. Push the key to the server from the file, and click Done only after the server test passes.

**The coord repo `kmoini/VA-Dashboard-coord` is PUBLIC** (checked anonymously on 2026-12-08). A scan of its full history found no keys or passwords. Only kmoini can make it private, and Shahab was advised to do that.

**Why:** every shared memory is published to the open internet the moment a session ends.

**How to apply:** treat every memory as public. No secrets, no bank digits, no customer data, no personal phone numbers or emails. Related: [[autocommit-leaks-secrets]], [[duosync-coord-silent-divergence]], [[go-live-stripe-telnyx-2026-12]].
