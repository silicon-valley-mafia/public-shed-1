# [i18n] Preserve placeholders and use locale-aware plural rules in translated strings

## Summary

Fix localization defects where placeholder-adjacent words disappear and where count strings use English plural rules in languages that require more complex forms.

The PR #203 review found 56 strings where a word between two placeholders was omitted, and reported incorrect Russian/Ukrainian/Polish plural forms such as “5 файлы”. The Russian failed-uploads pager also rendered “120 200” instead of the intended “1–20 of 200”.

## Expected work
- Preserve every placeholder and the words around it in all translated strings.
- Add automated checks that compare placeholder sequences and detect missing source words between adjacent placeholders.
- Use `Intl.PluralRules` (or the project's equivalent locale-aware mechanism) for count strings.
- Validate pagination strings with realistic values and locale-specific formatting.
- Ensure placeholder order remains valid for languages where grammatical order differs.

## Acceptance criteria
- No translation drops a required placeholder or the connective text between placeholders.
- Plural forms are correct for supported locales.
- Failed-upload pagination renders the intended range and total.
- Regression tests cover all reported examples.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724
