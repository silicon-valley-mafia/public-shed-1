# Community discussion backlog — November 24, 2026

This folder contains issue drafts extracted from the November 24, 2026 TDrive community discussion and the linked review of PR #203. These are **drafts for tracking and review**, not upstream TDrive issues. Each document includes the problem, scope, and acceptance criteria.

## Drafts

1. [01 — Direct URL import](01-url-import.md)
2. [02 — Android in-app updater](02-android-updater.md)
3. [03 — Portable desktop mode](03-portable-mode.md)
4. [04 — Advanced Settings](04-advanced-settings.md)
5. [05 — Transfer data budgets](05-transfer-budgets.md)
6. [06 — Configurable upload concurrency](06-upload-concurrency.md)
7. [07 — Telegram rate-limit handling](07-rate-limits.md)
8. [08 — Windows multi-instance isolation](08-multiple-instances.md)
9. [09 — Windows shared-drive streaming QA](09-windows-streaming-qa.md)
10. [10 — WinUI 3 evaluation](10-winui3-evaluation.md)
11. [11 — Experimental UI iconography](11-iconography.md)
12. [12 — Contextual translation correctness](12-i18n-contextual-translations.md)
13. [13 — Persian and Urdu catalog alignment](13-i18n-shifted-fa-ur.md)
14. [14 — Translation placeholders and plurals](14-i18n-placeholders-plurals.md)
15. [15 — Brand-name preservation](15-i18n-brand-names.md)
16. [16 — Localization coverage and RTL](16-i18n-coverage-rtl.md)
17. [17 — Consistent English byte formatting](17-english-byte-formatting.md)

## Existing tracking — do not duplicate

