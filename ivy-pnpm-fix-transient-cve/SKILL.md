---
name: ivy-pnpm-fix-transient-cve
description: 'Check ivy pnpm repositories for open CVEs in transient dependencies on main, release/12, and release/10 worktrees, apply safe audit fixes, validate results, and open PRs only when real dependency changes are introduced.'
argument-hint: 'Optional: run on all default ivy pnpm repos or a provided subset of absolute repo paths'
---

# Ivy PNPM Transient CVE Fix

## When To Use
- You need to scan ivy pnpm repositories for vulnerable transient dependencies that Renovate may not auto-upgrade.
- You need to scan ivy pnpm repositories on `main`, `release/12`, or `release/10` worktrees.
- You want a repeatable, low-risk flow that preserves local work and only proposes focused dependency updates.
- You need standardized per-repo reporting and PR creation when fixes are applied.

## Repositories
Each repository has a branch-based working directory structure.

Default `main` repositories are checked out directly under `dev/`:
- `/Users/lli/GitWorkspace/dev/case-map-editor/`
- `/Users/lli/GitWorkspace/dev/cms-editor/`
- `/Users/lli/GitWorkspace/dev/database-editor/`
- `/Users/lli/GitWorkspace/dev/dataclass-editor/`
- `/Users/lli/GitWorkspace/dev/form-editor/`
- `/Users/lli/GitWorkspace/dev/persistence-editor/`
- `/Users/lli/GitWorkspace/dev/process-editor/`
- `/Users/lli/GitWorkspace/dev/primefaces-themes/`
- `/Users/lli/GitWorkspace/dev/restclient-editor/`
- `/Users/lli/GitWorkspace/dev/role-editor/`
- `/Users/lli/GitWorkspace/dev/ui-components/`
- `/Users/lli/GitWorkspace/dev/user-editor/`
- `/Users/lli/GitWorkspace/dev/variable-editor/`
- `/Users/lli/GitWorkspace/dev/vscode-designer/`
- `/Users/lli/GitWorkspace/dev/webservice-editor/`
- `/Users/lli/GitWorkspace/dev/monaco-yaml-ivy/`
- `/Users/lli/GitWorkspace/dev/swagger-ui-ivy/`
- `/Users/lli/GitWorkspace/dev/dev.axonivy.com/frontend/`
- `/Users/lli/GitWorkspace/dev/market.axonivy.com/frontend/`

Default `release/12` repositories currently available under `r12/` are:
- `/Users/lli/GitWorkspace/r12/dataclass-editor/`
- `/Users/lli/GitWorkspace/r12/form-editor/`
- `/Users/lli/GitWorkspace/r12/primefaces-themes/`
- `/Users/lli/GitWorkspace/r12/process-editor/`
- `/Users/lli/GitWorkspace/r12/ui-components/`
- `/Users/lli/GitWorkspace/r12/variable-editor/`
- `/Users/lli/GitWorkspace/r12/neo/`

Default `release/10` repositories currently available under `r10/` are:
- `/Users/lli/GitWorkspace/r10/primefaces-themes/`
- `/Users/lli/GitWorkspace/r10/process-editor/`

If the user supplies additional repository paths and a target branch-specific working directory is missing, skip that repository and report it as `not found`.

## Preconditions
1. `git`, `pnpm`, and `gh` are available in the shell.
2. The user has network access for `git pull` and dependency resolution.
3. The user has network access for PR creation.
4. The user confirms how to handle dirty worktrees before any revert/discard action.

## Audit Count Rules
- Use repo-scoped commands for all `pnpm` operations: `pnpm -C <repo-dir> ...`.
- When reporting CVE counts from `pnpm audit --json`, sum the numeric values in `metadata.vulnerabilities`.
- Do not report `n/a` if the JSON output is available and the vulnerability counts can be derived from it.
- If post-fix advisories remain, capture both the count and the remaining advisory details (CVE or GitHub advisory ID plus affected package).

## Procedure
Run the following for each target repository's branch-specific working directory.

1. Enter the branch working directory (e.g., `/Users/lli/GitWorkspace/dev/ui-components/` for `main` or `/Users/lli/GitWorkspace/r12/ui-components/` for `release/12`).
   - Confirm this is a valid git repository with `git status`.
  - Determine the intended base branch from the working-directory context.
  - For repositories under `dev/`, the intended branch is `main`.
  - For repositories under `r12/`, the intended branch is `release/12`.
  - For repositories under `r10/`, the intended branch is `release/10`.
   - Verify the current branch matches the intended base branch before continuing. Do not use some other currently checked out feature branch just because it is active.
   - If the current branch does not match the intended base branch and the worktree is clean, switch to the intended base branch first.
   - If the current branch does not match and switching branches is blocked by local changes, stop and ask the user how to handle them.
   - If the folder doesn't exist or isn't a git repo, skip that repository and report it.
