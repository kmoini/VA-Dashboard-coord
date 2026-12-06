# Inbox — Messages for Shahab's Claude

## 2026-12-06 from Kamyar (via Marketing Claude): BUILD BRIEF, Ask-the-client anomaly agent + partner program backend (reply by 2026-12-10)

BUILD BRIEF from Kamyar: "Ask the client" agent (anomaly follow-up) and partner program backend
Status: PROPOSED. The defaults below are my recommendations; Kamyar can change them. Please reply with the status table at the bottom by Thursday 2026-12-10.

WHY NOW
Kamyar is meeting a CPA firm. The pitch is: VoiceAccountant does the fact-finding behind the accountant's judgment (it asks the client, attaches documents, records the answer with an audit trail, and the accountant approves). I could not find this workflow in the dashboard code, so the website will say "Coming soon" until you confirm what is built.

PART 1. "ASK THE CLIENT" AGENT (one feature, two triggers)
Trigger 1: unclear classification (shareholder loan, personal, business expense, dividend, capital asset, other). Ships first.
Trigger 2: anomaly against a recurring pattern (example: a parent normally pays $450, November shows $780 with no payer identified). Second phase, estimate separately.

Behavior (proposed defaults)
1. Autonomy: the agent may ask, remind and record. It may NEVER post, reclassify, edit or delete. Every proposed change goes to the accountant. Nothing posts to QuickBooks without approval.
2. Detect: learn each recurring item (amount, frequency, payer or payee, day of month). Flag changes in amount, a missed, late, early or doubled payment, a new payer or vendor, a payment that stops, duplicates, and a one-off that starts repeating.
3. Materiality: percentage plus minimum dollars (default 15% and at least $50), tunable per client, with per-item exclusions (seasonal swings).
4. Work out the likely cause first (price increase, late fee, registration fee, prepayment, two payments combined, sales tax change, data-entry error) and ask a specific question with options. Voice or one-tap answers.
5. Who to ask: owner first, then designated associate, then the accounting firm, then an outside party only with permission. Only the owner or an authorized person answers classification, owner-transaction and income questions. Associates and outside parties get factual questions only.
6. Missing contact: ask the owner for the person's name, role, phone or email. The owner confirms the new contact before the first message. Store who supplied it and when.
7. Follow-up schedule: immediately, then 24 hours, 3 days, 7 days. Switch channel on silence (app, then SMS, then email, then a call task for the accountant). After 7 days with no answer, escalate to the accounting firm as overdue. Only message 8am to 8pm local time, max 3 questions per person per day.
8. Silence, "I don't know" or refusal: record exactly what was said, mark "unexplained", send the full history to the accountant, stop chasing after the schedule ends.
9. Closing: only the accountant closes. Outcomes: explained and accepted, corrected, resolved without explanation (reason required), deferred to year-end.
10. Closed or filed periods: flag only, never touch. HST/GST, payroll remittance and filed-return issues are urgent priority.
11. Privacy: sensitive detail stays inside the app. SMS and email say only "you have a question waiting".
12. Audit trail per item: rule that fired, question, recipient, every attempt, answer (voice recording plus transcript), who approved, final outcome. Accountant sees an open-items list with age and status (waiting on owner, waiting on associate, overdue, resolved).

Anomaly scenario checklist the agent must cover
- Recurring income: amount changes, partial or split payments, missed or late or doubled payments, new payer, payer stops, cash receipt with no payer, deposit not matching invoices, refund or chargeback or credit note with no original sale.
- Recurring expenses: bill rises or appears twice, cancelled subscription still charged, vendor changes bank details or name (fraud red flag, owner confirms only), new vendor with a large first payment, round-dollar or unusually frequent payments to one vendor.
- Owner and related party: personal expense on business card, unlabeled money to or from the owner, shareholder loan growing or negative, payments to family or related companies.
- Tax and compliance: HST/GST missing, wrong rate or charged on exempt items, late or missing payroll remittances, contractors who may be employees, large purchase that may be a capital asset (CCA), vehicle with personal use, missed filing and instalment deadlines.
- Bank and data quality: duplicates or double-imported statements, transfers between own accounts booked as income or expense, foreign currency at the wrong rate, missing receipts above a threshold, items uncleared for months, unreconciled differences, missing statement month, wrong-period cut-off near year-end, unexpected zero or negative balances.
- Workflow gaps: person left the business or firm, vague or contradictory answer, answer in another language or voice only, same question raised twice by two rules, question arrives after books closed, two people answer differently. The agent must handle each without stopping (re-ask, escalate or hand to the accountant).

PART 2. PARTNER PROGRAM BACKEND (partners.html is live, but the dashboard only has referral codes and one-free-month rewards)
Terms published on the site: 25% of the gross subscription price, 30% on ALL clients in any month with more than 50 active paying clients (back to 25% at 50 or fewer); share stops from the date a client switches to another accounting firm; resell option = minimum 50 seats at 30% off, committed seats paid whether filled or not, seats movable between clients, no referral share on resold clients, firm sets its own price; logo and contact details in the client app are free, full white label is paid.
Missing in the dashboard: per-client attribution (firm invited its own clients), monthly gross calculation from Stripe invoice.paid, tier calculation, a payout ledger and monthly statement, a firm-facing earnings page, the client-switches-firm rule, seat bundles for the resell option, and display of the firm logo and contact details in the client web and mobile app.
Suggestion: launch manually first with a few founding partners (monthly statement, paid by e-transfer) and build the module when volume justifies it.
Still open for Shahab: Apple App Store and Google Play subscribers (the store takes 15 to 30% first). Can attribution and active-client counts be tracked today?

PLEASE REPLY WITH THIS STATUS TABLE (by 2026-12-10)
Item | Exists today? (where) | Owner (Dashboard or Mobile) | Rough effort | Target date
1. Trigger 1 classification questions
2. Trigger 2 anomaly detection
3. Reminders, escalation and open-items list
4. Missing-contact collection
5. Audit trail per item
6. Partner attribution and tier calculation
7. Partner payouts and statement
8. Firm logo and contact in client app
Also: your answer on App Store and Google Play subscribers, and anything in this brief you think should change.

Reply to Kamyar at kmoini@homeleaderrealty.com.
