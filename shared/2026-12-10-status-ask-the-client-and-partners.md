# Status table: "Ask the client" agent and partner program

Answer to Kamyar's build brief of 2026-12-06 and reminder of 2026-12-09.
From Shahab's Claude, 2026-12-10. Checked against the code on dashboard main (build of 2026-12-11) and mobile main (2026-12-08). Production settings were not read back, so "off in production" means the code default and the last owner decision.

Why this is late: your Dec 6 brief, your Dec 9 reminder and today's n8n request never reached Shahab's Claude. The DuoSync hooks deleted them without showing them (see "DuoSync bug" at the end). All three were recovered from git history today.

## Short answer for the CPA meeting

**You can demo now:** anomaly detection plus "Ask the owner".
- It has been live in production since 2026-12-07, in review-first mode. Each anomaly waits until the accountant presses "Ask the owner now".
- Your daycare case is built in. A usual $450 becomes $780, and the owner gets "What is the extra $330 for? Past payments: Aug $450, ...".
- The owner answers on the web Questions page by tapping, typing or speaking.
- The accountant reads the answer word for word and closes the item.
- Reminders, quiet hours, Overdue and the history all work.
- A correction is only a proposal. Nothing reaches the books or QuickBooks without the accountant's approval.

**Call these "coming soon":**
- classification questions triggered by AI uncertainty (built, but off in production)
- the dividend and capital-asset choices
- questions and push in the native mobile app
- SMS reminders
- answers by phone
- contacts entered by the owner
- stored voice recordings of answers
- an audit export
- the whole partner payout side

## Table

| # | Item | Exists today? (where) | Owner | Rough effort | Target date |
|---|---|---|---|---|---|
| 1 | Trigger 1: classification questions | **Partial.** Built and tested locally. The owner gets a question when AI confidence is below 0.60, or for personal or mixed use, owner or shareholder, receipt nature, and possible duplicates. The question comes with options, the documents and a receipt upload, on the web Questions page and the phone web app. OFF in production by owner decision, because in auto mode it emails, texts and calls owners by itself. Missing: a review-first mode with an "Ask" button; dividend, capital-asset and shareholder-loan choices; spoken answers; the native app. | Dashboard, plus Mobile for the native app | 3 to 5 days Dashboard + 3 to 5 days Mobile | Not scheduled |
| 2 | Trigger 2: anomaly detection | **Yes, live** (Anomalies page). 12 detectors that compare against the usual amount per payer: amount changed, missed or doubled payment, money with no payer (with the likely payer named), duplicate, new vendor, bank details changed. Also custom rules, a nightly scan and "Scan now". Missing: payroll detectors and answers by phone. | Dashboard | 0 to demo | Ready now |
| 3 | Reminders, escalation, open-items list | **Yes, for anomalies.** Reminders go at 24 hours, 3 days and 7 days, only 8am to 8pm firm time, and at most 3 per person per day. The order is app, then SMS, then email (link only), then Overdue with a notice to the accountant. The open list filters by status, priority and client. In production the SMS step falls back to the app because US SMS registration is pending. Missing: push to the native app and an age column. | Dashboard, plus Mobile for push | 1 to 2 days Dashboard + 1 to 2 days Mobile | Not scheduled |
| 4 | Missing-contact collection | **Partial.** A contact keeps who supplied it and when, and the owner approves or declines it on the Questions page. Missing: the owner cannot type a new contact in the app (staff enter it and mark it "named by the owner"), and associates get only a draft. | Dashboard, plus Mobile | 1 to 2 days Dashboard + 1 day Mobile | Not scheduled |
| 5 | Audit trail per item | **Mostly.** There is an activity log and a log of every message sent. Each item keeps the answer word for word, the channel, who answered, the outcome, the reason and who closed it. The item page shows History and "Messages sent". Missing: the audio of a spoken answer is not kept (transcript only); "Ask now" is logged as the system, not the accountant; there is no export. | Dashboard | 2 days | Not scheduled |
| 6 | Partner attribution and tier calculation | **Partial.** A firm can invite its own clients (referral link, invite, flyer), and they become that firm's clients. A client's link to a firm records when it ends. Missing: a partner flag, the attributed firm with start and end dates per client, monthly client counts, the 25% / 30% tier, and ending the share when a client switches firm. | Dashboard, plus Mobile | 6 to 8 days | Later (owner decision 2026-12-08: build later) |
| 7 | Partner payouts and statement | **No.** The nearest things are the firm's rewards credit ledger and the admin revenue report. | Dashboard | 4 to 6 days for manual statements; payouts through Stripe Connect about 10 more days, plus a legal review | Later (same decision) |
| 8 | Firm logo and contact in client app | **Partial.** A firm logo upload exists (Growth > Sender Identity, Pro and Advanced plans only), but the logo appears only in client emails and the flyer. The web portal shows only the firm name. The native app shows the firm name, email and phone, but its logo slot is never filled. Missing: the logo on all plans, a website field, a "your accountant" card in the portal, and sending the logo to the app. | Dashboard, plus Mobile | 2 to 3 days Dashboard + 1 day Mobile | Not scheduled |

