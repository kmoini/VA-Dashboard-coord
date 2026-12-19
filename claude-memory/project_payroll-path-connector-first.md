---
name: payroll-path-connector-first
description: "Payroll plan (2026-11-18): stage 1 pay stub -> AI -> accountant review -> QBO journal entry; Intuit Payroll API is read-only, premium (Silver ~US$300/mo), Canada unconfirmed; supersedes Frappe HR plan"
metadata:
  node_type: memory
  type: project
  originSessionId: 4c183233-613f-4a5b-8438-498a79a79569
  modified: 2026-11-19T00:57:57.377Z
---

Findings from Amin (2026-11-18) + payroll vendor research. Full text: Section 12 of `VA-Dashboard/docs/PRODUCT-MASTER-PLAN.md` (dev branch, PENDING REVIEW, not approved).

- Intuit Payroll API (GraphQL, "QuickBooks Workforce"): read-only (pay types, compensation + Time API), only for companies on QuickBooks Payroll, no sandbox, restricted scope `payroll.compensation.read`, Silver/Gold/Platinum partners only (Silver ~US$300/mo), we are on free Builder tier so cannot call it. Closed beta reports ("invalid scope"). Canada NOT confirmed.
- Standard Accounting API (Builder, all countries): Employee read/write, TimeActivity, posted payroll results in reports. No per-employee tax/deduction detail.
- Chosen path: stage 1 = pay stub in, AI reads, accountant review (required), journal entry to QBO. Stage 2 (only if firms ask) = Intuit Payroll API or Finch-type read connector. Stage 3 (only with demand) = white-label embed (Nmbr/Salsa/PayEvo). Do NOT build own tax engine/remittances.
- CRA has no public payroll API (PDOC web calculator + T4 XML upload only). Using PDOC as an automated test check is an open question (CRA terms must be checked; test data only).

**Why:** connector-first positioning ([[agentic-ai-accountant-positioning]]); payroll errors carry penalties/liability; the earlier Bigcapital + Frappe HR + custom engine plan ([[payroll-hr-architecture]]) conflicts with it and is marked for revision.

**How to apply:** payroll stays "Coming soon"; wording is "payroll journal entries from pay stubs, reviewed by an accountant", never "automatic payroll". Keep payroll out of price tiers (see [[quickbooks-online-pricing]]). Don't buy Silver until firms ask. Vendor prices in the research are unverified.
