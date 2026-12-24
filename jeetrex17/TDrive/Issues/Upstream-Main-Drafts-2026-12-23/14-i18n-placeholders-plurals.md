# Source 14 — Translation placeholders, pagination and plurals

**Prepared by ChatGPT (OpenAI).**

## Source proposal

Preserve placeholders and connective words in translated strings; use locale-aware plural rules; and render failed-upload pagination as a range plus total rather than concatenated values.

## Live upstream snapshot

- Repository: `jeetrex17/TDrive`; default branch dynamically resolved as `master`.
- Current HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC).
- Latest stable release: `v2.4.0`, published 2026-12-06 15:45:57 UTC.
- PR #203, “Localize the TDrive desktop app”, merged 2026-11-29 at `ae98157108329b9b03a5f8754d3af3b20c21471b`.
- The localization implementation is present on current master. PR #203 and its post-merge review context are the relevant upstream history; no separate open issue was found for this exact residual.

## Mainline implementation evidence

1. **Placeholder preservation across catalogs**
   - `frontend/src/ui/i18n/desktop-copy.test.ts` compares placeholder-token multisets for every source key against every non-English desktop catalog.
   - This catches missing, added or duplicated placeholders, including reordered placeholders.

2. **Connector words between adjacent placeholders**
   - The same test contains a locale/source fixture covering all 56 connector-word defects reported in the PR #203 review.
   - It checks Russian, Ukrainian, Korean, Turkish, Bengali and Hindi catalogs and requires a word between each adjacent placeholder pair after accounting for valid token reordering.
   - This is stronger than placeholder-presence-only validation, though it verifies that some word remains rather than proving a linguist-approved semantic equivalent.

3. **Locale-aware plural selection**
   - `frontend/src/ui/i18n/desktop-count-copy.ts` uses `Intl.PluralRules` for Russian, Ukrainian and Polish.
   - Dedicated `plurals-ru.ts`, `plurals-uk.ts` and `plurals-pl.ts` define one/few/many/other message forms.
   - `desktop-copy.test.ts` verifies representative one/few/many outputs (including Russian 1/2/5, Ukrainian 2/5 and Polish 2/5).

4. **Pagination**
   - The same test checks both Activity and failed-upload pager templates for all desktop locales, asserting that the 1–20 range and total 200 remain distinct.
   - This prevents the historical Russian “120 200” concatenation regression in the representative case.

## Residual test gaps

The implementation and reported examples are substantially addressed. The current tests do not yet exercise the full boundary matrix requested in the community proposal:

- plural boundary values such as 0, 11, 21, 101 and fractional values where supported by the formatter;
- first, middle and final pagination pages;
- empty results, a single result, totals larger than one page and very large totals;
- a direct semantic assertion for the exact intended connector phrase, rather than only requiring at least one word between placeholders.

These are test-strengthening gaps; the current code does not establish that the historical production defect remains reproducible.

## Existing issue/PR overlap and release

- PR #203 is merged and supplies the localization implementation and review history.
- Existing issue #169 is the broader language-support request; it is not a duplicate of a narrow regression-test gap.
- No new open/closed issue was identified that already tracks these specific boundary-test omissions.
- Current master contains the implementation and tests described above. The v2.4.0 release predates later master commits; do not infer that every current-mainline test-only refinement is present in the release without a tag-level file comparison.

## Disposition

**DRAFT_ISSUE — high confidence for a narrowly scoped test-coverage improvement.**

Do not propose reimplementing placeholder preservation, pagination formatting or CLDR plural selection. A justified issue would only request expanded boundary-value regression tests and semantic connector fixtures.

### Candidate title

Extend localization regression tests for plural and pagination boundaries

### Candidate issue body

The desktop localization code already preserves placeholder tokens across catalogs, has regression fixtures for the 56 connector-word cases from PR #203, uses `Intl.PluralRules` for Russian/Ukrainian/Polish count forms, and checks that pagination ranges and totals remain separate.

The current regression tests cover representative cases, but not the full boundaries described in the original review. Please extend the fixtures to cover:

- plural boundaries including 0, 1, 2, 5, 11, 21 and 101 for Russian, Ukrainian and Polish, plus fractional inputs where they can reach the formatter;
- first, middle and last pagination pages, empty and single-item results, and large totals;
- exact semantic expectations for the reviewed connector phrases, not merely the presence of any word between adjacent placeholders.

Keep locale-specific expectations explicit and avoid changing already-correct runtime behavior unless a failing case demonstrates a defect.

### Acceptance criteria

- Tests exercise the requested plural categories and boundary values for ru/uk/pl.
- Pagination tests cover start, middle, final, empty, single-item and large-total cases in all supported desktop locales where the template is used.
- Connector fixtures assert approved expected wording for the 56 reviewed cases or a documented reviewed subset, while continuing to permit valid grammatical placeholder reordering.
- Existing placeholder parity and current CLDR behavior remain green.

**Prepared by ChatGPT (OpenAI).**
