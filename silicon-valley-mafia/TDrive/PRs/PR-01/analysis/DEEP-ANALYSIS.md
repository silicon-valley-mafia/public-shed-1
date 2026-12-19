# PR #1 — Deep analysis

Source: [TDrive PR #1](https://github.com/silicon-valley-mafia/TDrive/pull/1)

## Lifecycle

Title: [CI mirror] Upstream PR #201 path bar, all-platform CI. Created 2026-11-24T15:26:17Z; closed 2026-11-30T20:53:39Z. GitHub reports `merged=false`. Head `feat/182-path-bar` at `727859742a5fb217bc80ed8018e73d85521413ee`; base `master` at `eae184b5ad47a2238cfbd8043673d0a4df0a4c66`. PR metadata reports 35 commits, 16 changed files, 1,681 additions and 24 deletions. The PR body says this is a fork-internal CI mirror of upstream `jeetrex17/TDrive#201`, says never merge, and instructs closing when upstream #201 lands. Thus closed state is not proof of merge into fork master. Metadata also exposes merge_commit_sha `0358eb73f6495ab0671a674a68ca34a5f6f0abb8`; this does not change the explicit merged=false state.

## Goal and behavior

Adds typed/pasted path navigation to the desktop breadcrumb. Ctrl/Cmd+L or clicking the blank trail space opens a text field. Enter resolves a drive-relative folder or file path; a folder opens directly, while a file opens its parent and schedules that row for focus. Escape restores the breadcrumb. Error feedback distinguishes empty, local path, link, too-long, missing, ambiguous and file-not-folder cases.

## Architecture

`frontend/src/modules/drive-path.ts` contains the domain types, parser, name matching and segment walk. The final parser reads the first non-empty line, strips quotes and bidi/BOM marks at its edges, supports slash/backslash and dot/dot-dot segments, and bounds input (8192 code units before normalization, 4096 normalized path chars, 256 segments). It explicitly recognizes `file:` URIs, other URI schemes, Windows drive-letter paths and UNC paths. It matches exact names first and then NFC-normalized lower-case variants. Root raw Telegram files are combined with managed root files and deduplicated by message id; name collisions between distinct objects are surfaced as ambiguous. Listing promises are cached for one resolution, including the leading-drive-label retry.

`frontend/src/modules/path-navigation.ts` supplies `getFolderContents` reads per segment and the raw-root file read. It captures drive, current folder, history generation, request token and caller cancellation predicate. It yields to newer navigation, Back/Forward, drive changes, virtual views and canceled/reopened fields. On success it clears search, closes channel overlay, updates folder state, schedules file focus if needed, renders breadcrumb and refreshes rows.

`frontend/src/ui/chrome/Breadcrumb.svelte` owns the editor interaction. Final implementation overlays the editor in a persistent breadcrumb row to avoid toolbar reflow. It keeps the hidden trail out of the accessibility tree while editing, supports keyboard shortcuts, Escape/Enter, focus containment, selectable errors, multiline text and URI-list clipboard, touch/hover affordances, forced-colors outline and older WebKit focus compatibility. AppShell wires submission and edit-start callbacks.

## Cross-commit development patterns

The 35-commit history shows successive correction of clipboard behavior (including GNOME Files basename + file URI), raw Telegram root-name collisions, keyboard shortcut ownership, focus handling, asynchronous request ordering, history navigation races, and toolbar layout. The parser briefly used Unix-style local path heuristics (`/Users`, `/home`, `~`, environment variables), but commit 33 removed them to avoid guessing; final code retains explicit `file:` / drive-letter / UNC detection only. Commit 35 optimizes first-line scanning, bidi mark stripping, one-pass name matching and per-resolution listing reuse.

## Status, trade-offs and verification

**Implementation status at branch head:** feature is present and hardened in this branch. **PR integration status:** not established; GitHub says closed and merged=false, matching the stated mirror lifecycle.

Resolved within the PR sequence: typed path parsing and navigation, file selection, explicit error categories, root raw-file ambiguity, URI clipboard precedence, direction-mark cleanup, bounded paste, focus and shortcut ownership, async request/history ordering, stable toolbar layout, and per-resolution performance caching.

Risks / limits: segment reads are still serial so latency grows with path depth; name fallback uses JavaScript lower-case rather than complete Unicode case folding; first-line and length limits are in JS code units rather than UTF-8 bytes. Final code comments state backend raw-root file read errors become an empty list, so such an error may appear as not-found. The tests were inspected but not executed in this audit. Selected commit workflow lookup returned no associated runs; this is not proof that no CI ran under another event/ref. Upstream integration is not inferred.

## References

- [Pull request](https://github.com/silicon-valley-mafia/TDrive/pull/1)
- [Head commit](https://github.com/silicon-valley-mafia/TDrive/commit/727859742a5fb217bc80ed8018e73d85521413ee)
- [drive-path.ts](https://github.com/silicon-valley-mafia/TDrive/blob/727859742a5fb217bc80ed8018e73d85521413ee/frontend/src/modules/drive-path.ts)
- [path-navigation.ts](https://github.com/silicon-valley-mafia/TDrive/blob/727859742a5fb217bc80ed8018e73d85521413ee/frontend/src/modules/path-navigation.ts)
- [Breadcrumb.svelte](https://github.com/silicon-valley-mafia/TDrive/blob/727859742a5fb217bc80ed8018e73d85521413ee/frontend/src/ui/chrome/Breadcrumb.svelte)
- [folder-history.ts](https://github.com/silicon-valley-mafia/TDrive/blob/727859742a5fb217bc80ed8018e73d85521413ee/frontend/src/modules/folder-history.ts)
