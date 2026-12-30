---
name: assistant-saved-places-fix
description: "Corner chat 'who is asking' + 'where a saved note is shown' fix 8441a6e8: DEPLOYED (prod 630ba140a, migration batch 209, 2026-12-15). Client page 'Intelligence' link 0b848d685: on main, NOT deployed. Owner question on firm_knowledge row 20 open."
metadata:
  node_type: memory
  type: project
  originSessionId: 51dd0b3d-6f1a-4a7e-9f3c-0f20d75066d8
  modified: 2026-12-15T23:58:32.584Z
---

Owner report 2026-12-15: impersonating a staff member with a client open in the header, the corner chat
answered "who am I?" with the CLIENT's name, saved "my name is ..." as a client fact (firm_knowledge row 20),
then guessed the note was on the client profile and sent the button to /clients. Client facts are listed only
on `/intelligence/{client}` (Known Facts); firm facts only on the Firm digest for 7 days.

**Fix 8441a6e8, LIVE since the 2026-12-15 21:53 UTC deploy** (prompt migration 2026_12_27_700001 ran, batch
209; `assistant.block.knowledge-brief` v1 active): "Person asking: <name>" in the brief; the prompt says where
each saved item is shown and forbids guessing; nav destinations `ai_preferences`, `client_intelligence`;
remember prompt files a person's own name as their instruction. Doc: va-dashboard2/docs/ASSISTANT-WHO-AND-WHERE-SAVED-2026-12-15.md.

**Follow-up 0b848d685 (pushed 2026-12-15 23:56 UTC, NOT deployed):** the new-UI client page's "More for this
client" menu gets "Intelligence" (prop `canOpenIntelligence`: role.min:2, plan feature intelligence, no portal
user). Before it, /intelligence/{client} had no link from any client page, only from the admin-only Firm digest.
Not deployed by me: deploys are coordinated by another session with post-deploy checks (OWNER-DECISIONS-PENDING T4).

**How to apply:** after the next prod deploy, check the menu item in ego and the doc's 3-step chat check.
Open owner question (default: leave as is): reword firm_knowledge row 20 into a third-person client note.
Where "disconnect accountant" lives in the new UI (owner asked 2026-12-15): portal Settings > Account tab >
"Your accountant" (not in a personal workspace); firm side "End engagement" in the client page's More menu and
the Clients list row menu (admins and owner only).
Related: [[deploy-permission-shahab]], [[global-ai-assistant-agent]], [[ai-shared-knowledge-plan]].
