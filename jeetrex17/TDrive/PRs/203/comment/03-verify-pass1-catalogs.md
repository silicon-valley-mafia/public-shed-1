# 03 - Verification pass 1 (mine, 2026-11-29 ~05:50 UTC): catalog claims

Method: re-fetched all 24 `catalogs/desktop/*.json` as BLOBS at `28b62306` via GraphQL (pass 0 used PR patches for 13 of them). All 24 are byte-identical in content to pass 0 (same key sets, same values). Every quote below is VERIFIED from blob text. Usage column = the file that calls `$desktopCopy(...)` with that exact key (from the PR patch).

## Confirmed: misaligned (shifted) entries in fa + ur - VERIFIED
| key (used in) | fa | ur |
|---|---|---|
| `No joined sources yet...` (ChannelPickerModal) | "The trash isn't here." | "The drive is never a video." |
| `No groups yet.` (SourceOrganizationModal) | text of the "No joined sources" sentence | same |
| `No folders here. Save here, or make a new one.` (SourceCopyModal) | "No groups yet." | "No groups yet." |
| `No folders here.` (MoveModal) | text of the "Save here, or make a new one" key | same |
| `Resume` / `Retry now` (ResumableUpload/DownloadRow) | ok | "Resume/Retry or delete the saved upload. The file list shows the first attempt." |
| `Unlock your vault, then resume this download.` | ok-ish | "Craft your director, then continue this download." |

## Confirmed: short labels, wrong sense (one key = every place it is used) - VERIFIED strings, meaning = JUDGEMENT
| key | used in | wrong in |
|---|---|---|
| `Undo` | delete.ts (undo after Move to Trash), channel-sources.ts | hi "nasht kar dena" (destroy), ru "Rasstegivat" (unbutton), zh-TW "廢棄" (discard), bn "khola" (open), id "Membuka" (open), tr "Cozmek" (untie), ar "فك" (untie) |
| `Saving` | ResumableDownloadRow | 20 of 24 = money savings (de Einsparung, es Ahorro, ru Ekonomiya, ja 節約...); zh-TW "而且" (moreover) |
| `Resume` | Activity + resumable rows | CV/summary in ar, he, ru, uk, tr, th, zh-TW, + bn/id/ko/hi "summary"; `Resume {name}` = CV in he, hi, ja, ko, th, vi, zh-CN, zh-TW, ru |
| `Clear` | Activity + bell "Clear" button | adjective "obvious/clear" in ~17 (de Klar, es Claro, ru Yasno, ja 明らか, ko 맑은, uk "transparent") |
| `Dismiss` | ToastStack | "fire from a job" in de, es, ru, nl, pt, he, zh-CN 解雇, bn, ko "evict" |
| `Drive` | ActivityDetails | "to drive a car" in es, fr, it, pt, he, vi, zh-CN 驾驶, ar; zh-TW "逼" (force) |
| `Transfers` | Activity tab + bell | bank transfers in de, nl, pl, uk, vi, zh-TW 轉帳 |
| `Skipped` | FailedUploadsModal | de "Blau" (blue), tr "atli" (horseman), th "jumped" |
| `Delete` | SelectionBar | zh-TW "槓" (bar), uk "cross out", nl "Doorhalen" (strike through) |
| `Back` | MoveModal | zh-CN/zh-TW "背面" (reverse side), es "Espalda", uk "spyna", vi "Lung" (body: back) |
| `Channel` | ChannelPickerModal | zh-TW "溝渠" (ditch), uk "ruslo" (riverbed), bn "nala" (drain) |
| `Download` | 5 places | de "Nachladen" (reload), tr "dolastirmak" (circulate), nl left English |
| `Leave drive?` | LeaveDriveModal | es "dejar conducir?" (let drive), nl "rijden verlaten?", pl "Zostawic jazde?" (ride), ru "Ostavit" (leave behind) |
| `Move to Trash` | SelectionBar | reflexive "move yourself" in pl, it, pt-BR, pt-PT; fr "demenager" (move house) |

## Confirmed: meaning inversion
- tr `Files stay unlocked until you lock, sign out or close the app.` -> "Dosyalar ... kilitli kalir" = files stay LOCKED. (Usage site: encryption modal; patch not shown by API, check in pass 2.)
- ja/he/ru `Leave "{name}"? You can rejoin later...` -> "leave behind / keep {name}?" (ja 「{name}」を残しますか).

## Confirmed: "of" lost (F1) - ru `{start}{end} {total}` also drops the en dash; uk/tr/ko keep the dash but drop "of".

## Withdrawn
- Pass-0 list of 23 "keys not in de.json": artefact of my regex (fable). All resolve via workspace/settings catalogs.

## Takeaway for the comment
The headline is not "machine translation is imperfect"; it is that **one English key = one translation everywhere**, so the 1-word buttons (Undo, Clear, Dismiss, Resume, Saving, Delete, Back) are the worst-hit, and they sit on the most-used surfaces (toasts, Activity, selection bar).
