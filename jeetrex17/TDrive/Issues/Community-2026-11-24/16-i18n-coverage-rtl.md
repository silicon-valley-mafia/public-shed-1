# [i18n] Complete localization coverage and right-to-left layout support

## Summary

Finish localization on important desktop surfaces and make the main application layout behave correctly for right-to-left locales.

The PR #203 review reported that the right-click context menu (`context-menu.ts`) and backend error messages (`errors.ts`) remain in English, and that the main window is not mirrored for RTL languages even though Settings and dialogs are.

## Expected work
- Identify and translate remaining user-visible strings in context menus and backend error messages.
- Ensure error codes remain stable while their display text is localized.
- Implement and test correct RTL direction/layout for the main window, not only Settings and dialogs.
- Preserve keyboard navigation, focus order, icons, and file-list column behaviour in RTL mode.

## Acceptance criteria
- User-visible context-menu and backend error strings are translated for supported locales.
- RTL locales render the main workspace with correct direction and usable interaction.
- Tests cover translated error paths and RTL layout.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724
