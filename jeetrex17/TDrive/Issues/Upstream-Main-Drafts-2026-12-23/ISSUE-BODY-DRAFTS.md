# Candidate upstream issue bodies — not yet published

**Prepared by ChatGPT (OpenAI).**

These are proposed bodies for review only. They are not filed upstream. Do not publish them without separate explicit authorization. Source 01's direct-file scope is already tracked by open PR #220; extractor-backed scope remains a clarification item and is not drafted here.

## Source 02 — Android in-app updater

**Disposition:** DRAFT_ISSUE (provisional; desktop PR #78 is not Android implementation).

Android users currently need to find and download a newer APK from GitHub Releases manually, then invoke Android's package installer themselves. The desktop updater does not cover this path: the mobile app deliberately leaves the desktop updater service disabled.

Add an Android-specific update flow that checks the official TDrive release source, selects the compatible Android APK, verifies the signed release manifest and APK identity, and hands the APK to Android's supported package installer. Installation must remain user-consented and must preserve the existing application signing identity.

Acceptance criteria:
- Provide an explicit Check for updates action and show current/latest version and release notes.
- Select only the supported Android package/ABI and reject incompatible or downgrade payloads.
- Authenticate the release checksum manifest using the embedded trusted signing keys before trusting an APK digest; verify the downloaded APK digest and package metadata before installation.
- Verify signer-certificate continuity against the installed release identity. Do not rely on a checksum alone as a substitute for APK signer continuity.
- Use Android's package installer and its normal user-consent / unknown-app-source permission flow. Never attempt silent installation or ask users to weaken Android security.
- Show download progress, cancellation, network/signature/package errors and a safe retry path.
- Handle interrupted downloads, insufficient storage, unsupported Android versions/devices and release assets without an Android APK.
- Keep the Android update implementation separate from desktop binary replacement and desktop rollback logic.
- Document whether F-Droid distribution is supported as a separate channel; it must not be required for GitHub-release updating.

## Residual questions

- Define the minimum supported Android API and package-installer behavior from the project's actual supported-device matrix; do not infer an Android version from the unconfirmed “Android 17?” community remark.
- Confirm whether any F-Droid metadata/build workflow exists before describing distribution support.
- Determine how the app obtains the expected signer certificate for already-installed builds and handles key rotation safely.
- Inspect the full historical PR search and Android-specific tests before publication.

## Source 03 — Portable desktop data profile

**Disposition:** DRAFT_ISSUE (provisional; reconcile with #206 before publication).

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

## Source 04 — Optional Advanced settings and desktop autostart

**Disposition:** DRAFT_ISSUE.

**Scope caveat:** #155 is closed as completed, but merged PR #157 says automatic retry settings were separate work and the current Settings window has no such toggle. This draft does not resolve that discrepancy; do not treat it as proof the #155 request shipped.

TDrive now has a discoverable Settings window for account, appearance, language, photo backup, encryption, mount and updates. The remaining request is not to create another Settings shell, but to provide an optional Advanced area for technical preferences and a desktop autostart-at-login setting.

Keep the ordinary experience simple: advanced controls should be opt-in, use sensible defaults, and explain their effect in concise language. Show platform-specific controls only where supported.

Acceptance criteria:

- Add an optional Advanced section within the existing Settings window; do not create a second Settings surface.
- Add an autostart-at-login preference for supported desktop platforms, with a clear enabled/disabled state and safe failure reporting.
- Persist the user's choice and apply it consistently across app restarts and supported installation types.
- Hide or explain unsupported platform/package cases rather than showing a non-functional toggle.
- Keep cache-location settings under #206, upload concurrency under its own issue, and daily/monthly data budgets under their own issue.
- Preserve existing account, appearance, language, backup, encryption, mount and update settings.
- Provide focused tests for preference persistence, platform capability gating and enabling/disabling autostart.

Do not reintroduce automatic retry settings already covered by #155.

## Source 05 — Daily and monthly transfer-data budgets

**Disposition:** DRAFT_ISSUE (provisional; check #71 and related PR history before publication).

Add optional daily and monthly transfer-data budgets for users with metered or limited network plans. When a configured allowance is exhausted, TDrive should stop starting additional queued transfers and resume them at the next configured reset boundary.

The accounting should measure bytes TDrive actually sends and receives. It must clearly state that this is application-level accounting, not a replacement for carrier or operating-system network metering.

Acceptance criteria:

- Allow daily and monthly limits to be enabled independently, with explicit units and reset periods.
- Persist usage totals and period boundaries across application restarts, logout/login and drive changes without resetting a user's allowance.
- Count actual transferred bytes, including partial/retried transfers according to a documented accounting rule; distinguish upload and download totals where applicable.
- Coordinate one shared budget with interactive uploads, photo/video backup, downloads and other supported transfer queues, rather than allowing each surface to exceed the same allowance independently.
- When a budget is exhausted, stop new work at a safe boundary. Define how already-running transfers finish and display any unavoidable in-flight overrun; do not corrupt an upload or discard an uncertain Telegram outcome.
- Resume automatically at the next daily/monthly reset boundary, using a documented local-time/timezone policy, and provide a visible manual override.
- Show used bytes, remaining allowance, paused queues and next reset time.
- Preserve Telegram FLOOD_WAIT handling as a separate transport constraint; a user budget must not overwrite the user's configured upload concurrency or retry preferences.
- Test exact-boundary accounting, partial transfers, retries, process restart, timezone changes, concurrent transfer surfaces and cancellation.

**Prepared by ChatGPT (OpenAI).**


## Source 06 — Configurable maximum parallel uploads

**Disposition: DRAFT_ISSUE.**

## Description

Expose and persist a bounded maximum number of simultaneous uploads in Advanced Settings. TDrive already has a service-wide upload semaphore and an internal MaxConcurrentUploads field, but the current Settings UI/store does not expose a user preference. The preference should apply across callers sharing the file service, including GUI uploads, imports, backup and mount writes.

Preserve the current safe default and maximum unless maintainers choose different documented bounds. Define changes during active transfers: lowering the cap must not cancel in-flight Telegram sends; it should hold new work until the active count is below the new cap. Raising the cap may admit more queued work. Keep the saved preference distinct from temporary FLOOD_WAIT, pause and future data-budget throttling.

Preserve retry/idempotency, per-file cancellation, resume checkpoints, uncertain manifest outcomes, account/channel scoping and existing transport limits. Do not imply this setting bypasses Telegram account-wide rate limits or enables multi-account rotation.

## Related Issue

Related to #73.

## Motivation and Context

#73 and PR #75 addressed safe concurrent large-file uploads and a shared bounded semaphore. PR #163 added upload queue and per-file controls. The remaining gap is a persisted user-facing choice of the concurrency cap. This issue is limited to exposing and persisting that preference, not rebuilding parallel upload support.


## Source 07 — Telegram account-wide rate-limit handling

**Disposition: DRAFT_ISSUE (provisional).** See [07-rate-limits.md](07-rate-limits.md) for full evidence, code paths, existing overlap and candidate body. Mainline has a per-`Gotd` write coordinator that shares the longest server wait across message and upload-part writes; `sync.go` truncates server waits above 60 seconds and retries early, while other read paths use separate retry boundaries. No inspected test proves one cooldown across read and write RPCs or across multiple `Gotd` instances. Issue #73 is closed; PR #156 is merged; PR #219 is open and scoped to mount read retries. The local 10,000 file/folder import cap is not a Telegram-safe threshold. Do not add account rotation or claim Telegram Premium removes limits. No upstream publication authorized.

## Source 08 — Windows multi-instance isolation

**Disposition: ALREADY_IMPLEMENTED (single backend per user data directory).** No upstream issue body proposed. See [08-multiple-instances.md](08-multiple-instances.md). The Windows implementation uses an OS-held exclusive LockFileEx guard for the backend lock under the current user's config/data directory. Config/session and cache are under per-user OS roots. A second backend in the same Windows profile is blocked; separate OS profiles naturally isolate paths but are not a first-class multi-profile feature. Maintainer's decision against multi-account parallel uploads remains unchanged.
## Source 09 — Windows shared-drive streaming QA

**Disposition: NEEDS_CLARIFICATION.** No upstream issue body proposed because no failing format/codec or reproducible Windows result was supplied, and issue #193 remains the broader streaming/virtual-drive umbrella. See [09-windows-streaming-qa.md](09-windows-streaming-qa.md) for the 12-case test matrix. All cases remain NOT RUN pending real Windows WebView2/mpv testing.

## Source 10 — WinUI 3 community implementation

**Disposition: NEEDS_CLARIFICATION. No upstream issue body proposed.**

The community proposal reports a native WinUI 3 implementation but supplies no repository URL, branch, commit, licence or implementation details. Current upstream uses Wails v3, a shared Go backend and a Svelte 5/TypeScript frontend. A targeted GitHub issue/PR search for WinUI, GPUI and native Windows UI returned no matches. The separate GPUI experiment and fork PR #2 (cache-path work) must not be conflated with this contribution. Defer adoption/adaptation until the exact candidate source and immutable commit are supplied; then review licence, feature parity, backend/session/transfer/streaming reuse, accessibility, Windows packaging/signing/updating, security, tests and dual-frontend maintenance. Keep the existing supported Wails frontend unchanged in the interim. See [10-winui3-evaluation.md](10-winui3-evaluation.md).

## Source 11 — Experimental UI iconography review

**Disposition: NEEDS_CLARIFICATION. No upstream issue body proposed.**

The maintained Wails/Svelte frontend currently uses `@lucide/svelte`, has a shared accessible `IconButton` wrapper and a regression test that enforces a Lucide-only icon family except for four explicitly listed video skip controls. The community feedback refers to an experimental desktop UI but does not identify the screenshot, build, branch or repository. It therefore cannot be mapped to a production defect. Request the exact screenshot and immutable source revision before changing icons. Do not conflate the GPUI experiment with WinUI 3 or the maintained Wails frontend. See [11-iconography.md](11-iconography.md).

## Source 12 — Contextual translation semantic regression

**Disposition: DRAFT_ISSUE.** The sampled current catalogs correct the original review's conspicuous short-label and encryption examples, and `desktop-copy.test.ts` now covers locale keys/placeholders, TDrive/Telegram names, selected action/security copy, plural forms and the 56 connector cases. The residual is narrower: the complete reviewed short-label set and all high-consequence encryption strings are not pinned by semantic assertions backed by qualified-speaker review. Issue title: **Add semantic regression coverage for high-consequence desktop translations**. Full proposed body, scope, acceptance criteria and overlap analysis are in [12-contextual-translations.md](12-contextual-translations.md). PR #203 is merged; #169 is closed and addresses language support, not translation QA. No upstream publication performed.

**Prepared by ChatGPT (OpenAI).**


## Source 13 — Shifted Persian/Urdu catalog entries

**Disposition: NEEDS_CLARIFICATION. No upstream issue body proposed.** The cited Persian and Urdu strings are now associated with the correct source keys, and current tests check locale key completeness and placeholder parity. Those structural checks cannot prove semantic correctness of every translation value. Complete a key-by-key Persian/Urdu review and obtain qualified-speaker sign-off before drafting a defect issue. See [13-i18n-shifted-fa-ur.md](13-i18n-shifted-fa-ur.md).


## Source 14 — Localization boundary-test coverage

**Disposition: DRAFT_ISSUE (narrow test-only scope).** Mainline already has all-locale placeholder parity, fixtures for the 56 connector defects across six locales, CLDR `Intl.PluralRules` count selection for Russian/Ukrainian/Polish, and all-locale pager range/total separation. Remaining gaps: plural boundaries (0/11/21/101 and fractional values), first/middle/final and empty/single/large pagination cases, and exact semantic connector expectations. Do not propose reimplementing existing runtime behavior. Full evidence and proposed body: [14-i18n-placeholders-plurals.md](14-i18n-placeholders-plurals.md).


## Source 15 — TDrive/Telegram brand-name casing

**Disposition: DRAFT_ISSUE (narrow test-only gap).** All 24 current desktop catalogs inspected on `master` preserve the exact translated brand spellings; no current translation defect was reproduced. PR #203 merged and the current test checks product names, but its case-sensitive `source.includes('TDrive')` predicate skips the legacy source key `Could not eject Tdrive`. Add a case-insensitive source-token detector and an explicit regression assertion that the translated value remains canonical `TDrive`. Telegram preservation is already checked for exact-case source keys. Do not claim the historical 22/24 defects persist or propose a localization rewrite. Full evidence and proposed body: [15-i18n-brand-names.md](15-i18n-brand-names.md).


## Source 16 — desktop RTL workspace coverage

**Disposition: DRAFT_ISSUE (narrow residual RTL gap).** The old context-menu and fixed backend-error translation complaints are now implemented: `context-menu.ts` uses `desktopText`/`desktopMenuText`, `errors.ts` uses the fixed error catalog, and `errors.test.ts` checks all non-English error translations and placeholders. Locale options mark non-English/non-Hindi locales beta. `AppRoot.svelte` sets the document `lang`/`dir` from the selected desktop locale. However, `files.css` and `ChannelView.svelte` still contain physical left/right spacing, alignment and offsets; folder navigation animations use fixed `translateX`; and `AppRoot.dom.test.ts` does not assert RTL direction/layout. Draft only a logical-CSS and RTL integration-test follow-up; do not claim the old translation work is still missing. Full evidence/body: [16-i18n-coverage-rtl.md](16-i18n-coverage-rtl.md).


## Source 17 — English byte-formatting consistency

**Disposition: ALREADY_IMPLEMENTED — no new upstream issue draft.** `formatBytes` in `frontend/src/utils.ts` explicitly sets `useGrouping: false` for localized output. `utils.test.ts` asserts that 1,010 MiB is rendered as `1010 MB` both with no locale and with `en`. File list, Trash, Activity/transfer and storage views share the helper. Optional non-English decimal-format and cross-surface integration assertions are not present, but the original English regression is directly covered. Evidence: [17-english-byte-formatting.md](17-english-byte-formatting.md).


## Source 18 — bounded-memory encryption and SSD write amplification

**Disposition: ALREADY_TRACKED — no duplicate upstream issue or second cache-path setting.** Upstream issue #206 remains open for configurable cache/storage location; upstream PR #217 was closed unmerged. The user's fork PR #2/#4 already adds a custom cache override, large temporary-files folder, component/storage write telemetry, bounded-memory/cache work and write-path tests. Upstream TDE1 already uses a fixed 64 KiB stream buffer. Encrypted multipart uploads stream encryption through `io.Pipe` but stage each seekable part for in-call retries; single-part encrypted uploads write a ciphertext temp. The PR #4 branch's `createTempWithFallback` only routes parts through `CreateCacheTemp` when a custom cache override is configured; otherwise it prefers the source directory, even if only the separate large-temp folder is configured. Clarify/test this within PR #4. Upstream PR #220 (open) adds direct-link import by staging downloaded files before the normal upload path and explicitly acknowledges doubled disk use. Include this additional stage in the existing #206/PR #2/#4 write-path diagnostics; do not add a second cache setting. The user's 100 GB/day SSD-write figure is not independently measured; current write-path tests measure logical app-managed temp bytes, not OS-level physical writes. Full evidence: [18-bounded-memory-encryption.md](18-bounded-memory-encryption.md).


## Follow-up 19 — Android storage and cache management

**Disposition: DRAFT_ISSUE (provisional).**

**Candidate title:** [feature] Add Android storage overview, cache cleanup and smart maintenance

The complete proposed issue body, current-mainline evidence, explicit exclusions, overlap analysis and acceptance criteria are in [19-android-cache-management.md](19-android-cache-management.md). The scope is a user-facing Android Storage & cache screen, measured cache usage, a confirmation-scoped **Clear cache** button and conservative smart maintenance. The existing bounded gallery-thumbnail LRU and backend `GetGalleryStorage`/`ClearGalleryCache` APIs must be reused rather than reimplemented. #206 remains cache-location scope; #148 and #221 are related reports but do not prove cache growth is the cause of the #221 listing failure. No upstream publication is authorized.
