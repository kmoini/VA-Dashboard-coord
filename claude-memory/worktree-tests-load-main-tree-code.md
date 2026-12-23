---
name: worktree-tests-load-main-tree-code
description: "Dashboard tests in a git worktree with a vendor junction run the MAIN tree's app code, not the worktree's; use a prepend bootstrap"
metadata:
  node_type: memory
  type: feedback
  originSessionId: cbb084b3-4edd-4dcf-b158-246bacbf8973
  modified: 2026-12-17T00:54:27.322Z
---

In a temporary worktree of va-dashboard2 whose `vendor` is a junction to the main tree's vendor, `php artisan test` loads `App\`, `Tests\` and `Database\` from `E:\Projects\va-dashboard2`, not from the worktree (Composer computes its base dir from the real vendor path). Tests then pass or fail on the wrong code (found 2026-12-16, checkpoint-680: an edit "had no effect").

**Why:** the main tree holds other sessions' uncommitted work, so work to push is done in a worktree from origin/main ([[push-pull-first-then-server-commands]]).

**How to apply:** run PHPUnit with a bootstrap file outside the repo that requires `vendor/autoload.php`, calls `setPsr4` for `App\`, `Tests\`, `Database\Factories\`, `Database\Seeders\` to the worktree paths, and removes those prefixes from the loader's class map: `php vendor/phpunit/phpunit/phpunit --bootstrap <file> <tests>`. Check with `ReflectionClass::getFileName()` when in doubt. `php artisan tinker` hangs there, use `php -r`.

Also end the bootstrap with `$_ENV['APP_BASE_PATH'] = $root; $_SERVER['APP_BASE_PATH'] = $root;` (found 2026-12-17): otherwise Laravel takes its base path from the vendor junction, so migrations, lang files, config and routes still load from the main tree and a new migration or lang key is never really tested.

⚠️ 2026-12-18: main tree `vendor` was found EMPTY at 20:28 (most likely a builder agent's `git worktree remove --force` on a worktree that still had its vendor junction: it deletes THROUGH the junction). Restored with `composer install` in the main tree. Rule: ALWAYS `cmd //c "rmdir vendor"` (junction only) BEFORE `git worktree remove`, and tell every builder agent this in its brief.


⚠️ 2026-12-21: `git worktree remove --force` on a worktree whose vendor is a JUNCTION to the main vendor DELETED the main vendor contents (followed the junction). Before removing, delete the junction itself first (`cmd //c rmdir <wt>\vendor`), then remove the worktree. Recovery: `composer install` in the main tree.
