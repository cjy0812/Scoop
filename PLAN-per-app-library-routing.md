# Plan: Per-app external install paths

> Status: Implementation in progress; CI and runtime validation blocked. This file is the authoritative checklist for PR #1.
> Scope: `app_paths` routing for installed application directories. No production deployment and no changes to upstream `master`.

## 0. Repository and delivery baseline

- [x] Confirm this repository is a fork of `ScoopInstaller/Scoop`.
  - Evidence: GitHub repository metadata reports `fork: true`, parent `ScoopInstaller/Scoop`.
- [x] Confirm PR direction.
  - Evidence: PR #1 head `cjy0812:feature/per-app-library-routing`, base `cjy0812/Scoop:master`.
- [x] Retrieve the complete PR diff and discussion.
  - Evidence: current PR diff contains 6 files: this plan, `lib/core.ps1`, `lib/install.ps1`, `libexec/scoop-config.ps1`, `libexec/scoop-uninstall.ps1`, `test/Scoop-Core.Tests.ps1`.
- [x] Identify the inherited CI workflow and test entry point.
  - Evidence: `.github/workflows/ci.yml`; `test/bin/test.ps1`.
- [x] Identify the likely CI blocker from official GitHub documentation.
  - Evidence: this repository is a fork; GitHub documents that workflows do not run in forked repositories until Actions are enabled in the fork's Actions tab. [Official event documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).
- [ ] Enable Actions in the fork and obtain approval/run evidence.
  - Limitation: current connector can read workflow files and run status, but cannot change the repository Actions enablement setting or dispatch a workflow. A repository owner must enable Actions in the fork's Actions tab.

## 1. Configuration and path-routing contract

- [x] Define `app_paths` as a JSON object mapping app names to absolute target directories; string entries are user-only legacy form, nested `user`/`global` entries are scope-specific.
- [ ] Confirm configuration loading uses Scoop's existing `get_config APP_PATHS` path and accepts the actual object type returned by `load_cfg`.
- [x] Define separate user/global mappings; legacy string entries do not route global installs.
- [ ] Validate empty, relative, malformed, root, drive-root, UNC, trailing-separator, case-variant, and duplicate/overlapping paths.
- [x] Preserve Scoop's canonical `apps/<app>` path by using Scoop's existing `New-DirectoryJunction` compatibility helper.
- [ ] Refuse to overwrite non-empty existing app data or an existing junction pointing somewhere else.
- [ ] Ensure an existing configured target is not silently adopted if it contains data; define an explicit safe migration/adoption policy if needed.

## 2. Application lifecycle and failure handling

### Audit findings on the current implementation (must resolve before acceptance)
### Additional data-preservation blocker

- [ ] **External root cleanup policy:** Scoop's existing uninstall and cleanup loops enumerate every child under `appdir` and recursively remove entries other than `current` / the active version. With a routed external directory, an unrelated user-created file or folder at the external root can be mistaken for an old version and deleted. Decide on a safe policy (recommended: preserve the external target and all unknown root entries; remove only version directories proven to be Scoop-managed) and add sentinel-file regression tests for both uninstall and cleanup.


- [x] **Drive-root normalization implementation:** `Normalize-AppInstallPath` preserves filesystem roots and trims separators only below the root. A Windows regression test covers `D:\\` and a normal path. Runtime result remains pending CI.
- [x] **User/global collision implementation:** string mappings remain user-only for backward compatibility; object mappings can specify separate `user` and `global` targets. Tests cover selection; runtime result remains pending CI.
- [ ] **Lifecycle deletion boundary:** uninstall now uses non-recursive removal for an empty reparse-point app root and Scoop's `New-DirectoryJunction` helper for creation. This does not yet protect unrelated files encountered by the earlier old-version enumeration; cleanup behavior is also unproven. Preserve unknown external-root entries before acceptance.
- [x] **Failure atomicity implementation:** target validation occurs before replacing the canonical empty directory; failed junction creation restores the empty directory and removes only a newly created empty target. Runtime failure-injection tests remain pending.
- [ ] **Target validation coverage:** drive-root normalization and scope-selection tests added. UNC, malformed values, non-empty targets, conflicting/broken junctions, parent/child overlap, inaccessible/missing volumes, and lifecycle sentinel cases still need coverage.


