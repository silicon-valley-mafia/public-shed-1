# [Evaluation] Assess the community WinUI 3 implementation for possible mainline integration

## Summary

Evaluate the community-reported WinUI 3 version of TDrive for possible inclusion or adaptation in the official Windows release.

The discussion said a contributor had made a native WinUI 3 version and asked whether it could be included in the main release. No repository/branch URL or implementation details were included in the discussion, so the source needs to be identified before any integration decision.

## Evaluation criteria
- Obtain the source repository/branch and confirm its licence and maintenance status.
- Compare feature parity with the current desktop application.
- Review backend reuse, account/session handling, cache paths, transfers, streaming, and updater integration.
- Assess Windows accessibility, keyboard navigation, high-DPI behaviour, packaging, signing, and update delivery.
- Estimate ongoing maintenance cost and the impact of introducing a second Windows frontend.

## Acceptance criteria
- Record a clear adopt/adapt/defer decision with technical reasons.
- Do not merge an unreviewed or generated UI implementation into the main release.
- Keep the current supported frontend working regardless of the evaluation outcome.
