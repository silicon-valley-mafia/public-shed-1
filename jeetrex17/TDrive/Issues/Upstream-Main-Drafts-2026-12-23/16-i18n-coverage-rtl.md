# [i18n] Complete desktop RTL layout and regression coverage

**Prepared by ChatGPT (OpenAI).**

## Original report and current question

Community source 16 asks to localize the desktop context menu and backend errors, mirror the main workspace for RTL locales, and test keyboard/focus and file-list behavior. It also asks that unreviewed translations be visibly marked beta.

Original source: [16-i18n-coverage-rtl.md](../Community-2026-11-24/16-i18n-coverage-rtl.md), blob `4cdf3c3233f3cfa8e905613791cde7858b83b2bb`.

## Current upstream state

- Repository: `jeetrex17/TDrive`, default branch `master`.
- Current HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC).
- Latest stable release: v2.4.0, published 2026-12-06 15:45:57 UTC.
- Upstream is READ-ONLY.

## Findings: original localization complaints are now implemented

### Context menu

- `frontend/src/modules/context-menu.ts`, blob `9fe889d3aec1c926205746f033658c4f8fdcf4d4`, imports both `desktopText` and `desktopMenuText` for menu actions.
- `frontend/src/ui/i18n/catalogs/desktop/surface-copy.ts`, blob `ca8ff1d1ab44429c3b2fc311cf512a11ffdb2846`, defines menu strings for every `Locale` using `satisfies Record<Locale, MenuCopy>`.
- `frontend/src/modules/context-menu.dom.test.ts`, blob `97454a40f1abf7e5e71260c5e0d01f64d3a3581b`, verifies Hindi context-menu labels such as Open, Rename and Move to.
- Therefore the historical “context menu remains English” report is not reproduced in current mainline.

### Backend/application errors

- `frontend/src/modules/errors.ts`, blob `d21f966e9b84a3aca070de797b97be488279c3c8`, maps stable operation codes to fixed user-facing English source strings, then uses `desktopText`/the error translation catalog for display.
- `frontend/src/modules/errors.test.ts`, blob `b20026b721634b00706a6a0f8f2d083146b9908f`, iterates every non-English `localeOptions` entry and every `errorSources` value, asserting a non-empty translation and exact placeholder parity.
- The original claim that backend errors are all English is therefore outdated for the fixed, app-authored error paths. Arbitrary backend details intentionally remain literal and redacted rather than being blindly translated.

### Beta labeling

- `frontend/src/ui/i18n/messages.ts`, blob `086bd81eee9e3b144aff4caad6185c6c09d33041`, appends `(beta)` to every locale except English and Hindi.
- The settings test asserts the Arabic label `العربية (beta)`.
- The suggested beta labeling is implemented. The community offer to review zh-CN/zh-TW is not evidence of completed human review; both remain visibly beta.

## RTL implementation: partially present, not fully covered

### Existing direction plumbing

- `frontend/src/ui/i18n/messages.ts` derives direction from each locale catalog's `direction` field.
- `frontend/src/ui/app/AppRoot.svelte`, blob `4abcd1fda7f05dfde8df49dc60f43cde74053333`, sets `document.documentElement.lang` and `document.documentElement.dir = localeDirection(language)` reactively from `desktopLocale`.
- `SettingsWindow.svelte` and `ModalShell.svelte` also set explicit locale direction.
- The desktop workspace inherits the root `dir`, so the earlier assertion that no RTL direction is applied to the main app is no longer accurate.
- Mobile is deliberately English-only: `desktop-copy.ts`, blob `9a5aa7b36956c1fd64183742940c9b9fd6476f6b`, returns locale `en` on mobile platforms. This source concerns desktop workspace behavior; do not conflate that explicit mobile policy with desktop RTL support.

### Concrete remaining physical-direction dependencies

Current `frontend/src/styles/files.css`, blob `a684e549a2dbaaf741d8bb4ab6a80d6d742be9cd`, still uses physical left/right properties in desktop workspace surfaces, including:

