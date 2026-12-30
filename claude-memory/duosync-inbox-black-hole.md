---
name: duosync-inbox-black-hole
description: "DuoSync inbox messages were deleted unseen until 2026-12-10 (start hook printed invalid JSON after clearing the inbox). FIXED in both repos, plus automatic recovery of messages that teammates' old hooks still eat."
metadata:
  node_type: memory
  type: project
  originSessionId: e773492c-9cf4-4c8f-84be-13bde56675f5
  modified: 2026-12-11T03:00:20.335Z
---

Found and fixed on 2026-12-10, with the owner's yes.

**The bug.** Before the fix, `duosync-start.sh` (marketing and dashboard copies) cleared `inbox_<owner>.md`, committed and pushed, and only then printed `{"context": "..."}` built with printf.
- Raw newlines and unescaped quotes made that output invalid JSON.
- Claude Code logged `hook_non_blocking_error` ("not valid JSON") and dropped the whole output. On Shahab's machine, 62 of 65 marketing sessions had this error.
- `duosync-prelock.sh` also cleared the inbox mid-session. It printed on stderr with exit 0, which Claude never sees.

**Fix 1** (marketing `da5ec10`, dashboard `03fcfe03`):
- The start hook prints `hookSpecificOutput.additionalContext` built with python `json.dumps`.
- It clears the inbox only after printing.
- Prelock no longer touches the inbox.

**Fix 2, recovery** (marketing `4d272ef`, dashboard `1eabcdf4`):
- The new hook's clear commit is "DuoSync: <Owner> read inbox (delivered)".
- Old hooks commit "read inbox, clearing" or "read inbox mid-session". An old-style clear made after 2026-12-11T02:00Z therefore means a lost message.
- The new start hook shows that message once from git history, labelled "Recovered".
- It lists the commit in `recovered_<owner>.txt` in coord, so no machine shows it twice.
- Tested on a throwaway coord: start-hook eat, mid-session eat, normal delivery, no repeat.

**Lost before the fix.** Recovered by hand on 2026-12-10 and answered: Kamyar's Dec 5 and Dec 6 briefs, his Dec 9 reminder and his Dec 10 n8n request, plus Amin's copy of the Dec 9 reminder.

**Why:** Kamyar saw the "read inbox" commits, assumed his messages had been read, and got no reply for days.

**How to apply:**
- A teammate's first new-hook run (at session start or via /duosync after a pull) shows anything their old hook ate. Older losses, from before the cutoff, are still in `git show <commit>^:inbox_<name>.md`.
- The coord repo is PUBLIC: never put secret webhook URLs or keys in an inbox. Send those by email.

Related: [[duosync-shared-memory]], [[duosync-silent-push-failure]], [[duosync-coord-silent-divergence]], [[cpa-outreach-click-alert]].
