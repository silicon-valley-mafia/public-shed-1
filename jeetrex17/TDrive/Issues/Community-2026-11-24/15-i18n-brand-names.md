# [i18n] Preserve TDrive and Telegram brand names across all locales

## Summary

Keep official product and service names intact in translated UI strings.

The PR #203 review found that “TDrive” was lowercased or recased in 22 of 24 locales, and that “Telegram” was translated as the generic word for a telegram/message in German, French, and Thai.

## Expected work
- Establish protected brand terms for `TDrive` and `Telegram`.
- Ensure translators and automated translation tooling preserve those terms verbatim.
- Add catalog validation tests for brand-name invariance.
- Review existing translations for altered brand references.

## Acceptance criteria
- `TDrive` and `Telegram` remain correctly cased and untranslated in every locale unless the project explicitly approves a localized brand form.
- Regression tests prevent future accidental recasing or translation.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724

 
## Affected catalog scope

The PR #203 review reported that `TDrive` had been lowercased or recased in **22 of 24 locales**. It also found “Telegram” translated as the generic word for a telegram/message:
- German: 14 affected strings.
- French: 5 affected strings.
- Thai: 17 affected strings.

Add a catalog-wide test that protects both tokens, not just the examples visible in the UI. Keep the exact casing `TDrive` and the service name `Telegram` in all locale files unless the project explicitly adopts a documented brand-localization policy. Coordinate the TDrive token check with the placeholder/catalog checks in [14-i18n-placeholders-plurals.md](14-i18n-placeholders-plurals.md).
