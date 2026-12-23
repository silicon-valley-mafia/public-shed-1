# Source 13 — Shifted Persian and Urdu catalog entries

**Prepared by ChatGPT (OpenAI).**

**Disposition: NEEDS_CLARIFICATION**  
**Confidence:** High that the cited examples are corrected; medium that the full semantic audit is complete.

## Proposal
Audit Persian (`fa`) and Urdu (`ur`) desktop catalogs for translation values accidentally associated with neighbouring source strings. The source cites the “No joined sources yet…”, “No groups yet.”, “No folders here. Save here, or make a new one.”, “Resume” and “Retry now” entries.

## Current mainline evidence
- Upstream repository: `jeetrex17/TDrive`, default branch `master`.
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC).
- Latest stable release: `v2.4.0`, published 2026-12-06; this predates the inspected HEAD.
- Persian catalog: `frontend/src/ui/i18n/catalogs/desktop/fa.json`, blob `cf854574605c29e1bbcc77c41e211c71b34ecfa9`.
- Urdu catalog: `frontend/src/ui/i18n/catalogs/desktop/ur.json`, blob `79643448591980d804c5c705f370d640990a681c`.
- Regression tests: `frontend/src/ui/i18n/desktop-copy.test.ts`, blob `10a6efc972a5004729cfebb0a0996481e3625aa6`.

## Reproduction examples rechecked
The current Persian and Urdu values are now associated with the correct source keys:
- “No joined sources yet…” describes no connected/joined source and explains that Telegram-accessible chats, groups and channels appear there.
- “No groups yet.” says no groups exist yet.
- “No folders here. Save here, or make a new one.” says no folder exists and offers saving here or creating a folder.
- Urdu “Resume” is “دوبارہ شروع کریں”; “Retry now” is “ابھی دوبارہ کوشش کریں”.
- Persian “Resume” is “ادامه”; “Retry now” is “همین الان مجدد کنید”.

These samples no longer reproduce the adjacent-entry substitutions described in the community report.

## Existing regression protection
The current `desktop-copy.test.ts` checks every locale against the canonical key set from the German catalog, requires non-empty translations, and compares interpolation placeholders for each source key. It also includes selected action and locale-specific tests.

This protects missing keys and placeholder mismatch. It does **not** prove semantic correctness of every translation value: a syntactically valid but semantically swapped value can still pass. JSON catalogs are key-addressed objects, so file ordering itself is not a runtime mapping mechanism.

## Why clarification remains
The cited examples are corrected and structural checks exist, but a complete semantic review of every Persian and Urdu entry has not been performed in this checkpoint, and no qualified-speaker sign-off record was found. No current production misalignment is established from the sampled examples.

## Residual work
1. Complete a key-by-key semantic audit of the full Persian and Urdu catalogs against the canonical source strings.
2. Obtain qualified Persian and Urdu reviewer sign-off for high-risk/action and encryption copy.
3. Add focused semantic regression fixtures for any newly identified wrong-value mappings.
4. Keep structural key/placeholder checks; do not mistake them for translation-quality validation.

## Existing overlap
- PR #203 (“Localize the TDrive desktop app”) is merged.
- PR #203 review comment #7251657724 is the historical source of the cited defects.
- Issue #169 is closed and concerns Chinese-language support, not this Persian/Urdu catalog audit.
- Targeted current issue search for translation/localization returned no open issue; PR #203 is the matching merged localization PR. Search coverage is targeted, not exhaustive across all historical discussion.

## Drafting decision
No new upstream issue body is proposed yet. Request completion of the full locale audit and qualified-speaker review before turning this into an actionable defect report. Upstream remains READ-ONLY.
