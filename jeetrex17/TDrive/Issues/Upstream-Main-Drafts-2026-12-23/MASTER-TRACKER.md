# Master tracker — 18 community proposals

**Prepared by ChatGPT (OpenAI).**

Upstream snapshot: `jeetrex17/TDrive:master` at `228e94842dc49b5754381ebd92a13f5a315a3d48`, commit dated 2026-12-23 16:44:58 UTC. Latest stable release: `v2.4.0`, published 2026-12-06 15:45:57 UTC. Mainline has advanced beyond the release; latest commit is PR #222 Linux arm64 CLI packaging, not WinUI work.

| ID | Proposal | Current disposition | Confidence / state | Main evidence / overlap |
|---|---|---|---|---|
| 01 | Direct URL/file/video import | ALREADY_TRACKED (direct files); NEEDS_CLARIFICATION (extractor sources) | High for direct-file tracking | Open unmerged PR #220; not on master or v2.4.0 |
| 02 | Android in-app updater | ALREADY_TRACKED | High for tracked scope; implementation not yet shipped | Open non-draft PR #232, 48 files, exact Android ARM64 APK selection, signed-manifest/APK verification and native installer flow; not in master/v2.4.0 |
| 03 | Genuinely portable desktop mode | DRAFT_ISSUE | Provisional, medium | `backend/datadir` defaults to OS config/cache; existing #206 and fork PR #2 cover narrower cache-path scope |
| 04 | Optional Advanced Settings preferences | DRAFT_ISSUE | Medium-high, provisional | PR #225 adds one mounted-upload encryption preference under Settings → Encryption; no general Advanced section or desktop autostart found. #155/#157 retry scope and #206 cache scope remain separate. |
| 05 | Daily/monthly transfer budgets | DRAFT_ISSUE | Medium, provisional | Existing photo-backup pause persistence but no cumulative byte counters/reset logic; distinguish from FLOOD_WAIT and per-file limits |
| 06 | Configurable maximum parallel uploads | DRAFT_ISSUE | High for missing user preference | PRs #223/#228 now implement dedicated upload connections, adaptive per-client uploadWindow and shared global request budget; no persisted user-configurable maximum found. Draft is only for the preference/runtime semantics |
| 07 | Account-wide rate-limit handling | DRAFT_ISSUE | High for remaining read/write and scope gap | PRs #223/#228 add adaptive upload backpressure; #231 adds per-job download cooldown. These remain separate from the per-Gotd writeCoordinator; sync read retry still caps waits at 60s and does not feed the write cooldown. No account-wide all-RPC coordination proven. |
| 08 | Windows multi-instance isolation | ALREADY_IMPLEMENTED | High for default same-Windows-user data directory; no 3-process E2E run | One backend per user data directory. Windows LockFileEx protects backend.lock.guard; config/session in UserConfigDir/TDrive; cache in UserCacheDir/TDrive. Same-profile second GUI/daemon is blocked. Separate OS profiles naturally isolate paths; no first-class multi-profile UI. Maintainer declined multi-account parallel uploads. |
| 09 | Windows shared-drive streaming QA | NEEDS_CLARIFICATION | High for missing real Windows evidence; no reproducible format failure | Mainline has shared-drive media sessions, byte ranges, Windows HTML/native mpv routing and browser-mock tests; no real Windows WebView2/mpv codec matrix or tester results. #193 remains open umbrella; #70 closed completed; PR #196 and #217 closed unmerged. QA matrix prepared, all cases NOT RUN. |
| 10 | WinUI 3 contribution evaluation | NEEDS_CLARIFICATION | High that integration is blocked | Community proposal provides no source URL/branch/commit; current upstream is Wails v3 + Svelte 5 + shared Go backend. Targeted WinUI/GPUI issue/PR search returned no matches. Defer integration; request exact candidate repository/commit. See 10-winui3-evaluation.md |
| 11 | Experimental UI iconography review | NEEDS_CLARIFICATION | High that target screen cannot be identified | Current Wails/Svelte frontend uses Lucide; IconButton wrapper and icon-system regression test exist; exact experimental screenshot/build/branch missing. See 11-iconography.md |
| 12 | Contextually incorrect translations | DRAFT_ISSUE | Medium-high for semantic-test gap; sampled catalog values corrected | PR #203 merged; #169 closed; current tests cover placeholders/brands/plurals/connectors and selected contexts, but not all reviewed critical strings with qualified sign-off. See 12-contextual-translations.md |
| 13 | Shifted Persian/Urdu catalog entries | NEEDS_CLARIFICATION | High for cited samples; full semantic audit pending | Cited fa/ur values are corrected; current test checks all locale keys/placeholders but cannot prove semantic mapping. Full locale audit and qualified-speaker sign-off absent. See 13-i18n-shifted-fa-ur.md |
| 14 | Translation placeholders/plurals | DRAFT_ISSUE | High for narrow test-coverage gap; core behavior implemented | `desktop-copy.test.ts` all-locale placeholder parity, 56 connector cases across six locales, CLDR plural tests and pager separation; `desktop-count-copy.ts` uses `Intl.PluralRules` for ru/uk/pl. Missing full plural/pagination boundary matrix and exact semantic connector fixtures. See 14-i18n-placeholders-plurals.md |
| 15 | TDrive/Telegram brand-name preservation | DRAFT_ISSUE | High for test blind spot; current translated values corrected in 24/24 catalogs | PR #203 merged; case-sensitive source-key predicate misses legacy `Could not eject Tdrive`; narrow test-only draft in 15-i18n-brand-names.md |
| 16 | Localization coverage and RTL | DRAFT_ISSUE | High for residual RTL CSS/test gap; original context/error translation defects implemented | Context-menu and fixed error copy now localized; beta labels present; AppRoot sets root dir, but desktop files.css/ChannelView retain physical left/right declarations and AppRoot has no RTL layout test. See 16-i18n-coverage-rtl.md |
| 17 | English byte-formatting consistency | ALREADY_IMPLEMENTED | High | Shared formatBytes disables grouping for locale output; utils.test.ts asserts 1010 MB both with and without `en`; all named surfaces use shared helper. See 17-english-byte-formatting.md |
| 18 | Bounded-memory encryption / SSD writes | ALREADY_TRACKED | High for existing cache/storage work; 100 GB/day user measurement unverified | Upstream #206 remains open; user's fork PR #2/#4 adds cache override, large-temp folder, write-path telemetry and tests. Upstream PR #217 closed unmerged. PR #220 direct-link import (open) explicitly stages downloaded files and doubles disk use; include it in diagnostics. No duplicate cache setting/issue. PR #4 follow-up: staging-only config does not redirect encrypted multipart parts unless cache override is also set. See 18-bounded-memory-encryption.md |