- Lines 26 and 30: search input left padding and search icon `left: 10px`.
- Line 40: breadcrumb `margin-left`.
- Lines 53, 126, 141–144: lock-badge/selection spacing, column padding and sort-button margins.
- Line 217: empty-state `text-align: left`.
- Lines 352 and 459: file/folder icon `margin-right`.
- Line 436: file metadata `text-align: right`.
- Lines 527–537: folder-navigation forward/back animations use fixed positive/negative `translateX` values without RTL inversion.

Current `frontend/src/ui/channels/ChannelView.svelte`, blob `4e6e2981f479d7588922f33182d56be1db08e2ca`, also contains physical-direction declarations: size columns `text-align: right`, selection spacing `margin-right`, row `text-align: left`, chip `margin-right`, a Telegram action `right: 12px`, and mobile row separators/padding using `left`/`right`. Some declarations are mobile-specific and mobile is English-only; desktop declarations still need logical-direction review.

### Test gap

- `frontend/src/ui/app/AppRoot.dom.test.ts`, blob `7e5815a78f5989c124d5db39020299dd5b54612e`, tests lifecycle and startup failure, but does not assert root `lang`/`dir` for an RTL locale.
- `locale-store.dom.test.ts`, blob `ba4c69dd04ef245fe42455f82571a0146a27c5cf`, tests preference persistence and system-language changes, not workspace layout.
- `nav-direction.test.ts`, blob `982325de3fb488151956462e99a960f7c31f5cea`, tests forward/back state transitions but not direction-aware animation.
- No `:dir(rtl)` rule or RTL-specific workspace visual test was found in the inspected current source/search results.

## Primary disposition

**DRAFT_ISSUE — narrow remaining RTL workspace layout and test gap.**

Do not re-open the context-menu or backend-error localization work as if it were still missing. Do not ask for wholesale retranslation. The concrete remaining work is logical CSS and an RTL regression suite for the desktop workspace.

## Proposed upstream issue body

### Title
Finish logical-direction handling and RTL regression coverage in the desktop workspace

### Description
The desktop root now sets `document.documentElement.dir` from the selected locale, and the Settings/dialog direction path is present. The context-menu and fixed application-error strings are also localized. However, desktop workspace styles still contain physical left/right offsets and alignments, and the main AppRoot DOM test does not exercise an RTL locale.

Examples include the search icon and input padding, breadcrumb offset, file/folder icon spacing, file metadata alignment, sort-button offsets and folder-navigation `translateX` animations in `frontend/src/styles/files.css`. ChannelView has additional physical offsets/alignment. These declarations can remain on the wrong visual side when the root direction is RTL.

### Acceptance criteria
- Replace directional spacing/alignment in desktop workspace CSS with logical properties (`margin-inline-*`, `padding-inline-*`, `inset-inline-*`, `text-align: start/end`) where the intent is inline-relative.
- Mirror forward/back folder-navigation animation direction under RTL.
- Add AppRoot DOM coverage that selects Arabic, Persian, Hebrew or Urdu and asserts the root `lang` and `dir` values.
- Add browser/visual coverage for search icon/input padding, breadcrumbs, sidebar/main-content placement, file-list columns, row actions, context-menu anchoring and keyboard focus order in both LTR and RTL.
- Preserve current LTR layout and the intentional English-only mobile policy unless a separate mobile-localization task changes it.

### Scope limits
Do not redo context-menu translation or fixed error-copy translation already implemented. Do not claim the root direction is absent. Do not modify upstream during this research task.

## Confidence and limitations

- High confidence that context-menu labels and fixed error copy are localized in current mainline.
- High confidence that beta labels are applied to non-English/non-Hindi locales.
- High confidence that the root document direction is set from the selected desktop locale.
- High confidence that physical left/right CSS and missing AppRoot RTL tests leave residual desktop layout risk.
- Static source/test inspection only; no app runtime or screenshot test was executed.
