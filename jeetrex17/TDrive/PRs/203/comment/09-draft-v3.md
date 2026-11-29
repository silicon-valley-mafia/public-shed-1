# 09 - Draft v3 (2026-11-29 ~06:10 UTC) - NOT POSTED

Supersedes 07. Every quote re-verified in round 3 (file 08). Post ONLY the text between the rules.

---

Thanks for this, it's a big lift. The sidebar, Settings nav and Account/Encryption/Language pages read well ("Papierkorb", "回收站", correct language names). The dialog and notification catalogs are uneven: many strings look auto-translated without context, and since one English string maps to one translation everywhere, the short labels on the most-used surfaces take the worst of it. TDrive follows the system language by default, so a Hindi or Russian user gets these without choosing anything.

**1. Labels and buttons that say something else**
- **Undo** on the "Moved to Trash" toast (`delete.ts:142`): hi "नष्ट कर देना" (*destroy*), ru "Расстегивать" (*unbutton*), zh-TW "廢棄" (*discard*).
- **Clear** / **Clear selection**: de "Klar" / "Auswahl klar", ja "明らか" (*obvious*). **Move**: ja "動き" (*motion*). **Dismiss**: zh-CN "解雇", de "Entlassen" (*dismiss an employee*). **Saving**: de "Einsparung", es "Ahorro" (*savings*). **Resume {name}**: ru "резюме", zh-CN "简历", es "Currículum" (*CV*). **My Drive**: de "Mein Antrieb" (*my propulsion*), es "mi impulso". nl **Save**: "Tenzij" (*unless*).

**2. Meaning changes in the encryption screens**
- tr "Files stay unlocked until you lock, sign out or close the app." says files stay **locked** (`EncryptionPasswordModal.svelte:105`).
- fa "New passwords do not match." says *new public keys* do not match. ur "Unlock on this device" reads as *handiwork/tampering on this device*, not unlock.

**3. Shifted entries (fa, ur):** "No joined sources yet..." became "The trash isn't here." (fa) / "The drive is never a video." (ur); "No groups yet." and "No folders here. Save here, or make a new one." carry their neighbours' text; ur "Resume" / "Retry now" carry a whole unrelated sentence.

**4. Numbers run together:** 56 strings drop "of" between placeholders (ru, uk, ko, tr, bn, hi). The ru Failed-uploads pager shows **"120 200"** for 1–20 of 200.

**5. Brand:** "TDrive" is lowercased or recased in 22 of 24 locales; "Telegram" becomes the telegram-message word in de "Telegramm" (14 strings), fr "télégramme" (5), th "โทรเลข" (17). (zh "电报" is fine, it's the common name there.)

**6. Small English regression:** `formatBytes(x, 'en')` now groups digits, so the storage line and Trash/Activity show "1,010 MB" while the file list still shows "1010 MB".

**Suggestions**
- Two cheap checks next to `desktop-copy.test.ts`, which today pins Hindi values but only checks presence and placeholders for the other 23: (a) a word between two placeholders in the source must not vanish (56 hits, almost no noise); (b) `TDrive` stays verbatim.
- Ship the locales someone has read, or mark the rest "(beta)". The #169 reporter offered to check zh-CN/zh-TW. Happy to send corrected strings for the worst keys in a follow-up PR, after a native check.

**Smaller notes:** the right-click menu (`context-menu.ts`) and backend error bodies (`errors.ts`) are still English (I saw the comment that the embedded Settings panels are deliberately English for now). The main window isn't mirrored for RTL, only Settings and dialogs. Plurals follow English 1/other (`Intl.PluralRules` later). All 154 files are under `frontend/`, so squash only tidies history.

---
Open decisions for Deepesh: (1) AI-assistance disclosure line as on #195? (2) keep the follow-up-PR offer? (3) cut item 5 or 6 to shorten.
