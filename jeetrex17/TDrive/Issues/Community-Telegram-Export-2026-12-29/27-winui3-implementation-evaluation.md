# Evaluation: Assess the community WinUI 3 implementation for possible mainline integration

## Summary

Evaluate the community-reported WinUI 3 version of TDrive for possible inclusion or adaptation in the official Windows release.

## Original report

A contributor said they had built a native WinUI 3 version and asked whether it could be included in the main release. The maintainer said they would review it later and try to add it. The discussion did not provide an exact repository, branch, commit, or completed review.

## Evaluation criteria

- Obtain the source repository/branch/commit and confirm licence and maintenance status.
- Compare feature parity with the current desktop application.
- Review backend reuse, account/session handling, cache paths, transfers, streaming, and updater integration.
- Assess Windows accessibility, keyboard navigation, high-DPI behaviour, packaging, signing, and update delivery.
- Estimate ongoing maintenance costs and the impact of introducing a second Windows frontend.

## Review boundaries

- Keep the WinUI 3 proposal separate from the experimental GPUI version unless the author confirms they are the same implementation.
- The user warned that an experimental PR used a “build, verify, fix, repeat” workflow and could still be poor quality. Automated build/test cycles are not a substitute for human code, architecture, platform, and security review.
- The maintainer explicitly said not to use the GPUI version because it had not been tried. Treat it as unverified, not as a supported Windows frontend.
- Do not conflate the user's fork PR #2 (cache-location work) with the community WinUI 3 contribution.

## Acceptance criteria

1. Identify the exact implementation being reviewed.
2. Record an adopt/adapt/defer decision with technical reasons.
3. Do not merge an unreviewed or generated UI implementation into the main release.
4. Keep the current supported frontend working regardless of the decision.

## Provenance

Merged from the November 24, 2026 community backlog (originally `10-winui3-evaluation.md`).