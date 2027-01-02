# Fix common problems

Start with the log. Open the **Actions** tab, pick the failed run, and see which
step failed.

## The "Mint installation token" step fails

| What you see | Likely cause | What to do |
|--------------|--------------|------------|
| A 404 error | The app is not installed on this repository | [Install the app](app-setup.md#3-install-the-app) on it |
| A message that the client ID or private key is missing | The repository cannot see the secrets | Check the secret names, and that this repository has access to them |
| An error about the key or a JSON web token | The key is wrong or incomplete | Save the whole `.pem` file again, with the `BEGIN` and `END` lines |

## The "Run release-please" step fails

| What you see | Likely cause | What to do |
|--------------|--------------|------------|
| A 403 error, or "Resource not accessible by integration" | The app lacks a permission | Check the [permissions list](app-setup.md#1-register-the-app). After a change, an owner must accept it on the app's installation page. |
| An error about a missing config or manifest file | The file is not on the target branch, or has another name | Merge both files, or set `config-file` and `manifest-file` |
| An error when a release changes a workflow file | The app lacks the Workflows permission | Add it to the app, then accept the change |

## The run passes, but there is no release pull request

Check these in order:

1. Is there a `fix:` or `feat:` commit since the last release? Other types, such
   as `chore:`, may not open a release pull request.
2. Is `skip-github-pull-request` on? If so, turn it off.
3. Does the log say "There are untagged, merged release PRs outstanding"? Find
   the merged pull request with the `autorelease: pending` label. If it has been
   released, or you do not want to release it, remove the label. Then run the
   workflow again.

## I merged the release pull request, but there is no release

1. Did the workflow run after the merge? If not, check that `on.push.branches`
   lists your branch.
2. Does the merged pull request have the `autorelease: pending` label? Without
   it, release-please skips the pull request. Add the label and run the workflow
   again.
3. Is `skip-github-release` or `skip-labeling` on? If so, turn it off.

## The changelog lists old changes again

release-please could not find your last release. Check that:

- The version in `.release-please-manifest.json` matches your latest tag.
- Your tag style matches the config. For tags like `v1.2.0`, set
  `include-component-in-tag` to `false` in the config file.

## A setting does nothing

The `path` and `include-component-in-tag` inputs have no effect. Set them in the
[config file](inputs-and-outputs.md#inputs-that-have-no-effect).

## A later job does not run

- Compare outputs with text: `== 'true'`.
- For packages in folders, use `releases_created`, `paths_released` and
  `all_outputs`. See
  [Release many packages from one repository](monorepos.md).

## The workflow is not allowed to run

Your organization may limit which actions and workflows you can use. Ask an owner
to allow Release Mate, or
[keep your own copy](workflow-or-action.md#keep-your-own-copy-of-the-workflow).

## Get more help

[Open an issue](https://github.com/release-mate/action/issues/new/choose). Include
the error, but never include your private key.

For security problems, follow the [security policy](../SECURITY.md) instead.
