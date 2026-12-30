---
name: claude-usage-check
description: "Usage-limit tooling: the usage-check skill (on-demand plan usage), usage-guard with Shahab's headless source (automatic warnings + HANDOFF.md), fork/PR/install details"
metadata:
  node_type: memory
  type: reference
  originSessionId: 753d50ec-2cdc-4fe1-b0ce-67708df2085d
  modified: 2026-12-22T19:44:05.917Z
---

**usage-check skill** (on demand: "how much usage is left", "work until 98%"):
- Repo https://github.com/shahabarvin/claude-usage-check (PUBLIC, author Shahab Avin). Install: `git clone https://github.com/shahabarvin/claude-usage-check ~/.claude/skills/usage-check`. Cloud session: paste "Clone https://github.com/shahabarvin/claude-usage-check into ~/.claude/skills/usage-check, follow its SKILL.md and check my usage." (cloud test result still UNCONFIRMED).
- Scripts make one `claude -p --output-format stream-json --verbose` call and parse `rate_limit_event` (`unifiedWindows.<w>.utilization` is a 0-1 fraction). Since 520eb70 a slim call first (`--effort low --system-prompt ... --tools '' --strict-mcp-config --disable-slash-commands --no-session-persistence --settings '{"disableAllHooks":true}'`): about 2,000 input tokens instead of about 45,000, no transcript; plain call once as fallback.
- Binary: `CLAUDE_CODE_EXECPATH` first (validated with --version). `apiKeySource: none` is normal for a claude.ai login. Number = the account currently logged in (after an account switch it showed 8% instead of 83%).
- Per-model weekly windows exist (`seven_day_opus`, `seven_day_sonnet`; also seen in the binary: seven_day_oauth_apps, seven_day_cowork, seven_day_overage_included).

**v2 (c909185, 2026-12-21): zero tokens by default.** `scripts/usage.py` (stdlib Python) takes the freshest free reading: Claude Code's own cache `~/.claude.json` → `cachedUsageUtilization` (`fetchedAtMs`, `accountUuid` checked against `oauthAccount.accountUuid`; `utilization.limits[]` has session, weekly_all, weekly_scoped with `scope_key` e.g. fable, team_daily, team_weekly; `seven_day_breakdown` = per-surface shares), usage-guard's cache, its own `~/.claude/usage-check/last.json`. Pays (~2K Haiku tokens) only if all 5-hour/weekly readings are older than `--max-age` (default 15 min); `--cached` never pays, `--fresh` always. SKILL.md has the decision procedure (quick question / frequency / hand-off or wait; defer to usage-guard when installed). 12 tests in `tests/test_usage.py`. Verified: a fresh Haiku session picked the skill by itself and used the free reading. Facts: `claude -p "/usage"` is NOT local (goes to the model, ~2K tokens) and refreshes nothing; headless calls don't refresh `cachedUsageUtilization` either (Claude Code refreshes it at sign-in and now and then).

**2.0.0 (29d306d, 2026-12-21): skill + automatic guard in one folder.** Owner wanted the original's capability built in, not a separate install. A folder in `~/.claude/skills/` that has `.claude-plugin/plugin.json` is adopted by Claude Code as a plugin (`usage-check@skills-dir`, "loaded"), hooks included; the root SKILL.md stays the personal skill `usage-check`; plugin skills under `skills/` become `usage-check:handoff|setup|status`. Guard = usage-guard's engine vendored in `scripts/usage_guard.py` (MIT notice in THIRD-PARTY-NOTICES.md), defaults headless_fallback=true, api_fallback=false, plus Claude Code cache as a free source and per-model (seven_day_<family>) and team limits. Config file name kept `usage-guard.json` (compatible). Data dir `~/.claude/plugins/data/usage-check-skills-dir`. 48 tests (need `NO_PROXY='*'` and `PYTHONIOENCODING=utf-8` on Shahab's Windows). Verified end to end 2026-12-21. The separate usage-guard (fork) was UNINSTALLED here and its marketplace removed to avoid double hooks; fork repo + PR #9 stay. License: MIT, Copyright (c) 2026 Shahab Avin (owner decision 2026-12-22, d8ed407); usage-guard's parts keep their notice in THIRD-PARTY-NOTICES.md. Shared with colleagues via the repo link + `git clone` into `~/.claude/skills/usage-check`.

**Prior art (checked 2026-12-21):** usage-guard (MohammadMD1383/claude-plugins) already does automatic warnings + HANDOFF.md before the limit; ccusage does daily/weekly/session/model token and cost reports. Owner decision 2026-12-21: no competing tool; contribute the headless method to usage-guard under Shahab's name.

**usage-guard with the headless source:**
- Fork https://github.com/shahabarvin/claude-plugins, local clone `d:/Projects/claude-plugins` (remote `upstream` = MohammadMD1383). Branch `headless-fallback` (2b26a4c, v1.1.0); fork `main` = same commit. PR https://github.com/MohammadMD1383/claude-plugins/pull/9 (open, by shahabarvin).
- Installed on Shahab's Windows machine: `usage-guard@mohammadmd-plugins` from the fork, user scope, `pluginConfigs` headless_fallback=true, api_fallback=false (never reads the OAuth token). Data: `~/.claude/plugins/data/usage-guard-mohammadmd-plugins`. Verified end to end 2026-12-21 (hooks spawned the background check, windows recorded with src `headless`). Background check at most every 10 min while Claude is active.
- When PR #9 merges: the upstream marketplace has the same name (`mohammadmd-plugins`); remove the fork marketplace before adding upstream.
- Marketing repo (f276e5a): `HANDOFF.md` gitignored and `.claude/usage-guard.json` = `{"auto_commit": false}`, because that site serves repo-root files publicly. See [[marketing-site-serves-repo-files]].
- Windows dev notes: upstream tests need `PYTHONIOENCODING=utf-8`; `test_fetch_and_backoff` fails locally (a localhost proxy catches 127.0.0.1); `site/build.py` needs `PYTHONUTF8=1`.

Gotchas: Claude Code 2.0.62 emits no `rate_limit_event`; 2.1.306 and 2.1.333 do. Usually only `seven_day` and `five_hour` come back. The old statusLine script (`~/.claude/statusline-usage.py`) never runs in the VS Code extension here (its output file never appeared).
