# TDrive community Telegram export audit — December 29, 2026

## Scope

This audit covers the complete Telegram export supplied for this task: 725 numbered lines, dated September 12 through December 29, 2026. It records every distinct TDrive development item, feature request, bug report, test result, maintainer response, and material project-process point.

Repeated messages are consolidated into one item, but their repeated dates/line references are retained so the repetition is visible. A short or ambiguous message is not promoted into a confirmed bug without supporting evidence.

**Important:** This folder is an archive of issue-ready drafts and triage records. It does not mean that a new issue has been opened in the upstream `jeetrex17/TDrive` repository. The connected GitHub account has read-only access to that repository; it has write access to this archive repository.

## New issue-ready drafts and triage records

| File | Topic | Disposition |
|---|---|---|
| [01-upload-queue-additions.md](01-upload-queue-additions.md) | Add more uploads while an existing upload batch is running | New issue draft; distinct from cross-drive queue advancement in #190 |
| [02-per-batch-local-file-retention.md](02-per-batch-local-file-retention.md) | Per-batch keep/delete source files choice and confirmation | Refinement to closed #158; verify current behaviour before filing |
| [03-shared-drive-collaborative-file-management.md](03-shared-drive-collaborative-file-management.md) | Allow members to organize files uploaded by other members | New issue draft; permission model needs maintainer decision |
| [04-multi-owner-account-resilience.md](04-multi-owner-account-resilience.md) | Multiple owner accounts for storage resilience | Clarification needed; must not be a rate-limit/enforcement bypass |
| [05-player-remember-playback-speed.md](05-player-remember-playback-speed.md) | Remember playback speed | New issue draft |
| [06-player-hold-for-2x.md](06-player-hold-for-2x.md) | Hold a control to temporarily play at 2× | New issue draft |
| [07-cache-other-sources-offline.md](07-cache-other-sources-offline.md) | Cache Other Sources media for offline viewing | New issue draft; distinct from a remote shortcut |
| [08-android-bulk-upload-cache-growth.md](08-android-bulk-upload-cache-growth.md) | Android cache reportedly grew to 20–40 GB during bulk uploads | Concrete reproduction evidence for existing #206; assess there before a duplicate |
| [09-bulk-import-rpc-failure-triage.md](09-bulk-import-rpc-failure-triage.md) | 46/46 imported uploads failed with truncated upload-part RPC error | Needs complete logs before a new upstream issue |
| [10-windows-exe-silent-start-triage.md](10-windows-exe-silent-start-triage.md) | Windows v1.8.1 executable appeared to do nothing | Needs reproduction/diagnostics before a new upstream issue |

## Already tracked upstream

