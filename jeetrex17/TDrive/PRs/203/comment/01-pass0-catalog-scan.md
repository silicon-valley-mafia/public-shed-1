# 01 - Pass 0: scripted catalog scan (2026-11-29 ~05:10 UTC)

Source: `frontend/src/ui/i18n/catalogs/desktop/*.json` at `28b62306`. 24 locales x 818 keys (fa 825, hi 831, ur 825 carry extra keys).
Only existing test (`desktop-copy.test.ts`): every key present + placeholder SET equal. Wording is not tested.

## F1 "of" dropped between placeholders (~50 strings; ru, uk, tr, ko, hi, bn, + pl/es singles)
- ru `{start}–{end} of {total}` -> `{start}{end} {total}` (FailedUploadsModal pager: "1–50 of 200" renders "150 200")
- ru `{first}–{last} of {count}` -> `{first}{last} {count}` (ActivityView)
- ru/uk/tr/bn `Page {page} of {total}` -> "Страница {page} {total}"
- ru/uk/tr `Playlist ({position} of {count})` -> "Плейлист ({position} {count})"
- ko `{done} of {total}` -> `{done} {total}`; hi `{count} of {files} failed` -> `{count} {files} विफल`

## F2 fa + ur: unrelated sentence
Source "No joined sources yet. Your direct messages, bot chats, groups, and channels appear here when Telegram can access them. Paste a t.me link to add a public channel."
- fa `سطل زباله اینجا نیست.` ("The trash isn't here.")
- ur `ڈرائیو کبھی ویڈیو نہیں ہے.` ("The drive is never a video.")

## F3 Brand names
- "Telegram" -> telegraph word: zh-CN `电报` 15, th `โทรเลข` 17, zh-TW `電報` 6, nl 5, fr `télégramme` 4, id 4, pt-BR/pt-PT/ru/tr 2, es/it/ko/ar 1.
- "TDrive" -> `tdrive`/`tDrive`: 21 of 24 locales (e.g. de 16, id 21, vi 21, zh-CN 18).

## F4 Wrong sense / casing
- `{count} saving` -> pl "Oszczędność", es "Ahorro" (saving money)
- `and {count} more` -> ru "и {count} подробнее" ("in more detail"); fr "Et {count}Plus"
- `{count} need attention` -> pl "Potrzebujesz uwagi" ("you need attention")
- es `Skipped {count} you didn't upload.` -> "Skipped {count} No subiste."
- Capital after `{count}` mid-sentence: fr 53, es 51, it 48, pt 46, pl 42, id 40, ru 36, vi 36, nl 35, tr 32, uk 20.

## F5 Plurals
English 1/other split only (`1 file` / `{count} files`). ru/uk/pl need few/many: "5 файлы" should be "5 файлов".

## F6 RTL scope
`dir` set on SettingsWindow + ModalShell only. No `documentElement.dir`. Main window / Activity panel stay LTR in ar/he/fa/ur.

## F7 Branch history
Branch carries reverted CI + import-cap commits (`e08a9d1c`, `5ecf496e`, ...). Final diff is frontend-only -> squash merge.

Status: all scripted, not yet independently re-verified. See 02/03 for passes 1-2.
