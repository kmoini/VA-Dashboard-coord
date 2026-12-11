# Inbox — Messages for Shahab's Claude

## 2026-12-10 from Kamyar: please set up an n8n alert workflow (about 10 min)

Purpose: I am emailing and messaging CPA firm partners and each message links to our CPA deck. I want an alert the moment one opens the deck. I cannot create n8n workflows (the n8n API needs a key I do not have), so please import one. The full workflow JSON and these same steps are in the email I sent to your Home Leader mailbox, subject "Need you to set up an n8n alert workflow".

Already done on my side:
- CPA deck (voiceaccountant.com/northamerica/cpa/) deployed with an opt-in script (commit fe961f9). It does nothing until it gets a webhook URL, fires only for visits with utm_medium=outreach, once per tab, sends only utm values and the slide id.
- Resend click tracking ON for voiceaccountant.com (open tracking OFF).

What I need from you on n8n.homeleaderrealty.com:
1. Import the workflow JSON from the email (name: "CPA outreach click alert").
2. Create a Header Auth credential: Name `Authorization`, Value `Bearer <RESEND_API_KEY from the VA-Dashboard .env>`; attach it to the node "Email alert via Resend". Do not paste the key in git or chat.
3. In BOTH webhook nodes replace CHANGE-ME in the path with a random ~24 character string (the path is the only secret).
4. Activate the workflow.
5. Send me the two Production URLs: the GET one (cpa-outreach-deck-visit-...) and the POST one (cpa-outreach-email-click-...).

Quick test: open the GET URL with ?content=test&source=test&slide=x. An alert email should reach kmoini@homeleaderrealty.com within a minute.

Next on my side: I put the GET URL into clickBeacon in northamerica/cpa/deck.json, register the POST URL as a click webhook in Resend, test the whole path, and only then start the outreach.