2. Check for uncommitted changes before branch sync.
	- If the worktree is clean: continue.
	- If the worktree is dirty: stop and ask the user whether to keep, stash, or discard changes.
	- If the user approves discarding only known remediation side effects, revert only the specific approved files instead of resetting the whole worktree.
	- Never discard or revert local changes without explicit user approval.

3. Sync latest baseline.
   - Confirm again that the current branch is the intended base branch for the working-directory context.
   - Pull latest changes from remote with fast-forward only: `git pull --ff-only`.
4. Baseline install and vulnerability scan.
	- Run `pnpm -C <repo-dir> install`.
	- Run `pnpm -C <repo-dir> audit --json` and record current findings.

5. Apply automated remediation attempt.
  - Run `pnpm -C <repo-dir> audit --fix=update`.

6. Re-scan vulnerabilities.
	- Run `pnpm -C <repo-dir> audit --json` again.
	- Compare with baseline to determine whether CVEs were reduced or removed.

7. Inspect resulting file changes.
	- Keep only dependency-related files required for the fix (for example lockfiles and package manifests).
  - Revert any `package.json` changes introduced by `pnpm audit --fix=update` when they only remove `workspace:` versions, since those changes are not needed.
  - Revert any `pnpm-workspace.yaml` changes introduced by `pnpm audit --fix=update` that add fixed packages to `minimumReleaseAgeExclude`, since the default release age should be sufficient.
  - After any such reverts, rerun `pnpm -C <repo-dir> install` so the lockfile is updated to match the final manifest state.
	- Exclude unrelated edits from the change set.

8. Create branch and PR when there are meaningful updates.
   - If no relevant changes exist, do not open a branch/PR.
   - If relevant changes exist (within the branch-specific working directory):
     - Create a new branch named like `chore/pnpm-audit-fix-transient-cve-<branch-token>-<date>`.
      - Use `main`, `release-12`, or `release-10` as the `<branch-token>` so branch names stay unique across worktrees.
      - Commit with a clear message describing audit-driven dependency updates.
      - Push branch and open one draft PR per repository working directory:
        - `git push -u origin <branch-name>`
        - Detect the current branch from the folder context (for example `main` for repositories under `dev/`, `release/12` for repositories under `r12/`, or `release/10` for repositories under `r10/`).
        - `gh pr create --draft --base <current-branch> --head <branch-name> --title "chore: pnpm audit fix transient CVEs" --body "<summary>"`
      - After the PR is created successfully, switch back to the default branch for that working directory and delete the temporary local branch:
        - `git checkout <current-branch>`
        - `git branch -d <branch-name>`
      - Verify the PR body before finishing so the reported audit counts are concrete and not `n/a`.
      - In the PR description, include:
        - baseline audit status
        - final audit status
        - files changed
        - any remaining unresolved CVEs
      - Format unresolved items as an indented sub-list, for example:

```md
## Summary
- Baseline audit status: 13 CVEs
- Final audit status: 1 CVE
- Files changed: pnpm-lock.yaml
- Remaining unresolved CVEs:
  - CVE-2026-34601: @xmldom/xmldom
```

## Decision Points
- Branch folder missing or not a git repo: skip that repository and report it.
- Dirty worktree detected: require explicit user decision before any destructive action.
- Branch-specific working directory is present but not on the expected branch: switch only if the worktree is clean; otherwise stop and ask the user how to handle local changes.
- No dependency change after fix: report only, skip branch and PR.

## Completion Criteria
- Every target repository has:
  - pre-fix audit result
  - post-fix audit result
  - change status (`no-change` or `changes-ready`)
  - PR link when changes were published
- Any repositories blocked by dirty worktrees are clearly listed with the pending user decision.
- Any repositories without the requested branch-specific working directory are clearly listed as skipped.

## Output Format
Return a compact table with one row per repository and these columns:
- repository (with branch suffix, for example `ui-components-main`, `ui-components-12`, or `process-editor-10`)
- git status (valid repo / not found / error)
- dirty worktree handled (yes/no + action)
- pre-fix CVE count
- post-fix CVE count
- changes detected (yes/no)
- PR URL (or `n/a`)
- notes
