# TDrive community issue backlog — November 24, 2026

This folder contains issue drafts derived from the complete community discussion supplied for November 24, 2026, plus the user's review of localization PR #203. These are **planning drafts**, not upstream GitHub issues. Each issue file contains its own scope, acceptance criteria and references.

## Issue drafts

1. [Direct URL/file/video import](01-url-import.md)
2. [Android in-app updater](02-android-updater.md)
3. [Genuinely portable desktop mode](03-portable-mode.md)
4. [Optional Advanced Settings preferences](04-advanced-settings.md)
5. [Daily/monthly transfer budgets and queue pausing](05-transfer-budgets.md)
6. [Configurable maximum parallel-upload count](06-upload-concurrency.md)
7. [Telegram account-wide rate-limit handling](07-rate-limits.md)
8. [Windows multi-instance isolation investigation](08-multiple-instances.md)
9. [Windows shared-drive streaming QA matrix](09-windows-streaming-qa.md)
10. [WinUI 3 contribution evaluation](10-winui3-evaluation.md)
11. [Experimental UI iconography review](11-iconography.md)
12. [Contextually incorrect translations](12-i18n-contextual-translations.md)
13. [Shifted Persian/Urdu catalog entries](13-i18n-shifted-fa-ur.md)
14. [Translation placeholders, pagination and plurals](14-i18n-placeholders-plurals.md)
15. [TDrive/Telegram brand-name preservation](15-i18n-brand-names.md)
16. [Localization coverage and RTL layout](16-i18n-coverage-rtl.md)
17. [English byte-formatting consistency](17-english-byte-formatting.md)
18. [Bounded-memory encryption and fewer SSD writes](18-bounded-memory-encryption.md)

## Existing upstream tracking — do not duplicate

