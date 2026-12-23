# Source 08 — Windows multi-instance isolation investigation

**Disposition: ALREADY_IMPLEMENTED (single-backend exclusion for one user data directory).**  
**Confidence: High for the default same-Windows-user path; medium for separate OS-profile behaviour because no three-instance Windows end-to-end run was performed.**  
**Upstream snapshot:** `jeetrex17/TDrive:master`, HEAD observed as `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.

## Exact scenario

The proposal asks whether three Windows TDrive instances can run concurrently under one Windows user, each signed into a different Telegram account, without sharing session/config/cache state. The community README explicitly says the maintainer declined multi-account parallel uploads. This investigation does not reopen that decision or propose account rotation.

## Current implementation

1. `backend/datadir/datadir.go` defaults desktop data to `os.UserConfigDir()/TDrive` and cache to `os.UserCacheDir()/TDrive`. On Windows these resolve to the current Windows profile's AppData and LocalAppData roots. `Set` and `SetCache` are internal path overrides; the package comments describe their use for mobile startup, not a desktop multi-profile UI.
2. `backend/processlock/lock.go` builds `backend.lock` under `datadir.Dir()` and locks a persistent `.guard` file. The guard is not unlinked on release, preventing inode replacement races. The package comment explicitly says one TDrive backend per user data directory.
3. `backend/processlock/lock_windows.go` uses Windows `LockFileEx` with an exclusive, fail-immediately lock. A second process using the same data directory receives `ErrAlreadyRunning`.
4. `internal/app/run.go` creates the GUI; the app startup path acquires `processlock.Acquire("gui")`. The architecture guide says GUI startup quits when acquisition fails. The CLI daemon also acquires the same lock; its startup refuses to run while the GUI owns the data directory, and the CLI client attaches to the existing daemon rather than creating a second engine.
5. `backend/auth/auth.go` places API credentials (`imp_config.json`) and the Telegram `session.json` under `datadir.Dir()`. The main database and other account state use the same data root. Thus a second same-profile process is blocked before it can concurrently use that state.
6. The cache is a separate root under `os.UserCacheDir()/TDrive`, not a per-account subdirectory under the data root. Under the default same-Windows-profile configuration it is shared by the would-be second instance, but the process lock prevents two backend owners from running concurrently against it.
7. A different Windows user profile naturally resolves different user config/cache directories and therefore a different lock, session and cache root. That is OS-user isolation, not a supported feature for three simultaneous instances inside one Windows user profile.
8. Changing `APPDATA` and `LOCALAPPDATA` per process could alter Go's resolved roots, but the product exposes no documented desktop profile selector or supported multi-instance launcher. Do not advertise environment-variable tricks as supported behaviour without an explicit product contract and Windows integration tests.

## Existing tests and documentation

- `backend/processlock/lock_test.go` tests one owner among 16 concurrent acquisitions, rejection of a second backend, stale metadata recovery, guard-inode stability and release ownership.
- `backend/datadir/datadir_test.go` tests default config/cache roots, independent overrides, private directories and cache cleanup.
- `docs/architecture/runtime-and-platforms.md` documents GUI and daemon as alternative owners guarded by the same process lock.
- `AGENTS.md` states the GUI and daemon are alternative owners, not independent concurrent engines.
- Windows-specific `LockFileEx` implementation is present, but no Windows GUI-level three-process / three-account end-to-end test was run in this audit.

## Outcome

The current product intentionally permits only one backend per user data directory. For the default Windows profile, a second GUI instance cannot start a second backend; it fails at lock acquisition rather than silently mixing credentials or account state. The GUI and daemon also cannot run concurrently against that same data directory. The lock is not a global machine-wide lock: separate OS user profiles have separate config/cache roots.

Therefore the investigation is answered by existing process isolation. There is no evidence that three concurrent TDrive instances for three Telegram accounts are a supported configuration under one Windows user. The maintainer's decision against multi-account parallel uploads remains in force.

**No new upstream issue is justified.** The existing lock, data-directory separation and architecture documentation already implement the safe single-backend boundary. If the product later wants first-class multiple profiles, that would require a separate, explicitly approved feature with independent data, cache, session, updater/log paths and Windows integration tests. It must not become an account-rotation or rate-limit workaround.

**No upstream issue, comment, PR, branch, commit or code was created or modified. This file is an investigation/disposition only.**  
**Prepared by ChatGPT (OpenAI).**
