# [Bug] Consistent English byte formatting across desktop surfaces

**Prepared by ChatGPT (OpenAI).**

## Original report

Community source 17 reproduces a mismatch after PR #203: storage summary and Trash/Activity showed values such as `1,010 MB`, while the file list showed `1010 MB`. The suspected path was `formatBytes(x, 'en')` applying grouping only on some surfaces.

Source: [17-english-byte-formatting.md](../Community-2026-11-24/17-english-byte-formatting.md), blob `77ade3a6fe8f0f53f55cefb07c70770139518f38`. Original review: [PR #203 comment #7251657724](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Current upstream state

- Repository: `jeetrex17/TDrive`, default branch `master`.
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC).
- Latest stable release: v2.4.0, published 2026-12-06 15:45:57 UTC.
- Upstream remains READ-ONLY.

## Current implementation

### Shared formatter

`frontend/src/utils.ts`, blob `d24b6d01d7c1881c21a25a874b9aad158c1636aa`, lines 49–55:

- `formatBytes(bytes, locale?)` chooses binary units (1024), rounds magnitude to one decimal, and uses the same helper for every surface.
- With a locale, it calls `magnitude.toLocaleString(locale, { maximumFractionDigits: 1, useGrouping: false })`. The explicit `useGrouping: false` prevents `1,010 MB` for English.
- Without a locale, it interpolates the numeric magnitude directly. For English, both paths yield the same decimal representation.
- Locale-specific decimal separators remain available while grouping is intentionally disabled.

### Direct regression test

`frontend/src/utils.test.ts`, blob `23e35ccb2c068f8c4bbbbf2bc3786312563d7edb`, lines 4–15, contains:

- `formatBytes(1010 * 1024 * 1024) === "1010 MB"`
- `formatBytes(1010 * 1024 * 1024, "en") === "1010 MB"`

This directly covers the reported English localized-vs-default mismatch. Unit selection and precision tests for B/KB/MB and 1.5 KB are also present.

### Shared-surface use

The same helper is used by:
- File list row metadata: `frontend/src/ui/file-list/row-meta.ts` blob `8e9753432c36086c269c2d8bd90ba123cf147fb1`.
- Trash rows and summary: `frontend/src/ui/trash/trash-view.ts` blob `030d40af73eff174381b3b9c5230dad33af92928`.
- Transfer/activity size pairs: `frontend/src/ui/notifications/transfer-view.ts` blob `5688e59d8d471eb42d7500fe911c5aba0db18b0e`.
- Activity details: `frontend/src/ui/notifications/ActivityDetails.svelte` blob `47d01839447d40d45a8c19be486228653b584b23`.
- Storage summary: `frontend/src/ui/AppShell.svelte` blob `d294c5aa490f04e8522c735e9efeecefeb20bdab`.
- Selection summary: `frontend/src/ui/selection/SelectionBar.svelte` blob `460da3322904a6a134e1fd3c2ab11fb9955bb07d`.

Some surfaces pass the active locale and others omit it; for English, the helper's tested outputs match. This is the relevant original regression.

## Disposition

**ALREADY_IMPLEMENTED.** The current helper explicitly disables grouping for localized output, and the unit test asserts the exact English value both with and without the `"en"` locale. The shared formatter is used across the named surfaces. No current reproduction of the historical `1,010 MB` vs `1010 MB` mismatch was found.

## Residual test note (non-blocking)

The existing unit test does not assert a non-English decimal convention (for example, a locale that renders a decimal comma) or an integration-level equality across rendered surfaces. The original English regression is nevertheless directly tested and the code's locale branch is explicit. Treat additional non-English/integration assertions as optional coverage, not a new defect or a reason to duplicate the already-fixed issue.

No upstream issue/PR/comment or source code was created or modified. No local test command was run; this disposition is based on current source and test inspection.