| Subject | Existing reference | Disposition |
|---|---|---|
| Encryption password recovery | [#140](https://github.com/jeetrex17/TDrive/issues/140) | Already open. Keep all forgotten-password and recovery-method discussion there. |
| Automatic retry setting | [#155](https://github.com/jeetrex17/TDrive/issues/155) | Closed as completed. The Advanced Settings draft is broader; do not recreate the retry feature. |
| Duplicate-file handling | [#191](https://github.com/jeetrex17/TDrive/issues/191) | Already open. The user explicitly asked to fix this ASAP; preserve that priority when triaging #191, not as a new duplicate ticket. |
| Cache/temp path and RAM-backed storage | [#206](https://github.com/jeetrex17/TDrive/issues/206) | Already open. Keep cache-location configuration and RAM-backed storage there. |
| Cache-location implementation | [Fork PR #2](https://github.com/silicon-valley-mafia/TDrive/pull/2) | Open in the user's TDrive fork at the time checked. It covers desktop cache location; it is not a full portable mode or in-process RAM-only cache. |
| Desktop localization | [PR #203](https://github.com/jeetrex17/TDrive/pull/203) | Merged November 29, 2026. The user's review comment documents post-merge defects split across drafts 12–17. |
| Privacy-focused usage analytics | [PR #209](https://github.com/jeetrex17/TDrive/pull/209) | Merged December 5, 2026. No duplicate analytics ticket is proposed. |
| Google Drive-style virtual drive | [#193](https://github.com/jeetrex17/TDrive/issues/193) | Existing broader virtual-drive/streaming proposal. Draft 09 is only Windows compatibility verification, not a replacement. |
| File/folder path-entry shortcut | [PR #201](https://github.com/jeetrex17/TDrive/pull/201) | Later merged November 27, 2026. Do not turn the unclear “small shortcut” praise into another issue without confirming it referred to this exact feature. |

## Decisions and special instructions

### Product scope and maintainer decisions

- **Multi-account uploads were declined.** The maintainer did not want to overuse Telegram or make promises that could risk important user files. Draft 08 investigates process isolation only; it must not implement account rotation or a rate-limit workaround.
- **Parallel uploads already exist.** Draft 06 asks for a user-configurable concurrency cap, not implementation of parallel uploading.
- **Settings:** the user requested an optional Advanced area because not everyone has unlimited data and technical controls need not burden ordinary users. The current source now contains a Settings window and account-menu entry, so draft 04 is about preferences such as autostart, not building a duplicate Settings shell.
- **Data budgets:** the explicit use case is a large photo-backup queue pausing when a daily limit is reached and resuming the next day. The setting should not be dismissed on the assumption that Telegram storage is unlimited.
- **Portable mode:** means all TDrive-owned local state should travel with the executable folder, not just the cache. TeraBox integration was asked about but never confirmed as part of the request.
- **URL import:** the initial roadmap was explicitly rough and needed a full revision. Draft 01 separates direct file/media downloads from the later YouTube/extractor phase. The exact input surface (“paste/post a link”) is still a design question.
- **Android updating:** current Android documentation describes manually downloading a newer APK from GitHub and installing it over the existing app with the official signing identity. The user's request is for a first-class in-app updater; the desktop updater does not satisfy it. F-Droid was raised as an additional option but is not a prerequisite.
- **100 GB encryption concern:** use bounded streaming or bounded staging; never load an entire 100 GB file into RAM. Measure application-managed disk writes; OS paging means absolute zero SSD writes cannot be guaranteed.
- **Telegram limits:** the maintainer said limits are account-wide. The 10,000-item selection warning is not proof of a Telegram-safe threshold; the transcript's approximately 1.8 GB / 10,000-small-file batch is a separate workload example. Telegram Premium's rate-limit behaviour was asked about but not answered. Do not invent a “9,999 is safe” rule.
- **Windows instances:** three instances with three distinct accounts were asked about, but not confirmed as supported. The repository's architecture guide describes the GUI and CLI daemon as alternative engine owners guarded by a process lock; inspect actual lock/path scoping before claiming concurrent GUI instances work.
- **WinUI 3 and GPUI are separate until proven otherwise.** A community member offered a native WinUI 3 version; no source URL was supplied. The maintainer said they would review it. The GPUI version was explicitly untested and should not be treated as production-ready.
- **Generated PR warning:** the user cautioned that one experimental PR had been produced by repeatedly telling an agent to build, verify and fix. Automated build loops do not replace code review, threat review, UX review or Windows testing.
- **Encryption recovery:** the user had forgotten their password and suggested sending the current password to Saved Messages. That is not an approved design. Never automatically send plaintext passwords to Telegram Saved Messages; keep recovery design under #140 and require clear consent and a secure recovery model.
- **Channel copy:** the maintainer announced copying content from any channel to the main drive. The maintainer said it forwards content into the user's TDrive channel and no “forwarded from” stamp is shown. The transcript does not establish album grouping, caption preservation, metadata or every supported message type. No duplicate feature ticket is proposed.
- **Windows shared-drive streaming:** the maintainer said a fix was attempted but not fully tested across formats/codecs and asked for testers. Draft 09 is a QA matrix, not a claim of a confirmed codec bug.
- **Cloudflare analytics:** PR #209 was already merged. Its description says configured desktop, CLI and Android builds send daily usage reports after a first-run disclosure to a private dashboard. Preserve the disclosure and verify actual fields before calling the analytics “fully anonymous”; no duplicate issue is proposed.
- **Workflow approvals:** the user asked whether PR workflows require approval; the answer was yes. The user then requested a workflow run for PR #201 and the maintainer said OK. The transcript does not prove that run completed successfully. This is an operational follow-up, not a product ticket.
- **Contributor offer:** the user offered codebase help and mentioned unusually high coding-agent capacity for the following two days. The maintainer encouraged participation, but no specific assignment was agreed.
- **Unresolved Android version:** the exchange “17?” was an unconfirmed guess about a pictured device/build, not a verified Android compatibility requirement.
- **Unidentified shortcut:** the user's praise of a “small shortcut” lacks enough context in the text transcript to identify the action. Do not create a speculative issue.

### Implementation-wide safety and quality requirements

- Do not promise unsupported functionality or risk users' important files.
- Preserve Telegram account/channel scoping across asynchronous operations, caches and persistence.
- For transfer changes, preserve manifest commit semantics, stable send identifiers, retry/resume, cancellation and uncertain Telegram outcomes.
- Keep concurrency, rate-limit backoff and transfer budgets coordinated; rate-limit backoff may lower effective concurrency without overwriting the user's chosen cap.
- Distinguish disposable cache from journals, staged sources, encryption keys, Telegram sessions and recovery-critical state.
- For memory-focused encryption, preserve the current authenticated TDE1 format and use bounded buffers; memory zeroing is best-effort and the OS may page.
- Do not move credentials or recovery secrets into plaintext chat messages, logs or Saved Messages.
- For localization, preserve contextual meaning, placeholders, locale-aware plural rules, brand names and RTL usability. Human review or explicit beta labelling is required for unreviewed locales.
- Require explicit approval for gated GitHub workflows, then verify the actual run result.
- Treat every draft as a proposal until reviewed against current upstream code and existing issues.

## Source references

- [Original URL-import proposal](https://github.com/silicon-valley-mafia/public-shed/tree/main/jeetrex17/TDrive/Issues/Proposals/URL-Import)
- [Upstream PR #203 localization review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724)
- [Issue #140 recovery research in this repository](../140/exploration.md)
- [TDrive architecture guide](https://github.com/jeetrex17/TDrive/blob/master/AGENTS.md)
- [TDrive encryption architecture](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/encryption.md)
- [TDrive transfer architecture](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/transfers-and-mounts.md)
- [TDrive media streaming architecture](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/media-streaming.md)
- [TDrive desktop updater architecture](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/desktop-updates.md)

**Status:** this folder is a traceability/planning collection in `silicon-valley-mafia/public-shed-1`. None of these drafts is represented as an issue already filed in upstream `jeetrex17/TDrive`. Check upstream again before filing to avoid duplicates.
