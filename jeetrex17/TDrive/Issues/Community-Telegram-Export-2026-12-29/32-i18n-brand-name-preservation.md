# i18n: Preserve TDrive and Telegram brand names across all locales

## Summary

Keep official product and service names intact in translated UI strings.

## Review findings from PR #203

- “TDrive” was lowercased or recased in 22 of 24 locales.
- “Telegram” was translated as the generic word for a telegram/message in German, French, and Thai.
- Reported affected examples included 14 German strings, 5 French strings, and 17 Thai strings.

## Expected work

- Establish protected brand terms for `TDrive` and `Telegram`.
- Ensure translators and automated translation tooling preserve those terms verbatim.
- Add catalog validation tests for brand-name invariance.
- Review existing translations for altered brand references.

## Acceptance criteria

1. `TDrive` and `Telegram` remain correctly cased and untranslated in every locale unless the project explicitly approves a documented brand-localization policy.
2. Regression tests prevent future accidental recasing or translation.
3. The check runs across the full catalog, not only visible UI examples.

## Related work

Coordinate the TDrive token check with [31-i18n-placeholders-and-plurals.md](31-i18n-placeholders-and-plurals.md).

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `15-i18n-brand-names.md`).