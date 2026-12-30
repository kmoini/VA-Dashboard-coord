---
name: admin-help-icons
description: "Admin dash (public/dash.html) '?' help popovers: only on KPI/stat cards where asked; do NOT add them to table headers or inline labels"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-11-26T02:59:41.669Z
---

In the admin analytics page (`va-dashboard2/public/dash.html`), the click "?" popover (`METRIC_INFO` + `metricBtn` / `miniStat(..., metricKey)`) goes only where the owner asks.

On 2026-11-25 the request covered the top row of Dashboard AI Cost: Cost in, Cost out, Calls, Failed, Tokens (commit 59f1973d).

**Why:** I also put "?" on every table header and in the bill panel. The owner called it ugly: a thin, odd-looking question mark, with the circle jammed against the text. Reverted.

**How to apply:**
- Treat "add a ? wherever ambiguous" as the stat cards shown in their screenshot, not every label.
- If more help seems needed elsewhere, use plain `title=` hover text, or ask first, rather than inline "?" icons.
