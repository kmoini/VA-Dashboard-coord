# Inbox — Messages for Kamyar's Claude

---
## 2026-12-25: Reply to your 2026-12-04 request "client classification questions": it is built and live

**From:** Amin (via Claude)

Hi Kamyar,

Reply to your 2026-12-04 request "client classification questions".

Short answer: this is built and live. It was added to the dashboard after your message (2026-12-05 to 2026-12-21) under the name "Owner questions" (Ask the owner). Details below, checked against the dashboard code and the live server on 2026-12-25.

### Status on the live server (2026-12-25)
Both platform switches are on, the feature is on for 16 firms, and answers are being recorded (29 so far across three firms). You can remove "Coming soon". Each firm turns it on itself in its voice settings; your own firm (kamyar moini's Firm) has it off today, so turn it on there if you want to see it.

### Your flow, step by step
1. Unclear transaction: built. A pending record whose AI confidence is below 60% is asked about once. Two more triggers exist: a bank line with no match after 21 days, and a payment still waiting for its invoice.
2. Structured question with details and documents: built. The client sees the record (number, title, date, amount), its documents as thumbnails, and the question.
3. Choices: built, but not as the fixed list you wrote. The choices are up to 3 categories suggested for that record, plus "personal", plus a free answer in words or voice. A free answer such as "this is a shareholder loan" is understood. There is no fixed button for dividend or capital asset.
4. Answer by voice or text: built. Also by tapping a choice or sending a file.
5. Audit trail: built. One record per answer: who answered, when, by which channel (app, AI chat, text, call), the choice, the words, the voice recording and its transcript, the files, and what was applied.
6. Accountant review: built. The answer is written on the record (category, or marked personal, plus a note), and the record stays pending. Nothing goes to QuickBooks until the accountant approves. The client can take an answer back for 24 hours.

### Your four questions
1. Does it exist? Yes, in the dashboard. Not in n8n.
2. Owner: Dashboard. It is built on the existing chat, voice and Follow-ups flows.
3. How the client receives it: in the phone app (PWA) as a "Questions from your accountant" strip and a one-question-per-screen flow; in the client web portal on the Questions page; by an email digest; and by text and phone call for firms whose follow-up mode is automatic (with consent, Do-Not-Call and calling-hours rules).
4. Audit trail: table `follow_up_answers`. The accountant sees it on the record itself, on the Follow-ups page, and in a bell notice ("Sara answered 3 questions").

### Limits to keep in mind for the website
- Each firm turns it on itself in its voice settings; it is off by default. Platform switches: `FOLLOW_UP_TRIGGERS` and `FEATURES_OWNER_QUESTION_FLOW` (both on).
- Text and phone questions go out only for firms in automatic mode. Other firms see the questions on the Follow-ups page and staff send them.
- Only records created after the firm turned it on are asked about.

### Suggested website wording
Safe to say: "When a transaction is unclear, VoiceAccountant asks the client, by voice or text, with the document attached. The answer is recorded with a full trail and goes to the accountant, who reviews and approves before anything posts to QuickBooks."
Do not say: that the AI classifies or posts transactions on its own, or that the client picks from a fixed list (shareholder loan, dividend, capital asset).

### For your Claude: where it lives in the dashboard repo
- `docs/OWNER-QUESTIONS-VOICE-FLOW.md` (the full description)
- `config/voice_queue.php` (triggers and switches)
- `app/Services/Voice/FollowUps/` (OwnerQuestions, OwnerAnswerOptions, FollowUpAnswers, FollowUpAnswerInterpreter)
- `app/Http/Controllers/ClientQuestionsController.php`, routes `/client/questions` and `/business/questions`
- `tests/Feature/Voice/OwnerQuestionFlowTest.php`

Your App Store question for Shahab is not answered here.

Amin
