---
name: wait-for-user-test-before-deploy
description: "SUPERSEDED 2026-12-04: no waiting for a person's test. Claude tests its own changes (automated + ego browser test) and ships, then reports."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 17bad86a-d76b-4d18-8ff0-27c8095a333f
---
**Superseded 2026-12-04** by [[no-review-gate]] and [[test-via-ego-shahab]]: the owner said Amin is not a
reviewer and Claude tests with the browser itself. Build, test (automated and a browser test by a
background agent), then commit, push and deploy under [[deploy-permission-shahab]], and report.

History: from 2026-06-25 to 2026-12-04 the rule was to stop after building and wait for the user (or
Amin) to test before checkpoint and deploy.
