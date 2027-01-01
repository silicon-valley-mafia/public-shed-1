# 06 — Configurable maximum parallel uploads

**Prepared by ChatGPT (OpenAI).**  
**Source:** [Community proposal 06](../Community-2026-11-24/06-upload-concurrency.md)  
**Disposition:** DRAFT_ISSUE  
**Confidence:** High that a user-facing setting is absent from the inspected mainline; medium on whether the proposed UX belongs in this exact Advanced Settings workstream.

## Proposal

Expose a user-configurable maximum number of simultaneous uploads, with a safe default and hard upper bound. The setting should control the shared upload scheduler used by desktop, imports, backup and mount writes, without cancelling active sends when the preference changes.

## Current mainline evidence

Upstream was resolved dynamically as jeetrex17/TDrive, default branch master, HEAD d1f8b257f2aecebbbc2da542b2f4d17df86d3c24 (commit dated 2026-12-06). Latest stable release is v2.4.0, published 2026-12-06.

### Existing backend capability

- backend/services/file/service.go defines Service.MaxConcurrentUploads int; its comment says it bounds active uploads across the service, including GUI/import/daemon calls and hidden mount writes. It must be set before the first upload; values <= 0 use the default.
- backend/services/file/upload_concurrency_test.go directly configures the service field and verifies the limit. Tests assert default concurrency 3, explicit 1, explicit 5, and clamping 99 to 8. Tests also verify concurrent Upload calls share one limiter and cancellation affects only the selected file.
- backend/services/file/upload_control.go documents that pause holds back files not yet started; it does not interrupt an in-flight send.
- service.go states one upload semaphore covers GUI uploads, imports, backups and mount writes.

### User-facing gap

The inspected frontend SettingsWindow.svelte (blob 4fe34c439b705311fc8788747ae1a308fdbc6dcf) and settings-store.ts (blob b9dd2098a42c008ed97afe79f68ee9a4e62400cc) contain no upload-concurrency preference or persisted setting. The backend field is an internal service configuration seam, not evidence of a user-configurable preference. The current README describes concurrent uploads and queueing but not a user setting.

### Existing issue / PR overlap

- Issue [#73](https://github.com/jeetrex17/TDrive/issues/73) requested safe concurrent large-file uploads, independent state and suggested a configurable maximum. It was closed as completed on 2026-08-25.
- Merged PR [#75](https://github.com/jeetrex17/TDrive/pull/75) fixed concurrent large-file failures, introduced a service-wide upload limit, cancellation support and concurrency tests. This satisfies reliability / bounded concurrency, not the user-facing preference.
- Merged PR [#113](https://github.com/jeetrex17/TDrive/pull/113) made transfer details scale with upload concurrency (8).
- Merged PR [#137](https://github.com/jeetrex17/TDrive/pull/137) improved backup upload concurrency and reliability without increasing shared transport limits.
- Merged PR [#163](https://github.com/jeetrex17/TDrive/pull/163) added queued uploads and per-file pause/resume/cancel controls. It did not expose a maximum-concurrency preference.
- The earlier Settings audit found no Advanced Settings section; source 04 is already drafting optional advanced preference organization. Keep the actual setting as source 06's scope, and cross-link source 04 rather than duplicating the settings-page proposal.

## Release status

The inspected v2.4.0 release is the latest stable release and contains the current queue/concurrency behavior described by mainline. No evidence found that a persisted user-facing maximum was included.

## Recommended draft issue

### Title

Expose a bounded upload concurrency preference

### Body

TDrive already supports concurrent uploads and bounds them through a shared service-wide upload semaphore. The backend exposes Service.MaxConcurrentUploads, but the current application settings do not expose a user preference for this value.

Add a persisted, user-configurable maximum number of simultaneous uploads, discoverable in the Advanced Settings area.

Requirements:
- Preserve the existing safe default (currently 3) and the existing hard maximum (currently 8), unless maintainers choose different documented bounds.
- Apply the preference to the shared upload scheduler used by GUI uploads, folder/archive imports, photo backup and mount writes where they share the same service.
- Define runtime-change semantics. A lowered limit must not cancel or corrupt in-flight Telegram sends; it should prevent new work from acquiring slots until active work falls below the new limit. A raised limit may admit additional queued work.
- Keep the configured preference distinct from effective throttling caused by Telegram FLOOD_WAIT, daily/monthly transfer budgets, pause state or other backpressure. Temporary throttling must not overwrite the user's saved preference.
- Validate persisted values and clamp/reject out-of-range or corrupt settings safely.
- Preserve per-file cancellation, retry/idempotency, resumable upload checkpoints, uncertain-send/manifest handling and account/channel scoping.
- Keep the setting local to the relevant account/profile or service scope, and document whether it is global or per-drive. Do not imply it bypasses Telegram account-wide rate limits or enables multi-account rotation.

Acceptance criteria:
1. The selected maximum is never exceeded across concurrent callers sharing the service.
2. Tests cover defaults, minimum/maximum, invalid persisted values, changes while slots are occupied, and queue admission after lowering/raising the cap.
3. A lowered cap never cancels an in-flight send; new starts wait until the active count is below the cap.
4. GUI, imports, backup and mount writes use the same effective limiter where they share the engine.
5. Existing retry, cancellation, resume and uncertain remote-outcome guarantees remain intact.
6. The saved preference survives application restart and is available through supported UI/service paths.

Related: #73 (completed reliability work); PR #75 (merged service-wide limiter); PR #113 (bounded transfer-detail state); PR #137 (backup concurrency); PR #163 (upload queue and Activity). This proposal is only for exposing and persisting the user preference, not reimplementing parallel upload support.


## Mainline revalidation — 2 January 2027 04:36 IST

- Current upstream master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3; latest stable remains v2.4.0 (2026-12-06).
- PR #223 (merged 2026-12-27) and PR #228 (merged 2026-12-30) materially expanded upload transport: dedicated upload connections, a shared global request budget, adaptive per-client uploadWindow, backoff after FloodWait/transient errors, and recovery after successful acknowledgements. Current transfers-and-mounts architecture documents up to eight upload connections per live client and an eight-request global budget.
- These changes implement transport concurrency and adaptive backpressure, not a persisted user-facing maximum. No Settings preference or runtime user control was found in the inspected current mainline. The proposal therefore remains **DRAFT_ISSUE**, narrowed to the missing persisted/user-configurable cap and runtime-change semantics. Do not propose reimplementing the pool, upload workers or adaptive throttle.
- Sources: https://github.com/jeetrex17/TDrive/pull/223 ; https://github.com/jeetrex17/TDrive/pull/228 ; backend/tgclient/upload_window.go (current master blob 6fccb1a5790dd0b9f20fab13607aaa5f735e841b); docs/architecture/transfers-and-mounts.md.
- No upstream changes made. Prepared by ChatGPT (OpenAI).
