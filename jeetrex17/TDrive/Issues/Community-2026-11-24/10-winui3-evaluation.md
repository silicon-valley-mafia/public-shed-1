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

 
## Review boundaries from the conversation

The WinUI 3 proposal and the experimental GPUI version must remain distinct unless their author confirms they are the same implementation.

- A community member said they had built a WinUI 3 version to provide a native Windows experience and asked whether it could be included in the main release. The maintainer said they would review it later and try to add it, but the transcript does not record a source URL or a completed review.
- Separately, the user warned that the linked experimental PR had been generated with a “build, verify, fix, repeat” workflow and could be poor quality. Successful automated build/test cycles are not a substitute for human code review, architecture review, platform testing and security review.
- The maintainer explicitly said not to use the GPUI version because it had not been tried yet. Treat it as unverified, not as a supported Windows frontend.
- Do not conflate the user's fork PR #2 (cache-location work) with the community WinUI 3 contribution.

The integration decision must identify the exact repository/branch/commit being reviewed. If the source cannot be identified, leave the evaluation blocked rather than inventing a candidate.
