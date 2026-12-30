---
name: power-automate-access
description: "Where Power Automate is reachable in ego (Profile 65 = Shahab.A, one environment) and what was checked on 2026-12-25 when a 'team forward to VoiceAccountant' flow could not be found"
metadata:
  node_type: memory
  type: reference
  originSessionId: b72623e6-3359-481e-aa10-27f80f9da0bd
  modified: 2026-12-26T14:41:59.707Z
---

- **Profile 65 ("Shahab Arvin")** is signed in to make.powerautomate.com as Shahab.A, environment "Home Leader Realty Inc (default)", the only environment. Use it first.
- **Profile 53** shows a Microsoft account picker with three company accounts. One of them belongs to another person (Ben Alan): the auto-mode classifier blocks signing in with it, so ask Shahab for an explicit yes first.
- The new flow designer often stays blank in ego: reload once, then the `.react-flow__node` cards appear (click a card to read its parameters).

**Designer click recipes in ego (worked 2026-12-28, new designer):**
- A field's expression: click into the field, two small round buttons appear at its right edge, the LOWER one opens the expression editor; paste, then "Add". An existing expression token: click the token, the editor opens with its text, replace, "Update". The editor shows only the visible lines of a long expression, so check the result in the step's "Code view" tab instead.
- Add a step: click the "+" on the line (its aria-label starts "Insert a new action between A and B" / "in X" / "after X"), then "Add an action", then the search box. A "+" below the window edge must first be brought in by a mouse wheel over the canvas. The first click after a panel was open may only close the panel: look up the position again.
- Attachments of Outlook "Send an email (V2)": "Show all" advanced parameters, then "Switch to input entire array" to give one expression.
- "Run after" of a step: Settings tab, expand the previous step's row, four checkboxes.
- Resubmit a run: the button opens a browser confirm (accept it with the dialog API), then STAY on the page until it moves to the new run. Leaving at once cancels the resubmit without any message.
- Copy a flow: details page → `button[name="Save As"]` → name field (placeholder "Untitled") → Save; the copy lands in My flows switched OFF. Its id: the link with that name on the My flows page. Switch on: the checkbox `role=switch` in the details command bar (state = its `checked` property). 16 copies took about 90 seconds each this way.
- The trigger's Channel field: `input[role=combobox][aria-label="Channel"]`, open it with the button beside it, options are `[role=option]`. Merely opening it marks the flow as changed: leave without saving when you only looked.
- A flow's trigger checks: `/flows/<id>/runs`, the filter at the top right ("All runs") → "Failed checks" or "Checks (no new data)"; a failed check opens in the classic run view, the trigger card's Body field holds the error.
- The page's sign-in token is encrypted in storage: change flows through the designer, not through the API.

**Update 2026-12-26:** that flow exists after all: it was "when a channel message arrived send message and attachments to a URL" below. Now renamed, fixed and working, see [[teams-ai-channel-flow]].

Checked 2026-12-25 for "the flow that sends the team's forwarded mail to VoiceAccountant": NOT found.
- Shahab.A: 17 own flows + 16 shared; the only VoiceAccountant one is "VoiceAccountant admin alerts" ([[teams-admin-alerts]]).
- "when a channel message arrived send message and attachments to a URL" (Amin's Teams connection, Sep 2026, suspended) posts to condoy.com/test, not to us.
- The shared company account in Profile 53: three flows, all six years old.
- Not checked: the other person's account, and teammates' own accounts that are not shared with Shahab.A.
