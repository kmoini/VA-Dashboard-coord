---
name: mobile-store-billing-direction
description: "Owner 2026-12-10: no work on App Store / Google Play pricing or a partner-share policy for store subscribers for now; the next version may keep only Stripe payments."
metadata:
  node_type: memory
  type: project
  originSessionId: e773492c-9cf4-4c8f-84be-13bde56675f5
  modified: 2026-12-11T02:26:15.764Z
---

Owner decision, 2026-12-10. Kamyar asked how the partner revenue share (25%, or 30% above 50 clients, per partners.html) applies to App Store and Google Play subscribers, since the store takes 15 to 30% first. Shahab answered: "we are not dealing with mobile pricing for now; the next version may keep only Stripe".

Facts at that date:
- Store subscriptions use react-native-iap and are checked by n8n, at $14.99 a month.
- Only the product id is stored: no price and no fee. `user_subscriptions` has one row per user and is overwritten, so there is no monthly history.

**Why:** store billing may be removed, so building partner attribution or pricing logic on it now is likely wasted.

**How to apply:**
- Do not propose or build partner-share, pricing or attribution logic for store subscribers.
- Partner billing work assumes Stripe (firm-paid books).
- If store billing comes up again, point to this decision instead of asking the owner again.

Related: [[ai-credits-pricing]], [[mobile-system-to-be-replaced]].
