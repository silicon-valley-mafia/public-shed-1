# i18n: Complete localization coverage and right-to-left layout support

## Summary

Finish localization on important desktop surfaces and make the main workspace behave correctly for right-to-left locales.

## Review findings from PR #203

- The right-click context menu (`context-menu.ts`) and backend error messages (`errors.ts`) reportedly remained in English.
- RTL behaviour was available in Settings and dialogs, but the main application window was not fully mirrored.

The follow-up discussion also suggested shipping locales that have been human-reviewed and visibly marking other locales as beta. A reporter of upstream issue #169 offered to review Simplified and Traditional Chinese (`zh-CN` and `zh-TW`).

## Expected work

- Identify and translate remaining user-visible strings in context menus and backend error messages.
- Keep error codes stable while localizing their display text.
- Implement/test complete RTL layout for the main window, not only Settings and dialogs.
- Validate file list, columns, breadcrumbs, sidebars, menus, keyboard focus order, icons, progress indicators, and dialogs in RTL mode.
- Consider marking unreviewed locales as beta until qualified review is complete.

## Acceptance criteria

1. User-visible context-menu and backend error text is translated for supported locales.
2. RTL locales render the full main workspace with correct direction and usable interaction.
3. Keyboard navigation, focus order, icons, and file-list columns remain usable in RTL.
4. Tests cover translated error paths and full-workspace RTL layout.
5. Locale readiness status distinguishes human-reviewed from beta/unreviewed translations.

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `16-i18n-coverage-rtl.md`).