---
name: mobile-n8n-attach-on-update
description: "Old mobile app n8n chat-with-file: the \"Transactions - Update\" AI tool now appends the turn's attachment (voice/photo) itself; live since 2026-12-08, repo copy uncommitted."
metadata:
  node_type: memory
  type: project
  originSessionId: a746e6dd-50a8-4e64-8e21-71cde5825d95
  modified: 2026-12-08T18:38:24.373Z
---

Problem (2026-12-08): a voice note replying to an AI message updated Ref #991 but the voice was not attached.
The AI had "Attachment ID: 9122" in its prompt and a rule to link it, but gemini flash-lite skipped the step.

Fix, live on workflow chat-with-file.json (id i2vEt7bM9AaBUr5x) since 2026-12-08 18:32 UTC: the expression of
the "Transactions - Update" tool node now adds
`attachment_ids = CASE ... JSON_CONTAINS ... JSON_ARRAY_APPEND ...` to the AI's UPDATE when SaveAttachment ran in
this execution and the AI's SQL does not mention attachment_ids itself. It finds WHERE outside quoted strings
(it used to take the first "where", even inside a text value) and rejects an UPDATE with no real WHERE.
Only that node changed (Trash / Permanently Delete use the same tail; do not copy the change there).
The live backup from before the change is in that session's scratchpad only; n8n workflow history also keeps it.
The repo copy va-mobile/n8n/chat-with-file.json matches it and was pushed to HLRI/va-mobile main as commit 4793e8f.
ai-chat.json was not changed (its Update tool is written differently).

Not fixed: PrepareAIResponse1 reads `$("SaveAttachment").first().json.insertId`, but SaveAttachment has
detailedOutput, so the id is at `.json.data.insertId`. The JSON-output attach path and the AUTO-LINK for uploads
from the Records detail sheet therefore never get an id.
Related: [[mobile-db-trigger-definer]], [[mobile-system-to-be-replaced]].
