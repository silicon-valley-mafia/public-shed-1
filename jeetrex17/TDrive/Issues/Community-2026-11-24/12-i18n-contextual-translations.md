# [i18n] Correct contextually wrong translations in UI labels and encryption flows

## Summary

Fix translations in the localization work introduced by PR #203 where the translated text changes the meaning of the original UI, especially for short action labels and encryption/security instructions.

PR #203 was merged on November 29, 2026. The follow-up review identified examples including:
- “Undo” translated as “destroy”, “unbutton”, or “discard”.
- “Clear”, “Move”, “Dismiss”, “Saving”, “Resume”, “My Drive”, and “Save” translated with unrelated meanings in several locales.
- A Turkish encryption instruction that says files remain locked instead of unlocked.
- Persian and Urdu encryption messages whose meaning no longer matches the English source.

## Expected work
- Review each affected locale against the source meaning and the actual UI context.
- Use a consistent glossary for short action labels and security terminology.
- Prioritize encryption, lock/unlock, delete/undo, and other high-consequence actions.
- Have native or qualified reviewers validate translations before treating a locale as production-ready.

## Acceptance criteria
- All concrete examples in the PR #203 review are corrected.
- Translation tests cover the reviewed strings and important contextual meanings.
- No security or destructive-action instruction reverses its intended meaning.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724
