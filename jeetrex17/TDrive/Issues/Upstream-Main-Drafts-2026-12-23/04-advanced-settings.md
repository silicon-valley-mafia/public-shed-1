# Source 04 - Optional Advanced settings and desktop autostart

**Disposition: DRAFT_ISSUE** for the remaining optional preferences and desktop autostart.
**Explicitly excluded:** creating another Settings shell; cache-location implementation; daily/monthly data-budget implementation; configurable upload concurrency; the already-tracked automatic retry request.

## Source request

The source proposal asks for a conventional discoverable Settings experience, an optional Advanced area, autostart-at-login on supported desktop platforms, and an organized home for technical preferences. It specifically says cache-path configuration is already tracked by #206, while transfer budgets and upload concurrency should be separate work items.

Source: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/04-advanced-settings.md (blob 1f3199efb124d64b52e416aa7e879fb38e7e9a06).

## Current upstream evidence

- Repository default branch: `master`; current HEAD at this audit: `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- Latest stable release: `v2.4.0`, published 2026-12-06.
- `frontend/src/ui/settings/SettingsWindow.svelte` exists and provides Settings sections for Account, Appearance, Language, Photo Backup, Encryption, Mount and Updates (the Mount and Updates sections are conditionally shown by platform capability).
- The Settings window is reachable from the account menu and through the conventional Cmd+, / Ctrl+, keyboard shortcut. `frontend/src/ui/settings/settings-store.ts` maintains the Settings window and section state.
- The current Settings window has no Advanced section and no autostart-at-login preference in its section list or visible controls. Repository code search for `autostart` returned no current mainline matches. This is bounded code-search evidence, not proof against every possible platform integration.
- Existing issue #155, “Add a settings page with automatic retries for failed uploads”, is CLOSED with state reason `completed` (closed 2026-10-14). PR #157 is merged and improves safe manual retry/failure handling and process-lock recovery. It does not provide the requested optional Advanced area or autostart setting. Do not reopen or duplicate #155.
- Existing issue #206 remains OPEN for configurable cache and temporary-storage paths. Keep that work there.
- Upload-concurrency cap is source 06; daily/monthly transfer budgets are source 05. Do not absorb either feature's implementation into this issue.

## Issue / PR overlap

- #155 and merged PR #157: prior settings/failed-upload retry work; do not recreate it.
- #206: cache/temp path and RAM-backed storage; explicitly excluded.
- No matching autostart issue or PR was found in the bounded searches for `autostart` and `startup login`. Recheck full history/comments before publication.
- The existing Settings shell means this is an incremental Settings information-architecture and preference issue, not a request to build a second Settings window.

## Release inclusion

The current mainline and `v2.4.0` include the Settings window and its existing sections. The inspected Settings source does not show an Advanced section or autostart preference. No autostart release behavior was established.

## Disposition rationale

**DRAFT_ISSUE, medium-high confidence.** The original request for a discoverable Settings page is already satisfied. A narrower residual issue remains for optional advanced preference organization and autostart-at-login on supported desktop platforms. Keep the design non-compulsory and avoid duplicating separate workstreams.

## Draft issue

### Title

Add optional Advanced settings and desktop autostart

### Body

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

## Confidence and remaining checks

- Existing Settings window and current section list: HIGH confidence (current source inspected).
- No autostart implementation surfaced: MEDIUM confidence (source and code search; perform a broader platform-specific search before publication).
- No duplicate autostart issue: MEDIUM confidence (bounded issue/PR searches; full historical discussion review remains).

Upstream remains strictly READ-ONLY. No upstream issue, comment, PR, branch or file was created or modified.

**Prepared by ChatGPT (OpenAI).**


### Important #155 completion-state discrepancy

Issue #155 is closed with state reason `completed`, but merged PR #157's own description explicitly says “automatic retry settings are separate work”. The current `SettingsWindow.svelte` inspected at HEAD does not expose an automatic-retry preference. Therefore this audit does **not** assert that the specific automatic-retry toggle requested in #155 was implemented. Treat it as a closure/evidence discrepancy and re-open the historical issue/PR comments or ask maintainers before deciding whether it should be revived. The present source 04 draft deliberately avoids duplicating #155 and focuses on Advanced preference organization/autostart; it must not be interpreted as resolving that discrepancy.


## Mainline revalidation — 2 January 2027 04:36 IST

- Current upstream master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3; latest stable v2.4.0 (2026-12-06).
- PR #225 merged 2026-12-28 adds a persisted, account/drive-scoped desktop preference under Settings → Encryption for encrypting new files written to mounted My Drive. It includes UI, mount lifecycle handling, fail-closed preference checks, tests and localization. This is a concrete new advanced/technical preference, but it is a single encryption control, not a general Advanced section or desktop autostart-at-login.
- PR #225 does not resolve the remaining source 04 scope. Disposition remains DRAFT_ISSUE, narrowed to optional Advanced preference organization and supported desktop autostart. Do not duplicate the mounted-upload encryption preference, cache location (#206), transfer budgets (source 05), upload concurrency (source 06), or automatic retry request (#155).
- Source evidence: https://github.com/jeetrex17/TDrive/pull/225 ; current SettingsWindow.svelte, MountEncryptionSetting.svelte, mount-encryption-store.ts, backend/auth/mount_preference.go and docs/architecture/transfers-and-mounts.md. No autostart implementation found in the inspected current files.
- No upstream changes made. Prepared by ChatGPT (OpenAI).
