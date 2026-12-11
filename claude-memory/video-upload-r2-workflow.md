---
name: video-upload-r2-workflow
description: "HARD RULE (2026-12-10) for the marketing repo (va-website): video never goes in git; upload to Cloudflare R2 bucket voiceaccountant-media with curl, verify, then link the storage.voiceaccountant.com URL"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d6e515cc-0f52-4826-8599-fbb64233a9c9
  modified: 2026-12-10T15:43:06.282Z
---

Rule given by Amin on 2026-12-10 (pasted team instruction) for the VoiceAccountant marketing repo (va-website).

**Rule:** never commit video (mp4, mov, webm) or other large media to git. `.gitignore` blocks them; never force-add. Videos live on Cloudflare R2, bucket `voiceaccountant-media`, served publicly at `https://storage.voiceaccountant.com/<path>`. Pages and `deck.json` link to that full URL. Small posters/thumbnails (jpg/png under about 300 KB) may stay in git.

**Why:** pitch-deck video made the repo about 294 MB and broke fetch/push for the team; video cannot be removed from git history. The repo auto-commits and auto-pushes.

**Keys:** stored ONLY as Windows USER environment variables `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` (set on Amin's machine 2026-12-10). ⚠️ NEVER write the key values to any repo file, commit, or Claude memory (memory is synced to a shared repo, see [[duosync-shared-memory]] and [[autocommit-leaks-secrets]]). The key can only read/write/list/delete objects in `voiceaccountant-media`.

Load into the current PowerShell session (setx only affects new processes):
`$env:R2_ACCESS_KEY_ID = [Environment]::GetEnvironmentVariable('R2_ACCESS_KEY_ID','User'); $env:R2_SECRET_ACCESS_KEY = [Environment]::GetEnvironmentVariable('R2_SECRET_ACCESS_KEY','User')`

**How to apply (upload one file, PowerShell):**
```
$file = "C:\path\to\opening-en.mp4"; $key = "arabic/qatar/media/opening-en.mp4"
curl.exe --fail -sS --aws-sigv4 "aws:amz:auto:s3" --user "$($env:R2_ACCESS_KEY_ID):$($env:R2_SECRET_ACCESS_KEY)" -H "Content-Type: video/mp4" -T $file "https://f29849d68493d4e8bb628b0e1babe71e.r2.cloudflarestorage.com/voiceaccountant-media/$key"
```
Content-Type: `video/mp4` for .mp4, `video/webm` for .webm, `video/quicktime` for .mov. On macOS/Linux: export the same two variables, use `curl`.

**Verify every upload:** `curl.exe -sI "https://storage.voiceaccountant.com/$key"` must return HTTP 200 and Content-Length equal to `(Get-Item $file).Length`. Only then put the URL in the page or deck and commit the page (without the video).

**Rules:**
- Bucket path mirrors where the file would sit in the repo (`arabic/<country>/media/...`, `assets/demo/...`). Lowercase, hyphens, no spaces.
- Before uploading, `curl -I` the public path to see if it exists. Never overwrite or delete an existing video. Changed video = new name (for example `-v2.mp4`); the public URL is cached, an overwrite can keep serving the old file.
- Many files: loop the same command and verify each file.
- On 401/403 or bucket unreachable: stop and ask Shahab. Never fall back to committing the video to git.
- Fresh clone (old videos still in history, about 270 MB): `git clone --filter=blob:none https://github.com/Amin88-hub/va-website.git`
