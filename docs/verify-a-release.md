# Check that a release is real

You can check that a release came from this project and has not been changed.
This works for `v1.3.0` and later. Older releases are not signed.

You need the [GitHub CLI](https://cli.github.com/), signed in to GitHub.

## Check the signature

```bash
gh release verify v1.3.0 --repo release-mate/action
```

If the release is real, you see something like this:

```text
Resolved tag v1.3.0 to sha1:c3593ef7e87463f5ca18829791bebf677f361cf4
Loaded attestation from GitHub API
✓ Release v1.3.0 verified!
```

GitHub makes the signature when the release is published. It covers the tag and
the commit. Release Mate has no other files to download.

If the check fails, do not use the release. Tell us through the
[security policy](../SECURITY.md).

## Check who made it

```bash
gh release view v1.3.0 --repo release-mate/action --json author --jq .author.login
```

The answer should be:

```text
release-mate[bot]
```

That is this project's own GitHub App. It makes a release only after a
[maintainer](../MAINTAINERS.md) merges the release pull request. Do not trust a
release from anyone else.

The signature comes from GitHub, not from a key that we hold. The signer's name
in the certificate is `https://dotcom.releases.github.com`. The command above
checks this for you.

## Use the commit you checked

The first command prints the commit after `sha1:`. Pin that commit in your
workflow to be sure that you run the code you checked:

```yaml
uses: release-mate/action/.github/workflows/release-please.yml@c3593ef7e87463f5ca18829791bebf677f361cf4 # v1.3.0
```

`v1` is not a release, so you cannot check it this way. It moves to each new 1.x
release.
