# Make a release

You make a release by merging a pull request. Release Mate does the rest.

## How it works

1. You merge changes into `main`.
2. Release Mate opens a release pull request. It has the next version number and
   the changelog.
3. As you merge more changes, Release Mate updates the same pull request.
4. When you are ready, you merge the release pull request.
5. Release Mate tags the commit and creates a GitHub Release.

Nothing is released until you merge the release pull request.

## Write commit messages that count

release-please reads your commit messages to choose the next version. They must
follow [Conventional Commits](https://www.conventionalcommits.org/).

| Commit message | What it means | Version change |
|----------------|---------------|----------------|
| `fix: Stop crash on empty file` | A bug fix | `1.2.0` to `1.2.1` |
| `feat: Add dark mode` | A new feature | `1.2.0` to `1.3.0` |
| `feat!: Remove old API` | A breaking change | `1.2.0` to `2.0.0` |

The `!` marks a breaking change. You can use it with any type.

Types such as `chore:` and `ci:` do not open a release pull request by
themselves.

If you squash pull requests, check the final commit message when you merge. That
is the one release-please reads.

## Choose the version yourself

Add `Release-As` to the body of a commit on `main`:

```bash
git commit --allow-empty -m "chore: Release 2.0.0" -m "Release-As: 2.0.0"
```

The release pull request then uses that version.

## Fix a changelog entry

If you squash merge, you can fix an entry before the release:

1. Open the pull request that has the wrong message. It must be merged already.
2. Edit its description and add this block:

   ```text
   BEGIN_COMMIT_OVERRIDE
   fix: The correct message
   END_COMMIT_OVERRIDE
   ```

3. Run the release workflow again.

Do not edit the changelog in the release pull request by hand. Your edits are
lost the next time Release Mate updates it.

## Next step

[Run steps after a release](after-a-release.md), such as publishing a package.
