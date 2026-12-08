# Second-pass audit — TDrive community conversation (November 24, 2026)

**Review date:** December 8, 2026  
**Source:** the complete transcript provided in chat, plus targeted checks of the linked TDrive issues, PRs and current source references.  
**Purpose:** preserve requirements and special instructions that were missing, under-specified, ambiguous or potentially stale in the first-pass backlog.

This document is a coverage ledger, not a claim that every conversation line should become a product issue. Casual conversation, repeated confirmations, decisions, already-shipped work and unresolved questions are recorded separately so they are not misrepresented as new defects.

## A. Direct URL import

**Original request**
- Add files to TDrive by simply posting/providing links.
- First concrete sample: `https://video.twimg.com/amplify_video/2124577617148030976/vid/avc1/720x898/TAYkfCibgRm7FmDJ.mp4`.
- Start with ordinary direct media/file links.
- Later revisions should support saving complete YouTube videos by URL.

**Requirements and open questions**
- Treat this as file import, not just video download.
- Preserve the exact MP4 URL as an acceptance-test example.
- Decide where the link is entered: URL-import dialog, upload queue, workspace drop/paste, or Telegram channel message. “Posting links” did not settle the UI.
- The first URL-import roadmap was explicitly rough and required a full revision. It is not an approved implementation contract.
- Keep direct file downloads separate from later extractor-backed YouTube support. Validate URLs, redirects, local/private network targets, filenames, large downloads, cancellation and retries.

**Tracking:** [01-url-import.md](01-url-import.md). Original roadmap: https://github.com/silicon-valley-mafia/public-shed/tree/main/jeetrex17/TDrive/Issues/Proposals/URL-Import

## B. Update discovery, update policy and platform differences

**Original feedback**
- A user could not find a “check for update” option and asked whether updates happen automatically.
- The discussion then clarified that Android did not have the updater path the user wanted. The user suggested the common open-source pattern of checking GitHub Releases, downloading the correct artifact and handing it to the installer.
- F-Droid was suggested as an additional possibility, but the user asked “why not both?” and raised F-Droid terms as something to check. The preferred request was still an in-app updater, not a mandatory F-Droid dependency.

