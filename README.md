# Metis Actions

## Release workflow

Open **Actions → RELEASE → Run workflow** in the project you want to release. Use the source branch input (`commit-hash-branch`) to select the code to release. The project's workflow configures its release target, usually `master` or `main`.

| Input | Regular release | Hotfix release |
| --- | --- | --- |
| Source branch | `develop` | `hotfix/v18.1` |
| Release version | `19` | `18.1` |
| Next snapshot version | `20-SNAPSHOT` | Leave blank |

### Regular release

The release target must already be an ancestor of the source branch. If it has diverged, merge the release target into `develop` with a merge commit before starting the release. When resolving POM conflicts, keep the current `develop` snapshot version and preserve the changes from both branches.

The workflow advances the release target and creates the Git tag at the release commit. It then advances the source to the next snapshot commit, which descends from the release commit.

### Hotfix release

1. Create a branch with the `hotfix/` prefix from the current release target, apply the fix, and push the branch.
2. Run **Release** with the hotfix branch as the source and a new patch version, such as `18.1`. The branch prefix selects hotfix mode. The workflow skips the snapshot bump.
3. After the draft release is created, the workflow opens or reuses a pull request from the release target into `develop`. The workflow requests auto-merge with a merge commit. GitHub merges it once the required reviews and checks pass. If the PR has conflicts, merge the release target into a branch based on `develop`, resolve the conflicts while keeping `develop`'s snapshot version, and open a replacement PR from that branch. Use **Create a merge commit** or run `gh pr merge <PR URL> --merge --auto` for the replacement PR.

The project must allow auto-merge and merge commits. Configure required reviews and checks on `develop` if GitHub should wait for them before merging. If `develop` requires a merge queue, the queue controls the merge method. The release token (`METIS_PERSONAL_ACCESS_TOKEN`) needs permission to open and merge pull requests. If the Git push succeeds but the back-merge step fails, open the PR or enable auto-merge on the existing PR manually. The release tag already exists at that point.

### Adopting hotfix releases in a project

Update the project's reusable workflow pin to a commit containing this change. In the project's `workflow_dispatch` form, describe the `hotfix/` source branch convention and make the next snapshot version optional. Continue passing both fields to the shared workflow. A next snapshot version is required for regular releases.
