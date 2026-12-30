---
name: no-claude-attribution
description: "Owner rule 2026-12-21 - Claude must never appear among GitHub contributors - no Co-Authored-By Claude trailer, no Claude line in PRs"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 956c48b9-8c8c-4866-a418-426415a84771
  modified: 2026-12-21T20:44:44.790Z
---

Never add Claude attribution to git commits or pull requests: no `Co-Authored-By: Claude ...` trailer, no "Generated with Claude Code" line, no Claude-Session link. The owner (Shahab) said on 2026-12-21: Claude's name must not be among a repository's contributors.

**Why:** a Co-Authored-By trailer makes GitHub list Claude as a contributor. It happened on the public repo shahabarvin/claude-usage-check. That commit was rewritten without the trailer and force-pushed (86b954d, content unchanged).

**How to apply:**
- Published work carries Shahab's name, not Claude's (owner, 2026-12-21: "the name should be Shahab's, not Claude's"): commits authored by Shahab Avin, forks and PRs from the `shahabarvin` account, PR text written in his voice. Example: usage-guard PR #9.
- On Shahab's Windows machine it is enforced in `~/.claude/settings.json`: `"attribution": {"commit": "", "pr": "", "sessionUrl": false}`. On other machines and in cloud sessions, follow this rule by hand. It takes precedence over Claude Code's default attribution reminder.
- Old history: most commits in the team repos already carry the trailer (counted 2026-12-21: marketing 209/248, dashboard 4560/4998, mobile 410/497, qb-migrator 46/69). Do not rewrite those histories: it breaks every teammate's clone and the servers' git-pull deploys. Recommended to the owner to leave them as they are; default if he does not answer = leave as is.
