---
name: cheque-company-one-account-rule
description: "Owner rule 2026-12-22 for cheques by voice: a company with one cheque-ready bank account is that account, taken and said, never asked"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 78f71aa3-9ea9-43de-8de1-85c8705be557
  modified: 2026-12-23T03:02:57.196Z
---

Owner (2026-12-22): «اگه شرکت یه حساب فقط داره باید همونو بفهمه دیگه نپرسه کدوم حسابه» (if the company has only one account, take it; never ask which account).

**Why:** on his live call he said "the account is for Axle Corp" and the assistant kept asking which bank account; Axle Corp has one account in QuickBooks (BMO Chequing 3851).

**How to apply:**
- A company named on a call (in the request, with the payee, or in answer to the account question; also when only heard like its name, "Axel Corp") that has exactly one bank account a cheque can be drawn on: take it and say it ("The account of Axle Corp is BMO Chequing 3 8 5 1."), no question. Several: ask only among that company's. None in QuickBooks: say so, ask every account numbered.
- The payee and the client's own name are never the drawer company (client KAMYAR MOINI also has a company "Kamyar Moini").
- Built in dashboard `ChequeVoiceForm` + `AssistantCheques::companyNamed`; details in va-dashboard2 docs/VOICE-CALL-NAMES-AND-PLACES-2026-12-22.md. Nothing is recorded without the read-back's yes, so the read-back is the check, not an extra question.
- Do not add "Did you mean <company>?" questions back for this case. Related: [[prod-voice-calls-live]].
