# Contributing

Thank you for helping. This page explains how to report a problem, suggest a change and send a pull request.

## Report a bug

Search the existing issues first. If yours is new, open an issue with the bug report form. Include the version, the steps to reproduce it, and what you expected to happen.

For security problems, follow [SECURITY.md](SECURITY.md) instead.

## Suggest a feature

Open an issue with the feature request form **before** you write any code. Features add long-term maintenance work, so we agree on the idea first. A pull request for a feature that nobody has discussed may be closed.

Small fixes, such as typos and clear bugs, can go straight to a pull request against `develop`. Fixes on `hot-fix` need an issue.

## Set up and test

```sh
./scripts/setup   # install dependencies
./scripts/lint    # check style and common mistakes
./scripts/test    # run the tests
./scripts/build   # build the project
```

CI runs these same four scripts, so a change that passes on your machine should pass there too.

## Send a pull request

1. Create a branch from `hot-fix` for a bug fix that has an issue, or from `develop` for anything else. Open the pull request against that same branch, not `main`.
2. Keep the pull request to one topic.
3. Add or update tests when behavior changes.
4. Update the documentation when users will notice the change.
5. Run the four scripts above.
6. Describe what changed and why, and link the issue.

Pull requests are merged with a merge commit. See [docs/releasing.md](docs/releasing.md) for the branches and version numbers.

You may use AI tools. You must understand the change and be able to explain it in your own words.

## License of contributions

Contributions are accepted under the [MIT license](LICENSE), the same as this project.