## Current repository search coverage

- GitHub issue search returned 17 open and 35 closed issues in the queried result set.
- Pull-request search returned 3 open PRs and up to 100 closed PR results on its first result page; additional API pages were checked. PR #78, #203, #209, #217 and #220 were individually inspected. Per-topic issue/PR overlap was checked for all 18 source items, including relevant linked review comments and current open/closed PR state where accessible. This is a scoped audit of the 18 supplied sources, not an exhaustive review of every historical PR discussion.
- PR #220 is open/unmerged; PR #217 is closed/unmerged; PR #78 and #203 are merged.

## Completion gate

Completion criteria for this scoped audit: each of the 18 supplied sources has exactly one evidence-backed primary disposition or an explicit NEEDS_CLARIFICATION blocker; all 18 per-item outcome files and the README, tracker, issue-body drafts, traceability and run log exist; every per-item file contains the required attribution; source-to-outcome mapping is complete; relevant issue/PR overlap has been checked as far as accessible; and every destination write has been read back and verified. These criteria are now met. This does not claim an exhaustive review of unrelated historical PR discussions or execution of Windows/runtime tests that were explicitly unavailable.

**Prepared by ChatGPT (OpenAI).**


## New follow-up proposal — outside the original 18-source audit

| ID | Proposal | Current disposition | Confidence / state | Main evidence / overlap |
|---|---|---|---|---|
| 19 | Android storage overview, Clear cache and smart maintenance | DRAFT_ISSUE (provisional) | Medium; user-facing gap supported by current code/API evidence; broader app-storage inventory not yet complete | Existing 256 MiB mobile gallery-thumbnail LRU and `GetGalleryStorage`/`ClearGalleryCache` APIs exist, but the tested app surface does not expose them. #206 is cache/temp location; #148 is a historical cache-wipe symptom; #221 is a separate open Android listing failure. See [19-android-cache-management.md](19-android-cache-management.md). |

This is a new follow-up, not a nineteenth item retroactively added to the original 18-source community audit. It must not change the original 18 disposition counts. The draft is limited to safe, user-facing visibility and cleanup of disposable cache plus any future verified orphan-only maintenance. Do not claim that cache growth caused #221.


## Current-mainline revalidation — 2 January 2027 04:36 IST

- Default branch confirmed dynamically as master. HEAD f19db35b46a069cda3310ab1f42b994e4c393bd3 (2027-01-01 19:46:20 UTC). Latest stable release remains v2.4.0 (2026-12-06 15:45:57 UTC).
- PR #232 (open, non-draft, head ee5e6b7e40b0739c980467241c04306ec1399448) now tracks source 02; source 02 reclassified ALREADY_TRACKED, not shipped. Source 06 remains DRAFT_ISSUE for the absent user preference after PRs #223/#228. Source 07 remains DRAFT_ISSUE for read/write/account-scoped cooldown gaps after #223/#228/#231. Source 18 remains ALREADY_TRACKED by #206 and fork PR #2/#4; new transfer PRs do not prove physical SSD write reduction.
- PRs #223, #228 and #231 merged; #232 open; #220 open; #217 closed unmerged. New PRs #224–#230 were inspected at metadata/diff level for topic overlap; no further original 18 primary disposition change was established in this pass.
- Prepared by ChatGPT (OpenAI).
