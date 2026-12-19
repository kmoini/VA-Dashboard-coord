---
name: reference-ego-browser
description: "ego lite browser (ego-browser CLI) is the user's default for any browser task; skill registered at ~/.claude/skills/ego-browser; exe not on PATH in some shells"
metadata:
  node_type: memory
  type: reference
  originSessionId: 0b02caf8-1a36-4237-a5ff-bb7425048ce7
  modified: 2026-11-21T23:32:02.629Z
---

User wants ego-browser used for ANY browser task in any project (skill at `~/.claude/skills/ego-browser/SKILL.md`; run `ego-browser skill` first each time). Do not clear cookies/storage; do not buy/send/post/delete unless asked for that exact action.

Windows gotcha (2026-11-21): `ego-browser` was NOT on PATH in the Claude shell. Full path: `C:\Program Files\Citro Labs\ego lite\Application\<version>\ego-browser.exe` (was 0.6.3.17; version folder changes on upgrade, glob it). In PowerShell write a UTF-8 .mjs file (under C:/Users/kamyar.m.HLRI/ego/<goal>/) and run `ego-browser nodejs -e "await import('file:///...')"`.
