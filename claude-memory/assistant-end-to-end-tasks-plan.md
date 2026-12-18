---
name: assistant-end-to-end-tasks-plan
description: "⭐ 2026-12-17 owner direction: Assistant must do EVERY system task end to end via the manual path, confirm only where needed, show the filled form, offer the next step; phased plan + agents"
metadata:
  node_type: memory
  type: project
  originSessionId: cbb084b3-4edd-4dcf-b158-246bacbf8973
  modified: 2026-12-18T01:52:24.004Z
---

Owner (Amin) direction 2026-12-17, after noticing the name/pending/account fixes (cp-684..704) were built only on the lookup ("how is it booked") path while the original failing request was a cheque (chat msg 594: "cheque from account 3851 of Axle Corp, 179k, to Maziar Moini, for loan"):

- The Assistant (web chat typed/spoken, phone calls) must do ANY task the system can do, start to finish, along the same path as the manual UI. Ask confirmation ONLY for steps that need it (QuickBooks writes, money, sending outside the firm, delete/void, access).
- After a task, offer the next manual step. Cheque: recorded in QBO -> "send for signature?" if the company has a signer, else "print?" (owner agreed).
- Web/app must ALWAYS show the filled form (same fields as the manual page, editable, missing required field highlighted, confirm disabled until filled). Read-aloud is extra only; phone calls read back + yes.
- Never guess a required value; similar = ask; learn after yes (same rules as before, see [[ai-does-the-work-fewer-questions]]).

**Why:** the Assistant exists to reduce the user's work; partial flows that stop at a link or a list were the owner's complaint.

**How to apply:** Phase 0 = read-only inventory of every manual task (6 parallel agents, outputs in E:\Projects\va-inventory-out\*.md, snapshot worktree E:\Projects\va-inventory) + server usage counts from AiAssistantLog -> owner approves priority. Phase 1 = shared engine (one name resolver for all tasks, one pending-question mechanism, one confirm mechanism, next-step chain, form card). Phase 2 = cheque end to end incl. direct cheque with Charged-to. Then other tasks by usage priority, each live-tested by Amin before the next deploy. Owner asked for parallel agents with me as project manager reviewing their work; agents in separate worktrees, no two on the same file.

**Status 2026-12-17:** phase 0 DONE. Six inventories in E:\Projects\va-inventory-out\ (banking, money-out, money-in, records-documents, clients-team-settings, reports-periods; each ends in a summary table with file:line citations, spot-checked). Snapshot worktree removed. Usage (prod, 90 days, 860 turns): create_transaction 306, none 125, query_data 70, lookup 64, navigate 45, prepare_cheque 37. Cross-cutting gaps found everywhere: no next-step offer after any write (only Undo); confirm cards are text lines, not the page form; one action per turn ("and approve it" dropped); most write tools web only; names matched by exact substring outside lookup. HIGH RISK: cheque to a payee with open bills applies the amount to those bills (loan cheque becomes bill payment). Merged Persian table sent to Amin; WAITING for his approval before phase 1.

**Status 2026-12-17 (later):** Amin approved phases 1+2. Built by 2 parallel agents, reviewed, merged, pushed as checkpoint-705. Engine: execute() data['next'] offers -> card.next, POST /ai-assistant/tools/next (only tokens minted as offers, ToolTokens 'o' flag, auto-confirm when plain), typed/spoken yes via OpenCardContext (any PRESSABLE card with done_at + next), phone via PendingVoiceActions kind offer; confirm.fields form card (re-preview on edit). First consumer: approve -> "Send to QuickBooks now?". Cheque: direct cheque with Charged-to (2-3 offered, learned from recorded cheques table), client/company/bank last4 from words, choose bills vs separate cheque, next = send_signer/print stored on cheque_request. Prompt keys assistant.block.cheques(-client) memo line changed (may be DB-overridden on prod). Waiting for Amin's live test. Next after that: transactions end to end.
