# Add Release Mate to a repository

This guide adds three files to your repository. When you are done, each push to
`main` keeps a release pull request up to date.

## Before you start

- Your organization has [set up the GitHub App](app-setup.md).
- The app is installed on this repository.
- This repository can use the `RELEASE_MATE_CLIENT_ID` and
  `RELEASE_MATE_PRIVATE_KEY` secrets.

## 1. Add the release-please config

Create `release-please-config.json` in the root of the repository:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "simple",
  "include-component-in-tag": false,
  "packages": {
    ".": {}
  }
}
```

- `release-type` says what kind of project this is. `simple` works for any
  project. Others, such as `node`, `python` and `go`, suit one language. See the
  [full list](https://github.com/googleapis/release-please#strategy-language-types-supported).
- `include-component-in-tag` set to `false` gives you tags like `v1.2.0`.
- `packages` lists what to release. `.` means the whole repository.

## 2. Add the version file

Create `.release-please-manifest.json` in the root of the repository. It holds
the current version. release-please updates it for you after this.

If you have released before, put in your latest version, without the `v`:

```json
{
  ".": "1.2.0"
}
```

If you have never released, leave it empty. release-please picks the first
version:

```json
{}
```

## 3. Add the workflow

Create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches: [main]

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

permissions: {}

jobs:
  release:
    uses: release-mate/action/.github/workflows/release-please.yml@v1
    secrets:
      client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
      app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
```

Change `main` if your default branch has another name.

`permissions: {}` is safe here. Release Mate uses the app's token, not the
default `GITHUB_TOKEN`. The `concurrency` block stops two releases running at
the same time.

## 4. Check that it works

1. Merge the three files into `main`.
2. Open the **Actions** tab and check that the **Release** run passes.
3. Merge a change with a commit message that starts with `fix:` or `feat:`.
4. Look for a new release pull request, opened by your app.

No pull request? See [Fix common problems](troubleshooting.md).

## Choose a version of Release Mate

| You write | You get |
|-----------|---------|
| `@v1` | The latest 1.x release. Updates reach you on their own. |
| `@v1.2.0` | That release. You choose when to update. |
| `@<full commit SHA>` | That exact code. This is the safest choice. |

From `v1.3.0` on, the tag for each release is locked, so it always points to the
same code. `v1` moves to each new 1.x release. Tags older than `v1.3.0` are not
locked.

GitHub also signs each locked release. To check one, run:

```bash
gh release verify v1.3.0 --repo release-mate/action
```

[Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot)
can keep tags and commit SHAs up to date for you.

## Next step

[Make a release](making-releases.md).
