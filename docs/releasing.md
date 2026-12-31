# Branches and releases

## Branches

| Branch | Purpose | Changes come from |
| --- | --- | --- |
| `main` | Released code. Protected by a ruleset. | Pull requests from `develop` or `hot-fix` only |
| `develop` | New features and other development | Topic branches, and `hot-fix` |
| `hot-fix` | Fixes for reported bugs only. Each commit names its issue | Commits that the maintainer makes directly on it, and fast-forwards to `main` |

Nothing is ever merged into `hot-fix`, not even `main`. That keeps unreleased features out of a patch release. The `branch-policy` check rejects pull requests into `hot-fix`, and rejects a `hot-fix` release that contains a merge commit or a commit made on `develop`.

The title of each commit on `hot-fix` names the bug it fixes:

```text
Fix the crash on empty input (#12)
```

`branch-policy` reads these titles when `hot-fix` is released. Each `#<number>` must be an issue in this repository, not a pull request, with the `bug` label. The bug report form adds that label. Only a [security fix](#fix-a-security-vulnerability) names an advisory instead.

If a commit with a missing or wrong number is already on `hot-fix`, you cannot change its title, because the ruleset does not allow a force push. Add a line to the description of the release pull request instead, with the commit and the right issue:

```text
1a2b3c4 #12
```

Write one line for each commit, and nothing else on that line. It replaces every number in the title, and `branch-policy` checks it in the same way. The check runs again when you save the description.

All pull requests use a merge commit. Squash and rebase merges are turned off, because `develop` and `hot-fix` live on after each merge and need to share history with `main`.

Never delete `develop` or `hot-fix` after merging them.

With GitHub Free, rulesets work only in public repositories. While the repository is private, GitHub does not protect these branches: a pull request can be merged when its checks fail, and anyone with write access can push to `main`. Follow the rules anyway, and look at the checks before you merge.

## Version numbers

Versions are `<major>.<minor>.<patch>`, and the tag has the same name, for example `1.4.2`.

| Release | Change | Example from `1.4.2` |
| --- | --- | --- |
| Breaks compatibility | major + 1, minor and patch become 0 | `2.0.0` |
| New features, still compatible | minor + 1, patch becomes 0 | `1.5.0` |
| Only `hot-fix` was merged since the last release | patch + 1 | `1.4.3` |

The first release is `0.1.0`, or `1.0.0` if you select **breaking**.

## Make a release

1. Before a `develop` release, bring in any fixes that wait on `hot-fix`. If there are none, this changes nothing.

   ```sh
   git fetch origin
   git switch develop
   git pull --ff-only
   git merge --no-ff origin/hot-fix
   git push origin develop
   ```

   Keep `--no-ff`. Without it, `branch-policy` cannot tell the fixes from work that was done on `develop`.

2. Open a pull request from `develop` or `hot-fix` into `main`, and merge it when the checks pass.
3. Right after the merge, fast-forward both branches to `main`. This needs no pull request, and does not wait for the release.

   ```sh
   git fetch origin
   git push origin origin/main:refs/heads/hot-fix
   git push origin origin/main:refs/heads/develop
   ```

   Git rejects a push that is not a fast-forward:

   - **`develop` is rejected** after a `hot-fix` release, when it has new work. Merge `hot-fix` into it with the commands from step 1.
   - **`hot-fix` is rejected** when it has fixes that are not in `main`, because step 1 was skipped. Leave it as it is, release those fixes, and then fast-forward it.

4. Go to **Actions → Release → Run workflow** on `main`. Select **breaking** if the release breaks compatibility. Leave **dry run** on to see the version first.
5. Run it again with **dry run** off. This creates the tag and the GitHub release.

The workflow works out the version with `scripts/next-version`.

## Fix a security vulnerability

Security advisories exist only in public repositories. While the repository is private, fix the problem like any other bug, with an issue.

Keep the problem private until the fixed version is out. Do not open an issue for it. This is the one case where a commit on `hot-fix` names no issue. Its title names the advisory instead, for example `Fix a path traversal in uploads (GHSA-xxxx-xxxx-xxxx)`.

1. In the **Security** tab, open the report and choose **Accept and open as draft**. If you found the problem yourself, create a draft security advisory. Reply to the reporter early, even if you cannot start yet.
2. In the advisory, choose **Start a temporary private fork**. Create a branch there from `hot-fix`, and fix the problem. CI does not run in this fork, so run `lint`, `test` and `build` on your machine. Put the advisory's ID in each commit title. Check it before you push in step 4, because the pull request description can add an issue but not an advisory.
3. Agree on a date with the reporter. Fill in the affected versions, the severity and the credits. Request a CVE if you want one.
4. On that date, push the fix commits from your machine directly to `hot-fix` in this repository. The fix is public from here on, so do the remaining steps without a break.
5. Release `hot-fix` as described above. `branch-policy` warns about each commit that names an advisory, because it cannot read drafts. Check that the ID is the right one. In the release notes, say that this is a security fix.
6. Add the fixed version to the advisory, then publish it. Publishing deletes the private fork.

Do not use **Merge pull request(s)** in the advisory. It skips the rules that protect the branch, and no status checks run.

These steps follow GitHub's guides on [managing reports](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/manage-vulnerability-reports), [private forks](https://docs.github.com/en/code-security/tutorials/fix-reported-vulnerabilities/collaborate-in-a-fork), [publishing an advisory](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/publish-repository-advisory) and [coordinated disclosure](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/coordinated-disclosure).
