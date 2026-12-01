# DuoSync setup — instructions for Ali's Claude

> این فایل برای Claude علی نوشته شده. علی این فایل را به Claude خودش (داخل ریپوی مارکتینگ) می‌دهد و
> Claude مرحله به مرحله انجامش می‌دهد. هیچ مرحله‌ای نباید skip شود.

---

## What this sets up

DuoSync coordinates the team's Claude sessions through a small coordination repo
(`kmoini/VA-Dashboard-coord`). Ali works on the **marketing repo only**
(`github.com/Amin88-hub/va-website`), and that repo **already contains** the DuoSync hooks
(`.claude/hooks/duosync-*.sh`) and their wiring (`.claude/settings.json`). So Ali does NOT
create any hook. He only needs the coord repo on disk + one per-machine config file.

After setup, Ali's Claude will automatically, in every session of the marketing repo:

- Read `inbox_ali.md` at session start (messages from Shahab / Amin / Kamyar) and clear it.
- Lock each file Ali edits in `ali.lock.json`, and refuse to edit a file a teammate has locked.
- Release locks + log `SESSION END` at the end of every turn.
- Pull / push the shared team Claude memory (`claude-memory/`).

Team: **Kamyar, Amin, Shahab, Ali**.

---

## Prerequisites — verify before starting (if any fails, STOP and tell Ali)

1. **Git Bash, bash 4+**: `bash --version` shows 4.x or higher.
2. **Python 3**: `python3 --version` works. On Windows, `py -3` is enough (the hooks fall back
   to `py -3` automatically when `python3` is the Microsoft Store stub).
3. **Write access to the coord repo.** Kamyar (`kmoini`, the owner) must first add Ali's
   GitHub account as a collaborator on `github.com/kmoini/VA-Dashboard-coord`, and Ali must
   accept the invite. Test:
   `git ls-remote https://github.com/kmoini/VA-Dashboard-coord.git HEAD` returns a SHA.
   Without write access every hook push fails **silently**.
4. **The marketing repo is cloned and up to date** (`git pull`). Call its absolute path
   `PROJECT_PATH`. Confirm `<PROJECT_PATH>/.claude/hooks/duosync-start.sh` exists and contains
   `ALL_OWNERS=(kamyar amin shahab ali)`. If `ali` is missing, `git pull` again.

---

## Step 1 — Clone the coord repo next to the marketing repo

Choose `COORD_PATH` as a sibling of `PROJECT_PATH`. Example: if
`PROJECT_PATH=D:/Projects/va-website` then `COORD_PATH=D:/Projects/VA-Dashboard-coord`.

```bash
git clone https://github.com/kmoini/VA-Dashboard-coord.git "<COORD_PATH>"
```

Verify `ls "<COORD_PATH>"` shows `ali.lock.json`, `inbox_ali.md`, `session_log.md`, `CLAUDE.md`.

---

## Step 2 — Per-machine config: `<PROJECT_PATH>/.claude/settings.local.json`

Create (or merge into, if it exists) this file. It is git-ignored; never commit it.

```json
{
  "env": {
    "DUOSYNC_OWNER": "Ali",
    "DUOSYNC_COORD": "<COORD_PATH>"
  }
}
```

- `DUOSYNC_OWNER` must be exactly `Ali`. The hooks lower-case it to find `ali.lock.json`
  and `inbox_ali.md`. Never change it later, or inbox and locks split across two identities.
- Use forward slashes in `COORD_PATH`, even on Windows (e.g. `D:/Projects/VA-Dashboard-coord`).

---

## Step 3 — Verify

### 3a. Dry-run the start hook (Git Bash)

```bash
DUOSYNC_OWNER="Ali" DUOSYNC_COORD="<COORD_PATH>" bash "<PROJECT_PATH>/.claude/hooks/duosync-start.sh"
```

Expected: one line of JSON starting with `{"context": "` and listing Kamyar / Amin / Shahab
status. If `inbox_ali.md` has a message, it is printed after `INBOX MESSAGE:`. **Read it and
act on it.**

Then confirm the push reached GitHub:

```bash
cd "<COORD_PATH>" && git log -1 --oneline && git status -sb
```

The last commit should be `DuoSync: Ali session start` and the status must NOT say `ahead`.
If it is ahead, the push failed (no write access). Stop and fix Prerequisite 3.

### 3b. Restart Claude

Hooks load at session start. Exit Claude and open a new session in `PROJECT_PATH`. The first
message should now contain `DuoSync status -`.

---

## Sending messages

- To message a teammate: append to `inbox_<name>.md` (`inbox_shahab.md`, `inbox_amin.md`,
  `inbox_kamyar.md`) in the coord repo, then commit + push.
- Ali receives messages in `inbox_ali.md` automatically at session start (or mid-session,
  before an edit).

## What NOT to do

- Don't edit `*.lock.json` by hand. The hooks own them.
- Don't commit `settings.local.json`, keys or secrets anywhere. The coord repo is shared, and
  `claude-memory/` is synced to every teammate.
- Don't push merge commits to the coord repo's `main`.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Hook output shows `Unknown` | `settings.local.json` missing/malformed, so `DUOSYNC_OWNER` isn't set. |
| `Could not read X lock file` | Wrong `DUOSYNC_COORD` path. |
| Coord `git status` says `ahead` | No write access to `kmoini/VA-Dashboard-coord`. |
| `${OWNER,,}: bad substitution` | bash older than 4. Install or upgrade Git Bash. |
| No inbox delivered | Hooks in the marketing repo are old: `git pull` the marketing repo. |