| Upstream item | Conversation point | Current disposition checked on Dec 29, 2026 |
|---|---|---|
| [#189 — Encrypted uploads to shared drives](https://github.com/jeetrex17/TDrive/issues/189) | Maintainer said shared-drive encryption design was worked out and only implementation remained; community suggested opening an issue (Dec 27, lines 661–669) | Open; exact feature already tracked |
| [#190 — Upload queues should not require manual drive switching](https://github.com/jeetrex17/TDrive/issues/190) | Relevant queue architecture context | Open; distinct from adding files to a running batch |
| [#191 — Duplicate file handling during upload](https://github.com/jeetrex17/TDrive/issues/191) | Same path/name/size duplicate concern (Nov 22, line 276; Nov 25, lines 312–314) | Open; duplicate behaviour already tracked |
| [#192 — Column auto-fit, sorting, and keyboard shortcuts](https://github.com/jeetrex17/TDrive/issues/192) | Column fit request (Nov 22, lines 261–265) and Backspace navigation follow-up (line 298) | Open; [PR #194](https://github.com/jeetrex17/TDrive/pull/194) merged the Backspace/navigation and Delete-to-Trash work; column auto-fit is not shown as completed by that PR |
| [#202 — Remove the 10,000-item selection limit](https://github.com/jeetrex17/TDrive/issues/202) | 10,000-item warning and 1.8 GB batch discussion (Nov 20–26, lines 197–199 and 323–346) | Open; maintainer's explanation was rate-limit/account-ban risk, not total byte size |
| [#206 — Configurable cache and temporary storage](https://github.com/jeetrex17/TDrive/issues/206) | Android cache growth report (Dec 27, lines 615–657) | Open; attach the Android 20–40 GB report before filing a duplicate cache-limit issue |
| [#212 — Windows .mov preview black screen](https://github.com/jeetrex17/TDrive/issues/212) | Windows tester played a supplied .mov; it had no audio and showed no black screen (Dec 27, lines 683–699) | Open; one successful sample on the maintainer's Windows 11 Pro 25H2 environment does not disprove the original Windows 10 report |
| [#213 — Shortcuts to restricted media in MyDrive](https://github.com/jeetrex17/TDrive/issues/213) | Detailed restricted/private-channel shortcut proposal and maintainer rewrite (Dec 8, lines 425–478) | Open; already raised |
| [#221 — Android file/folder list fails to load after days of use](https://github.com/jeetrex17/TDrive/issues/221) | Infinite loading reappeared after fresh install; reinstall/wipe required (Dec 10, lines 538–548; follow-up promised logs Dec 26, lines 600–608) | Open; strong match to the reported symptom |

Other related upstream records:
- [#158 — Automatic deletion of local files/folders after upload](https://github.com/jeetrex17/TDrive/issues/158) is closed. The per-batch choice and warning request needs a current-release check before filing a refinement.
- [#71](https://github.com/jeetrex17/TDrive/issues/71), [#73](https://github.com/jeetrex17/TDrive/issues/73), and [#74](https://github.com/jeetrex17/TDrive/issues/74) are closed historical transfer/retry/concurrency reports. The October 9 report of 46/46 import failures is too incomplete to equate with them.
- [#155 — automatic retries for failed uploads](https://github.com/jeetrex17/TDrive/issues/155) is closed; it is related reliability context, not the same as adding files to an active queue.

## Implemented or otherwise resolved in the conversation

- **Protected-channel streaming:** On October 9 the maintainer said protected-channel streaming was fixed and working (lines 121–125). Treat this as maintainer-confirmed at that time; no separate regression report appears in this export.
- **Virtual copy / copy into MyDrive:** Requested and promoted as an important feature around November 20–21 (lines 193–215 and 223–229). [PR #179](https://github.com/jeetrex17/TDrive/pull/179), “Copy Telegram and Shared Drive files to My Drive,” is closed and merged. This is distinct from #213's remote shortcut to restricted media.
- **Backspace navigation:** [PR #194](https://github.com/jeetrex17/TDrive/pull/194) is closed and merged. It implements Backspace-to-parent-folder navigation on non-Apple desktops and Delete-to-Trash handling. This does not establish that column auto-fit was implemented.
- **Desktop localization:** PR #203 was presented as a 25-locale desktop localization contribution (Nov 29, lines 368–372). [PR #203](https://github.com/jeetrex17/TDrive/pull/203) is closed and merged.

## Existing archive drafts to reuse — do not duplicate

The following work was already present under the Issues archive when this audit was prepared:

- [Android in-app updater](../Community-2026-11-24/02-android-updater.md) and [Upstream draft](../Upstream-Main-Drafts-2026-12-23/02-android-updater.md) — discussion on Nov 27 and Dec 1, lines 352–378 and 384–417.
- [True portable mode](../Community-2026-11-24/03-portable-mode.md) and [Upstream draft](../Upstream-Main-Drafts-2026-12-23/03-portable-mode.md) — repeated Oct 8, Oct 13, Oct 14, and Nov 25 messages, lines 63–65, 141–143, 171–173, and 306–308.
- [Advanced Settings page](../Community-2026-11-24/04-advanced-settings.md) — autostart, settings discoverability, and optional advanced controls (Oct 8/13 and Dec 1, lines 69–79, 147–157, and 387–417).
- [Daily/monthly transfer budgets](../Community-2026-11-24/05-transfer-budgets.md) — pause a large queued backup at the daily data allowance and continue after reset (lines 73–79 and 405–417).
- [Configurable upload concurrency](../Community-2026-11-24/06-upload-concurrency.md) — max parallel upload control (Dec 1, lines 395–417).
- [Bulk small-file rate-limit handling](../Community-2026-11-24/07-rate-limits.md) — verify Telegram account-wide rate-limit behaviour; do not assume “9,999 is safe” (Nov 20/26, lines 197–199 and 323–346).
- [Windows shared-drive streaming QA](../Community-2026-11-24/09-windows-streaming-qa.md) — earlier request for Windows video compatibility testing.
- [URL import proposal](../Community-2026-11-24/01-url-import.md) — relevant only as broader context for the Internet Archive/VPS discussion; the December 11 chat itself was exploratory banter, not a concrete feature specification.

## Chronological conversation ledger

### September 12, 2026
- **Windows release launch report:** after downloading v1.8.1 and extracting the ZIP, a Windows user said double-clicking `tdrive.exe` did nothing (lines 19–55). Captured in [10-windows-exe-silent-start-triage.md](10-windows-exe-silent-start-triage.md); unconfirmed because no logs, OS build, or process evidence were supplied.

### October 8–14, 2026
- **Portable mode:** user repeatedly requested a genuinely portable folder that stores TDrive data alongside the executable and can move between directories/PCs (lines 63–65, 141–143, 171–173). Repeated requests on October 13, October 14, and November 25 are not separate issues.
- **Autostart, data limits, and queue pausing:** user challenged the practical value of daily/monthly limits; the maintainer explained that users may have metered data, and the user suggested pausing a large queue and resuming the next day (lines 69–79, repeated at 147–157). Reuse the existing transfer-budget proposal.
- **Shared-drive mount:** a user reported that a mounted shared drive appeared read-only; the maintainer confirmed shared drives were read-only when mounted at that time (lines 111–113). This was a behaviour clarification, not a demonstrated defect or explicit request to change mount semantics.
- **Bulk import RPC failure:** 46 of 46 uploads failed with a truncated upload-part RPC error (lines 115–117). See triage record 09.
- **Protected-channel streaming:** maintainer said it had been fixed and was working (lines 121–125).

### November 19–22, 2026
- **Virtual copy:** maintainer said they used TDrive for PDFs and photos and referred to work on virtual copy; community endorsed the capability and linked PR #179 (lines 193–215). PR #179 is now merged.
- **10,000-item selection warning:** a selection-size warning was discussed, with concern that repeated Telegram rate-limit hits could lead to an account being flagged (lines 197–199). The later explanation was that rate limits, not total size, were the concern (lines 323–346); issue #202 remains open.
- **Add uploads during active uploads:** Blu requested adding new uploads while current uploads were in progress; maintainer agreed (lines 231–237). New draft 01.
- **Per-batch local-file retention:** Blu requested a per-batch keep/delete choice and warning before deleting local source files (lines 239–243). Existing closed #158 is related; see draft 02.
- **Player requests:** multiple owners for account resilience, remembered playback speed, hold-for-2×, and offline caching of Other Sources media were proposed (lines 249–252). See drafts 04–07.
- **Column auto-fit:** requested both selected-column and all-column auto-fit so long names are visible (lines 261–265). Already covered by #192.
- **Duplicate upload:** the same-size/same-path wording in line 276 is ambiguous, but the later clear report says uploading a file that already exists in the destination creates a duplicate (lines 312–314). Already covered by #191.
- **Backspace navigation:** raised during PR #194 review (line 298); PR #194 is now merged.

### November 25–December 1, 2026
- **Android updater:** community asked for an in-app Android updater using official releases / Android's package installer, with F-Droid also discussed (lines 352–378 and 384–385). Reuse the existing Android updater drafts; do not create another.
- **Localization:** PR #203 added 25 desktop locales; the contributor posted a review and maintainer said they would check (lines 368–372). PR #203 is now merged.
- **Settings discoverability:** a conventional Settings page and optional Advanced section were requested, including autostart, daily/monthly data budgets, cache location, and max parallel uploads. The maintainer challenged the breadth/maintenance cost; the user accepted that controls could be optional (lines 387–417). Reuse the existing Advanced Settings and focused setting drafts.
- **TeraBox:** one unanswered question asked whether TeraBox would be integrated (line 310). No context or follow-up is present, so it is not ready for an issue.

### December 8–11, 2026
- **Restricted-media shortcut:** a detailed feature request described creating a mutable MyDrive shortcut to media in a private/restricted channel without downloading/re-uploading it (lines 425–478). Already tracked by #213. The maintainer's rewritten summary was accepted, though one user felt it sounded AI-generated (lines 482–504); this is feedback about wording, not a separate product issue.
- **ChatGPT complaint:** the December 9 message criticizes ChatGPT's ability to follow instructions (line 510). This is not TDrive product feedback and is not converted into a TDrive issue.
- **AO3 in WebView:** the December 10 exchange demonstrates that TDrive's web-view wrapper can open a website. No defect or specific feature request was raised (lines 516–534).
- **Android infinite loading:** Blu reported that after a fresh install the first uploads worked, but hours/days later the app returned to infinite loading until reinstall or data wipe (lines 538–548). This strongly matches existing #221. Logs were promised again on December 26 (lines 600–608); no logs are included in this export.
- **Internet Archive discussion:** December 11 messages discuss the scale, bandwidth, VPS limits, and time required to archive Internet Archive content into Telegram (lines 554–596). This is exploratory discussion, not a sufficiently specified feature request.

### December 26–29, 2026
- **Android cache growth:** reported 20–30 GB and possibly 40 GB cache use during bulk uploads; the maintainer expected a 1–2 GB maximum but was unsure whether the cap was enforced (lines 615–659). See draft 08 and existing #206.
- **Shared-drive encryption:** maintainer said a design had been identified and implementation remained; community member suggested documenting it as an issue (lines 661–669). Already tracked by #189.
- **Shared-drive collaboration:** maintainer could not move/organize files uploaded by other members and considered whether all members should be allowed to do so, leaning toward all members (lines 671–681). New draft 03.
- **Windows .mov test:** issue #212 was circulated for Windows testing. A supplied 4.7 MB .mov sample had no audio and did not show a black screen in the test; the maintainer stated their test environment was Windows 11 Pro 25H2 (lines 683–699). This is one sample only; #212 remains open.
- **Stuck failed uploads:** on December 28 the report described failed uploads stuck in the active window, with no way to resume, discard, or keep parts; selecting the same file again restarted from scratch (lines 705–712). On December 29 the extra error was “remote part 5 does not match job” (lines 718–720). Open draft [PR #227](https://github.com/jeetrex17/TDrive/pull/227) directly addresses resume/discard of interrupted uploads over 2 GB and reuse of verified parts. Treat PR #227 as the current fix path; test it against this exact error rather than filing a duplicate issue.

## Community-process and incomplete-context notes

- On November 22 the maintainer explicitly asked contributors to open focused GitHub issues with proper explanations and use the feature-request template so requests would not be lost (line 271).
- The exchange about opening GitHub issues on the website / Android client (lines 482–500) is process advice, not a TDrive feature request.
- On November 21 a participant asked whether an unspecified issue could be fixed in the next release, and the maintainer replied “Yes” (lines 241–243). The referenced issue/context is absent from this export; do not invent its subject.
- Media attachments at lines 127, 225–227, 258, 338, 352, 516, and 538 are referenced in the export, but their visual contents are not embedded in this text file. Do not infer details beyond accompanying text.

## Recommended filing order

1. Attach the Android 20–40 GB cache report to #206 and verify whether the intended cache ceiling is enforced on Android.
2. Test PR #227 against “remote part 5 does not match job” and the stuck active-window state.
3. File the shared-drive collaboration permission proposal (03).
4. File the “add uploads during active uploads” request (01).
5. Clarify and then file the multi-owner resilience request (04).
6. File the player speed and offline-cache requests (05–07).
7. Obtain complete logs for the 46/46 import error and Windows silent-start report before filing upstream.
8. Check the current release for #158 behaviour before filing the per-batch retention refinement (02).

## Audit rule

A point is marked as already tracked only when a matching upstream issue or PR was found. A maintainer's verbal acknowledgement is recorded as acknowledgement, not proof of implementation. Open PRs are not marked complete. One successful test sample is not generalized to all platforms or media formats.