# i18n: Correct contextually wrong translations in UI labels and encryption flows

## Summary

Fix translations where the translated text changes the meaning of the source UI, particularly short action labels and encryption/security instructions.

## Review findings from PR #203

The PR #203 review identified examples including:
- “Undo” translated as “destroy”, “unbutton”, or “discard”.
- “Clear”, “Move”, “Dismiss”, “Saving”, “Resume”, “My Drive”, and “Save” translated with unrelated meanings in several locales.
- Turkish encryption help text reversing the meaning of files staying unlocked.
- Persian encryption text changing “New passwords do not match” into a message about public keys.
- Urdu “Unlock on this device” being rendered as a phrase suggesting tampering/handiwork on the device.

The examples are contextual defects in real controls and security prompts, not a demand for literal word-for-word translation.

## Expected work

- Review affected translations against the source meaning and actual UI context.
- Establish a glossary for short action labels and security terminology.
- Prioritize encryption, lock/unlock, delete/undo, and other high-consequence actions.
- Have native or qualified speakers validate translations.
- Do not mark unreviewed machine-translated locales as production-quality merely because keys/placeholders exist.

## Acceptance criteria

1. All concrete examples from the PR #203 review are checked and corrected where still present.
2. Translation tests cover the reviewed strings and their contextual meaning.
3. Security and destructive-action instructions never reverse their intended meaning.
4. Review evidence identifies locale, source string, target string, UI context, and reviewer.

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `12-i18n-contextual-translations.md`).