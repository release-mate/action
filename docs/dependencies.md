# Dependencies

This page explains how we choose, get and track the code we rely on.

## What we depend on

Two actions run in your workflow when you use Release Mate:

| Dependency | What it does |
|------------|--------------|
| [`actions/create-github-app-token`](https://github.com/actions/create-github-app-token) | Swaps the app's private key for a short-lived token |
| [`googleapis/release-please-action`](https://github.com/googleapis/release-please-action) | Opens release pull requests, and creates tags and releases |

Everything else is used only to work on this project. It does not run in your
workflow:

- The actions in our own workflows, under
  [`.github/workflows`](../.github/workflows)
- `check-jsonschema` and the Python packages it needs, listed in
  [`uv.lock`](../uv.lock)
- The command-line tools that [`bin/setup`](../bin/setup) installs

## How we choose them

Before we add a dependency, we check that:

- We need it, and cannot do the job simply without it.
- It is actively maintained and comes from a source we trust.
- Its license lets us use it.
- It has no known serious security problems.
- It needs no more access than the job calls for.

We take extra care with anything that sees the private key or the token.

## How we get them

Each kind is pinned, so that we get the same code every time:

| Kind | Where it comes from | How it is pinned |
|------|---------------------|------------------|
| Actions | GitHub | Full commit SHA, with the version in a comment |
| Python packages | PyPI, through uv | Version and hash in `uv.lock` |
| Command-line tools | GitHub Releases, through `bin/setup` | Version in `bin/setup`, and SHA-256 hash in [`bin/setup.shasums`](../bin/setup.shasums) |

`bin/setup` stops if a download does not match its hash.

CI also uses tools that come with GitHub's `ubuntu-latest` runner, such as `yq`
and `gh`. GitHub chooses those versions.

## How we track them

- **Updates:** Dependabot looks for new versions of actions and Python packages
  each week. It waits seven days before it suggests a new Python package
  version, so that a bad release can be pulled first.
- **Known problems:** Dependabot alerts us when a dependency it tracks has a
  known security problem.
- **New changes:** Dependency Review checks each pull request. It fails if the
  change adds a dependency with a known problem rated moderate or higher.
- **By hand:** Dependabot does not cover the tools in `bin/setup`. A maintainer
  updates the version and its hashes together. The uv version is also set in
  `.github/workflows/ci.yml`, so both must change.

Each update goes through a pull request and the normal CI checks.
