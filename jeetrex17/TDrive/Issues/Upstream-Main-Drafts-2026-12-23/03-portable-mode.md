# Source 03 - Genuinely portable desktop mode

**Primary disposition: DRAFT_ISSUE**

## Source request
Provide an opt-in desktop portable mode in which the complete TDrive-owned local state travels with the executable folder. The proposal explicitly excludes TeraBox integration unless separately confirmed.

Source proposal: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/03-portable-mode.md (blob 9d99d7762493b98504fec2572306708b6df92a75).

## Current upstream mainline evidence
- Repository metadata was refreshed on 2026-12-23: default branch is `master`; branch HEAD is `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` (commit authored 2026-12-06 12:48:33 UTC).
- Latest stable release endpoint returns `v2.4.0`, published 2026-12-06 15:45:57 UTC, target `master`. The release is not newer than the current branch HEAD.
- `backend/datadir/datadir.go` (blob `70d01f328a0f927bb18219e0cff11923f0b48d27`) centralizes application data and cache roots. On desktop/daemon/CLI, data defaults to `os.UserConfigDir()/TDrive` and cache to `os.UserCacheDir()/TDrive`. It exposes independent `Set` and `SetCache` base overrides; the comments state mobile hosts set overrides at startup. There is no portable-mode selector or executable-relative default in this package.
- `backend/datadir/datadir_test.go` (blob `59e19328e721a5708cc6923b80275d8b54ed7397`) explicitly tests the user-config/user-cache defaults, independent overrides, private 0700 directories, temporary cache files and cleanup. These tests do not test a desktop portable profile.
- `backend/auth/config.go` (blob `9d4c7de20570088ce50cbf067dc9951ed22ddca0`) persists the selected Telegram channel config under `datadir.Dir()/config.json`; `backend/auth/session_storage.go` stores the Telegram session at a supplied path using private-file writing. These are state categories that a complete portability design must account for, not just the cache.
- `docs/architecture/runtime-and-platforms.md` (blob `f3833c9601738d5b8fc4e9e250cb7593475f8744`) documents desktop shared data/cache helpers and separate mobile overrides. It does not document a desktop portable mode. The same guide warns GUI and CLI daemon are alternative owners guarded by the shared process lock.
- `CONTRIBUTING.md` and `TESTING.md` were re-read. Substantial behavior changes should be discussed before implementation; tests should cover observable behavior, persistence and platform boundaries, and distinguish unit tests from native/platform integration evidence.

## Existing issue/PR overlap and release state
- Community README identifies upstream issue #206 as cache/temp path and RAM-backed storage; it is narrower than a complete portable installation. It also references fork PR #2 for desktop cache-location configuration. These must be treated as overlap to reconcile, not as proof that all local state can be relocated.
- A complete exhaustive issue/PR history search for all portable-mode terms has not yet been finished in this invocation. Therefore issue/PR duplication clearance is **provisional**.
- v2.4.0 contains the same recorded datadir architecture as current master; no separate released portable-mode support was established.

## Disposition rationale
**DRAFT_ISSUE, medium confidence.** Current source explicitly retains desktop data and cache under OS user directories and tests those defaults. Independent overrides exist as internal APIs, but no evidence was found in the inspected datadir package/runtime architecture that desktop users can select a portable profile beside the executable. Existing #206/fork PR #2 concern cache paths, not demonstrably the complete portable state.

## Draft issue
### Title
Add an opt-in portable desktop data profile

### Body
Desktop TDrive currently resolves its data and cache roots through the operating system's user config and cache directories. Moving the executable folder therefore does not move the complete TDrive installation state.

Add an explicit, opt-in portable mode for desktop installations. When enabled, TDrive should resolve all application-owned local state through a documented directory beside the executable (or an explicit portable root), while leaving installed-mode defaults unchanged.

Acceptance criteria:
- Define and inventory every TDrive-owned local path: configuration, Telegram session/authentication material, encryption/vault metadata and keys, databases/projections, logs, cache, transfer staging, updater state and recovery-critical files.
- Make portable mode explicit and deterministic; do not silently activate it merely because a marker file happens to exist in an unsafe location.
- Keep sensitive files private and protected. Do not weaken Telegram session, vault or encryption-key protections to make the folder movable.
- Detect an unwritable, read-only or unavailable portable root and show an actionable error. Do not silently fall back to the original user's Local/Roaming/config/cache directories, because that would split state and violate portability.
- Preserve installed-mode paths and behavior for existing users.
- Define safe migration in both directions, backup/restore, cross-PC movement, removable-drive removal and safe-ejection behavior.
- Keep process-lock ownership and GUI/daemon exclusivity correct when the data root changes.
- Add tests proving portable mode keeps all owned paths inside the selected root, rejects unsafe fallback, preserves permissions, and leaves installed-mode defaults unchanged. Add platform integration coverage for Windows, macOS and Linux where path semantics differ.

## Open questions before publication
- Confirm whether portable mode is desktop-only (the source proposal says desktop) and which OSes are in scope.
- Reconcile #206 and fork PR #2, including whether cache-path preferences already have a committed implementation elsewhere.
- Inventory every path beyond the inspected datadir/auth config/session paths; this draft must not claim a complete audit yet.
- Verify the actual process-lock path, updater staging and logs follow the selected root or explicitly document exceptions.
- Complete exhaustive related issue/PR search and inspect relevant historical discussions before publication.

Upstream `jeetrex17/TDrive` remains strictly READ-ONLY. No upstream issue, comment, PR, branch, commit or code was created or modified.

**Prepared by ChatGPT (OpenAI).**
