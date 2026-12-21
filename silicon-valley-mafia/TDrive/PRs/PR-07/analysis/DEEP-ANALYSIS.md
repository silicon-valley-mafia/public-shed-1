# PR #7 — deep analysis: direct link intake into the transfer queue

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/7
- **Title:** `[CI check] Import dropped, pasted and typed links straight into the queue`
- **Base/head:** `master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` → `feat/direct-link-import` at `e996883b3bc883ed0d43fb16c09762ab19704d5b`.
- **PR state:** Closed, unmerged and draft. GitHub metadata reports 953 commits, 341 changed files, +57,059/−1,003. The PR body says the integration branch was fast-forwarded to `e996883`.
- **Audit status:** Complete compare-SHA coverage: all 953 source SHAs are documented by 952 numbered legacy records plus the supplemental unnumbered record for `df4030a98717dab2179ab53fd41edb91af18723b` at source compare position #698. Existing record IDs are preserved.
- **Unique head commit:** `e996883b3bc883ed0d43fb16c09762ab19704d5b`, titled “Import dropped, pasted and typed links straight into the queue.” This commit is recorded as commit #952 in the shared integration-history ledger.

## Objective and PR context

The PR description calls this a “CI check only” and says the tests passed and `integration/pr2-pr3` was fast-forwarded to `e996883`. However, the branch diff against `master` is not a small CI-only patch: GitHub reports 953 commits and 341 changed files. The history carries the earlier configurable-cache and URL-import integration work, plus the new direct-intake behavior at the PR head.

The source PR #7 branch head is an ancestor of the later PR #4 integration head `aa116db5aac68eb72e04f0a2c99f4c89200811dd`: comparing those two heads returned zero commits ahead for PR #7, 126 commits behind, and `e996883` as the merge base. PR #7 is therefore a historical integration snapshot, not an independent copy of all later PR #4 work. Later PR #4 commits must not be attributed to PR #7.

## Main behavior delivered at the PR head

The head commit changes the default for dropped and pasted links from **Review before importing** to **Import immediately**. An explicit review-first setting remains available and persists. With immediate mode selected, supported direct links are preflighted and routed to the currently open destination; platform-media entries use the remembered or default format. Sources requiring a deliberate selection, including Internet Archive items and playlists, still open the review flow. URLs that fail preflight are skipped with a warning summary rather than being silently enqueued.

The same intake flow is extended to the search bar. A query composed only of HTTP(S) links is recognized as links rather than ordinary search text; pressing Enter clears the search state and imports into the open folder. Text containing ordinary words remains a normal search. A paste event targeting the document body (nothing focused) is handled like a paste on the file list, but not while a modal is active. Ctrl/Cmd+Shift+V remains the explicit shortcut for opening the review dialog.

The direct-import planner divides preflight results into three outcomes: queue, review or skipped. Eligible states include valid links, unknown-size links and Telegram source links. Platform results are expanded with the format preset. Archive and playlist results are delegated to review. Invalid, unsafe, oversized, no-space and unavailable/tool-missing results are not directly queued. The upload-selection wrapper and destination rechecks protect the asynchronous preflight/queue transition, and the preflight session is ended in a `finally` block.

## Architecture and code impact

- **Preference model:** The stored `tdrive.dropped-paste-mode.v1` preference now defaults to `immediate`, including when localStorage is unavailable. The explicit `review` choice remains supported.
- **Transfer orchestration:** `importURLsForCurrentFolder` accepts an explicit review override. The immediate path begins a preflight session, resolves the links, builds a direct-import plan, records eligible source links, maps them to upload items and enqueues them. It hands choice-driven items to the review flow after the direct queue operation.
- **URL import model:** Adds `searchQueryLinks`, which accepts a query only when each whitespace-separated token is an HTTP(S) URL; ordinary text or mixed text/link queries return no link list.
- **Drop/paste behavior:** The overlay recognizes document-body paste events when there is no active modal, and routes URLs to the same transfer intake method.
- **Search interaction:** Link-only search queries are not sent through the debounce search route. Enter returns to the open folder and triggers import; mobile handling also blurs the input.
- **Settings UI:** The setting label and help text now explicitly cover dropped, pasted and typed links, explain the immediate/default-format path, and retain the review option.
- **Tests:** Changes cover search-query classification, modal-aware unfocused paste, default preference/persistence, direct queue execution, skipped unsafe links, forced review and playlist review fallback.
- **Scope limit:** The head commit changes frontend intake/orchestration and its tests/settings. The broader PR diff includes inherited cache-location, URL import, staging, memory-budget, media and related work. Those pre-existing commits are preserved in the inherited per-commit ledger rather than being described as newly introduced by the head commit.