- [ ] Install: create/verify routing before creating the version directory; verify failed setup does not delete or move user data.
- [ ] Update: verify version switching and the `current` junction continue to work through the routed app directory.
- [ ] Reset: verify reset removes only version/current links and does not remove the external app root or unrelated files.
- [ ] Uninstall: verify uninstall removes the app routing junction without recursively deleting external target data or treating unknown root entries as old versions.
- [ ] Failed install/retry: verify reruns are idempotent and recover safely from partially created target directories or junctions.
- [ ] Global install: verify the global root is used and user/global installations cannot collide.
- [ ] Missing external volume / inaccessible target: fail with a clear error and preserve existing data.
- [ ] Path safety: reject targets equal to, inside, or parent of Scoop's apps root; assess cross-drive and UNC behavior on Windows.

## 3. GitHub Actions and validation

- [x] Reuse the repository's existing CI; do not add a duplicate workflow or third-party Action.
  - Evidence: `.github/workflows/ci.yml` already runs on `pull_request` and `workflow_dispatch`, on `windows-latest`, with `powershell` and `pwsh` shells.
- [x] Reuse the official test entry point `./test/bin/test.ps1`.
- [ ] Confirm workflow enablement: repository contents expose `.github/workflows/ci.yml`, but the workflow API lookup returns 404 and no runs/checks/status exist. This does not prove whether Actions are disabled, approval-gated, or otherwise blocked.
- [ ] Obtain successful CI results for both existing shell matrix jobs.
- [ ] Add focused tests for all routing and lifecycle cases above, using the repository's existing Pester conventions.
- [ ] Ensure test cleanup removes only temporary test directories and never follows a junction into external data.
- [ ] Add uninstall/cleanup sentinel tests proving unknown external-root files and folders survive.
- [ ] Record run URLs, job names, and pass/fail summaries in the PR.

## 4. Code review and PR hygiene

- [ ] **PowerShell 5.1 junction-target compatibility:** current idempotency check reads `$existing.Target`; confirm that property is populated on Windows PowerShell 5.1. If not, replace it with a supported reparse-point target reader before accepting.
- [ ] Review all changed lines for PowerShell 5.1 compatibility and existing Scoop conventions.
- [ ] Review configuration naming/documentation and whether a user-facing command/help change is needed.
- [ ] Review all path operations for junction traversal/deletion hazards.
- [x] Review PR comments, inline review threads, and review submissions. Evidence: one CodeRabbit bot issue comment warns draft PRs are not automatically reviewed; zero inline review comments and zero submitted reviews. Manual review remains outstanding.
- [x] Update PR body with a collapsible AI-generated contribution disclosure.
- [x] PR body now explicitly states CI is not verified and lists unchecked acceptance gates.
- [ ] Commit cleanup not performed: branch has accumulated 13 commits from sequential file updates; history rewrite is deferred until CI/implementation stabilize to avoid more churn.

## 5. Acceptance and delivery gates

The PR is **not ready for handoff** until all of the following are true:

1. The behavior contract is documented and matches the implementation.
2. Install/update/reset/uninstall/failure/global/missing-volume cases have automated coverage.
3. Existing CI matrix jobs for both `powershell` and `pwsh` pass on the final head SHA.
4. Static review finds no unresolved data-loss, junction traversal, compatibility, or lifecycle issue.
5. PR comments and review threads are checked and all actionable findings are resolved.
6. PR description accurately reports the final diff and validation evidence.

**Merge/deploy policy:** this work remains in the fork PR. No production deployment, no release workflow, and no merge is performed as part of this task. Any merge into the upstream project requires a separate explicit decision by the repository owner.
