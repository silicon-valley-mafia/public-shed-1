# PR #9 — deep analysis

## Executive conclusion

PR #9 is a temporary CI-only screenshot-capture mirror for upstream `jeetrex17/TDrive#217`, not a product integration PR. It is closed, draft and unmerged; the title/body explicitly say `[DO NOT MERGE]`. The body describes a one-off Playwright screenshot job, artifact upload, then closure/deletion of the scratch branch. The final commit's workflow also says never merge.

The branch contains a broad integration snapshot. GitHub reports 984 commits and 434 changed files against `master`. Exact ancestry comparison shows PR #8 head `9952dce3f8a3bd1f5d1a43540ac4068ec33ee07f` is the merge base; PR #9 adds 28 commits (#957–#984). These additions include Copy to/shared-drive implementation, import encryption and temporary vault-password reset before the screenshot-only workflow replacement. That work is snapshot lineage, not the stated purpose of PR #9.

**Disposition:** retain as historical CI/screenshot evidence only. Do not merge, approve or treat as feature delivery. Source `silicon-valley-mafia/TDrive` remains read-only.

## Metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#9](https://github.com/silicon-valley-mafia/TDrive/pull/9) |
| Title | `[CI only] [DO NOT MERGE] PR 217 screenshots` |
| State | Closed; draft; merged = false |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `ci-only/pr217-screenshots` — `b9d4558c4c1b6d01638bd611456678748a78037b` |
| Compare master → head | 984 ahead, 0 behind |
| Compare PR #8 head → PR #9 | 28 ahead, 0 behind; PR #8 head is merge base |
| Changed files / aggregate diff | 434; +68,048 / −2,955 |
| Created / closed | 2026-12-14 17:18:51 / 19:12:59 UTC |

The PR body says it is based on `integration/pr2-pr3` at `f868619`, and references upstream `jeetrex17/TDrive#217`. The inherited PR #8 ledger now covers all 956 source SHAs through 955 numbered legacy records plus the supplemental source-position #698 handover entry. Adding PR #9's 28 incremental records yields 984/984 cumulative coverage.

## Intended screenshot operation

The stated task was to run `npx playwright test --config playwright.screenshots.config.ts` from `frontend/`, capture screenshots under `docs/screenshots/pr-217/`, upload an Actions artifact named `pr-217-screenshots`, then close/delete the scratch branch.

The dedicated Playwright suite uses independent `.capture.ts` tests and Wails mocks, and writes an `INDEX.md` based on images that exist so one failed scene need not block the other screenshots. The capture inventory spans desktop and phone shell states: sign-in, My Drive, shared drives, Copy to dialogs/folders/encryption, Activity progress/cancel/retry, gallery/albums/preview, Trash, Settings, URL import, password-reset states, uploads, source channels and mobile Transfers/navigation.

The separate config targets `frontend/e2e/screenshots/**/*.capture.ts`, uses Chromium, one worker/no retries, 30-second test timeout and 5-second expect timeout. Desktop is 1440×900; phone scenes explicitly set 390×844 and the Android mobile shell. Frontend preview is served at `127.0.0.1:4173`; diagnostics go to `frontend/test-results-screenshots`, screenshots/index to `docs/screenshots/pr-217/`.

## Incremental implementation themes

### #957–#959: staging lifetime and macOS memory detection

URL-import/browser-drop workspaces are tracked while in use and retained while resumable uploads reference their staged payloads. Cleanup skips live/referenced workspaces; startup removes unreferenced retained entries. This closes a data-loss race where cleanup could delete staged payloads before a paused upload resumed. A Darwin physical-memory detection bug is fixed by reading `hw.memsize` as uint64 rather than a string path that lost its terminating NUL. The final commit narrows a test assertion to its own workspace to avoid interference from a shared registry.

### #960–#977: Copy to, shared drives and operation lifecycle

The sequence adds portable collision-safe folder naming and typed Telegram write-forbidden errors; journaled copy operations/folders with stage, transform, encryption, progress, cancellation and retry; and My Drive/shared-drive source and destination support with membership and post-right checks. The worker rechecks permissions. Telegram supergroups are treated as shared-drive peers.