## Root cause / motivation

The head commit's stated goal is to reduce the steps required for common link intake. Previously, dropping or pasting links required the review flow by default. The new default starts a normal transfer queue run for ordinary importable links, while retaining review where the source needs user choices or the user has explicitly selected review-first mode. Link-only search Enter and unfocused paste are brought into the same interaction model.

## Resolution and behavior status

| Area | Assessment |
|---|---|
| Direct-link default | Implemented: no saved preference now defaults to immediate import. |
| Explicit review-first setting | Retained and tested for persistence. |
| Direct URL preflight/queue | Implemented in the head commit; eligibility is restricted to supported preflight states. |
| Platform-media links | Eligible media is expanded through remembered/default format presets. |
| Internet Archive and playlist choices | Continue through review rather than being silently auto-selected. |
| Unsafe/invalid/no-space/too-large links | Excluded from direct queue and surfaced through skipped-reason notices. |
| Link-only search Enter | Implemented; mixed text/link queries remain ordinary search. |
| Unfocused paste | Implemented when no modal is active; modal ownership is respected. |
| Full PR commit inventory | Complete: 953/953 source compare SHAs documented by 952 numbered legacy records plus the supplemental unnumbered source-position #698 record. |
| CI verification | PR body says tests passed, but exact-head Actions/status queries in this audit returned no workflow runs or status entries. |

## Pros, cons and risks

**Benefits**
- Reduces friction for common HTTP(S) imports by queueing directly into the open folder.
- Centralizes eligibility decisions around preflight states and makes the queue/review/skip split explicit.
- Keeps review for playlists and archive selections that need user choices.
- Avoids hijacking ordinary search input and avoids intercepting paste while a modal is active.
- Keeps an explicit review-first preference for users who prefer confirmation before import.

**Costs and risks**
- Changing the default from review-first to immediate changes a user-visible safety/consent expectation. The Settings copy must be discoverable and explicit.
- Link-only text in the search bar now has a different Enter action: it imports instead of searching. This should remain clearly explained to avoid surprising users.
- The planner must remain coupled to the preflight contract. If a new preflight state is introduced, it needs a deliberate queue/review/skip rule rather than falling through to a generic failure notice.
- The asynchronous path depends on the destination remaining current after each await and on upload-selection serialization. Regressions in those guards could enqueue into a stale destination or overlap an existing selection.
- Direct import still depends on downstream transfer handling for retries, progress, cancellation and encrypted-upload policy; the head commit does not replace those subsystems.
- The broad 953-commit PR diff makes it difficult to isolate the head feature from inherited changes without the commit-level record and exact-head validation.

## Tests, CI, reviews and evidence limits

- The head diff adds/updates tests in the URL-import model, drop overlay, search scheduling, transfer intake and Settings DOM coverage. The tests cover link-only search recognition, ordinary/mixed search preservation, modal-aware paste, immediate queue operation, skipped unsafe links, review override and playlist review routing.
- The PR body states “The tests passed.” This is retained as a claim from the PR description, not an independently observed run identifier or result.
- The exact-head workflow-run query for `e996883b3bc883ed0d43fb16c09762ab19704d5b` returned no workflow runs. The combined-status query returned no status entries. No passing or failing CI result is independently established for that exact SHA by these queries.
- PR #7 issue comments, submitted reviews and inline review threads were empty when queried.
- No local frontend tests, typecheck, Playwright run or platform build were performed during this documentation session.

## Commit inventory and relationship to PR #4

The target ledger preserves 952 detailed numbered commit records through the PR #7 head. The source compare says 953 commits ahead from the recorded master base. One source compare entry is not yet represented by a numbered record. The unresolved discrepancy is consistent with the outstanding inventory reconciliation already recorded for PR #4, but the missing SHA is not guessed here. The commit ledger remains **in progress** until the exact compare list is reconciled and the missing commit is documented.

Later PR #4 history contains commits after the PR #7 head, including a dedicated Imports Settings section and additional UI/E2E polish. These are outside PR #7's head and are excluded from the PR #7 ledger.

## Final disposition

PR #7 is a closed, unmerged CI/integration snapshot whose head introduces a meaningful direct-link intake improvement. The head commit is documented in detail, and the inherited history is retained as individual commit records. The PR is **not marked audit-complete** because one of the 953 compare-listed commits has not yet been matched to the 952-record ledger. No approval, merge, reopen, retarget or ready-for-review action was taken. Source TDrive remains read-only.

See [the commit ledger](../commits/COMMITS.md), [PR #4 integration analysis](../../PR-04/analysis/DEEP-ANALYSIS.md), [the PR index](../../README.md), and [the project tracker](../../PROJECT-TRACKER.md).