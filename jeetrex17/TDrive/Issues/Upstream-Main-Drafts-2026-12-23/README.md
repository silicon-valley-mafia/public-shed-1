# TDrive upstream-mainline issue disposition audit

**Prepared by ChatGPT (OpenAI).**

This is a working evidence ledger for the 18 proposals in [Community-2026-11-24](../Community-2026-11-24/README.md). It is not a set of upstream issues and does not authorize publication.

## Scope and authority

- Upstream source: [jeetrex17/TDrive](https://github.com/jeetrex17/TDrive), default branch dynamically resolved as `master`.
- Current observed mainline HEAD (revalidated 2027-01-02 04:36 IST): `f19db35b46a069cda3310ab1f42b994e4c393bd3` (2027-01-01 19:46:20 UTC; PR #231 download scheduling).
- Latest stable release observed: [v2.4.0](https://github.com/jeetrex17/TDrive/releases/tag/v2.4.0), published 2026-12-06 15:45:57 UTC.
- Upstream is strictly READ-ONLY. All analysis and issue text remain in `silicon-valley-mafia/public-shed-1`.

## Navigation

- [Master tracker](MASTER-TRACKER.md)
- [Source traceability](SOURCE-TRACEABILITY.md)
- [Issue body drafts](ISSUE-BODY-DRAFTS.md) (provisional drafts for 02–06)
- [Run log](RUN-LOG.md)
- [Android cache management follow-up 19](19-android-cache-management.md)
- [Community source README](../Community-2026-11-24/README.md)

## Current progress

- Source 01: direct HTTP(S) import is ALREADY_TRACKED by open, unmerged PR #220; extractor-backed YouTube/media scope remains NEEDS_CLARIFICATION.
- Source 02: ALREADY_TRACKED by open upstream PR #232 (created 2027-01-01); it is not merged or shipped. The former duplicate issue body was withdrawn from the candidate queue.
- Source 03: portable desktop mode is provisionally DRAFT_ISSUE. Existing #206 and fork cache-path work are narrower overlap requiring careful separation.
- Sources 04–06: provisional DRAFT_ISSUE outcomes created; see their evidence and caveats.
- Source 07: provisional DRAFT_ISSUE created after code-level FloodWait audit; per-Gotd writes share the longest cooldown, while sync read retries truncate server waits above 60s and retry early. Cross-instance/account boundary needs source 08 and PR #75 full-review completion.
- Source 08: ALREADY_IMPLEMENTED for safe same-data-directory exclusion. Windows LockFileEx guards one backend per user data directory; default config/session and cache roots are per Windows profile. Three concurrent accounts under one profile are not a supported mode; maintainer's no-multi-account-upload decision stands.
- Source 09: NEEDS_CLARIFICATION. Mainline has shared-drive media sessions, byte ranges, Windows HTML/native mpv routing and browser-mock tests, but no real Windows codec/format QA matrix or specific failure reproduction. A 12-case Windows QA matrix was prepared with all outcomes NOT RUN; issue #193 remains the broader umbrella.
- Source 10: NEEDS_CLARIFICATION. The WinUI 3 offer has no source URL/branch/commit; current Wails v3 + Svelte 5 + shared Go backend was checked, and targeted issue/PR search found no WinUI/GPUI match. Defer integration until the exact candidate is identified. See [10-winui3-evaluation.md](10-winui3-evaluation.md).
- Source 11: NEEDS_CLARIFICATION. Current mainline has a Lucide-only icon policy, shared IconButton and icon-system regression test; the specific experimental screenshot/build/branch is absent, so the reported complaint cannot be mapped to a production screen. See [11-iconography.md](11-iconography.md).\n- Source 12: DRAFT_ISSUE for semantic regression tests and qualified-speaker review; the original mistranslations are corrected in sampled current catalogs. See [12-contextual-translations.md](12-contextual-translations.md).
- Source 14: DRAFT_ISSUE for expanded plural/pagination boundary tests and exact connector semantics; runtime behavior and reported examples are implemented. See [14-i18n-placeholders-plurals.md](14-i18n-placeholders-plurals.md).
- Sources 15–18: detailed current-mainline audit and final dispositions pending.

The existence of an outcome file does not imply the proposal is complete or that issue duplication clearance is final. See each outcome's evidence and confidence.

## Attribution

Prepared by ChatGPT (OpenAI).


## Latest checkpoint — 24 December 2026, 03:43 IST

**Prepared by ChatGPT (OpenAI).**

Source 12 assessed against current `master` HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` and stable release v2.4.0 (6 Dec 2026). Original review examples were rechecked in ten locale catalogs; all sampled examples use contextually appropriate wording. Current tests cover placeholders, brand names, selected actions/security copy, plural forms and the 56 placeholder-connector cases. Residual gap: no full semantic assertion set for every reviewed high-consequence string with qualified-speaker provenance. Source 12 disposition DRAFT_ISSUE. Sources 13–18 remain pending. See tracker and run log.

- Source 13: NEEDS_CLARIFICATION. The cited Persian/Urdu examples are corrected and structural key/placeholder tests exist, but a full semantic catalog audit and qualified-speaker sign-off remain outstanding. See [13-i18n-shifted-fa-ur.md](13-i18n-shifted-fa-ur.md).


### Latest checkpoint — 24 December 2026, 05:42 IST

**Prepared by ChatGPT (OpenAI).**

Source 14 assessed against current `master` HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` and stable release v2.4.0. Existing implementation includes all-locale placeholder parity, 56 connector fixtures across ru/uk/ko/tr/bn/hi, CLDR plural selection for ru/uk/pl and pager range/total checks for all locales. Source 14 is a narrow DRAFT_ISSUE for missing boundary-value and exact-semantic test coverage; no production defect was reproduced. Sources 15–18 remain pending.


### Latest checkpoint — 24 December 2026, 07:35 IST

**Prepared by ChatGPT (OpenAI).**

Source 15 assessed against current `master` HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` and stable release v2.4.0. All 24 desktop catalogs were fetched and inspected; translated brand values preserve canonical `TDrive` and `Telegram` spellings. The current test has a narrow blind spot: its case-sensitive source-key predicate misses legacy key `Could not eject Tdrive`, whose current translation values are correct. Source 15 disposition: DRAFT_ISSUE for a test-only guard improvement, not a current translation defect. See [15-i18n-brand-names.md](15-i18n-brand-names.md). Sources 16–18 remain pending.


### Latest checkpoint — 24 December 2026, 07:35 IST

**Prepared by ChatGPT (OpenAI).**

Source 16 assessed against current `master` HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48`. The original context-menu and fixed error-copy complaints are implemented: menu builders use localized desktop copy, and `errors.test.ts` verifies every fixed error source across all non-English locales with placeholder parity. Locale options visibly mark non-English/non-Hindi locales `(beta)`. `AppRoot.svelte` sets the root document direction from the selected desktop locale. The residual is desktop RTL layout coverage: `files.css` and `ChannelView.svelte` still contain physical left/right padding, margins, alignment and offsets, and folder navigation animations use fixed `translateX`; `AppRoot.dom.test.ts` has no RTL direction/layout assertion. Source 16 disposition: DRAFT_ISSUE for logical CSS and RTL integration tests only. See [16-i18n-coverage-rtl.md](16-i18n-coverage-rtl.md).

**Progress:** 16/18 sources assessed. Dispositions: DRAFT_ISSUE 10; ALREADY_TRACKED 1; ALREADY_IMPLEMENTED 1; NEEDS_CLARIFICATION 4; pending 17–18 (2). Upstream remains READ-ONLY.


### Latest checkpoint — 24 December 2026, 07:35 IST

**Prepared by ChatGPT (OpenAI).**

Source 17 (English byte formatting) is ALREADY_IMPLEMENTED. Current `formatBytes` explicitly disables grouping for localized output; `utils.test.ts` asserts `1010 MB` both with default formatting and with `en`. File list, Trash, Activity/transfer and storage views share the helper. Optional non-English/integration tests are not present, but no current English mismatch was reproduced. See [17-english-byte-formatting.md](17-english-byte-formatting.md). Progress: 17/18 sources assessed; only source 18 remains pending.


### Final source checkpoint — 24 December 2026, 07:35 IST

**Prepared by ChatGPT (OpenAI).**

All 18 community sources have now been assessed. Dispositions: DRAFT_ISSUE 10; ALREADY_TRACKED 2; ALREADY_IMPLEMENTED 2; NEEDS_CLARIFICATION 4; pending 0. Source 17 byte formatting is ALREADY_IMPLEMENTED. Source 18 is ALREADY_TRACKED by upstream issue #206 and the user's fork PR #2/#4; no duplicate cache setting or upstream issue was drafted. The remaining PR #4 details are that large-temp-only configuration does not redirect encrypted multipart part staging unless cache override is also configured, and upstream PR #220 direct-link import adds a download-stage copy before the normal upload pipeline (explicitly acknowledging doubled disk use). Include that path in the existing write-path diagnostics. See [17-english-byte-formatting.md](17-english-byte-formatting.md) and [18-bounded-memory-encryption.md](18-bounded-memory-encryption.md). Upstream TDrive remains read-only.


## New follow-up proposal — Android cache management (27 December 2026)

**Prepared by ChatGPT (OpenAI).**

A new, separate Android proposal has been added: [19-android-cache-management.md](19-android-cache-management.md). It requests an Android Storage & cache view, a scoped **Clear cache** action, and safe smart maintenance for disposable cache / verified orphaned temporary artifacts. It does not request a second cache-location setting or a wipe-all-data action.

The scope is deliberately distinct from the original 18 community proposals and from their final dispositions. Current-mainline inspection found an existing bounded 256 MiB mobile gallery-thumbnail cache with LRU eviction, plus `GetGalleryStorage` and `ClearGalleryCache` backend APIs; the tested app surface does not currently expose the storage labels/actions. The proposal therefore focuses on surfacing and safely using existing capabilities, not rebuilding the cache implementation.

Overlap is recorded explicitly: #206 remains the cache/temp location topic; #148 is historical evidence that an OS cache wipe temporarily helped one saved-drive symptom; #221 remains the open Android file-list failure and must be diagnosed independently. Neither #148 nor #221 establishes cache growth as the root cause. Upstream remains READ-ONLY.


## Mainline revalidation — 2 January 2027 04:36 IST

- PR #223 and #228 (upload transport/concurrency) and PR #231 (resumable download scheduling) are merged. Source 06 remains a narrow draft for the missing persisted user preference; source 07 remains a narrow draft for read/write/account-scoped rate-limit coordination. Source 18 remains ALREADY_TRACKED by #206 and the user's separate fork PR #2/#4; the new transfer changes do not establish reduced physical SSD writes.
- PR #232 is open, non-draft and mergeable at head ee5e6b7e40b0739c980467241c04306ec1399448, based on current master f19db35b46a069cda3310ab1f42b994e4c393bd3. It covers source 02's core Android updater request but is not in mainline or v2.4.0.
- Prepared by ChatGPT (OpenAI).


- Source 04 revalidated against merged PR #225: mounted-upload encryption is now a persisted Settings → Encryption preference; the remaining draft is only Advanced organization/autostart.
- Source 19 remains a separate follow-up: PR #232's proposed APK-update cache and PR #230's temporary share cache must not be treated as disposable gallery thumbnails or cleared by generic cache maintenance.
