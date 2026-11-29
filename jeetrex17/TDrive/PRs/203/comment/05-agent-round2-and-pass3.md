# 05 - Agent round 2 + my pass 3 (2026-11-29 ~06:20 UTC)

Round 2 angles: red-team of my claims (sonnet-2), TS catalogs (fable), encryption/destructive sweep (terra), visibility fix-list + provenance (Astra), lint design (sonnet-1), corrections (luna -> file 06).

## Red-team result (sonnet-2): 6 CONFIRMED, 1 PARTLY
- PARTLY: ru pager. `FailedUploadsModal` `PAGE_SIZE = 20`, not 50. Page 1 of 200 failures renders **"120 200"**, page 2 **"2140 200"**. Pager only shows with >20 failures. **My example corrected.**
- NEW: `SettingsWindow.svelte` forces `lang="en" dir="ltr"` on the body for every section except Account, Encryption, Language -> Appearance, Photo backup, Mount, Updates panes stay English. (CLAIM, consistent with PR scope.)
- NEW: `index.html` `<html lang="en">`, no dir anywhere at document level.
- Frozen-history: narrower than first stated; `notify()` keeps only error/warning toasts in history by default, and delete.ts error paths use `noticeMessage` (re-renders). Real exposure = error/warning notices built from `desktopText` + every `humanizeBackendError` body.
- Toast labels are fixed at creation; a toast open during a language switch keeps the old label (minor).

## TS catalogs are a different quality tier (fable) - VERIFIED samples by me
- Settings (23 keys) + workspace (54 keys) TS catalogs: correct autonyms, platform terms (de Papierkorb, zh-CN 回收站), locale quotes, brand untouched. Hand-quality.
- The desktop JSON disagrees with them on core nouns. VERIFIED: de `My Drive` -> "Mein Antrieb" (my propulsion), es "mi impulso", zh-CN "我的驱动器"; de `Join shared drive` -> "Teilen Sie das gemeinsam genutzte Laufwerk" (share the shared drive); es `1 archive` -> "1 archivo" (1 file); ru `Close` -> "Близко" (nearby); ru `Play` -> "Игра" (a game).
- de sidebar says "Papierkorb", dialogs say "Muell"; de TS uses "du", JSON uses "Sie" in 146 strings. Source bug: workspace `ejectDrive: 'Eject Tdrive'` (lowercase d in English).

## Encryption/destructive sweep (terra, 104 keys x 24) - VERIFIED by me
| locale | key | translation | meaning |
|---|---|---|---|
| tr | Files stay unlocked until you lock... | ...kilitli kalir | files stay LOCKED |
| fa | New passwords do not match. | کلیدهای عمومی جدید مطابقت ندارند | new PUBLIC KEYS do not match |
| fa | Pick how much to clear from this device. | ...عکس‌هایی... | how many PHOTOS to delete |
| ur | Unlock on this device | ...دستکاری کریں | do handicraft on this device |
| nl | Save | Tenzij | unless |
| ko | Save | 구원하다 | save (a soul) |
| ar | Folder | ملف | file |
| bn / th | Folder | ছোটো বই / เครื่องพับกระดาษ | small book / paper-folding machine |
| es / nl / uk | File | Presentar / Indienen / пиляти | submit / submit / to saw |
| ru / ko / fr | Leave | Отпуск / 휴가 / Congé | vacation |
| ja | Leave | 残す | leave behind |

## Visibility (Astra)
- 1,058 static call sites; top-30 keys = 141 sites (13.33%). So "fix the top 30" is NOT a fix; the problem is catalog-wide.
- Worst short keys by #bad locales: `Clear` 19, `Clear selection` 18 (de "Auswahl klar", ja "明確な選択" VERIFIED), `Move` 17 (de "Bewegen", es "Movimiento", ja "動き" VERIFIED), `Resume` 12, `Transfers` 9, `Save` 9, `Preview` 8.
- Provenance: NOT FOUND. Jeet's 8 commits have subject-only messages. Do not say "machine-translated" as fact; say "reads like".

## My lint run (sonnet-1's 3 classes, run by me on the 24 blobs)
- (a) connector lost between placeholders: **60** (ru 13, uk 11, ko 11, tr 10, bn 6, hi 4, zh-TW 2, es/ja/pl 1). Low noise, good CI gate.
- (b) brand not verbatim: 388, BUT inflated: native-script "Telegram" (he טלגרם, ko 텔레그램, th, hi, bn) is legitimate. Usable rule = `TDrive` verbatim + `Telegram` never as telegraph word (电报/電報/โทรเลข/télégramme/Telegramm/telegrama/телеграмма/전보).
- (c) unrelated duplicate translation: 91, NOISY (Retry/Try again etc). Not a CI gate; only useful for a one-off human pass. Real hits inside: ur `Review` -> "re-download", ur `Resuming upload`/`Review` share one string.
- Not caught by any class: de `{start}– {end} von {total}` (stray space after dash).
