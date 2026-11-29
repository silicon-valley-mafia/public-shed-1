# 08 - Verification round 3 (2026-11-29 ~06:05 UTC): audit of draft v2 itself

PR head still `28b62306`, 0 comments. Four independent checks: my pass 4 script on all 24 blobs, sonnet-2 (red-team of every sentence), gpt-terra (back-translation of every quoted string), fable (fresh-eyes code check, no prior context). Plus 1 web check.

## Exact-value audit (mine): 25/25 quoted strings match the blobs byte-for-byte.

## REFUTED / must change
1. **zh-CN/zh-TW "电报/電報" for Telegram is NOT an error.** Chinese Wikipedia lists 电报 as the mainland-China name for Telegram; Zhihu calls it the colloquial name. Removed from the brand item. (th "โทรเลข", de "Telegramm" 14, fr "télégramme" 5 stay.)
2. **Settings panes English = known and intentional.** `SettingsWindow.svelte`: `// The embedded panels still render English copy.` then `bodyLang = ... ? undefined : 'en'` for appearance, backup, mount, updates (4 panes, draft said 3). Do not present as a finding.
3. **de "Bewegen" is a correct verb** ("to move"), not "motion". Only ja "動き" (motion) stays.
4. **"Only test is presence + placeholders" (said in chat, not in draft) is wrong:** Hindi values are pinned in `desktop-copy.test.ts`, `legacy-notice-copy.test.ts`, `e2e/activity.spec.ts`, `e2e/settings.spec.ts`, `modals.test.ts`, `encryption-modals.dom.test.ts`. Other 23 locales: presence + placeholders only.

## OVERSTATED -> reworded
- "60 strings drop of": strict `} of {` count = **56** (ru 13, uk 11, ko 10, tr 9, bn 5, hi 4, zh-TW 2, es 1, pl 1). 60 = any connector.
- "TDrive becomes tdrive in most locales" -> **22 of 24 locales** alter it (fa, ur keep it); zh-CN/id/vi alter all 21 strings.
- Dismiss "fire from a job": exact for zh-CN 解雇; de/es carry that sense among others.
- Saving "money savings": de/es = savings/economising; reword.
- de My Drive "engine": -> "my propulsion".
- ur "handicraft": two agents split (handicraft vs tampering). Say "handiwork/tampering, not unlock".
- "818-string": hi 831, fa/ur 825.
- "Saving" is a status label, not a button: heading -> "Labels and buttons".

## CONFIRMED (no change)
delete.ts:142 Undo through translator -> ToastStack renders it; hi OS language picks hi automatically (default pref 'system'); tr inversion at EncryptionPasswordModal.svelte:105; fa "public keys"; fa/ur shifted entries (all reachable); ru pager "120 200" (PAGE_SIZE 20, start 1-based); main window has no dir (index.html `<html lang="en">`, AppShell only per-span dir=auto; ToastStack lang but no dir); plurals English 1/other; 154 files all under frontend/, so squash is cosmetic only.

## UPGRADED
- formatBytes: a small **regression** for English, not a scope note. Storage line (`AppShell.svelte:199`), TrashConfirmModal, ActivityDetails print "1,010 MB"; FileList and SelectionBar print "1010 MB" (base printed "1010 MB" everywhere).

## Tone (sonnet-2)
The translation commits are Jeet's own. Soften "raw machine output" -> "look auto-translated without context". Don't post the header/footer meta lines.
