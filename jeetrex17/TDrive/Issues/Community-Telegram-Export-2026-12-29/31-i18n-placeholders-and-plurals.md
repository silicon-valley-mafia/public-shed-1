# i18n: Preserve placeholders and use locale-aware plural rules

## Summary

Fix localization defects where text between placeholders disappears and count strings use English plural rules in languages requiring more complex plural forms.

## Review findings from PR #203

- 56 strings reportedly omitted a word between adjacent placeholders in Russian, Ukrainian, Korean, Turkish, Bengali, and Hindi catalogs.
- Russian/Ukrainian/Polish plural handling included forms such as “5 файлы”.
- The Russian failed-uploads pager rendered “120 200” instead of the intended “1–20 of 200”.

## Expected work

- Preserve every placeholder and all connective text around/between placeholders.
- Add automated checks for placeholder sequences and omitted source words between adjacent placeholders.
- Use `Intl.PluralRules` or an equivalent locale-aware system.
- Validate pagination with realistic values and locale-specific formatting.
- Preserve valid placeholder order where grammar requires reordering.

## Acceptance criteria

1. No translation drops a required placeholder or the connective text between placeholders.
2. Plural forms are correct for supported locales.
3. Failed-upload pagination renders the intended range and total.
4. Tests cover first/middle/last pages, zero items, and large totals.
5. Tests cover every affected locale identified in the review.

## Related work

Brand-token preservation is tracked separately in [32-i18n-brand-name-preservation.md](32-i18n-brand-name-preservation.md).

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `14-i18n-placeholders-plurals.md`).