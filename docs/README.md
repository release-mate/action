# User guides

Release Mate runs [release-please](https://github.com/googleapis/release-please)
for you. It uses a GitHub App token that lasts about an hour, so you do not need
a personal access token (PAT).

## Start here

1. [Set up the GitHub App](app-setup.md). An organization owner does this once.
2. [Add Release Mate to a repository](getting-started.md). Do this for each
   repository you want to release.
3. [Make a release](making-releases.md). This is the day-to-day guide.

## Do more

- [Choose the workflow or the action](workflow-or-action.md)
- [Run steps after a release](after-a-release.md)
- [Release many packages from one repository](monorepos.md)
- [Move from a PAT](move-from-a-pat.md)

## Look things up

- [Inputs and outputs](inputs-and-outputs.md)
- [Fix common problems](troubleshooting.md)
- [Check that a release is real](verify-a-release.md)

## Learn how it works

- [Design](design.md)
- [Security assessment](security-assessment.md)
- [Dependencies](dependencies.md)
- [How we handle secrets](secrets.md)
- [How we handle security findings](security-checks.md)
