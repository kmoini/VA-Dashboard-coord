---
name: ai-shared-knowledge-plan
description: "One VoiceAccountant brain: execution plan VALIDATED 2026-12-04 in va-dashboard2/docs/ai-shared-knowledge-plan.md (+ evidence folder); nothing built, uncommitted; waits for owner yes (O1, O2, O3, O5) and Amin's answers (V1-V13). READ before any AI assistant / knowledge / lookup / teaching / auto-approval work."
metadata:
  node_type: memory
  type: project
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-04T16:43:28.356Z
---

Owner (Shahab) 2026-12-03: VoiceAccountant must act as ONE accountant that learns the accountant, firm, clients and books, with the same knowledge and the same answer on every surface where people talk to it; integrated instead of independent AI calls; least human intervention; cost matters but never over quality; must fit the books + credits billing ([[ai-credits-pricing]]). Tools for the corner chat, spoken replies and phone (Vapi) come AFTER shared knowledge and reuse it.

**The plan** is `va-dashboard2/docs/ai-shared-knowledge-plan.md` (about 1,800 lines, rewritten 2026-12-04 after validation by five investigators; an independent reviewer then raised 49 findings, all applied). Evidence: `va-dashboard2/docs/ai-shared-knowledge-evidence/` (surfaces, v2-stores, ai-plumbing, gemini-api, vapi, prod-usage-30d, prod-flags, the review, and the superseded draft). Committed and pushed to `main` 2026-12-04 as `85dc419f` (docs only). Nothing is built.

**Re-check (2026-12-04, DONE, pushed `01f21b3c`):** it was validated at checkpoint-616 while `origin/main` was already at checkpoint-660 (see [[validate-against-origin-main]]). Re-checked against checkpoint-661: line numbers moved by a script that maps each `file:line` through `git diff -U0` hunks (scratchpad `reanchor.py`; bare `` `:NNN` `` refs take the file named before; `method :line` spans need a separate pass), three read-only reviewers, 84 corrections in place, summary in plan section 2.5, record in `docs/ai-shared-knowledge-evidence/recheck-2026-12-04.md`. Headline facts: 21 business-owner portal sign-ins in 20 firms on prod (DF-05 client-list leak, DF-09, DF-42 are live; K0-5/K0-7 moved first; owner 2026-12-04: privacy between parties is a standard, D24 in the plan, O5 settled; K0-5 and K0-7 DONE and deployed (checkpoint-662, with the portal audit's fixes; rest in checkpoint-664), see [[privacy-between-parties-standard]]; V10 answered yes by Amin 2026-12-04: K6 never auto-approves the weaker new sources, plan commit fa4119ed); the V2 chain reads QuickBooks via `OpenBillInQuickBooks` (lookup dry run must switch it off, V1); cheque actions already answer from data; pricing is per book (seam `AiBudget::check(firm, client, company, feature)` with a reason).

**Why:** prod runs Accounting V2 for all firms (5,258 decisions, 2,049 patterns, 4,666 past-book entries) and none of it reaches a conversation; 42 open defects (4 expose one party's data to another: DF-05, DF-09, DF-11, DF-42); 16 places where the same thing is done two ways.

**How to apply (decisions D1-D23 in section 5 of the plan, do not re-ask):**
- Phases K0 (9 defect fixes) → K1 (knowledge layer on the 4 real surfaces: corner chat accountant, corner chat business owner, transaction panel, voice quick-entry) → K2 (same enrichment on both intake doors; cards create machine rows) → K3 (teach by talking, memory) → K6 (automatic approval); K4 and K5 alongside.
- What validation changed from the first draft: 4 surfaces not 6; NO gateway class (guards in GeminiClient + attribution lock in AiUsage + a knowledge layer); lookups are actions in the existing reply envelope, ONE model call, the server writes the answer (function-calling loop deferred to the tools phase); voice-in-one-call withdrawn; cache is not the main cost lever (4,096-token floor), thinking tokens are; taught rules get a `taught_rules` table (recommended; Amin decides); the credit cap is built by the billing work, this plan ships only the seam.
- Owner decisions already taken: automatic approval ON by default, visible, undoable, firm can turn it off (D14, 2026-12-03); read-only lookups wanted (D15).
- No review gate (D25, owner 2026-12-04): the V-questions of 11.2 are decided by their recommendation; nothing waits for Amin. Waiting only for the owner: his new items (he said he has more to add) and his go (O1); O2 `store:false` stays parked until he answers; O3 settled as D26 (firm changes its own limit, platform changes the default, new default only for new firms); O5 settled by D24.
- Traps the review caught, keep them in mind: `user_ai_instructions` already has a `scope` column with a CHECK (use a new `audience` column); a taught rule must be written to the row through `CanonicalDraft::legacyOverrides`; cards become machine rows for STAFF only (a business owner's card stays a client entry); the live prod constraint lacks `escalation` (read 2026-12-04).
- Engine work packages are marked "V2 change": behind flags, from the latest main, commit says what changed in the engine (D25).
- Live AI evaluations are capped at 60 calls and never scheduled (a 1,750-call model test coincided with an hour of Gemini HTTP 402 on 2026-12-03, see [[gemini-billing-account]]).

Related: [[global-ai-assistant-agent]], [[ai-instructions-store]], [[gemini-model-policy]].

**Execution 2026-12-04: phase K0 DONE and deployed** (checkpoints 662, 664, 665; migrations run, caches cleared, queue restarted). Next is K1 (plan section 6.2), after the owner adds his new items. Still open for him: the "to sort" inbox for mixed batch uploads (AI files by client; unclear ones cost nothing until filed). CI of 665 not yet checked. K0-9 (store:false) decided yes by the owner 2026-12-04 (D23; live call confirmed HTTP 200) and handed to the K0-8 agent.

**Process trap (2026-12-04):** background agents write as-built notes into the plan file. `git commit -- docs/ai-shared-knowledge-plan.md` while an agent is working commits its notes too (it happened in dd0d1a1f with the K0-8 note). Check `git diff` of the plan before committing it.

**Google storage, what store:false does NOT cover (2026-12-04):** files sent through the Files API (PDF/images) are kept by Google up to 48 h unless deleted. Single extractions already delete best-effort (GeminiClient::deleteFile); Batch API files were never deleted, so the K0-8/9 agent adds a delete once the batch result is stored. The dormant mobile chat upload (DF-24) is left (off, being replaced). The AI Studio Logs and Datasets setting was not read (needs the Google account).

**2026-12-05:** another Claude session (web, branch claude/ecstatic-edison-9d2vr7, merging into main) is now the builder: it recorded D28 (no-book work goes to the account's default book, no free share; replaces D27), resolved the 402 incident, capped every Gemini call's output, and republished the owner's status artifact https://claude.ai/artifact/3G1t48Ctf1ro9Vz4XUUGXy as a short memo. Before acting here, pull main and read the plan's decision table.
