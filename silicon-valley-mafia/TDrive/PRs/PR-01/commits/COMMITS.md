# PR #1 — Commit-by-commit documentation

Source: [TDrive PR #1](https://github.com/silicon-valley-mafia/TDrive/pull/1)
Audited head: `727859742a5fb217bc80ed8018e73d85521413ee`
Inventory: **35 commits**; every commit diff was retrieved and reviewed.

## 01. [`1f6920f2dfe144536de867a35e9edf08b3fb3bdd`](https://github.com/silicon-valley-mafia/TDrive/commit/1f6920f2dfe144536de867a35e9edf08b3fb3bdd)

**feat: resolve typed drive paths for the breadcrumb**
Author: Deepesh J · Date: 2026-11-24T12:26:07Z
**Classification:** Feature

Adds `drive-path.ts` domain types, bounded parser and segment resolver; `path-navigation.ts` adapter; breadcrumb edit-request store. Handles slash/backslash, quoted paths, dot/dot-dot, 4096-character/256-segment limits, NFC + lower-case fallback matching, root raw Telegram files, ambiguity and file targets. App adapter applies path only if request remains current. Motivation: typed/pasted navigation without whole-drive scan. Status: core implemented and refined later. Pros: explicit result types and lazy traversal. Cons: serial latency scales with depth; lowercasing is not full Unicode case folding.

## 02. [`bf4ee27ddc081c98d84b5d32889dfe0f54cac6df`](https://github.com/silicon-valley-mafia/TDrive/commit/bf4ee27ddc081c98d84b5d32889dfe0f54cac6df)

**test: cover drive path parsing and the breadcrumb path field**
Author: Deepesh J · Date: 2026-11-24T12:27:14Z
**Classification:** Test

Adds domain and DOM tests for path parsing, matching, resolution and breadcrumb behavior. Status: test-only; adds protection but doesn't alter runtime. Pros: isolates parser rules. Cons: no proof tests ran; they were not executed in this documentation audit.

## 03. [`b9c318ef829ee4eb57d0d8f096f239d8fd67d646`](https://github.com/silicon-valley-mafia/TDrive/commit/b9c318ef829ee4eb57d0d8f096f239d8fd67d646)

**feat: type or paste a path into the breadcrumb**
Author: Deepesh J · Date: 2026-11-24T12:28:18Z
**Classification:** Feature / UI

Adds breadcrumb path editor and shortcut integration: Ctrl/Cmd+L, click blank trail space, Enter submission, Escape, errors, view-change close. Includes tests/docs. Status: core UI implemented; later commits fix focus/layout/touch/shortcut details. Pros: familiar address-bar interaction. Cons: initial UI geometry and focus behaviors needed refinement.

## 04. [`4170f2f5693b9411d1868c3d7832e86b546cbf4d`](https://github.com/silicon-valley-mafia/TDrive/commit/4170f2f5693b9411d1868c3d7832e86b546cbf4d)

**test: cover the Ctrl/Cmd+L path shortcut and edit button**
Author: Deepesh J · Date: 2026-11-24T12:29:25Z
**Classification:** Test

Adds Ctrl/Cmd+L shortcut tests for root/search, editors, modifiers, overlays, virtual views and mobile. No product changes. Status: test-only. Pros: codifies shortcut ownership. Cons: no native runtime execution in this audit.

## 05. [`aad920918660ccbf428bd98dd8971ff4acda0e2a`](https://github.com/silicon-valley-mafia/TDrive/commit/aad920918660ccbf428bd98dd8971ff4acda0e2a)

**feat: open typed paths from the desktop breadcrumb**
Author: Deepesh J · Date: 2026-11-24T12:30:47Z
**Classification:** Feature / integration

Wires `goToDrivePath` into AppShell using `onPathSubmit`; adds desktop E2E coverage for folder and file navigation and missing path errors; documents architecture. Status: feature integrated in branch. Pros: E2E scenario coverage. Cons: CI execution is not established by inspecting test code.

## 06. [`500c7f7225d52a46e19f5f814b1cf14b4faaf1ea`](https://github.com/silicon-valley-mafia/TDrive/commit/500c7f7225d52a46e19f5f814b1cf14b4faaf1ea)

**docs: list the Ctrl/Cmd+L path shortcut**
Author: Deepesh J · Date: 2026-11-24T12:32:11Z
**Classification:** Documentation

Adds Ctrl/Cmd+L typed-path shortcut to root README including click-to-edit, paste, Enter, file selection and Escape. Status: docs-only. Pros: discoverability. Cons: docs could drift.

## 07. [`b4d2181702c95734bda8cbf55477aeef32dcfe6e`](https://github.com/silicon-valley-mafia/TDrive/commit/b4d2181702c95734bda8cbf55477aeef32dcfe6e)

**fix: show the edit path button on hover and keep the field's answers**
Author: Deepesh J · Date: 2026-11-24T13:03:07Z
**Classification:** Bug fix / UX

Updates root file matching for trailing slash, path cancellation messaging, search clearing, prevents editing under Telegram channel overlay, adds path format helper, Ctrl/Cmd+L select-all, busy paste guard, selectable error text, button hover and error contrast. Status: addresses these UI/path issues; later commits further refine. Pros: clearer feedback. Cons: hover layout still needed adjustment.

## 08. [`35ad2b64e229304052a58f0688daaa429495b89c`](https://github.com/silicon-valley-mafia/TDrive/commit/35ad2b64e229304052a58f0688daaa429495b89c)

**test: cover channel, paste, Ctrl+L and root-file path cases**
Author: Deepesh J · Date: 2026-11-24T13:04:23Z
**Classification:** Test

Adds edge tests for root Telegram files, channel overlay, paste/shortcut, error selection. Status: test-only. Pros: regression coverage. Cons: no runtime change.

## 09. [`24e71010a7cd1a4c1135d405e3c821577a3d6c59`](https://github.com/silicon-valley-mafia/TDrive/commit/24e71010a7cd1a4c1135d405e3c821577a3d6c59)

**fix: keep the path row still and let the message be selected**
Author: Deepesh J · Date: 2026-11-24T13:11:08Z
**Classification:** Bug fix / UX

Fixes E2E click target by calculating gap after last crumb; improves cancellation classification; changes input blur to editor focusout so error-message focus remains inside editor; refines button styling. Status: improves focus and click geometry; later commit finalizes persistent overlay layout. Pros: stable error interaction. Cons: focusout depends on platform behavior.

## 10. [`ebddfb2281d012b7b7b25559eacafa4023afbb27`](https://github.com/silicon-valley-mafia/TDrive/commit/ebddfb2281d012b7b7b25559eacafa4023afbb27)

**test: cover the path field closing when focus leaves it**
Author: Deepesh J · Date: 2026-11-24T13:11:47Z
**Classification:** Test

Tests focus from input to error message remains open and leaving editor closes it. Status: test-only. Pros: formalizes intended focus containment. Cons: DOM tests don't cover every WebView.

## 11. [`93e126992556eea5b324d8d06f1209e289c1e27a`](https://github.com/silicon-valley-mafia/TDrive/commit/93e126992556eea5b324d8d06f1209e289c1e27a)

**fix: handle keys on the path message and never drop a typed path**
Author: Deepesh J · Date: 2026-11-24T13:16:59Z
**Classification:** Bug fix / accessibility

Handles keys on focused error message: Escape cancels; other keys don't leak into global shortcuts; message becomes selectable. Path walk invalidated by drive switch gets a retry answer instead of silent drop. Status: addresses keyboard ownership and stale results; refresh behavior refined in next commit. Pros: prevents accidental navigation. Cons: shortcut policy needs coordination.

## 12. [`88e339671418e7ac94293b3cad1f62ce48aba7e0`](https://github.com/silicon-valley-mafia/TDrive/commit/88e339671418e7ac94293b3cad1f62ce48aba7e0)

**fix: report a root file name shared with a raw Telegram file**
Author: Deepesh J · Date: 2026-11-24T13:21:10Z
**Classification:** Bug fix

Merges managed and raw Telegram root files, deduplicating same `msgId`; reports ambiguous when distinct files share a name. Status: fixes root name collisions. Pros: avoids arbitrary file selection. Cons: additional raw file listing; later cached for one resolution.

## 13. [`3b5ec9f29bca09beb2894cf13c9eab2aed065a08`](https://github.com/silicon-valley-mafia/TDrive/commit/3b5ec9f29bca09beb2894cf13c9eab2aed065a08)

**fix: treat the breadcrumb path field as an editor for shortcuts**
Author: Deepesh J · Date: 2026-11-24T13:22:06Z
**Classification:** Bug fix

Marks `.breadcrumb-path-editor` as an editor in `folder-shortcuts.ts` so shortcuts don't fire while the error text has focus. Status: fixes shortcut leakage. Pros: correct keyboard ownership. Cons: broad exclusion could block F5, addressed next.

## 14. [`f7efe6bd84f531265cf9a5396b836f2b4e6681ab`](https://github.com/silicon-valley-mafia/TDrive/commit/f7efe6bd84f531265cf9a5396b836f2b4e6681ab)

**fix: let refresh keys through from the path message**
Author: Deepesh J · Date: 2026-11-24T13:23:31Z
**Classification:** Bug fix

Changes message keyboard handling so Escape is intercepted while other keys reach global editor-aware shortcut handling; Backspace no longer navigates, F5 refresh remains available. Status: resolves refresh-vs-input shortcut conflict. Pros: preserves refresh. Cons: relies on consistent global/component coordination.

## 15. [`eed970148804f5321e3d7c16d50a5298382e5508`](https://github.com/silicon-valley-mafia/TDrive/commit/eed970148804f5321e3d7c16d50a5298382e5508)

**feat: hint when a missing path looks like one on this computer**
Author: Deepesh J · Date: 2026-11-24T14:56:45Z
**Classification:** Feature later reverted

Adds `localHint` heuristic for Unix/macOS/Linux-rooted paths and home/environment shorthand to hint that a missing path may be local. Later removed by commit 33. Status: not in final branch. Pros: helpful when correct. Cons: can falsely classify valid drive paths; OS-specific guesswork.

## 16. [`3e4b78a7b156da5fd477f158e585ca5e7aa8a365`](https://github.com/silicon-valley-mafia/TDrive/commit/3e4b78a7b156da5fd477f158e585ca5e7aa8a365)

**fix: show the edit path button on touch screens and older WebKit**
Author: Deepesh J · Date: 2026-11-24T15:42:02Z
**Classification:** Compatibility / accessibility

Adds `onPathEditStart`; parses URI-list clipboard and skips comments; reveals edit button on touch; uses old-WebKit-compatible `:focus`; adds forced-colors focus outline. Status: improves touch/older WebKit/clipboard support; mixed MIME later refined. Pros: cross-platform input access. Cons: initial precedence incomplete when both plain name and URI exist.

## 17. [`d6223f51b870f0684b3ec4550938947e9e951488`](https://github.com/silicon-valley-mafia/TDrive/commit/d6223f51b870f0684b3ec4550938947e9e951488)

**test: cover URI list pastes and the path field's open hook**
Author: Deepesh J · Date: 2026-11-24T15:43:02Z
**Classification:** Test

Adds clipboard URI-list and edit-start hook tests plus shared paste helper. Status: test-only. Pros: documents MIME handling. Cons: doesn't yet test plain basename + URI in same clipboard.

## 18. [`549bd574715a75c787f72ec030a90a9368640213`](https://github.com/silicon-valley-mafia/TDrive/commit/549bd574715a75c787f72ec030a90a9368640213)

**fix: read paths copied with an invisible direction mark**
Author: Deepesh J · Date: 2026-11-24T15:44:37Z
**Classification:** Bug fix

Strips invisible bidi marks/BOM at path edges to handle Windows copied paths. Status: addresses invisible characters breaking parser. Pros: clipboard resilience. Cons: enormous runs required later performance guard.

## 19. [`80977964ad3429c59ba411d0078c7306601a8ffd`](https://github.com/silicon-valley-mafia/TDrive/commit/80977964ad3429c59ba411d0078c7306601a8ffd)

**fix: let a newer folder or reopened field win over an earlier path**
Author: Deepesh J · Date: 2026-11-24T15:46:03Z
**Classification:** Bug fix / async safety

Adds path-navigation tests and stale-result guards (starting folder, history generation, request, view/drive state); adds `forgetPendingFileFocus()` on editor open; removes a catch that previously masked raw-file read failure as an empty list at this point. Status: improves async safety; history ordering evolves later. Pros: stale paths can't overwrite newer view. Cons: adds concurrency complexity.

## 20. [`2ea54dd33a0649a8008341837a7aaea6592be392`](https://github.com/silicon-valley-mafia/TDrive/commit/2ea54dd33a0649a8008341837a7aaea6592be392)

**fix: refuse a runaway paste before stripping direction marks**
Author: Deepesh J · Date: 2026-11-24T15:51:44Z
**Classification:** Defensive parsing

Rejects very long input (>8192 units) before bidi stripping; tests 50,000 invisible marks and 8,000-mark path. Status: bounds pathological input work. Pros: protects responsiveness. Cons: early cutoff can reject a normalized-short input.

## 21. [`39d5c9813b2165a825dc122f458804d04d5553af`](https://github.com/silicon-valley-mafia/TDrive/commit/39d5c9813b2165a825dc122f458804d04d5553af)

**fix: let a Back or Forward step win over a path still opening**
Author: Deepesh J · Date: 2026-11-24T16:29:29Z
**Classification:** Bug fix / race

Adds history-step counter and observes it from path resolution so Back/Forward requested while a path is reading can take precedence. Status: intermediate; following commit refines no-op/interruption semantics. Pros: explicit ordering signal. Cons: initial count policy needed refinement.

## 22. [`6da8723fc208493257f8aa112d164ac8dc87e0e8`](https://github.com/silicon-valley-mafia/TDrive/commit/6da8723fc208493257f8aa112d164ac8dc87e0e8)

**test: paste through the shared helper while a path is opening**
Author: Deepesh J · Date: 2026-11-24T16:30:22Z
**Classification:** Test refactor

Uses shared `paste()` helper for busy-paste test. No product change. Status: test-only cleanup. Pros: reusable fixture. Cons: none material.

## 23. [`c7b1b7890d1d9fb7b225b107245fdbfa4c0a2204`](https://github.com/silicon-valley-mafia/TDrive/commit/c7b1b7890d1d9fb7b225b107245fdbfa4c0a2204)

**fix(frontend): only count history steps that can move**
Author: Deepesh J · Date: 2026-11-24T16:38:48Z
**Classification:** Bug fix / concurrency

Counts only history steps with a destination; adds interruption generation to drop in-flight history when newer navigation wins; typed navigation interrupts history after resolving. Status: improves ordering; interruption moves to start of valid walk in commit 27. Pros: last-action-wins. Cons: pending slot stayed held until stale read finished.

## 24. [`030cf86b52ed1fef6ea1ac74c869397972a6f4ab`](https://github.com/silicon-valley-mafia/TDrive/commit/030cf86b52ed1fef6ea1ac74c869397972a6f4ab)

**fix(frontend): prefer the file URI when Files pastes a bare name**
Author: Deepesh J · Date: 2026-11-24T16:39:51Z
**Classification:** Bug fix / clipboard

Prefers `file:` URI from `text/uri-list` over a basename when GNOME Files supplies both; web URI doesn't override plain path. Status: fixes mixed MIME clipboard ambiguity. Pros: retains actual file location. Cons: file URI is rejected as local, not imported.

## 25. [`c6e52c10ca0b588a355953d3af032233c34c783d`](https://github.com/silicon-valley-mafia/TDrive/commit/c6e52c10ca0b588a355953d3af032233c34c783d)

**test(frontend): cover a Files paste with a name and a file URI**
Author: Deepesh J · Date: 2026-11-24T16:40:40Z
**Classification:** Test

Adds test for basename + URI clipboard and web URI behavior. Status: test-only. Pros: protects MIME precedence. Cons: no runtime change.

## 26. [`391ff9deb9d6ce19595ded87489f0bfa6e147cca`](https://github.com/silicon-valley-mafia/TDrive/commit/391ff9deb9d6ce19595ded87489f0bfa6e147cca)

**fix(frontend): read any file: URI as a path on this computer**
Author: Deepesh J · Date: 2026-11-24T16:51:09Z
**Classification:** Bug fix

Treats all `file:` URI forms case-insensitively as local, including `file:/...` and `FILE:C:/...`. Status: closes URI grammar gap; remains in final code. Pros: comprehensive scheme recognition. Cons: local files remain intentionally non-importable.

## 27. [`3cd63f33c9ad84407512be13e550feabbbf4dad1`](https://github.com/silicon-valley-mafia/TDrive/commit/3cd63f33c9ad84407512be13e550feabbbf4dad1)

**fix(frontend): stop an earlier Back as soon as a path walk starts**
Author: Deepesh J · Date: 2026-11-24T16:51:48Z
**Classification:** Bug fix / race ordering

Moves history interruption to the start of a valid path walk, before first folder read. Invalid syntax and drive-not-ready conditions do not interrupt. Status: fixes older Back landing mid-path-walk. Pros: clear ordering. Cons: valid path attempt cancels older history even if target later proves missing.

## 28. [`70facf36533106984542e2a52e352e8976939c29`](https://github.com/silicon-valley-mafia/TDrive/commit/70facf36533106984542e2a52e352e8976939c29)

**test(frontend): give the Files paste case a value of its own**
Author: Deepesh J · Date: 2026-11-24T16:52:39Z
**Classification:** Test fixture

Changes test fixture basename from Docs to Reports to make clipboard case distinct. No production change. Status: test-only. Pros: clearer distinct case. Cons: none material.

## 29. [`d04cbaf2a681b88f720492b4e3d6571a7b3d401d`](https://github.com/silicon-valley-mafia/TDrive/commit/d04cbaf2a681b88f720492b4e3d6571a7b3d401d)

**fix(frontend): let a new Back through after a path interrupts one**
Author: Deepesh J · Date: 2026-11-24T17:00:20Z
**Classification:** Bug fix / concurrency

Clears the pending history promise slot immediately upon newer navigation; stale `.finally` clears only if it still owns slot. Allows new Back while old index read still pending. Tests deferred reads and folder focus preservation. Status: fixes blocked subsequent Back. Pros: responsive, race-safe. Cons: overlapping stale reads require generation guards.

## 30. [`99b20ac40d9973f310e100e5bb99ebeb49ed971a`](https://github.com/silicon-valley-mafia/TDrive/commit/99b20ac40d9973f310e100e5bb99ebeb49ed971a)

**test(frontend): check a late answer skips a reopened path field**
Author: Deepesh J · Date: 2026-11-24T17:01:12Z
**Classification:** Test

Improves late-answer test: cancel, reopen editor, return old response and ensure reopened editor stays open/not busy/no stale error. Status: test-only. Pros: verifies attempt-token safety. Cons: no runtime change.

## 31. [`de19e82b9215ef9f94a1e382822ad33ec33edf59`](https://github.com/silicon-valley-mafia/TDrive/commit/de19e82b9215ef9f94a1e382822ad33ec33edf59)

**docs(frontend): say which module walks a typed path**
Author: Deepesh J · Date: 2026-11-24T17:42:26Z
**Classification:** Documentation

Corrects frontend README to assign walk/matching to `drive-path.ts`, reads/cancellation/application navigation to `path-navigation.ts`. Status: docs-only. Pros: architecture clarity. Cons: keep aligned with future refactors.

## 32. [`d13315fa234c767fd38f3503ea9327ce0569126a`](https://github.com/silicon-valley-mafia/TDrive/commit/d13315fa234c767fd38f3503ea9327ce0569126a)

**fix(frontend): keep the toolbar still when the path field opens**
Author: Jeetraj · Date: 2026-11-27T19:46:07Z
**Classification:** Bug fix / layout

Moves editor into absolutely positioned overlay inside persistent breadcrumb wrapper; hides underlying trail from accessibility tree while editing, stops toolbar shift; changes icon; guards deferred focus restore if field reopened. Status: final layout/focus fix at PR head. Pros: stable geometry. Cons: overlay/accessibility state must stay synchronized.

## 33. [`b09f417a12375ac7ee82a574b41f4001bb489063`](https://github.com/silicon-valley-mafia/TDrive/commit/b09f417a12375ac7ee82a574b41f4001bb489063)

**refactor(frontend): stop guessing computer paths without a drive letter**
Author: Jeetraj · Date: 2026-11-27T19:46:07Z
**Classification:** Refactor / rollback

Removes Unix-style `localHint` heuristics and tests/types. Retains explicit `file:` URI, Windows drive-letter and UNC recognition. 'Stop guessing' plus removal shows concern about misclassification. Status: final parser deliberately no longer guesses slash-rooted local paths. Pros: avoids false positives. Cons: real Unix local path might show ordinary not-found.

## 34. [`baa76abb731e1e51c8237fa5e7cd4b4997af76b0`](https://github.com/silicon-valley-mafia/TDrive/commit/baa76abb731e1e51c8237fa5e7cd4b4997af76b0)

**docs(frontend): say what a failed root file read does**
Author: Jeetraj · Date: 2026-11-27T19:46:08Z
**Classification:** Documentation / comment

Corrects comment to match backend behavior: a failed raw Telegram root file read is returned as empty list, so file can be reported not found. Status: comment-only. Pros: accurate contract. Cons: underlying I/O failure may be indistinguishable from true missing file.

## 35. [`727859742a5fb217bc80ed8018e73d85521413ee`](https://github.com/silicon-valley-mafia/TDrive/commit/727859742a5fb217bc80ed8018e73d85521413ee)

**perf: read typed paths in one pass and list the root once**
Author: Jeetraj · Date: 2026-11-27T19:53:31Z
**Classification:** Performance improvement

Adds first-nonempty-line scan, iterative bidi mark stripping, one-pass name matching with normalization once, and per-resolution cached folder/root-file listing promises. Breadcrumb reuses `firstLine`; tests cover helper and root-cache read count. Status: final head contains optimizations. Pros: fewer allocations, repeated normalizations and duplicate root reads. Cons: segment lookup remains sequential; cache is intentionally limited to one resolution.
