# PR #6 — Commit-by-commit documentation

Source: [TDrive PR #6](https://github.com/silicon-valley-mafia/TDrive/pull/6)

## Inventory

GitHub reports 7 commits, 5 changed files, +36/-30. The PR commits endpoint returned exactly 7 unique commits, matching the metadata count. Every commit diff was retrieved and reviewed.

## 1. [2102dceba42b0d5c189d0c37bd1118b3504df5bc](https://github.com/silicon-valley-mafia/TDrive/commit/2102dceba42b0d5c189d0c37bd1118b3504df5bc)

**TEMP: probe the slow step of the canceled-enrollment test**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:02:47 UTC  
**Classification:** Temporary diagnostic / reverted

Adds temporary instrumentation to `frontend/e2e/biometric.spec.ts`: raises timeout to 90 seconds, records elapsed marks for saving the cleanup message, opening profile/menu/settings, changing language, reload and Activity review, and deliberately throws a `TEMP-TIMINGS` error containing the measurements. It is an experiment to isolate which UI step consumes the 15-second timeout, not a lasting test fix. Commit 3 later reverts this probe. **Status:** intentionally superseded/reverted by commit 3; no final product behavior changed. **Pros:** diagnostic timing evidence in CI. **Cons:** deliberately fails the test and increases runtime; must not remain in production CI.

## 2. [4d4b626ec8fa3e3bbfcdbb1d02f8897459c13b6d](https://github.com/silicon-valley-mafia/TDrive/commit/4d4b626ec8fa3e3bbfcdbb1d02f8897459c13b6d)

**TEMP: probe dropped Ctrl/Cmd+L presses in the path bar**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:03:44 UTC  
**Classification:** Temporary diagnostic / removed

Adds a new `frontend/e2e/zz-path-bar-probe.spec.ts` that repeats typed navigation 15 times, triggers Ctrl/Cmd+L after it, observes whether the field opens and remains open, and reports focus/overlay state for failures. It deliberately throws a `TEMP-PATHBAR` diagnostic at completion. Commit 5 deletes the probe after diagnosis. **Status:** temporary and removed; no product fix. **Pros:** reproducible signal for intermittent keyboard event loss. **Cons:** intentionally failing, slow exploratory test; not part of lasting regression suite.

## 3. [2936906f9c314833f81a89b7da2c45562b505a02](https://github.com/silicon-valley-mafia/TDrive/commit/2936906f9c314833f81a89b7da2c45562b505a02)

**Revert TEMP biometric probe**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:13:27 UTC  
**Classification:** Revert / test cleanup

Reverts the timing instrumentation from commit 1 in `frontend/e2e/biometric.spec.ts`: removes extended timeout, clock marks, counts and forced diagnostic exception, restoring the original behavior. **Root cause:** the probe was temporary, and its diagnostic measurement is no longer required. **Status:** successful cleanup of diagnostic-only change; does not fix the underlying timeout. **Pros:** restores a normal test that can pass. **Cons:** diagnostic timing details are retained only in CI evidence/commit history.

## 4. [ab2e014fb2acd5ba450243fff05a2e2e8fe59842](https://github.com/silicon-valley-mafia/TDrive/commit/ab2e014fb2acd5ba450243fff05a2e2e8fe59842)

**e2e: stop two tests from timing out or racing on slow runners**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:13:41 UTC  
**Classification:** Bug fix / E2E stability

Changes two existing Playwright tests. In `frontend/e2e/biometric.spec.ts`, selects the Settings menu item using keyboard `press('Enter')` because a persistent cleanup-error toast could visually cover the menu item; the pointer click waited 5.5 seconds on WebKit and 8.1 seconds on Chromium and pushed the test beyond its 15-second limit. In `frontend/e2e/path-bar.spec.ts`, wraps the second Ctrl/Cmd+L attempt after typed navigation in `expect(...).toPass({timeout:5000})`, retrying only if the field is still absent and checking the value with a 1-second local timeout. This preserves the assertions while tolerating one dropped shortcut press immediately after folder transition. **Status:** fixed in test synchronization/input strategy; no application runtime behavior was changed. **Pros:** avoids hit-testing through transient toast and reduces timing flakiness on slow runners. **Cons:** bounded retry can hide an intermittent first keypress drop from the test; it validates eventual field opening, not exactly one keypress.

## 5. [e8f123dbfa1e3d39754058629803a7f5b6e32206](https://github.com/silicon-valley-mafia/TDrive/commit/e8f123dbfa1e3d39754058629803a7f5b6e32206)

**Remove TEMP path-bar probe**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:13:49 UTC  
**Classification:** Temporary probe removal

Deletes `frontend/e2e/zz-path-bar-probe.spec.ts` added by commit 2. Removes the 15-iteration experiment and its deliberate failure. **Status:** cleanup complete; no behavior change. **Pros:** removes deliberately failing exploratory test from suite. **Cons:** detailed reproduction is no longer continuously exercised.

## 6. [ed104b729df87b00e8f4bd1149ef3343ec190d6c](https://github.com/silicon-valley-mafia/TDrive/commit/ed104b729df87b00e8f4bd1149ef3343ec190d6c)

**TEMP: resolve the x/net security bump on the CI runner**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:38:35 UTC  
**Classification:** Temporary CI instrumentation / dependency investigation

Adds a temporary step in `.github/workflows/ci.yml` which runs `go get golang.org/x/net@v0.64.0`, `go mod tidy`, prints the resulting `go.mod`/`go.sum` diff and exits with status 1. The forced failure is intentional: it is a CI-runner mechanism to calculate and expose the exact dependency changes without a local Go toolchain. Commit 7 removes this step and commits the generated module changes. **Status:** intentionally temporary and removed; it is not a lasting CI fix. **Pros:** obtains reproducible dependency resolution/checksums in the validation environment. **Cons:** intentionally turns that workflow run red; must be removed before final validation. No security remediation by this commit alone.

## 7. [f326ed332eb84fd7de4fc7455a11306ffc729b96](https://github.com/silicon-valley-mafia/TDrive/commit/f326ed332eb84fd7de4fc7455a11306ffc729b96)

**deps: fix GO-2026-7051 and GO-2026-7052 (Go 1.26.12, x/net v0.64.0)**  
Author: svm-mcp-reserve[bot] · Date: 2026-12-12 11:42:06 UTC  
**Classification:** Security / dependency update

Removes the temporary dependency-probe workflow step from `.github/workflows/ci.yml`; updates Go version from 1.26.11 to 1.26.12 in `go.mod` and `TESTING.md`; updates `golang.org/x/net` from v0.60.0 to v0.64.0 and the associated `x/crypto`, `x/sync`, `x/sys`, `x/term`, `x/text`, `x/mod`, and `x/tools` dependencies and `go.sum` checksums. Commit message states govulncheck reports GO-2026-7051 in `net/http` and GO-2026-7052 in `golang.org/x/net`; it identifies the newer Go and x/net versions as fixes. The PR body says the exact go.mod/go.sum changes were generated by `go get ... && go mod tidy` on CI, and that the same module update is present in PRs #2, #3 and #4. **Status:** the repository update is committed; the final PR CI run 48970023631 is recorded as successful, including static/vulnerability analysis, WebKit/browser contracts and all platform builds. The audit did not independently run govulncheck. **Pros:** closes reported vulnerable dependency exposure, records checksums, updates Go toolchain floor. **Cons:** dependency family is upgraded together and may include upstream API/behavior changes; compatibility relies on CI coverage. The change duplicates the same module update in related PRs, so merge conflict/redundancy must be managed consistently.
