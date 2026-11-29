# 07 - Draft v2 of the PR comment (2026-11-29 ~06:30 UTC) - NOT POSTED

Built from 01-06. Every quote VERIFIED against blobs at `28b62306`. Changes vs v1 (chat draft): pager example fixed (20/page), added Undo/encryption harms, TS-vs-JSON split, lint numbers, dropped the 23-missing-keys idea, softened "machine-translated" to "reads like" (provenance NOT FOUND).

---

Thanks for this. The Settings and sidebar catalogs (the TS ones) read well: correct autonyms, platform terms like "Papierkorb" / "回收站", brand left alone. The 818-string desktop JSON is a different story. It reads like raw machine output, and because one English string maps to one translation everywhere, the worst errors sit on the most-used buttons. TDrive follows the system language by default, so users get these without opting in.

**1. Buttons that say the wrong thing**
- **Undo** on the "Moved to Trash" toast (`delete.ts:142`): hi "नष्ट कर देना" (*destroy*), ru "Расстегивать" (*unbutton*), zh-TW "廢棄" (*discard*).
- **Clear** / **Clear selection**: de "Klar" / "Auswahl klar", ja "明らか" (*obvious*). **Move**: de "Bewegen", ja "動き" (*motion*). **Dismiss**: de "Entlassen", es "Despedir", zh-CN "解雇" (*fire from a job*). **Saving**: de "Einsparung", es "Ahorro" (*money savings*). **Resume {name}**: ru "резюме", zh-CN "简历", es "Currículum" (*CV*). **My Drive**: de "Mein Antrieb", es "mi impulso". nl **Save**: "Tenzij" (*unless*).

**2. Meaning changes in the encryption flow**
- tr "Files stay unlocked until you lock, sign out or close the app." says files stay **locked** (`EncryptionPasswordModal.svelte:105`).
- fa "New passwords do not match." says *new public keys* do not match. ur "Unlock on this device" says *do handicraft on this device*.

**3. Shifted entries (fa, ur):** "No joined sources yet..." became "The trash isn't here." (fa) / "The drive is never a video." (ur); "No groups yet." and "No folders here..." carry their neighbours' text; ur "Resume" / "Retry now" carry a whole unrelated sentence.

**4. Numbers run together:** 60 strings drop "of" between placeholders (ru, uk, ko, tr, bn, hi). ru Failed-uploads pager shows **"120 200"** for 1–20 of 200.

**5. Brand:** "Telegram" becomes the telegraph word (zh-CN "电报" in 15 strings, th "โทรเลข" 17, fr "télégramme", de "Telegramm"); "TDrive" becomes "tdrive" in most locales.

**Suggestions**
- Two cheap tests next to `desktop-copy.test.ts`: (a) a word between two placeholders in the source must not vanish (60 hits today, almost no noise); (b) `TDrive` stays verbatim and `Telegram` is never a telegraph word.
- Ship the locales someone has read, or mark the rest "(beta)". The #169 reporter offered to check zh-CN/zh-TW. I can send corrected strings for the worst keys in ru/de/es/fr/pl/tr as a follow-up PR if useful.

**Scope notes (not blockers):** right-click menu (`context-menu.ts`), Settings > Updates/Appearance/Mount panes and backend error bodies (`errors.ts`) are still English; the main window isn't mirrored for RTL (only Settings and dialogs); `formatBytes(x, 'en')` now prints "1,010 MB"; plurals follow English 1/other (Intl.PluralRules later). The branch still carries the reverted CI/import-cap commits, so squash merge keeps master clean.

---
Word count ~430. Open decisions for Deepesh: (1) keep the AI-assistance disclosure line used on #195? (2) offer the follow-up PR or not? (3) cut item 5 if too long.
