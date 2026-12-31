# Instructions for coding agents

This file is for AI coding tools. People should start with [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Commands

| Task | Command |
| --- | --- |
| Install dependencies | `./scripts/setup` |
| Check style | `./scripts/lint` |
| Run tests | `./scripts/test` |
| Build | `./scripts/build` |

Run `lint`, `test` and `build` before you say that a change is done. Report failures with their output.

## Layout

TODO(template): List the main directories and what each one holds.

## Conventions

- Keep each change to one topic, and match the style of the code around it.
- Add or update tests when behavior changes. Never skip, delete or weaken a test to make it pass.
- Put build and test commands in `scripts/`, not in the workflow files.
- Pin GitHub Actions to an exact release tag, then run `gh actions-lock` and commit `.github/workflows/actions.lock`, which pins the commits. Never edit that file by hand.
- Work on `develop`. Use `hot-fix` only when the maintainer asks for a fix there. There, end each commit title with the number of the bug report, such as `(#12)`. Only the maintainer decides that a fix names a security advisory instead. Never merge anything into `hot-fix`, and never push to `main`. See [docs/releasing.md](docs/releasing.md).
- Merge with a merge commit. Do not squash or rebase.

## Ask first

- Adding a dependency
- Changing the license, the CI permissions or the release process
- Pushing, publishing or tagging

Never commit secrets, credentials or internal data.
