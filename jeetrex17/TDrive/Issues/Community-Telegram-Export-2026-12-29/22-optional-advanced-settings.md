# UX: Provide a discoverable Settings page with optional Advanced controls

## Summary

Provide one discoverable Settings location for application preferences, with an optional Advanced section for technical controls. Keep the default experience simple for users who do not need them.

## Original request and maintainer feedback

The November 24 backlog described a conventional Settings page because preferences were spread across the profile/avatar menu. The user clarified that the existing dropdown had selected controls (such as encryption password and theme) but was not a discoverable Settings page.

The maintainer raised concerns about product complexity and maintenance burden. The user accepted an optional Advanced configuration area rather than forcing technical controls on every user.

A source review recorded that a Settings window and account-menu entry already exist in the codebase. Therefore, this request must not create a second Settings shell; it should focus on organizing and exposing the remaining requested preferences.

## Requested preferences

- Autostart with the operating system on supported desktop platforms.
- Daily and monthly transfer-data budgets (tracked separately in the focused transfer-budget work item).
- Configurable maximum parallel uploads (tracked separately).
- Discoverable access to cache-location controls (already covered by upstream issue #206 and related cache work; do not duplicate it here).
- A clear home for existing preferences such as encryption and theme.

## Acceptance criteria

1. Users can find the Settings entry point without relying on undocumented profile-menu behaviour.
2. Existing preferences have a clear, non-duplicated location.
3. Advanced controls are optional, with safe defaults and concise explanations.
4. Platform-specific controls are shown only where supported.
5. Setting persistence and migration are safe.

## Existing work and boundaries

- Upstream #155 concerns automatic retry preference and is closed.
- Upstream #206 covers configurable cache and temporary storage.
- [Daily/monthly transfer budgets](23-daily-monthly-transfer-budgets.md) and [configurable upload concurrency](24-configurable-upload-concurrency.md) are separate functional requirements.
- Do not file a second Settings-shell issue; confirm which preference controls remain unimplemented.

## Provenance

Merged from the November 24, 2026 community backlog (originally `04-advanced-settings.md`).