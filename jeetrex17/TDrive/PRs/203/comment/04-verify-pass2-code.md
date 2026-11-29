# 04 - Verification pass 2 (mine, 2026-11-29 ~06:00 UTC): code-level claims

All read from blobs at `28b62306`.

## VERIFIED
1. **Undo on the Trash toast.** `modules/modals/delete.ts:142` `label: desktopText('Undo')` = the one-tap Undo after Move to Trash (file header comment: "Delete does not destroy anything ... a successful move offers a one-tap Undo"). So hi "nasht kar dena" (= destroy) sits on the button that RESTORES. Highest-harm single string found.
2. **tr encryption inversion is live.** `ui/modals/EncryptionPasswordModal.svelte:105` `{$desktopCopy('Files stay unlocked until you lock, sign out or close the app.')}` -> tr says files stay LOCKED.
3. **Right-click menu is English.** `modules/context-menu.ts:86-145` literal labels ('Open', 'Download', 'Rename...', 'Move to...', 'Delete', 'New folder'); `ui/menus/ContextMenu.svelte` renders `{item.label}` raw, `aria-label="Actions"` literal. Neither file is in the PR.
4. **Settings > Updates pane is English.** `ui/updates/UpdatesPanel.svelte` (not in PR): "Software Update", "Ready to install", "Skip this version", "Undo skip", "Automatic updates", "Cancel".
5. **Backend error bodies are English.** `modules/errors.ts` (530 lines, not in PR, no i18n import): "Telegram is not reachable right now. Try again.", "The request took too long. Try again.", fallback `message || 'Something went wrong. Try again.'`. These become toast bodies, so a translated title sits over an English body.
6. **Main window is not RTL.** `ui/AppShell.svelte`: `<main class="main-content">` has no `dir`; only `dir="auto"` on individual spans/inputs. RTL is applied only in SettingsWindow + ModalShell.
7. **formatBytes('en') adds a separator.** `utils.ts:55` `magnitude.toLocaleString(locale, {maximumFractionDigits: 1})`; `AppShell.svelte:199` passes `$locale` (can be 'en'). node: `(1010).toLocaleString('en')` = "1,010" -> storage reads "1,010 MB" for English users; base printed "1010 MB". Cosmetic.
8. **Frozen history language (mechanism).** `modules/notif-bell.ts:76-90` `pushHistoryEvent` stores `copy` only when title/body are NOT strings. Callers that pass `desktopText(...)` (already a string) are frozen in the language active at that moment.

## PARTIALLY VERIFIED / NOT CHECKED
- Sign-in screens (`ui/auth/AuthScreens.svelte`), ErrorFallback, PhotosModeBar: fable's claim; folder `ui/auth`, `ui/errors`, `ui/gallery` exist at head; text not re-read by me.
- Native Go dialogs ("Select files to upload", "Save File As..."): fable, base SHA; not re-read.

## Coverage verdict
The PR translates every surface it touched well (all 23 "missing" keys resolve). The description "Settings, the file workspace, in-app dialogs, and notifications" overstates: right-click menu, Updates pane and error bodies are still English, and the main window is not mirrored for RTL. Worth saying, but it is a scope note, not a blocker.