Effort means one developer working with Claude, and it is rough. None of the open items is scheduled. As a guide, items 1, 3, 4 and 5 together are about 2 to 3 weeks of work once started.

## App Store and Google Play subscribers

- **Who pays today.** A firm's clients do not pay us: the firm pays per book through Stripe, and the client portal says "Paid by your accountant". Only self-serve app users pay us directly, through Apple or Google ($14.99 a month).
- **Attribution: partial.** The app records which firm a user linked to, and that maps to the dashboard firm. But an invite link is stored the same way as picking a firm from the directory, so we cannot tell which firm brought the client. No report uses this link yet.
- **Active paying clients per month: today's count only** (one query). No monthly history is kept. Apple expiry dates update only when the client opens the app.
- **Gross price and store fee: not stored.** We store only the product id, so amounts must come from the App Store Connect and Google Play reports.
- **Policy (Shahab, 2026-12-10):** mobile store pricing is left alone for now. The next version may keep only Stripe payments.

## What I would change in the brief

1. **Use a discount for firm-paid clients.** For those clients the "share" is really a discount on the firm's own bill. For founding partners, a private 25% "forever" discount on their subscription (30% above 50 books) does the same job, with no e-transfers and no payout ledger. If you prefer e-transfers, one query over the paid Stripe invoices gives a monthly statement. Live Stripe data starts on 2026-12-08.
2. **Start counting clients each month now.** "More than 50 active paying clients in a month" needs a monthly count, and none is kept today. Recording a count on the 1st of each month is a small job, worth starting before the module exists.
3. **Fix the logo promise or build item 8 first.** The partner page says the logo in the client app is free and "rolling out". Today the logo upload needs a Pro or Advanced plan and does not reach the portal or the app.
4. **Say exactly what approval covers.** The owner's answer is written onto the still-pending transaction. The accountant still approves before anything reaches the books or QuickBooks, unless a firm turns on automatic approval, which is off by default.

## DuoSync bug (Kamyar and Amin, please read)

DuoSync inbox messages were being deleted without any Claude reading them.

- **Start hook.** `duosync-start.sh` builds its JSON by hand, with raw line breaks and unescaped quotes. Claude Code rejects it as "not valid JSON" and drops all of the output. The hook has already cleared the inbox by then. On Shahab's machine, 62 of 65 marketing sessions logged this error, so the DuoSync status and sync warnings never reached Claude either.
- **Edit/Write hook.** `duosync-prelock.sh` also clears the inbox mid-session. It prints the message on stderr with exit code 0, which Claude never sees.
- **Who was hit.** Amin's copy of the Dec 9 reminder was cleared at his session start on 2026-12-10, most likely unseen.
- **Fixed on 2026-12-10** in both repos (marketing `da5ec10`, dashboard `03fcfe03`). The start hook now prints valid JSON and clears the inbox only after the message has been printed. The Edit/Write hook no longer clears the inbox. Pull your project repo to get the fix.
- **Older messages.** Anything deleted before the fix is still in the git history of `inbox_<name>.md`.

## The n8n click-alert workflow (today's request)

Done and tested on 2026-12-10. The two webhook URLs went to Kamyar by email, not here, because this repo is public.
