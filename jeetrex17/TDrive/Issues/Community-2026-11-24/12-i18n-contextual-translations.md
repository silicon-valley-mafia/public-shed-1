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

 
## Full set of contextual examples and release-quality guidance

The review examples included:
- “Undo” on the “Moved to Trash” toast translated as “destroy” in Hindi, “unbutton” in Russian, and “discard” in Traditional Chinese.
- “Clear” / “Clear selection” rendered as “obvious” in Japanese/German-like contexts; “Move” as “motion” in Japanese; “Dismiss” as “fire/dismiss an employee” in Simplified Chinese and German; “Saving” as “savings” in German and Spanish; “Resume {name}” as “CV” in Russian, Chinese and Spanish; “My Drive” as “my propulsion” in German/Spanish; and “Save” as “unless” in Dutch.
- Turkish encryption help text reversed the meaning of files staying unlocked. Persian text changed “New passwords do not match” into a message about public keys; Urdu changed “Unlock on this device” into a phrase that reads as tampering/handiwork on the device.

Treat the list as contextual defects in actual controls and security prompts, not as a demand for literal word-for-word translation. Review each string in its UI context, prioritize destructive/security language, and have qualified speakers validate translations. Do not mark an unreviewed machine-translated locale as production-quality solely because keys/placeholders exist.
