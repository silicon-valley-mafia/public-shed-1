# [i18n] Preserve canonical TDrive brand casing in every desktop locale

**Prepared by ChatGPT (OpenAI).**

## Source and question

Community source 15 alleges that `TDrive` was lowercased or recased in 22 of 24 desktop locales and that `Telegram` was translated as the generic telegram/message word in German, French and Thai. It asks for canonical brand preservation across every locale and a regression test.

Source: [15-i18n-brand-names.md](../Community-2026-11-24/15-i18n-brand-names.md), blob `eedbf458bd0bab4298a81b03c81c53123f2e542b`.

## Live upstream state

- Repository: `jeetrex17/TDrive`
- Default branch: `master`
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC; signed commit adding Linux arm64 CLI packaging and updating Go dependencies).
- Latest stable release: [v2.4.0](https://github.com/jeetrex17/TDrive/releases/tag/v2.4.0), published 2026-12-06 15:45:57 UTC.
- Therefore current mainline is newer than the stable release; do not imply all current-mainline test changes are in v2.4.0.

Repository metadata and branch were freshly resolved. Upstream remains strictly READ-ONLY.

## Current 24-locale catalog audit

Fetched all 24 desktop JSON catalogs from current `master`. Searched translated values for brand-like spellings and checked the current source-key variants. The inspected values preserve exact `TDrive` and `Telegram` spellings; no translated value containing a recased `Tdrive`, separated `T Drive`, lowercase `telegram`, or German `Telegramm` was found in the inspected catalog text.

| Locale | Catalog blob SHA |
|---|---|
| ar | `7659de5c61c2c3cc546e59dc49a754ae28e7c7b6` |
| bn | `1dc00e82765ae03a87266542abceca55f7c7cc5c` |
| de | `e0a74a2b963bfb16859b14247577bb9c175a24f4` |
| es | `f2232f7590502510b50b6143a798bce440845f28` |
| fa | `cf854574605c29e1bbcc77c41e211c71b34ecfa9` |
| fr | `5d79ea8db1677614cf85b227aa57a3f545977bdc` |
| he | `a63b9c3c9639f80cbd6828171a195f543d434ee9` |
| hi | `69189c068036cdb7bdb65f5dbb719a4419f55d2e` |
| id | `f6ce20a5663cd733c796f1ddbb0c136674b3dafc` |
| it | `b3a6b2c6224d5852b435ace95b1a7852319c1233` |
| ja | `4e77e1fa8862cfdc9286d336544c6d934918f2e7` |
| ko | `cb7e97346f43c831c7084d293386105dd33513a7` |
| nl | `303fb575b84c3064f06ddc841521f37c94b1e82a` |
| pl | `92b112287256003e5f29d364a3b31366e674eccc` |
| pt-BR | `c690ac568bc907384ffffa263fa191e7852a8b55` |
| pt-PT | `be6fd72eb66d1520103fda1dcf7b13f4cfbd0be1` |
| ru | `6ad94a43b14bf1ee755304c4c22c6440213100e8` |
| th | `866242890f88d41edad57f76c4f86ca83572dbbd` |
| tr | `3ce412de7ade971de1240689e1a9a21fc6b51406` |
| uk | `196e3ebded4ce60e210a635e1cba25f116c1f58` |
| ur | `79643448591980d804c5c705f370d640990a681c` |
| vi | `0dbffa2582d45dd8408e534429f75d57a97d9a22` |
| zh-CN | `c6149feed5f0b507d8f80f3137cc879b6f2efa24` |
| zh-TW | `6fc24960cfe1db3c98c83ecddfca7be822fd9228` |

The Indonesian catalog was additionally inspected directly: `Could not eject Tdrive` maps to `tidak dapat mengeluarkan TDrive`; its output is canonical. Other uses of the generic word “drive” are not brand violations.

## Test and PR evidence

- PR [#203](https://github.com/jeetrex17/TDrive/pull/203) was merged on 2026-11-29 as `ae98157108329b9b03a5f8754d3af3b20c21471b`.
- Review comment [#7251657724](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724) records the original brand defects and explicitly asks for brand-preservation checks.
- Current `frontend/src/ui/i18n/desktop-copy.test.ts`, blob `10a6efc972a5004729cfebb0a0996481e3625aa6`, has a test named `preserves product names in the translations themselves`. It checks every locale catalog entry and workspace English source where the English source string contains exact-case `TDrive` or `Telegram`.
- **Narrow uncovered source-key variant:** the catalog contains the English key `Could not eject Tdrive` (lowercase “d” in “drive”). The current test uses case-sensitive `source.includes('TDrive')`, so this key does not enter the TDrive preservation assertion. Its current translations are correctly cased, but this key can regress without that test catching it.
- The test is therefore meaningful and broad, but not fully invariant to source-key spelling variants. A narrow test improvement is justified; no current translated-value defect was reproduced.

Issue #169 is closed as completed and concerns adding Chinese-language support. PR #203 is merged and contains the localization implementation and review. No separate open upstream issue for this exact residual test gap was identified in the reviewed tracking context.

## Primary disposition

**DRAFT_ISSUE — narrow regression-test coverage gap.**

Do not claim that the historical 22/24 recasing or Telegram translations still exist. Do not propose a second localization implementation or re-review all translation semantics here; those are separate sources 12 and 13.

## Proposed upstream issue body

### Title
Protect brand casing when source keys contain legacy spelling variants

### Description
The desktop localization test checks translated brand names when the English source key contains exact-case `TDrive` or `Telegram`. The catalog also contains the legacy source key `Could not eject Tdrive`. Because the test uses case-sensitive `source.includes('TDrive')`, that key is skipped by the TDrive brand assertion even though its current translations correctly render `TDrive`.

The current 24 locale catalogs inspected on `master` preserve the canonical brand in translated values. This is a regression-test gap, not a report of a currently incorrect translation.

### Acceptance criteria
- Identify brand tokens in source strings independently of their casing (for example, case-insensitive matching of the TDrive brand token).
- Assert that translated values retain the exact canonical spelling `TDrive` and `Telegram`.
- Include the legacy `Could not eject Tdrive` key as an explicit regression case.
- Run the existing desktop localization test suite; do not weaken current placeholder, connector or locale assertions.

### Scope limits
No runtime localization redesign, translation rewrite, or broad semantic QA duplication. Keep qualified-speaker review and contextual translation issues separate. Do not modify upstream as part of this research task.

## Confidence and limitations

- High confidence that the cited translated-value defects are corrected in the 24 current catalog files inspected.
- High confidence that the current test's case-sensitive source-key predicate misses `Could not eject Tdrive`.
- No local test command was run; source/test inspection only.
- Release v2.4.0 predates current master HEAD, so release inclusion of the current test state is not established.
