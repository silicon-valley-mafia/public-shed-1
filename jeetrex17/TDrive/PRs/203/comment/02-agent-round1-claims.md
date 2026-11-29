# 02 - Agent round 1 (2026-11-29 ~05:35 UTC) - CLAIMS, not yet re-verified

Six read-only agents, one angle each, head `28b62306`. gpt-luna (European linguistics) failed to run; retry pending.

## A. sonnet-1 - i18n core logic
- Source-as-key = one translation per English string regardless of context. de: `Skipped` -> "Blau" (blue), `Drive` -> "Fahrt" (car ride), `Dismiss` -> "Entlassen" (fire someone), `Transfers` -> "Ueberweisungen" (bank transfers, the Activity tab), `Clear` -> "Klar", `Download` -> "Nachladen", `Rate-limited` -> "preisbegrenzt".
- 52 de values start lowercase, some broken: `Could not remove {name}` -> "konnte nicht entfernt {name}".
- Persisted notices keep `copy.source` = English text. Editing an English string later = key drift, old Activity renders English. No test checks code literals vs catalogs.
- `interruptedNote()` in transfer-persistence.ts returns English literals not in any catalog.
- `fileCountLabel` uses `count.toLocaleString()` (OS locale) inside a translated template.
- Reverse maps: no collisions TODAY (50 workspace + 22 settings values unique, none in de.json) but nothing enforces it.
- Positive: notice store bounded (HISTORY_CAP 100, 300 chars), `__proto__` safe, interpolate single-pass, `$&` literal.

## B. sonnet-2 - regression hunt (no functional regression found)
- `formatBytes(x, 'en')` now adds a thousands separator: 1010 MB -> "1,010 MB" for English users (AppShell storage, ActivityDetails, TrashConfirmModal pass a truthy 'en').
- Notices built with `desktopText()` are stored as literal strings with `copy: {}` -> frozen in the language active at the time; mixed-language history after a switch (delete.ts "Moved to Trash", updates.ts "TDrive is up to date", ...).
- Trash sort button aria-label changed "Sort by date" -> "Sort by time left" (cosmetic).
- Checked clean: column-mode-store removal, search.ts, video.ts identity checks, tests not loosened (updates test got stricter).

## C. fable - coverage gaps
- The 23 "not in de.json" strings from pass 0 are ALL covered (6 were a quote-escaping artefact, 15 via workspace, 2 via settings). Pass-0 list withdrawn.
- Still English on desktop: sign-in/welcome (`ui/auth/AuthScreens.svelte`), file context menu (`modules/context-menu.ts` "Open", "Rename...", "Delete"), error recovery page (`ui/errors/ErrorFallback.svelte`), Settings > Updates pane (`ui/updates/UpdatesPanel.svelte`), Media switch (`ui/gallery/PhotosModeBar.svelte`), `FileList.svelte:491` title="Creating...", all backend error BODIES (`modules/errors.ts` / humanizeBackendError, 36 call sites), native Go dialogs.

## D. gpt-terra - Asian + RTL linguistics
- hi `Undo` -> "nasht kar dena" (destroy). zh-TW `Delete` -> "槓" (bar/lever), `Undo` -> "廢棄" (discard), `Saving` -> "而且" (moreover), `Channel` -> "溝渠" (ditch), `Back` -> "背面".
- ja/he `Leave "{name}"?` reads as "leave {name} behind / keep in place".
- ur `Unlock your vault, then resume this download.` -> "craft your director...".
- `Resume {name}` rendered as resume/CV in he, hi, ja, ko, th, vi, zh-CN, zh-TW.
- fa/ur: a run of SHIFTED entries (each translation belongs to a neighbouring key): `No folders here.`, `No folders here. Save here, or make a new one.` -> "No groups yet.", `No groups yet.` -> the sources text; ur `Resume` / `Retry now` -> another key's sentence.
- zh-TW: 0 Simplified-only chars found; vocabulary mixed (文件 49 vs 檔案 54).
- RTL: no bidi isolation of interpolated `{name}`.

## E. gpt-Astra - maintainability / process
- No CI check source<->catalog either direction; test inventory = de.json keys.
- #169 requester (not Jeet) offered zh review; no maintainer statement on MT or reviewers.
- 24 JSON catalogs = 1,475,323 bytes raw, all statically imported (`catalogs/desktop/index.ts`).
- Plurals: Intl.PluralRules helper `pluralText(id, count)` is the minimal fit.
- Suggest "Needs language review" label; Weblate libre / Crowdin OSS as later options.
