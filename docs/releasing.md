# Branches and releases

## Branches

| Branch | Purpose | Changes come from |
| --- | --- | --- |
| `main` | Released code. Protected. | Pull requests from `develop` or `hot-fix` only |
| `develop` | New features and other development | Topic branches |
| `hot-fix` | Fixes for reported bugs only, each linked to an issue | Topic branches |

All pull requests use a merge commit. Squash and rebase merges are turned off, because `develop` and `hot-fix` live on after each merge and need to share history with `main`.

Never delete `develop` or `hot-fix` after merging them.

## Version numbers

Versions are `<major>.<minor>.<patch>`, and the tag has the same name, for example `1.4.2`.

| Release | Change | Example from `1.4.2` |
| --- | --- | --- |
| Breaks compatibility | major + 1, minor and patch become 0 | `2.0.0` |
| New features, still compatible | minor + 1, patch becomes 0 | `1.5.0` |
| Only `hot-fix` was merged since the last release | patch + 1 | `1.4.3` |

The first release is `0.1.0`, or `1.0.0` if you select **breaking**.

## Make a release

1. Open a pull request from `develop` or `hot-fix` into `main`, and merge it when the checks pass.
2. Go to **Actions → Release → Run workflow** on `main`. Select **breaking** if the release breaks compatibility. Leave **dry run** on to see the version first.
3. Run it again with **dry run** off. This creates the tag and the GitHub release.
4. Merge `main` back into both `develop` and `hot-fix` with pull requests, so that they start from the released code.

The workflow works out the version with `scripts/next-version`.
