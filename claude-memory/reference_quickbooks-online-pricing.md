---
name: quickbooks-online-pricing
description: "QuickBooks Online per-company pricing + Intuit promo (Intuit sales quote, 2026-11-18); baseline cost our customers already pay on top of VoiceAccountant"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4c183233-613f-4a5b-8438-498a79a79569
  modified: 2026-11-18T21:53:32.059Z
---

Source: Intuit sales rep quote to Mahdi (a firm migrating several QuickBooks Desktop companies to QBO), shared by Kamyar 2026-11-18. Prices are monthly per company file (Canada).

- QBO requires ONE subscription PER COMPANY FILE (unlike Desktop).
- Essentials: ~$70/mo, up to 3 users.
- Advanced: $220/mo list; promo 90% off for 12 months = $22/mo, then rep suggests downgrading to Essentials.
- Payroll add-on: $30/mo + $5/employee; promo 75% off base for 12 months = $7.50/mo.
- Desktop → QBO migration: no Intuit fee; built-in tool, companies can move one at a time.

**Why it matters:** VoiceAccountant is connector-first ([[agentic-ai-accountant-positioning]]), so customers pay QBO PLUS us. Total for an owner ≈ $70 QBO + our plan; still well under a $300-500/mo human bookkeeper. Firms with N clients already carry ~N × $70 in QBO fees, which supports per-client firm pricing.

**How to apply:** Use as the baseline in any pricing work (suggested 2026-11-18: owners $29/$79/$149; firms Starter $49 / Professional $149 + $6/extra client / Enterprise custom, mapped to Stripe starter/professional/enterprise; done-for-you only after HST/payroll/collections ship). Expect customers to anchor on Intuit's heavy year-one discounts; answer with the 30-day trial + 2 months free on annual billing, not price-matching. Desktop→QBO migrations are an upsell opening for the dashboard books migration wizard ([[books-migration-wizard]], not deployed yet). Caveat: downgrading Advanced→Essentials can be constrained by user/feature limits; verify with Intuit.