| Topic | Existing reference | Treatment |
|---|---|---|
| Encryption password recovery | [jeetrex17/TDrive#140](https://github.com/jeetrex17/TDrive/issues/140) | Already open; password recovery discussion belongs there. |
| Automatic retry setting | [jeetrex17/TDrive#155](https://github.com/jeetrex17/TDrive/issues/155) | Closed as completed; new Advanced Settings draft is broader. |
| Duplicate handling | [jeetrex17/TDrive#191](https://github.com/jeetrex17/TDrive/issues/191) | Already open; do not duplicate. |
| Configurable cache/temp paths and RAM-backed storage | [jeetrex17/TDrive#206](https://github.com/jeetrex17/TDrive/issues/206) | Already open; do not duplicate. |
| Cache location implementation | [silicon-valley-mafia/TDrive#2](https://github.com/silicon-valley-mafia/TDrive/pull/2) | Open PR in the TDrive fork; cache setting overlap excluded. |
| Localization implementation | [jeetrex17/TDrive#203](https://github.com/jeetrex17/TDrive/pull/203) | Merged Nov 29, 2026; specific review defects split into drafts 12–17. |
| Usage analytics | [jeetrex17/TDrive#209](https://github.com/jeetrex17/TDrive/pull/209) | Merged Dec 5, 2026; no duplicate issue raised. |
| Virtual drive and streaming | [jeetrex17/TDrive#193](https://github.com/jeetrex17/TDrive/issues/193) | Existing broader proposal; draft 09 is limited to Windows codec/format verification. |

## Decisions and scope notes

- Multi-account parallel uploads were explicitly declined by the maintainer. Draft 08 investigates safe process/cache/session isolation only; it does not propose account rotation or rate-limit evasion.
- Parallel uploads already exist. Draft 06 requests a configurable concurrency cap, not parallel upload implementation.
- Cache location and RAM-backed storage are already represented by #206 and PR #2. No duplicate cache issue is created here.
- The user asked about encrypting very large files in RAM to reduce SSD writes. This is not treated as a request to buffer an entire 100 GB file in memory. Any implementation must use bounded memory and streaming.
- Telegram Premium's effect on rate limits was asked but not answered. Draft 07 requires verification and makes no unsupported claims about Premium or safe file-count thresholds.
- The URL import roadmap was described as rough and needing a full revision. Draft 01 separates ordinary direct-file URL import from a later extractor-backed YouTube phase.
- The desktop updater architecture already documents a desktop update flow. Draft 02 is specifically about the Android in-app updater request.
- The channel-copy feature was reported implemented; it forwards content into the user's TDrive channel without a visible forwarded-from stamp. No new ticket was warranted.
- A shortcut was praised, but the transcript does not identify its exact action or target. It is recorded in the review notes rather than turned into an ambiguous ticket.
- The shared-drive Windows streaming fix was not fully tested across media formats/codecs. Draft 09 is a QA matrix, not a claim that a particular codec is broken.
- The WinUI 3 contributor did not provide a source URL in the discussion. Draft 10 is an evaluation task and does not assume the implementation is ready to merge.
- The icon feedback refers to an experimental UI; the GPUI version was explicitly untested. Draft 11 does not conflate GPUI and WinUI 3.
- PR #203 review defects include contextual mistranslations, shifted Persian/Urdu entries, missing placeholder words, incorrect plural forms, brand-name corruption, untranslated surfaces/RTL issues, and inconsistent English byte formatting.
- Non-product chat about operating systems, AI model preferences, Devin ambassador status, age/DM discussions, and the unknown Android version did not contain actionable TDrive defects.

**Source:** user-provided community transcript beginning November 24, 2026; [PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

 
## Second-pass review (December 8, 2026)

A second line-by-line review of the original chat added one new issue draft and more precise requirements to the existing drafts. See [SECOND-PASS-AUDIT.md](SECOND-PASS-AUDIT.md) for the full coverage ledger and decision record.

18. [Bounded-memory encryption and reduced SSD staging writes](18-bounded-memory-encryption.md)

### Additional clarifications captured in the second pass

- The direct URL-import request began with the exact `video.twimg.com` MP4 example, covered ordinary files as well as media, and reserved full YouTube-video URLs for a later revision. The intended place to paste/post URLs remains an open UX question.
- “Portable” meant all TDrive-owned local files beside the executable and a folder that can be moved to another directory or PC—not merely moving the disposable cache. TeraBox integration was raised as a question but never confirmed.
- The Settings request was for an optional Advanced area. The user named autostart, daily/monthly data budgets, cache location and upload concurrency; the maintainer's simplicity concern must be retained. Current repository source now contains a Settings window, so do not duplicate that shell.
- The 10,000-item selection warning, the approximately 1.8 GB / 10,000-small-file example, account-wide Telegram rate limits and unanswered Telegram Premium question are separate facts. No fixed count is guaranteed safe.
- Memory-friendly encryption is now a separate draft because the user specifically raised the SSD-write cost of encrypting and uploading a 100 GB file. The draft requires a bounded streaming design, not loading the whole file into RAM.
- The user proposed sending the current/old encryption password to Telegram Saved Messages. That is recorded in the audit as a proposal that needs security review, not as an approved implementation requirement; never send plaintext passwords to Saved Messages automatically.
- The copy-from-any-channel feature was announced as implemented. The maintainer said content is forwarded to the TDrive channel and that no “forwarded from” stamp is shown. The transcript does not fully specify album/caption/metadata behaviour or whether every content type is supported.
- Windows shared-drive streaming needed volunteer testing across media formats/codecs; it was not confirmed as fully working.
- The Cloudflare integration was already present as privacy-focused usage analytics in PR #209. The PR description says reports are sent after a first-run disclosure and cover configured desktop, CLI and Android builds; no duplicate issue is needed.
- The desktop update question was raised because the user could not find an update-check option. Current source now has a **Check for updates** account-menu entry and scheduled silent checks. Auto-download and installation/restart are distinct; restart remains a user action. Android updates are still documented as manual APK downloads, which is why the Android updater draft remains separate.
- The user asked for the workflow for PR #201 to be run and the maintainer replied “Ok”. The conversation also established that workflow approval was required. The chat itself does not prove that run completed; this is an operational follow-up, not a TDrive product issue.
- The user offered to help with codebase work and said they had unusually high coding-agent capacity for the following two days. The maintainer encouraged them to contribute, but no specific task was assigned in this transcript.
