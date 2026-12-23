# Source 12 — Contextually incorrect translations

**Prepared by ChatGPT (OpenAI).**

## Primary disposition

**DRAFT_ISSUE — add targeted semantic regression coverage for high-consequence desktop translations.** Confidence: medium-high for the test-coverage gap; medium for translation quality because no independent native-speaker sign-off record was found.

## Source and review provenance

Community proposal: `Community-2026-11-24/12-i18n-contextual-translations.md` (blob `a737c19b646231126670cdeadf0e6fb880459bb2`).

The proposal points to PR #203 review comment [7251657724](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724), posted 29 November 2026. PR #203, “Localize the TDrive desktop app”, was merged on 29 November 2026 at merge commit `ae98157108329b9b03a5f8754d3af3b20c21471b`. It introduced 25 desktop locales and translations for workspace, dialogs and notifications.

Current upstream snapshot:
- Repository: `jeetrex17/TDrive`
- Default branch: `master`
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (23 December 2026 16:44:58 UTC; PR #222 Linux arm64 CLI packaging)
- Latest stable release: `v2.4.0`, published 6 December 2026 15:45:57 UTC.
- The localization merge is on current mainline, but this audit does not establish that every later catalog correction is present in v2.4.0. Current branch and stable release must not be conflated.

## Current implementation and tests

Inspected current desktop catalogs for German, Spanish, Persian, Hindi, Dutch, Russian, Turkish, Urdu, Simplified Chinese and Traditional Chinese. The cited high-profile examples are now translated with contextually appropriate meanings in those sampled files:
- “Undo” uses undo/revert wording (e.g. Hindi `पूर्ववत करें`, Russian `Отменить`, Traditional Chinese `復原`).
- “Clear selection”, “Move”, “Dismiss”, “Saving”, “Resume {name}”, “My Drive” and “Save” use action/storage/progress meanings rather than the misleading senses quoted in the original review.
- Turkish “Files stay unlocked…” now says the files remain unlocked (`kilitsiz kalır`).
- Persian “New passwords do not match.” refers to passwords, not public keys.
- Urdu “Unlock on this device” now uses unlock wording, not tampering/handiwork.

Current test file: `frontend/src/ui/i18n/desktop-copy.test.ts` (blob `10a6efc972a5004729cfebb0a0996481e3625aa6`). It now:
- checks all non-English locale keys and source-placeholder preservation;
- checks TDrive/Telegram brand-name preservation in workspace and desktop catalogs;
- has selected contextual action tests, Chinese irreversible-delete/password-hint tests, and explicit unencrypted-hint checks in several locales;
- tests Russian/Ukrainian/Polish CLDR plural forms and pager ordering;
- includes a table covering the 56 placeholder-connector examples cited in review #203.

The current plural implementation uses `Intl.PluralRules` for Russian, Ukrainian and Polish in `desktop-count-copy.ts`.

## Residual gap

The catalog values in the sampled languages appear corrected, and several broad regression checks have been added. However, the current tests do not pin the complete cited short-label set and all three high-consequence encryption statements against independently reviewed expected translations in each affected locale. Presence and placeholder parity cannot detect a semantically wrong but well-formed translation. No native/qualified reviewer sign-off artifact was found in the inspected mainline or PR discussion.

This is a narrow residual quality/guardrail issue, not a claim that the old mistranslations remain in current catalogs. Keep sources 13–18 separate: shifted catalog entries, placeholder/plural defects, brand preservation, locale/RTL coverage and byte formatting have their own audit items.

## Existing issue/PR overlap

- PR #203 is merged and provides the localization foundation; its review comment is the defect source, not an open implementation PR.
- Issue #169 (“Support Chinese Language”) is closed as completed on 9 December 2026; it covers adding Chinese locale support, not semantic QA of high-consequence translations.
- Targeted current GitHub searches for `is:issue translation`, `is:issue localization` and `is:pr translation` returned only #169 and #203 respectively. This is targeted search coverage, not proof that no related discussion exists under other terms.

## Proposed upstream issue draft

### Title
Add semantic regression coverage for high-consequence desktop translations

### Body
The desktop localization work in #203 corrected many contextual translation problems, and the current catalogs contain several fixes from the review. The existing test suite now checks locale completeness, placeholders, product-name preservation, selected action vocabulary, plural forms and the reviewed placeholder-connector cases.

A remaining gap is that the complete set of reviewed short action labels and security-state messages is not pinned by semantic regression tests. A translation can preserve all placeholders and still reverse or change the meaning of a destructive action or encryption instruction.

Please add locale-specific, reviewer-approved regression cases for the affected strings, prioritizing:
- Undo after moving an item to Trash;
- Clear/Clear selection, Move, Dismiss, Saving, Resume {name}, My Drive and Save in their actual UI contexts;
- the Turkish statement that files remain unlocked until the user locks, signs out or closes the app;
- the Persian new-password mismatch message;
- the Urdu “Unlock on this device” action.

Expected translations should be reviewed by native or otherwise qualified speakers and stored as explicit test fixtures. Do not generate expected text from the same translation source under test. Where a locale has not been reviewed, mark its quality state as unverified/beta rather than treating key/placeholder completeness as proof of production-quality translation.

Acceptance criteria:
1. Every original review example in this scope is mapped to its current source string, UI context and locale.
2. Each affected translation is reviewed by a qualified speaker, with review provenance recorded.
3. Regression tests assert the intended meaning/action for each reviewed locale-specific string.
4. Encryption lock/unlock and password-validation messages cannot regress to a reversed or unrelated meaning.
5. Existing placeholder, brand-name, plural and locale-completeness tests continue to pass.

### Draft status
Local draft only. Do not publish without separate explicit authorization.

## Release status and conclusion

The relevant localization implementation and tests are present on current `master`; release v2.4.0 predates the current mainline HEAD, so its exact catalog/test content needs a release-tag diff before claiming all current fixes shipped in that release.

**Disposition: DRAFT_ISSUE.** The historical literal mistranslations appear corrected in the sampled current catalogs; the justified residual is a narrower semantic-regression and qualified-review gap. No upstream issue, comment, branch or PR was created or modified.

**Prepared by ChatGPT (OpenAI).**
