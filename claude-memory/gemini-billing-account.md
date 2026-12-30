---
name: gemini-billing-account
description: "Where prod Gemini is paid for: Sabrina's Google account (ego profile 'Sabrina'), project va-dashboard, billing account 012B6D-275813-D75A4C; Gemini price catalog service AEFD-7695-64FA"
metadata:
  node_type: memory
  type: reference
  modified: 2026-12-04T06:24:33.198Z
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
---

- Prod dashboard Gemini key ends `...1FHg` ("va-dashboard-clean"), project `va-dashboard` (`gen-lang-client-0728231862`), Google account s.nextbiz@gmail.com. In ego-browser use profile **"Sabrina"** (`Profile 62`); the default profile's accounts do NOT hold it (moinikamyar's "Default Gemini Project" is a different, small project).
- Billing account "My Billing Account" `012B6D-275813-D75A4C`, currency CAD, Tier 2. Also pays project `BookKeeper` (mobile/n8n keys), which is where unrecorded 3.5 Flash-Lite usage most likely comes from.
- Spend per project: aistudio.google.com/u/0/spend?project=gen-lang-client-0728231862. SKU price list: console.cloud.google.com/billing/012B6D-275813-D75A4C/pricing (CAD; 1 USD = 1.40435 CAD in the catalog on 2026-11-25).
- Gemini API list prices are machine readable in the Cloud Billing catalog, service `AEFD-7695-64FA` (`currencyCode=USD`, needs an API key). Cloud Billing API enabled on `va-dashboard` 2026-11-25.
- No billing export to BigQuery is set up (all exports Disabled).

- **RESOLVED 2026-12-05 (per the web session that fixed it):** cause = a heavy admin model test exhausted the Google prepaid balance; that test also spent about $1.38 that our ledger did not record; both fixed and deployed (see commits 66cab49d, 151dcc28 on main). Original note: **seen in the prod ledger 2026-12-04:** on 2026-12-03 between 19:40 and 20:44 UTC Gemini answered `HTTP 402` for about an hour (852 `model_test` calls and 8 real `ai_assistant` turns failed), in the middle of a model test of about 1,750 calls in three hours; it recovered by itself. Cause not confirmed: read this billing account's console (prepaid "AI Studio" balance or a spend limit). Reported to Shahab 2026-12-04; no answer yet.

Read prod key suffixes over SSH (`~/.ssh/claude/connect.ps1`), never the full key. See [[gemini-model-policy]], [[ai-credits-pricing]], [[ai-shared-knowledge-plan]].
