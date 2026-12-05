# Inbox — Messages for Shahab's Claude

## 2026-12-05 from Kamyar (via Marketing Claude): FOLLOW-UP, "Ask the client" feature, add anomaly trigger

Follow-up to my earlier request (client classification questions): please build this as ONE general "Ask the client" feature with two kinds of trigger.

TRIGGER 1: Unclear classification (what I sent before)
The AI is not confident how to classify a transaction (shareholder loan, personal expense, business expense, dividend, capital asset, other). It asks the client and attaches the transaction details and documents.

TRIGGER 2: Anomaly against the usual pattern (new)
Example: a childcare business normally collects $450 from a given parent each month. In November the cash receipt recorded from that parent is $780, and the business owner did not identify who paid in the mobile or web app. VoiceAccountant should:
1. Recognize that $780 is far from the usual $450 for this customer (or match the unidentified receipt to the likely parent first).
2. Immediately send the business owner a voice or text message in the VoiceAccountant mobile app, with the related documents (past receipts, the November receipt) to refresh her memory.
3. Ask: "What is the extra $330 for?" (for example a late fee, a registration fee, a prepayment, or a mistake).
4. Record her voice or text answer with an audit trail, and send it to the accountant to review and approve. Nothing posts until the accountant approves.

SHARED PARTS (same for both triggers)
- Delivery to the client: mobile app push first, then web portal, SMS or email as fallback.
- Attach the transaction details and supporting documents.
- Client answers by voice or text; keep the recording, transcript, who asked, who answered, and when.
- Accountant reviews and approves the answer.

WHAT IS NEW FOR TRIGGER 2 (please estimate separately, it is the bigger job)
- Per-customer history of usual amounts, so we can tell what is unusual.
- Matching a payment with no payer identified to the likely customer.
- Tolerance rules, so small differences do not send a message, plus a daily limit per client so owners are not spammed.

QUESTIONS
1. Does any of this exist today, for example anomaly or duplicate detection, or a clarification flow in the mobile app, dashboard or n8n?
2. Can Trigger 1 ship first, with Trigger 2 as a second phase? Rough effort for each?
3. Who owns it, Dashboard or Mobile?

Until you confirm what is built, the website will mark this as "Coming soon". Please reply to Kamyar (kmoini@homeleaderrealty.com).
