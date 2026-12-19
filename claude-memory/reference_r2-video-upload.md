---
name: r2-video-upload
description: How to upload video/large media for the marketing site to Cloudflare R2 (bucket voiceaccountant-media) instead of git; keys live only in Windows user env vars
metadata:
  node_type: memory
  type: reference
  originSessionId: fc4119ee-c501-4205-b3c4-9c7c96d4a762
  modified: 2026-12-10T15:50:59.638Z
---

Never commit video (mp4, mov, webm) or other large media to va-website; .gitignore blocks it, never force-add. Videos live on Cloudflare R2, bucket `voiceaccountant-media`, public at `https://storage.voiceaccountant.com/<path>`. Pages and deck.json link the full URL. Small posters (jpg/png under ~300 KB) may stay in git.

**Keys:** stored ONLY as Windows USER environment variables `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` (set 2026-12-10). Never write the values into any file, repo, memory or commit (marketing repo auto-pushes; memory is synced to a shared repo). In a new PowerShell session, load with `[Environment]::GetEnvironmentVariable('R2_ACCESS_KEY_ID','User')` (same for the secret). The key can only read, write, list and delete in that one bucket.

**Upload (PowerShell):** `curl.exe --fail -sS --aws-sigv4 "aws:amz:auto:s3" --user "$($env:R2_ACCESS_KEY_ID):$($env:R2_SECRET_ACCESS_KEY)" -H "Content-Type: video/mp4" -T $file "https://f29849d68493d4e8bb628b0e1babe71e.r2.cloudflarestorage.com/voiceaccountant-media/$key"`. Content-Type: video/mp4, video/webm, video/quicktime (audio: audio/mp4 for m4a).

**Verify every upload:** `curl.exe -sI https://storage.voiceaccountant.com/$key` must be HTTP 200 and Content-Length must equal the local file size. Only then put the URL in the page and commit the page.

**Rules:** path mirrors repo location (arabic/<country>/media/..., assets/demo/..., canada/media/...), lowercase, hyphens, no spaces. Check with curl -I that the path doesn't exist first; never overwrite or delete an existing file, use a new name like -v2 (public URL is cached). On 401/403 or unreachable bucket: stop and ask Shahab, never fall back to git. Fresh clone: `git clone --filter=blob:none` (old videos are in history, ~270 MB).

**Why:** three days of pitch-deck video made the repo 294 MB and broke git for the team (2026-11-29). Related: [[autocommit-leaks-secrets]].
