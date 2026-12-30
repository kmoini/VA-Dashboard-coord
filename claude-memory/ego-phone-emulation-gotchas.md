---
name: ego-phone-emulation-gotchas
description: "Phone-size (390x844) tests in ego: CDP emulation drops after each round, ego clicks land at 0.9x the target under emulation, and a probe click must swallow every event. Working helper from 2026-12-15."
metadata:
  node_type: memory
  type: project
  originSessionId: 0d816bf4-f0e7-4ee0-99a4-32d2415c52a9
  modified: 2026-12-16T00:07:27.094Z
---

Learned running team test C001-10 (upload from a phone screen) on the live dashboard, 2026-12-15.

- `Emulation.setDeviceMetricsOverride` through `page.cdp()` lasts one ego round only: the next round
  starts at the real window width (1777 px) again. Set it at the start of every round AND reload; setting
  it without a reload left the Design D top bar laid out wider than the screen (buttons at x=500).
- Under emulation, both `page.click()` and `page.mouse.click()` (and raw `Input.dispatchMouseEvent`)
  land at 0.9 x the given coordinates (probably the profile's browser zoom), so taps on the right half
  miss. Measure the factor each round with one probe click and divide target coordinates by it.
  `deviceScaleFactor: 0` does not change this.
- The probe click must swallow pointerdown, mousedown, pointerup, mouseup and click in the capture
  phase on `window`: a probe that stopped only pointerdown let the click through and opened a
  Record Keeping row (`?open=` review view; nothing saved).
- Helper module with `phone()`, `tapXY()`, `tapWhere()`: C:/Users/shahab/ego/c001-10-phone-upload-20261215/lib.mjs
  (local only). Do the steps that need one page state inside a single round.
- Bash heredoc with nested escaped quotes failed in the Bash tool ("unexpected EOF"): write the round
  script with the Write tool and run `ego-browser nodejs -e "await import('file:///...')"`.

Related: [[test-via-ego-shahab]], [[sharepoint-feature-test-list]].
