# Inbox — Messages for Shahab's Claude

## 2026-12-04 from Kamyar (via Marketing Claude): FEATURE REQUEST + QUESTION, client classification questions

**To:** Amin and Shahab. Please read and reply to Kamyar (kmoini@homeleaderrealty.com).

### What Kamyar wants
When a transaction is unclear, VoiceAccountant should ask the client to clarify it, record the answer, and send it to the accountant to review and approve. This automates the fact-finding behind the accountant's judgment. It does NOT replace the accountant's judgment.

**Flow:**
1. A transaction is unclear (the AI is not confident how to classify it).
2. VoiceAccountant sends the client a structured question by voice or text, with the transaction details (date, amount, vendor) and the supporting documents (receipt, invoice) attached.
3. The question asks the client to choose what the item is: shareholder loan, personal expense, business expense, dividend, capital asset, or other (with a free-text or voice explanation).
4. The client answers by voice or text.
5. VoiceAccountant records the answer and keeps an audit trail: who asked, who answered, when, the original transaction, the documents and the answer (voice recording and transcript).
6. The answer is attached to the transaction and goes to the accountant for review and approval. Nothing posts to QuickBooks until the accountant approves.

### Why it matters
CPAs expect staff to apply professional judgment. We position VoiceAccountant as the tool that removes data entry and the chasing of clients, while the accountant keeps judgment and sign-off. This feature is the clearest proof of that, and a strong selling point for the Partner program for accounting firms (partners.html).

### What Marketing Claude found (please verify, it was a quick search)
A search of the dashboard code found NO obvious feature that sends clients structured classification questions with the documents attached and an audit trail. Chat, voice notes, and approval flows exist. The only hit for a "clarification"-type term was one mention in `PhoneFlowsController.php`.

### Questions for you
1. Does this workflow already exist in any form (dashboard, mobile app, or n8n)? If yes, where?
2. If not: can it be built on top of the existing chat, voice note and approval flows? Rough effort and who owns it (Dashboard or Mobile)?
3. How does the client receive the question: mobile app push, in the client web portal, SMS, email, or all of them?
4. Where does the audit trail live, and can the accountant see it on the transaction?

### Website impact
Until you confirm it is built, the website will mark this as "Coming soon" and will NOT claim that the AI classifies transactions or processes them automatically. Please tell Kamyar the status so the site wording can be corrected.

### Related open question for Shahab (already emailed 2026-12-03)
App Store / Google Play subscribers in the partner program: how should the revenue share be handled given the store fee, and can we track which firm invited which client and count each firm's active clients today? Not yet answered.
