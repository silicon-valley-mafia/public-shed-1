# Documentation methodology

## Evidence hierarchy

1. Commit metadata and full commit diff from the source repository.
2. PR metadata, PR description, discussion comments, review threads, and checks.
3. Referenced files at the relevant commit, where needed to understand surrounding behaviour.
4. Earlier/later commits in the same PR to establish whether an intermediate issue was corrected.

Commit subject lines and PR descriptions are leads, not proof that a change works.

## Required commit record

For every commit, record:

- Full SHA, subject, author, author date, committer/date when available, and source link.
- Parent/sequence context where relevant.
- Files added, modified, renamed, and deleted.
- Detailed behaviour-level description of each meaningful code/config/API/schema/test/doc change.
- Root cause or requirement, with evidence. Use **not stated / inferred / unverified** where the source does not establish it.
- Status: **Resolved**, **Partially resolved**, **Unresolved**, or **Unverified**. Explain the status and the exact scope assessed.
- Classification: feature, improvement, bug fix, refactor, test, documentation, build/CI, dependency/security, revert, or regression.
- Pros, cons, trade-offs, risks, edge cases, compatibility implications, and technical debt.
- Tests/CI evidence, including run or check identifiers if present. Do not imply tests were run locally unless they were.
- Relationship to later commits: corrected, superseded, reverted, extended, or no follow-up found.

## Important distinctions

- A test-only commit can improve regression protection without fixing runtime behaviour itself.
- A documentation or checkpoint commit does not independently implement the feature it describes.
- A commit may introduce a regression that a later commit fixes. Record both facts.
- If a commit diff is unavailable or truncated, do not manufacture a file-level explanation. Mark the audit incomplete and keep the commit in the inventory.
- PR closure, merge metadata, and downstream integration are separate facts.
- Shared changes repeated across PRs should be cross-referenced, not silently deduplicated.