**Current-source recheck**
- The current desktop source contains a **Check for updates** entry in the account/profile menu and routes it to the Updates section. References: [ProfileMenu.svelte](https://github.com/jeetrex17/TDrive/blob/master/frontend/src/ui/chrome/ProfileMenu.svelte), [updates module](https://github.com/jeetrex17/TDrive/blob/master/frontend/src/modules/updates.ts), [UpdatesPanel.svelte](https://github.com/jeetrex17/TDrive/blob/master/frontend/src/ui/updates/UpdatesPanel.svelte).
- Desktop also schedules silent checks. Automatic download is a separate preference/policy; installing/restarting remains a user action. The desktop updater design is documented in [desktop-updates.md](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/desktop-updates.md).
- Windows builds with package identity, including sideloaded MSIX, use the Microsoft Store path rather than the GitHub binary replacement updater.
- The Android README still describes updates as manual: download a newer APK from GitHub and install it over the existing release.

**Disposition**
- Do not add a duplicate desktop updater issue based solely on the November feedback; the current source has an explicit check action and scheduled checks. If the user still cannot see it in a particular release/build, reproduce on that build and file a visibility/regression bug.
- Keep [02-android-updater.md](02-android-updater.md): the Android in-app updater request is distinct from desktop update discovery.
- F-Droid remains an optional distribution route to evaluate, not a requirement to block GitHub-based updates.

## C. Settings page and advanced configuration

**Original request**
The user asked for a conventional Settings page and then named specific preferences:
- Autostart with the operating system.
- Daily/monthly transfer-data limits.
- Cache location.
- Maximum parallel upload count.

The user pointed out that the existing profile-avatar dropdown exposed encryption password/change-password and themes, but did not feel like a normal Settings page.

**Maintainer position**
- The maintainer wanted the product to remain simple for ordinary users and did not initially plan to add a technical settings surface.
- The user proposed optional advanced configuration as a compromise.
- The maintainer asked why data limits were needed; the user explained that not everyone has unlimited data and gave the scenario of a large photo backup pausing at a daily cap and continuing the next day.

**Current-source correction**
The current repository now contains a Settings window and account-menu Settings entry. The original ask should not be translated into a duplicate Settings-shell ticket. The remaining request is the optional advanced preferences and a sound place for them.

**Disposition**
- Keep #04 focused on advanced preferences, not creating a second Settings page.
- Keep daily/monthly transfer budgets as a separate feature (#05).
- Keep configurable upload concurrency separate (#06); parallel uploads already existed.
- Cache location/temporary storage is already covered by #206 and PR #2.
- Autostart was explicitly named but no implementation or final resolution is recorded in this conversation.

## D. Transfer-data budgets

The desired semantics were more specific than a warning or a per-file cap:
1. The user sets a daily and/or monthly data budget.
2. A large queue is allowed to proceed until the configured budget is reached.
3. The queue pauses automatically.
4. Queued work resumes on the next day/month boundary, without requiring the user to remember to restart it.

The user gave a large photo backup as the motivating use case. This requirement is about metered network usage; do not dismiss it on the assumption that Telegram storage is unlimited.

**Tracking:** [05-transfer-budgets.md](05-transfer-budgets.md).

## E. Upload concurrency, Telegram account limits and 10,000-item selection

**Facts from the exchange**
- The maintainer confirmed parallel uploads already exist.
- The user's request was to configure how many run in parallel, not to add parallelism itself.
- The discussion described a selection warning: “Selection is too large”; keep it under 10,000 items by removing generated/cache folders or splitting into smaller batches.
- The user said the selected batch contained many small/KB-sized files, not just photos/videos, and was approximately 1.8 GB for 10,000 files.
- The maintainer said frequent rate-limit hits can make Telegram flag activity as bot-like and explicitly confirmed that rate limits are account-wide.
- The user asked whether Telegram Premium is also rate-limited. No answer appears in the transcript.

**Special instructions**
- Do not state that 9,999 is safe. The warning's 10,000-item threshold and Telegram's server-side rate limit are different controls.
- Measure file count/request rate separately from total bytes.
- Test batches of small files as well as large-file transfers.
- Honour server-directed wait times and avoid retry storms.
- Do not imply Premium removes all limits without evidence.
- Do not implement account rotation or multi-account parallel upload as a way to evade Telegram limits; the maintainer explicitly declined this direction.

**Tracking:** [06-upload-concurrency.md](06-upload-concurrency.md), [07-rate-limits.md](07-rate-limits.md), [08-multiple-instances.md](08-multiple-instances.md).

## F. Multi-account support versus multiple local instances

These are not the same request:
- The user asked whether multi-account support or parallel uploads across accounts would help when an account is rate-limited.
- The maintainer declined first-class multi-account support, citing Telegram Terms of Service concerns and not wanting to make promises that could cause users to lose important files.
- The user then asked a narrower Windows question: can three separate TDrive instances, each with a different account, run without conflicts in cache/storage?
- The maintainer did not give a definitive technical answer to the Windows instance-isolation question in the transcript.

**Disposition**
Do not reopen the declined product request. The only acceptable engineering follow-up is to determine whether concurrent processes are supported and prevent cross-account cache/session/configuration collisions. If unsupported, fail clearly and document the limitation.

**Tracking:** [08-multiple-instances.md](08-multiple-instances.md).

## G. Encryption in RAM and SSD write amplification — newly added issue

The user asked whether encryption could happen in RAM because encrypting and uploading a 100 GB file appeared to cause around 100 GB of SSD writes. The maintainer answered that it was possible.

This is not a request to load a 100 GB file wholly into RAM. The intended outcome is to reduce unnecessary full-size temporary writes by streaming encryption to upload using bounded buffers, or by using a controlled RAM-backed staging location when seekable staging is required.

The engineering investigation must measure actual writes first, retain existing authenticated file-format compatibility, and preserve retry/resume/uncertain-send guarantees. OS paging means an application cannot promise that process memory causes literally zero SSD writes.

**New tracking:** [18-bounded-memory-encryption.md](18-bounded-memory-encryption.md). This complements #206/PR #2; it is not another cache-location setting.

## H. Portable desktop mode

The user said “truly portable”: store all application files inside the executable's folder so the complete folder can be moved anywhere on the same PC or to another PC and work plug-and-play.

The request is broader than a portable cache. It potentially includes profile/configuration, Telegram session/auth, encryption configuration, persistent app data, cache, logs, staging and updater data. A design that leaves essential data in the original Local/Roaming profile is not fully portable.

The maintainer asked whether TeraBox integration was also meant. The user did not confirm it; do not assume TeraBox is part of this request.

**Tracking:** [03-portable-mode.md](03-portable-mode.md).

## I. Duplicate-file upload handling

The user linked [upstream #191](https://github.com/jeetrex17/TDrive/issues/191) and explicitly asked for it to be fixed ASAP because duplicate handling would be more helpful. The issue already requested choices such as replace, skip, keep both and per-file decisions for bulk uploads. The maintainer acknowledged that having a choice would be handy.

**Disposition:** keep #191 as the canonical upstream ticket; do not create another duplicate-file issue in this collection. The user's requested priority should be retained when triaging the upstream issue.

## J. Channel-to-My-Drive copy feature

The maintainer announced that copying content from any channel to the main drive had been added. The user described the intended use as saving memes/content from channels and asked how it worked:
- The maintainer said it forwards the content to the user's TDrive channel.
- The user asked whether the normal “forwarded from” stamp appears.
- The maintainer confirmed that it does not show that stamp.

**What remains unspecified**
The transcript does not settle exact media-reference semantics, captions, album grouping, original-message metadata, supported message types, source permissions, or how bulk selection works. Do not invent guarantees for those cases. Current architecture notes describe a “Copy to My Drive” flow, including shared-drive files and multipart commit behaviour: [storage-and-sync.md](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/storage-and-sync.md).

**Disposition:** record the implemented behaviour and test details if the feature is changed; no new feature issue is justified solely by this exchange.

## K. Windows shared-drive streaming

The maintainer said a fix had been attempted but was not fully tested across all video formats/codecs and asked whether Windows users could test it. The user specifically asked whether shared-drive streaming worked on Windows.

**Disposition:** keep the Windows test matrix as a QA task. Record OS, player path, containers/codecs, start/buffer/seek behaviour, byte-range behaviour and results. The conversation contains no confirmed codec-specific bug and no final Windows verification.

**Tracking:** [09-windows-streaming-qa.md](09-windows-streaming-qa.md).

## L. WinUI 3, GPUI and icon feedback

- A community member said they had made a WinUI 3 version to provide a native Windows experience and asked whether it could be included in the main release.
- The user expressed interest in adding it to the main release.
- The maintainer said they would review it later and try to add it.
- The user warned that another linked PR was generated with a “build, verify, fix, repeat” approach and could be poor quality.
- The conversation also includes direct negative icon feedback and an explicit warning not to use the GPUI version because it had not been tried/tested.

**Special instructions**
- Keep WinUI 3 and GPUI as distinct prototype references unless the contributor confirms they are the same codebase.
- Do not merge a prototype because it builds; require code, platform, UX, licence and maintenance review.
- Do not use an untested GPUI build as a production recommendation.
- The exact screenshot/branch attached to the icon complaint is not present in the plain-text transcript, so the affected icons/screens must be identified before changing them.

**Tracking:** [10-winui3-evaluation.md](10-winui3-evaluation.md), [11-iconography.md](11-iconography.md).

## M. Password recovery and Saved Messages suggestion

The user stated that they had successfully forgotten the encryption password and asked for password recovery urgently. They suggested sending the current/old password to Telegram Saved Messages as an immediate fallback. The maintainer replied that they would try.

Later, the user again suggested Saved Messages as the simplest option and proposed prompting users who receive a recovery key to upload/save it to Google Drive or another secure location. These are suggestions in the conversation, not a secure design decision.

**Security requirements**
- Keep [upstream #140](https://github.com/jeetrex17/TDrive/issues/140) as the canonical issue.
- Do not automatically send plaintext passwords to Saved Messages. That would create another readable copy of the secret in the Telegram account and needs explicit security review/consent.
- Recovery must account for the fact that Telegram login ownership alone cannot recreate a random encryption master key.
- A recovery-key flow must clearly prompt users to store the key somewhere separate and secure; do not imply that Google Drive or Saved Messages is automatically safe.
- The linked research notes in the user's public-shed folder already explore recovery-key and previous-password options: [Issue #140 exploration](https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/140/exploration.md).

## N. Localization review of PR #203

The user's review comment was posted on [PR #203](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724). The maintainer said they would check it. The PR later merged, so the review findings need post-merge follow-up rather than being treated as fixes already completed.

The review contained these distinct defects:

1. **Contextually wrong labels:** Undo translated as “destroy”, “unbutton” or “discard”; Clear, Clear selection, Move, Dismiss, Saving, Resume, My Drive and Save had unrelated meanings in affected locales.
2. **Security-message reversals:** Turkish text said files stay locked rather than unlocked; Persian/Urdu password and device-unlock messages changed meaning.
3. **Shifted catalog entries:** Persian/Urdu strings for joined sources, groups, folders, Resume and Retry appeared to contain neighbouring entries.
4. **Placeholder and pagination defects:** 56 strings dropped a word between placeholders; the Russian failed-upload pager rendered “120 200” instead of “1–20 of 200”.
5. **Brand damage:** “TDrive” was lowercased/recased in 22 of 24 locales; “Telegram” was translated as the generic telegram/message word in German, French and Thai.
6. **English formatting regression:** `formatBytes(x, 'en')` grouped digits in Storage/Trash/Activity but not the file list (e.g. “1,010 MB” versus “1010 MB”).
7. **Coverage and layout gaps:** context menu and backend error bodies remained English; main app was not mirrored for RTL; English 1/other plural handling produced forms such as “5 файлы”.

**Specific review instructions**
- Add checks beside `desktop-copy.test.ts`: source text between placeholders must not disappear, and `TDrive` must remain verbatim.
- Use `Intl.PluralRules` or an equivalent locale-aware plural mechanism.
- Ship locales that have been reviewed by humans or visibly label unreviewed translations as beta.
- The reporter of upstream #169 offered to help verify Simplified and Traditional Chinese (`zh-CN`/`zh-TW`); invite that review rather than leaving it unused.
- Validate translated security/destructive-action language in context, not only key presence and placeholder substitution.

**Tracking:** drafts [12](12-i18n-contextual-translations.md) through [17](17-english-byte-formatting.md).

## O. Cloudflare integration and analytics

The user asked what Cloudflare tools could add to TDrive and the maintainer replied that integration was already done, linking [PR #209](https://github.com/jeetrex17/TDrive/pull/209).

PR #209 was merged on December 5, 2026. Its description says configured desktop, CLI and Android builds send daily usage reports after a first-run disclosure; a private Cloudflare dashboard summarizes activity, activation, Day 7 retention, transfers, streaming, feature usage and approximate country breakdowns. The user had described the intended data collection as basic and fully anonymous.

**Disposition:** no new analytics issue. Preserve the first-run disclosure and privacy-focused, non-content/account-data approach when modifying analytics. Do not describe analytics as “fully anonymous” without verifying the actual fields and token model.

## P. GitHub Actions approval and PR #201

The user asked whether workflows run automatically on PRs or require approval. The answer in the conversation was **approval is required**. The user then explicitly asked the maintainer to run the workflow for PR #201; the maintainer replied “Ok”.

The transcript does not itself prove that the requested workflow run succeeded. PR #201 was a desktop breadcrumb/path-entry change and later merged on November 27, 2026. Treat workflow approval as a contribution/operations constraint, not as an end-user TDrive feature. When requesting a workflow run, specify the PR/run and verify the resulting Actions status; do not assume approval equals successful completion.

## Q. Contributor offer and unresolved references

- The user offered to help with the codebase and said they had unusually high token/coding-agent capacity for the next two days. The maintainer encouraged them to contribute, but no concrete task assignment appears in this conversation.
- The user asked “which Android version is it?” about an image/build under discussion, received “17?” and “let me check”; no confirmed version appears in the transcript. Do not use Android 17 as a confirmed compatibility target.
- The user praised a “small shortcut” and shared an image, but the plain-text transcript does not identify what the shortcut does. Keep this as an unresolved reference; do not create a guessed feature issue.
- The TeraBox question under portable mode was not answered.
- The question whether Telegram Premium is subject to the same rate limits was not answered.

## R. Conversation deliberately not turned into TDrive issues

Operating-system preferences and jokes (Windows, macOS, Ubuntu, Arch, Omarchy), the user's historical Linux file drag-and-drop difficulty, AI model comparisons (Opus/Fable/Neon), Devin ambassador discussion/eligibility, age/DM arrangements and general social chat do not describe actionable TDrive product defects in the supplied transcript. They are retained here as reviewed-and-excluded topics so they are not mistaken for overlooked bugs.

## S. Special instructions for any later implementation

1. Do not promise unsupported functionality or risk important user files; the maintainer explicitly raised this concern when declining multi-account upload.
2. Do not design a workaround to evade Telegram rate limits or Terms of Service.
3. Keep parallel uploads distinct from multi-account upload; the former already exists.
4. For encryption and upload changes, preserve authenticated file format, key ownership, manifest commit semantics, stable send identifiers, resumability and uncertain Telegram outcomes.
5. For large-file memory work, use bounded streaming; never buffer an entire 100 GB file.
6. Do not put passwords or keys into Saved Messages or logs as an automatic recovery mechanism.
7. For portability, do not silently fall back to the original Local/Roaming profile while claiming the folder is portable.
8. For Android updates, use the official release artifact and Android's supported installer/security model; keep F-Droid optional unless separately approved.
9. Do not merge unreviewed GPUI/WinUI prototypes or generated PRs based solely on successful compilation.
10. For localization, preserve brands/placeholders/plurals and validate strings in their real UI context.
11. Require explicit workflow approval where repository policy asks for it, then verify the actual run status.
12. Keep new tickets linked to existing canonical upstream issues/PRs; do not duplicate #140, #155, #191, #206, PR #2, PR #203 or PR #209.

## T. Revised issue inventory

| Draft | Topic | Second-pass action |
|---|---|---|
| 01 | URL import | Added exact sample URL, file scope, future YouTube phase and unresolved entry-point decision |
| 02 | Android updater | Kept separate from desktop updater; F-Droid optional |
| 03 | Portable mode | Expanded from cache/config to all TDrive-owned local state; TeraBox excluded unless confirmed |
| 04 | Advanced settings | Reframed to preferences only because Settings shell now exists |
| 05 | Daily/monthly data budgets | Clarified pause-at-budget and resume-next-period semantics |
| 06 | Parallel upload cap | Clarified that parallel uploads already exist |
| 07 | Rate-limit handling | Added 10,000-item warning, 1.8 GB small-file batch, account-wide limit and unanswered Premium question |
| 08 | Multi-instance isolation | Narrowed to safety/isolation; no multi-account feature |
| 09 | Windows streaming QA | Added explicit request for volunteer testing across codecs/formats |
| 10 | WinUI 3 evaluation | Kept separate from untested GPUI reference |
| 11 | Iconography | Marked prototype/screenshot ambiguity |
| 12–17 | PR #203 localization findings | Preserved all seven categories and the review's concrete test/reviewer suggestions |
| 18 | Bounded-memory encryption | Newly added from the 100 GB SSD-write concern |

**No issue is claimed to be filed in upstream `jeetrex17/TDrive`.** These documents are a planning and traceability pack in the user's `public-shed-1` repository. Upstream filing remains a separate action subject to repository issue permissions and avoiding duplicate canonical tickets.
