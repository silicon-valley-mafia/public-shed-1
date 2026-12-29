# TDrive community issue lifecycle and disposition

**Audit date:** December 29, 2026  
**Scope:** All 27 numbered topic files in this directory (IDs 01–10 and 18–34). This file is the lifecycle index; individual files remain the detailed proposals, evidence and triage notes.

## Status rules

- **Implemented:** a merged upstream change covers the specific requested behaviour.
- **Partially implemented:** some behaviour exists, but a material part remains absent or unverified.
- **Resurfaced / regression:** earlier hardening exists, but a later report shows a similar or narrower failure still occurs.
- **Tracked upstream:** an issue or PR already covers the same or substantially overlapping work; update that tracker instead of filing a duplicate.
- **Declined:** the maintainer explicitly rejected the feature; a variant needs reconsideration, not duplicate filing.
- **Unfiled / needs clarification:** no matching upstream tracker or merged implementation was established.
- **Blocked / insufficient evidence:** the source implementation, reproduction or requirement is too incomplete to make a reliable status claim.

A closed issue is not automatically a shipped feature. An open PR is not a completed implementation. A merged PR counts only for the behaviour actually described in its scope.

## 1. Implemented or superseded

| Archive item | Lifecycle | Evidence and action |
|---|---|---|
| [01 — Add uploads while another upload is running](01-upload-queue-additions.md) | **Implemented** | [PR #163](https://github.com/jeetrex17/TDrive/pull/163) merged Nov 3. It lets users prepare another upload batch while the current batch runs, separating selection from execution and preserving the confirmed destination. Mark done; do not file again. Keep distinct from [#190](https://github.com/jeetrex17/TDrive/issues/190), which is about automatically advancing queues across different drives without manually opening each drive. |

## 2. Partially implemented or in progress

| Archive item | Lifecycle | Evidence and remaining work |
|---|---|---|
| [05 — Remember playback speed](05-player-remember-playback-speed.md) | **Partially implemented** | [PR #66](https://github.com/jeetrex17/TDrive/pull/66) added custom playback-speed controls. [PR #174](https://github.com/jeetrex17/TDrive/pull/174) remembers playback **position**, not playback **rate**. Current video code has speed controls and playback-rate hints, but this audit did not establish a persisted user speed preference. Keep only the missing “remember selected rate” requirement; confirm persistence scope before filing. |
| [18 — Multiple Windows instances / profile isolation](18-windows-multiple-instances-isolation.md) | **Related work in progress; concurrent instances unresolved** | [PR #205](https://github.com/jeetrex17/TDrive/pull/205) is open and adds account-scoped slots and account switching. It runs one Telegram engine per process and switches by draining/rebuilding it; it does not establish that multiple independent TDrive processes can run concurrently. Test Windows process locks, sessions, cache, staging and shutdown isolation. |
| [19 — URL import](19-url-import.md) | **Partially addressed by open PR** | [PR #220](https://github.com/jeetrex17/TDrive/pull/220) is open and adds direct HTTP(S) file links and public Google Drive file links to the normal upload flow. [PR #217](https://github.com/jeetrex17/TDrive/pull/217) is closed unmerged; do not count its broader branch implementation as shipped. PR #220 excludes HTML pages, X/Twitter and YouTube extraction, and Google Drive folders. Do not duplicate the direct-link portion while #220 is under review; retain broader extractor-backed import as later scope. |
| [22 — Settings page / Advanced controls](22-optional-advanced-settings.md) | **Partially implemented — shell delivered** | [PR #181](https://github.com/jeetrex17/TDrive/pull/181) merged Nov 22 and moved preferences into one Settings window. Current sections include Account, Appearance, Language, Backup, Encryption, Mount and Updates. Do not request another Settings shell. Missing preferences identified here are autostart, daily/monthly data budgets and a user-facing concurrency control. Cache location belongs to [#206](https://github.com/jeetrex17/TDrive/issues/206). |
| [24 — Configurable upload concurrency](24-configurable-upload-concurrency.md) | **Backend capability exists; user preference not established** | Current backend source exposes a MaxConcurrentUploads configuration, defaults to 3 and clamps to 8. The Settings window does not expose it as a user preference. [PR #163](https://github.com/jeetrex17/TDrive/pull/163) also provides bounded active upload scheduling. Keep the request for a persisted GUI setting and documented runtime-change behaviour. Do not confuse it with Telegram upload-part connection scheduling in [PR #228](https://github.com/jeetrex17/TDrive/pull/228). |
| [25 — Bulk small-file / account-wide rate-limit reliability](25-account-wide-rate-limit-reliability.md) | **Partially addressed; related work continues** | [PR #77](https://github.com/jeetrex17/TDrive/pull/77) added bounded import windows, a 10,000-object admission guard and FloodWait coordination. [PR #149](https://github.com/jeetrex17/TDrive/pull/149) added waiting through upload cooldowns. [PR #228](https://github.com/jeetrex17/TDrive/pull/228) is open and changes upload-part scheduling/responsiveness. Keep as reliability/test work, not a “safe batch size” claim. [#202](https://github.com/jeetrex17/TDrive/issues/202) remains open and the 10,000-object guard is still present in the implementation evidence reviewed. |
| [26 — Windows shared-drive streaming compatibility](26-windows-shared-drive-streaming-qa.md) | **Earlier hardening delivered; later Windows failure resurfaced** | [PR #79](https://github.com/jeetrex17/TDrive/pull/79) merged Sep 5 and hardened cross-platform media playback. Later, [#212](https://github.com/jeetrex17/TDrive/issues/212) reported .mov audio with a black video image on Windows 10 / v2.4.0; #212 remains open. Treat this as a platform/codec regression or compatibility gap. Continue the test matrix and attach reproducible samples, player path and OS version to #212. |
| [29–34 — Localization quality follow-ups](29-i18n-contextual-translation-corrections.md) · [30](30-i18n-persian-urdu-catalog-alignment.md) · [31](31-i18n-placeholders-and-plurals.md) · [32](32-i18n-brand-name-preservation.md) · [33](33-i18n-completeness-and-rtl.md) · [34](34-english-byte-formatting-consistency.md) | **Base localization implemented; quality follow-ups unverified** | [PR #203](https://github.com/jeetrex17/TDrive/pull/203) merged Nov 29 and added 25 desktop locales. The detailed defects are in [its review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724). PR #217 later contains some translation/RTL polish but was closed **without merging**, so those branch changes are not shipped. Keep these six items as one coherent localization-quality follow-up with six subtasks and regression tests; verify each defect against current mainline before filing. |

## 3. Existing upstream tracker — update it, do not duplicate

| Archive item | Existing tracker | Disposition |
|---|---|---|
| [08 — Android cache growth during bulk uploads](08-android-bulk-upload-cache-growth.md) | [#206 — configurable cache and temporary storage](https://github.com/jeetrex17/TDrive/issues/206) | **Tracked, open.** The 20–40 GB Android cache report is new reproduction evidence for #206. Attach it there and investigate the intended cache ceiling. Do not open a second cache-limit issue. PR #217's cache work was not merged. |
| [07 — Offline cache for Other Sources](07-cache-other-sources-offline.md) | [#193 — virtual drive, mirroring and offline access](https://github.com/jeetrex17/TDrive/issues/193) | **Potential overlap; scope unconfirmed.** #193 is open and covers a broad virtual-drive/offline concept; this archive request is specifically about Other Sources media. Confirm that Other Sources are included before marking it a duplicate or opening separate work. |
| [02 — Per-batch keep/delete local files](02-per-batch-local-file-retention.md) | [#158 — automatic deletion after upload](https://github.com/jeetrex17/TDrive/issues/158) | **Related request explicitly declined.** The maintainer closed #158 citing the risk of losing the only local copy if Telegram/account access is lost. Per-batch selection is a variant, not an implemented feature. Reconsider only with safe defaults, explicit confirmation and maintainer agreement. |
| [25 — 10,000-item/rate-limit handling](25-account-wide-rate-limit-reliability.md) | [#202 — remove the 10,000-item selection limit](https://github.com/jeetrex17/TDrive/issues/202) | **Tracked, open.** The 10,000-object admission guard remains in implementation. Discuss an alternative architecture/limit in #202; do not promise that an arbitrary higher cap is safe. |
| [26 — Windows .mov preview failure](26-windows-shared-drive-streaming-qa.md) | [#212 — .mov audio plays but video is black](https://github.com/jeetrex17/TDrive/issues/212) | **Tracked, open.** One 4.7 MB sample tested on Windows 11 Pro 25H2 did not reproduce the black screen and had no audio. That does not disprove the Windows 10 / v2.4.0 report. Add meaningful test results to #212. |
| Restricted-media shortcut from the December export | [#213 — shortcuts to restricted media in MyDrive](https://github.com/jeetrex17/TDrive/issues/213) | **Tracked, open; no separate numbered archive file.** Do not confuse it with [PR #179](https://github.com/jeetrex17/TDrive/pull/179), which copies files into MyDrive rather than creating a remote shortcut. |
| Shared-drive collaboration / file management | No exact matching issue found | **Not covered by #189 or #179.** #189 is encrypted uploads to shared drives; #179 is copy-to-MyDrive. This request is about moving/organizing files uploaded by other members. Specify permissions and ownership semantics before filing. |

## 4. New, not yet filed, or awaiting a clear specification

| Archive item | Current disposition | Filing guidance |
|---|---|---|
| [03 — Shared-drive collaborative file management](03-shared-drive-collaborative-file-management.md) | No exact tracker found. | Define who may move, rename or delete files uploaded by other members, and how ownership/audit history behaves. Keep distinct from encryption and copy features. |
| [04 — Multi-owner account resilience](04-multi-owner-account-resilience.md) | No exact requirement established; [PR #205](https://github.com/jeetrex17/TDrive/pull/205) is related account-switching work and remains open. | Clarify whether this means switching personal accounts, redundant/recovery ownership, or something else. Do not frame it as account rotation or rate-limit evasion. |
| [06 — Hold for temporary 2× playback](06-player-hold-for-2x.md) | No matching merged feature or active tracker established. | New player UX request. Specify control placement, touch/keyboard accessibility and whether it temporarily overrides the persistent speed preference. |
| [20 — Android in-app updater](20-android-in-app-updater.md) | Not addressed by the desktop updater. | [PR #78](https://github.com/jeetrex17/TDrive/pull/78) is a merged updater for macOS/Windows/Linux, not Android APK update support. Do not mark the Android request done. |
| [21 — Portable desktop mode](21-portable-desktop-mode.md) | No merged true portable mode established. | PR #217 includes cache/temp-path and second-profile safety work but closed unmerged. Portable mode still needs an inventory of config, session, secrets, cache, staging and OS-bound state. |
| [23 — Daily/monthly transfer budgets](23-daily-monthly-transfer-budgets.md) | No implementation or matching upstream issue established in the reviewed Settings/code. | New focused feature request. Specify upload/download accounting, reset timezone, in-flight transfers, persistence and override behaviour. |
| [27 — WinUI 3 implementation evaluation](27-winui3-implementation-evaluation.md) | **Blocked:** source repository/branch/commit not identified. | Obtain the exact contribution before evaluating licence, code, feature parity, architecture, security and packaging. Keep experimental GPUI separate. |
| [28 — Experimental UI iconography review](28-experimental-ui-iconography-review.md) | **Blocked:** exact screenshot/build/branch not identified. | Identify the UI implementation and visual evidence before filing. Do not assume the feedback targets WinUI 3 or GPUI. |

## 5. Historical reports — possibly superseded, but not proven fixed at root-cause level

| Archive item | Related implementation history | Disposition |
|---|---|---|
| [09 — 46/46 bulk-import RPC failure](09-bulk-import-rpc-failure-triage.md) | The Oct 9 error resembles the older large-upload/retry family: [#73](https://github.com/jeetrex17/TDrive/issues/73), [#74](https://github.com/jeetrex17/TDrive/issues/74), plus merged [PR #77](https://github.com/jeetrex17/TDrive/pull/77), [PR #149](https://github.com/jeetrex17/TDrive/pull/149) and [PR #172](https://github.com/jeetrex17/TDrive/pull/172). | **Possibly superseded; root cause unverified.** The export has only a truncated RPC error and no complete logs/version/platform. Do not reopen or duplicate based only on this old report. Re-triage with full logs if it recurs. The Dec 28–29 “remote part 5 does not match job” report is separate and is being addressed by open [PR #227](https://github.com/jeetrex17/TDrive/pull/227). |
| [10 — Windows v1.8.1 executable silently did nothing](10-windows-exe-silent-start-triage.md) | Android [#170](https://github.com/jeetrex17/TDrive/issues/170) described a stale backend lock; [PR #157](https://github.com/jeetrex17/TDrive/pull/157) fixed that Android startup problem. | **Not proven fixed.** #170 is not the same as a Windows extracted executable that appears to do nothing. Keep this as a diagnostic-only report unless reproducible with Windows version, process state, logs and Event Viewer evidence. |

## 6. Other upstream items relevant to avoiding duplicate work

- [#189](https://github.com/jeetrex17/TDrive/issues/189) — encrypted uploads to shared drives: still open. [PR #225](https://github.com/jeetrex17/TDrive/pull/225) resolves [#211](https://github.com/jeetrex17/TDrive/issues/211), a separate setting for encryption of new files saved through a mounted My Drive; it does not implement shared-drive upload encryption.
- [#190](https://github.com/jeetrex17/TDrive/issues/190) — queue progression across multiple drives: still open. It is distinct from PR #163's ability to queue another batch while the current upload runs.
- [#191](https://github.com/jeetrex17/TDrive/issues/191) — file-level duplicate handling (replace/skip/keep both/per-file choice): still open. Merged [PR #198](https://github.com/jeetrex17/TDrive/pull/198) merges same-name folders during import; that is not the same file-conflict UI.
- [#192](https://github.com/jeetrex17/TDrive/issues/192) — column auto-fit/sorting/keyboard navigation: partially delivered by [PR #66](https://github.com/jeetrex17/TDrive/pull/66), [PR #177](https://github.com/jeetrex17/TDrive/pull/177), [PR #194](https://github.com/jeetrex17/TDrive/pull/194) and [PR #197](https://github.com/jeetrex17/TDrive/pull/197). PR #197 explicitly says column auto-fit and a Date created column remain open.
- [#193](https://github.com/jeetrex17/TDrive/issues/193) — virtual drive, mirroring and offline access: still open; compare carefully with the Other Sources offline-cache proposal before splitting work.
- [#205](https://github.com/jeetrex17/TDrive/pull/205) — account switching: open PR; one account engine at a time, not concurrent multi-process operation.
- [#216](https://github.com/jeetrex17/TDrive/issues/216) — slow upload speed: remains open. [PR #223](https://github.com/jeetrex17/TDrive/pull/223) merged large-upload speed/progress improvements and [PR #228](https://github.com/jeetrex17/TDrive/pull/228) is open for upload responsiveness/performance; re-benchmark before calling this solved.
- [#220](https://github.com/jeetrex17/TDrive/pull/220) — direct URL import: open PR, not yet merged.
- [#227](https://github.com/jeetrex17/TDrive/pull/227) — resume/discard stuck uploads and remote-part mismatch: open PR, not yet merged.

## Recommended next actions

1. Mark **01** implemented by PR #163 and remove it from any “new work” queue.
2. Attach the 20–40 GB Android cache evidence from **08** to #206.
3. Let #220 complete its review path; keep only broader extractor/web-page import as later scope in **19**.
4. Test #227 against the stuck-upload / remote-part mismatch case; do not conflate it with the older 46/46 RPC failure in **09**.
5. Update existing trackers (#189, #190, #191, #192, #193, #202, #206, #212, #213, #221) rather than filing duplicates where scopes match.
6. Clarify the meaning of **04** and compare **07** with #193 before opening new issues.
7. Treat localization findings **29–34** as one quality follow-up with six subtasks and regression tests. Verify current mainline before filing.
8. Keep **27** and **28** blocked until their source implementation/screenshots are identified.
9. Obtain maintainer agreement before revisiting declined **02**.

## Audit limitations

This is an issue/PR/source review as of December 29, 2026, not a full runtime QA pass on every OS/device. The audit did not compile the latest application or reproduce the Android cache/list failures, Windows .mov failure or silent-start report. “No matching implementation found” means none was established from the reviewed repository evidence; it is not proof that no implementation exists anywhere.
