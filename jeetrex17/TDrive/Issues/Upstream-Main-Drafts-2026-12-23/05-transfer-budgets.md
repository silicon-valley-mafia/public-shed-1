# Source 05 - Daily and monthly transfer-data budgets

**Disposition: DRAFT_ISSUE** (provisional; issue/PR history recheck required before publication).

## Source request

The proposal asks for independently configurable daily and monthly transfer budgets, byte accounting, queue pause at exhaustion and automatic resume at the next reset boundary. Its motivating case is a large photo-backup queue on a metered connection.

Source: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/05-transfer-budgets.md (blob de028f5372d1083d0d62e42d181f189cb838595a).

## Current upstream evidence

- Repository default branch: `master`; current HEAD at this audit: `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- Latest stable release: `v2.4.0`, published 2026-12-06.
- `backend/photobackup/types.go` defines persistent photo-backup settings for Enabled, Photos, Videos, WiFiOnly, ManualPaused, DestinationParentID and Encrypt. There are no daily/monthly byte budgets or usage-period counters in the inspected settings model.
- `backend/photobackup/engine.go` stores and retrieves those settings per account and drive. Manual pause is persisted separately so saving other settings cannot accidentally resume a user-paused backup.
- `backend/photobackup/README.md` documents a persistent queue with pause/resume/retry semantics. Pause cancels in-flight backup work, persists per account/drive and only explicit Resume clears the choice. This is useful queue infrastructure, not byte-budget accounting.
- `docs/architecture/transfers-and-mounts.md` documents ordinary interactive upload pausing: queued files that have not started are held; files already sending finish because ordinary uploads cannot be stopped part-way and continued. This is not a persistent network-budget controller.
- `backend/tgclient/floodwait_retry.go` has bounded Telegram FLOOD_WAIT retry policies and server-directed wait handling. FLOOD_WAIT is a Telegram service limit, not a user's daily/monthly mobile-data budget.
- The current Settings window includes a Photo Backup section but no daily/monthly byte-usage panel. Code search for “daily budget”, “monthly budget” and “transfer budget” did not surface a matching mainline feature.
- Existing global upload limits (40 GiB logical file, part size limits) are per-file safety limits, not cumulative transfer budgets.

## Issue / PR overlap

- Issue #71 (“Add resumable transfers and network recovery”) is historical network-recovery scope, not evidence of user-configured daily/monthly byte budgets; inspect its full body/comments and related merged PR before final publication.
- Issue #206 covers cache/temp storage locations and RAM-backed storage, not transfer accounting.
- Source 06 separately covers the maximum parallel-upload cap.
- No direct issue match for “transfer budget” or “daily/monthly data limit” surfaced in the current bounded issue search. Recheck relevant comments and the full historical PR list before publishing.

## Release inclusion

The inspected mainline `v2.4.0` includes persistent photo-backup queue state and pause/resume, but no daily/monthly byte counters, reset-boundary logic or usage/remaining-allowance UI were found in the reviewed models, engine or settings panel.

## Disposition rationale

**DRAFT_ISSUE, medium confidence.** Existing queue controls provide useful pause/resume primitives, but the proposal's core is cross-session cumulative byte accounting and automatic queue gating across transfer surfaces. This is not the same as Wi-Fi-only policy, per-file limits or Telegram FLOOD_WAIT handling.

## Draft issue

### Title

Add daily and monthly transfer-data budgets with automatic queue pausing

### Body

Add optional daily and monthly transfer-data budgets for users with metered or limited network plans. When a configured allowance is exhausted, TDrive should stop starting additional queued transfers and resume them at the next configured reset boundary.

The accounting should measure bytes TDrive actually sends and receives. It must clearly state that this is application-level accounting, not a replacement for carrier or operating-system network metering.

Acceptance criteria:

- Allow daily and monthly limits to be enabled independently, with explicit units and reset periods.
- Persist usage totals and period boundaries across application restarts, logout/login and drive changes without resetting a user's allowance.
- Count actual transferred bytes, including partial/retried transfers according to a documented accounting rule; distinguish upload and download totals where applicable.
- Coordinate one shared budget with interactive uploads, photo/video backup, downloads and other supported transfer queues, rather than allowing each surface to exceed the same allowance independently.
- When a budget is exhausted, stop new work at a safe boundary. Define how already-running transfers finish and display any unavoidable in-flight overrun; do not corrupt an upload or discard an uncertain Telegram outcome.
- Resume automatically at the next daily/monthly reset boundary, using a documented local-time/timezone policy, and provide a visible manual override.
- Show used bytes, remaining allowance, paused queues and next reset time.
- Preserve Telegram FLOOD_WAIT handling as a separate transport constraint; a user budget must not overwrite the user's configured upload concurrency or retry preferences.
- Test exact-boundary accounting, partial transfers, retries, process restart, timezone changes, concurrent transfer surfaces and cancellation.

## Confidence and remaining checks

- Existing photo-backup pause persistence: HIGH confidence (current model, engine and architecture docs inspected).
- No daily/monthly counters in inspected backup settings and engine: MEDIUM confidence; broader repository search and DB schema review remain.
- No duplicate issue: MEDIUM confidence; inspect #71, related PRs and all relevant historical issue comments before final publication.

Upstream remains strictly READ-ONLY. No upstream issue, comment, PR, branch or file was created or modified.

**Prepared by ChatGPT (OpenAI).**


### Historical network-recovery issue clarification (2026-12-23)

Issue #71 is CLOSED with state reason `completed`, and PR #127 is MERGED. PR #127 implements durable resume for individual unencrypted uploads larger than 2 GiB, including pause/resume and retry after temporary network interruption. Its own PR description explicitly says that the other transfer scenarios in #71 remain open.

Issue #71's body mentions bandwidth limits and Wi-Fi/mobile-data preferences only under “Future Possibilities”; those were not implemented by PR #127 and are not evidence of cumulative daily/monthly byte-budget accounting. Keep source 05 separate from resumable-upload recovery.

- Issue #71: https://github.com/jeetrex17/TDrive/issues/71
- Merged PR #127: https://github.com/jeetrex17/TDrive/pull/127

This strengthens the distinction between transfer recovery and transfer budgeting, but issue/PR comment history still needs final review before publication.
