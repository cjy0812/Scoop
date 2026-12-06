# Plan: Per-app external install paths

> Status: Investigation / implementation plan. This file is the authoritative checklist for PR #1.
> Scope: `app_paths` routing for installed application directories. No production deployment and no changes to upstream `master`.

## 0. Repository and delivery baseline

- [x] Confirm this repository is a fork of `ScoopInstaller/Scoop`.
  - Evidence: GitHub repository metadata reports `fork: true`, parent `ScoopInstaller/Scoop`.
- [x] Confirm PR direction.
  - Evidence: PR #1 head `cjy0812:feature/per-app-library-routing`, base `cjy0812/Scoop:master`.
- [x] Retrieve the complete PR diff and discussion.
  - Evidence: 4 changed files: `lib/core.ps1`, `lib/install.ps1`, `libexec/scoop-config.ps1`, `test/Scoop-Core.Tests.ps1`.
- [x] Identify the inherited CI workflow and test entry point.
  - Evidence: `.github/workflows/ci.yml`; `test/bin/test.ps1`.
- [ ] Resolve why no PR workflow run/check/status exists for the current head.
  - Evidence required: a GitHub Actions run for the PR head, or a documented repository-level reason that prevents it.

## 1. Configuration and path-routing contract

- [ ] Define `app_paths` as a JSON object mapping exact app names to absolute target directories.
- [ ] Confirm configuration loading uses Scoop's existing `get_config APP_PATHS` path and accepts the actual object type returned by `load_cfg`.
- [ ] Define whether user and global installs use separate mappings or the same app-name mapping; do not silently route both scopes to one location without an explicit contract.
- [ ] Validate empty, relative, malformed, root, drive-root, UNC, trailing-separator, case-variant, and duplicate/overlapping paths.
- [ ] Preserve Scoop's canonical `apps/<app>` path by using a directory junction only where the configured mapping applies.
- [ ] Refuse to overwrite non-empty existing app data or an existing junction pointing somewhere else.
- [ ] Ensure an existing configured target is not silently adopted if it contains data; define an explicit safe migration/adoption policy if needed.

## 2. Application lifecycle and failure handling

### Audit findings on the current implementation (must resolve before acceptance)

- [ ] **Drive-root normalization defect:** the current implementation applies `.TrimEnd('\\')` to normalized paths. A configured target such as `D:\\` becomes `D:`, which is drive-relative rather than the drive root. Preserve filesystem roots during normalization and add a regression test.
- [ ] **User/global collision:** `Get-AppInstallPath` currently keys only by app name and ignores `$global`. A user install and a global install of the same app can therefore resolve to the same external target. Define and implement scope-aware mapping or explicitly reject ambiguous dual-scope routing.
- [ ] **Lifecycle deletion boundary:** uninstall and cleanup contain existing recursive deletion operations around `appdir`. Verify on both supported PowerShell shells that removing the routed app root removes only the junction and never traverses/deletes unrelated external target data. Add regression tests with sentinel files outside version directories.
- [ ] **Failure atomicity:** the current initializer can remove an empty canonical app directory before target validation/junction creation completes. Reorder validation and mutation so failures leave the original layout intact, or prove the empty directory is safely restored.
- [ ] **Target validation coverage:** add tests for drive roots, UNC paths, malformed values, non-empty targets, conflicting/broken junctions, parent/child overlap, inaccessible/missing volumes, and global/local scope.


- [ ] Install: create/verify routing before creating the version directory; verify failed setup does not delete or move user data.
- [ ] Update: verify version switching and the `current` junction continue to work through the routed app directory.
- [ ] Reset: verify reset removes only version/current links and does not remove the external app root or unrelated files.
- [ ] Uninstall: verify uninstall removes the app routing junction without recursively deleting external target data.
- [ ] Failed install/retry: verify reruns are idempotent and recover safely from partially created target directories or junctions.
- [ ] Global install: verify the global root is used and user/global installations cannot collide.
- [ ] Missing external volume / inaccessible target: fail with a clear error and preserve existing data.
- [ ] Path safety: reject targets equal to, inside, or parent of Scoop's apps root; assess cross-drive and UNC behavior on Windows.

## 3. GitHub Actions and validation

- [x] Reuse the repository's existing CI; do not add a duplicate workflow or third-party Action.
  - Evidence: `.github/workflows/ci.yml` already runs on `pull_request` and `workflow_dispatch`, on `windows-latest`, with `powershell` and `pwsh` shells.
- [x] Reuse the official test entry point `./test/bin/test.ps1`.
- [ ] Confirm the workflow is enabled and can run for this fork/PR.
- [ ] Obtain successful CI results for both existing shell matrix jobs.
- [ ] Add focused tests for all routing and lifecycle cases above, using the repository's existing Pester conventions.
- [ ] Ensure test cleanup removes only temporary test directories and never follows a junction into external data.
- [ ] Record run URLs, job names, and pass/fail summaries in the PR.

## 4. Code review and PR hygiene

- [ ] Review all changed lines for PowerShell 5.1 compatibility and existing Scoop conventions.
- [ ] Review configuration naming/documentation and whether a user-facing command/help change is needed.
- [ ] Review all path operations for junction traversal/deletion hazards.
- [ ] Review PR comments, inline review threads, and unresolved findings.
- [ ] Update PR body with a collapsible section identifying AI-generated content.
- [ ] Ensure PR summary, tests, and actual workflow results agree.
- [ ] Consider commit cleanup only if it can be done safely with a lease and without unnecessary CI churn.

## 5. Acceptance and delivery gates

The PR is ready for handoff only when all of the following are true:

1. The behavior contract is documented and matches the implementation.
2. Install/update/reset/uninstall/failure/global/missing-volume cases have automated coverage.
3. Existing CI matrix jobs for both `powershell` and `pwsh` pass on the final head SHA.
4. Static review finds no unresolved data-loss, junction traversal, compatibility, or lifecycle issue.
5. PR comments and review threads are checked and all actionable findings are resolved.
6. PR description accurately reports the final diff and validation evidence.

**Merge/deploy policy:** this work remains in the fork PR. No production deployment, no release workflow, and no merge is performed as part of this task. Any merge into the upstream project requires a separate explicit decision by the repository owner.