Copy supports keep/encrypt/decrypt transforms. Shared-drive encryption deliberately fails closed until the upstream #189 hook exists. Folder copy uses revision-pinned manifests capped at 10,000 entries, creates parent folders first (including empty folders), resumes without duplicate work, and exposes operation listing/cancel/retry. The backend service, Wails bindings, frontend drive/folder/encryption picker, Activity details, desktop translations and browser contracts are added. Phone selection and Transfers UI are also wired into the flow.

This is a broad integration slice across persistence, Telegram peer semantics, copy orchestration, encryption transforms, generated bindings and desktop/mobile UI. It should be treated as inherited implementation work in later PRs, not as the stated purpose of this CI-only PR.

### #978–#983: import encryption and temporary password reset

URL-import review gains an Encrypt choice seeded from Settings > Imports and shared with ordinary uploads/drag-and-drop. Shared-drive encryption remains disabled until #189 is implemented. A temporary vault-password reset sends a six-digit code to the signed-in Telegram account's Saved Messages (10-minute expiry, five attempts, 60-second resend). If unlocked, the master key is re-wrapped; if locked, the user must type RESET to create a new vault while the old config is archived. The commit explicitly warns this proves Telegram session control, not cryptographic recovery.

Follow-ups remove superseded Copy to APIs, update docs, add screenshots for import encryption/password reset states, fix radio/checkbox sizing and set the phone screenshot fixture to a remembered-password state.

## Final workflow change (#984)

The final commit replaces the normal `.github/workflows/ci.yml` with a screenshot-only workflow (about +41/−1,058). It triggers on pull requests targeting `master`, grants `contents: write`, checks out the PR head, installs Node 22 dependencies and Chromium, then runs the screenshot config. On success it force-pushes captures to `scratch/pr217-shots` and uploads `pr-217-screenshots` for 14 days; on failure it uploads diagnostics for 7 days.

It no longer runs the normal test suite, frontend build/lint/typecheck, Go tests/vet, race detector, staticcheck/govulncheck, generated-binding comparison or platform builds. The write permission and force-push are purpose-specific to this throwaway capture. Merging this branch would replace normal validation with screenshot capture and broaden the workflow token's write permission.

## CI and artifact verification

The Actions query filtered to `ci-only/pr217-screenshots` returned zero runs; the queried recent run inventory had no PR #9 run; exact-head check-runs returned `total_count: 0`. Lookup for `scratch/pr217-shots` returned 404. The workflow YAML establishes intended behavior only: successful execution, artifact upload, scratch push and owner download are **not independently verified**. The current 404 does not establish whether the branch never existed or was later deleted as planned. Do not call PR #9 CI-green or claim the artifact exists.

No issue comments or reviews were returned. The review-thread query had incomplete pagination due a connector paging error, so an exhaustive zero-thread claim is not justified.

## Risks and verification boundary

| Area | Assessment |
|---|---|
| Merge safety | **Do not merge.** Normal CI is removed and `contents: write` is granted; explicit in PR title/body. |
| CI/artifact | **Unverified.** No exact-head run/checks or current scratch ref found. |
| Password recovery | Saved Messages code proves Telegram session control, not an independent recovery factor; commit discloses limitation. |
| Shared-drive encryption | Fails closed until #189 hook exists; unavailable by design in this snapshot. |
| Upload staging | Retained workspace references protect paused/resumable uploads; cleanup paths must preserve the lifecycle. |

This audit verified PR metadata, ancestry, all 28 incremental commit records/stats, screenshot config, capture suite, final workflow and available CI/check evidence. It did not execute Playwright or application tests locally.

## Final disposition

**Historical CI-only screenshot snapshot — closed, unmerged, do not merge.** The 28 incremental records are in `PR-09/commits/COMMITS.md`; shared history links to PR #8's ledger. Cumulative lineage SHA coverage is 984/984, including the recovered supplemental PR #8 handover record. Screenshot execution and artifact delivery remain unverified.