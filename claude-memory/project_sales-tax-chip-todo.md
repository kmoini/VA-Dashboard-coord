---
name: project_sales-tax-chip-todo
description: "Tax wording on the site matches what the code supports (Canada, UK, Australia); US state sales tax is not built yet"
metadata:
  node_type: memory
  type: project
  originSessionId: b0dc3d2e-0449-4659-85ce-aeaafc64ddd6
  modified: 2026-10-08T23:16:19.397Z
---

On 2026-10-08 the owner wanted "sales tax" in the home hero chip. I checked the dashboard code (VA-Dashboard app/Accounting/TaxCodeVocabulary.php): full Canadian GST/HST/PST/QST/RST codes, UK VAT, Australian GST codes. The US list is deliberately empty: US purchase sales tax stays inside the amount and posts gross; no state rate packs, no collected-tax tracking, QuickBooks US Automated Sales Tax not mapped.

The site now says "Canadian, UK & Australian sales tax built in" (index.html chip, FAQ, product.html, llms.txt) and states that US state sales-tax rates are not set up yet.

**Why:** keep public claims true while the owner plans US sales-tax work.

**How to apply:** when US state sales tax ships, update the hero chip, home FAQ, product.html and llms.txt "Tax and regions" together. Check the dashboard code again before changing tax claims; do not rely on this note.
