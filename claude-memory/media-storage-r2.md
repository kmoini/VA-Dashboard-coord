---
name: media-storage-r2
description: "Video and large media never go in git; they live on Cloudflare R2 bucket voiceaccountant-media served at storage.voiceaccountant.com (set up 2026-11-29), with how to upload and the marketing-repo gotchas"
metadata:
  node_type: memory
  type: project
  originSessionId: 80ff4f6a-8291-41ee-8ba2-87917555ef1b
  modified: 2026-12-10T15:44:59.855Z
---

Owner rule (2026-11-29): no video or large media in any git repo. Video lives on Cloudflare R2, bucket `voiceaccountant-media`, public at `https://storage.voiceaccountant.com/<path>`. The rule is written in the marketing repo's `Claude.md`, and its `.gitignore` blocks `*.mp4`, `*.mov`, `*.webm`.

**Why:** colleagues committed six Gulf pitch decks (`arabic/<country>/media/`, 185 mp4, 237 MB of a 294 MB repo) in three days; git fetch and push then failed mid-transfer on Shahab's machine for a whole night.

**What was done:** all 185 deck videos uploaded to R2 under the same paths (`arabic/qatar/media/opening-en.mp4` etc.), verified by size (all) and by git blob hash (sample), each `arabic/*/deck.json` now holds absolute storage URLs, and the videos were removed from the repo head (commit 5128e73). Posters (jpg) stay in git. The ~27 demo videos under `assets/` (about 20 MB) were deliberately NOT moved: their URLs sit in SEO VideoObject data and tests. Git history still contains the old videos; rewriting history was not done.

**How to apply:**
- Cloudflare account that holds the voiceaccountant.com zone and R2: Kamyar's (moinikamyar@gmail.com), account id f29849d68493d4e8bb628b0e1babe71e. In ego-browser the signed-in profile is "kamyar" (`Profile 54`); a new task space in another profile is NOT signed in.
- Teammate uploads (2026-11-30): an account R2 token "team-video-upload (voiceaccountant-media)", Object Read & Write on that bucket only, was created 2026-11-30 and handed to Ali (owner clicked Create; the auto-mode classifier blocks Claude from creating tokens). Tested: upload 200, public read 200, delete 204, other bucket 403. The ready-to-send teammate prompt (keys included) is saved on Shahab's PC at `C:\Users\shahab\AppData\Local\voiceaccountant\r2-video-upload-prompt.txt` (moved there 2026-12-10: Windows Temp cleanup had deleted the first copy under `AppData\Local\Temp\voiceaccountant\`; restored byte-identical, 2934 bytes, from Claude's file-history snapshot of session 17c315a2; keys re-checked that day, R2 read 200). When Shahab asks for the upload prompt or its address, give that path (check it still exists; Cloudflare cannot re-show the secret, so a lost file means a new token; Claude's transcripts and file-history are a fallback only for about 30 days). Teammates keep the keys in USER env vars R2_ACCESS_KEY_ID / R2_SECRET_ACCESS_KEY, never in a repo or in memory (this memory pool is pushed to the coord repo). Upload with Windows curl.exe: `--aws-sigv4 "aws:amz:auto:s3" --user KEY:SECRET -T file https://f29849d68493d4e8bb628b0e1babe71e.r2.cloudflarestorage.com/voiceaccountant-media/<path>`; verify with `curl -I https://storage.voiceaccountant.com/<path>`. Changed videos get a new file name, because the public URL is cached. Other existing R2 tokens: "claude-code-readonly" (user token, Admin Read only, all buckets, until 2027-11-02) and "snapdance-railway-media" (other project).
- Without a token, upload through the signed-in dashboard page: `PUT /api/v4/accounts/<acc>/r2/buckets/voiceaccountant-media/objects/<key>` with the cookie session works from `page.evaluate`. `page.evaluate` times out at 15 s, so start the fetch, store the result on `window`, and poll for it.
- The local marketing clone on Shahab's machine is now a partial clone (`--filter=blob:none`), which is why fetch works again; old video blobs are simply never downloaded. A backup tag `backup/local-before-sync-2026-11-29` marks the pre-sync local head.
- When git transfers fail in that repo, commits can be published through the GitHub git-data API (blobs, tree, commit, ref) and merged with `POST /merges`. See [[marketing-site-suite]].
