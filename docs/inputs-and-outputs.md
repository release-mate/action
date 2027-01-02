# Inputs and outputs

The reusable workflow and the composite action share the same settings, apart
from `runs-on`.

## Credentials

Both are required. Pass them under `secrets:` for the workflow, or under `with:`
for the action.

| Name | What it is |
|------|------------|
| `client-id` | The GitHub App's Client ID |
| `app-private-key` | The GitHub App's private key, in PEM format |

## Inputs

All inputs are optional. Pass them under `with:`.

| Name | Default | What it does |
|------|---------|--------------|
| `config-file` | `release-please-config.json` | Path to the release-please config |
| `manifest-file` | `.release-please-manifest.json` | Path to the version file |
| `target-branch` | The branch the workflow runs on | The branch to release from |
| `skip-github-release` | `false` | Opens release pull requests, but does not tag or release |
| `skip-github-pull-request` | `false` | Tags and releases merged release pull requests, but does not open new ones |
| `skip-labeling` | `false` | Does not label release pull requests. Read the warning below first. |
| `include-component-in-tag` | `false` | Has no effect. Set it in the config file instead. |
| `path` | Empty | Has no effect. List paths under `packages` in the config file instead. |
| `runs-on` | `ubuntu-latest` | The runner to use. Reusable workflow only. Read the warning below first. |

### Take care with `skip-labeling`

release-please uses the `autorelease: pending` label to find merged release pull
requests. Without the label, it does not tag or release them. Only turn
labels off if you add that label some other way.

### Take care with `runs-on`

The runner sees your app's private key and the token. Anyone who controls a
self-hosted runner could take them. Only use a runner you trust, or keep the
default, which GitHub hosts.

### Inputs that have no effect

Release Mate always uses a config file. When there is a config file,
release-please ignores the `path` and `include-component-in-tag` inputs. Use the
config file for both:

```json
{
  "include-component-in-tag": true,
  "packages": {
    "packages/api": {}
  }
}
```

If `include-component-in-tag` is not in the config file, release-please treats
it as `true`.

## Outputs

Every output is text. Compare with `'true'`, not `true`.

| Name | What it holds |
|------|---------------|
| `releases_created` | `true` if this run released anything, `false` if not |
| `release_created` | `true` if this run released the root package (`.`). Empty if not. |
| `tag_name` | The new tag for the root package, such as `v1.2.0`. Empty if it was not released. |
| `paths_released` | A JSON list of the paths released, such as `["."]`. `[]` if none. |
| `pr` | Details of the release pull request, as JSON. Empty if none was opened or updated. |
| `all_outputs` | Everything release-please returned, as one JSON object. Use it to get the tag or version of each package. |

If a run opens more than one pull request, `pr` holds only the first.

With `skip-github-release` on, `releases_created`, `release_created`, `tag_name`
and `paths_released` are empty. With `skip-github-pull-request` on, `pr` is empty.

### What is in `all_outputs`

For the root package, names are plain, such as `tag_name`. For a package in a
folder, the name starts with the folder and two dashes:

```json
{
  "releases_created": "true",
  "paths_released": "[\"packages/api\"]",
  "packages/api--release_created": "true",
  "packages/api--tag_name": "api-v1.3.0",
  "packages/api--version": "1.3.0"
}
```

This example is cut short. The release-please action has the
[full list of names](https://github.com/googleapis/release-please-action#outputs).

Only packages released in this run are listed. Every value is text. A name that
is not there reads as empty.

`all_outputs` includes release notes and pull request text. Read single values
from it, as the [monorepo guide](monorepos.md#get-the-tag-or-version-of-each-package)
shows. Do not paste the whole object into a `run` script.

See [Run steps after a release](after-a-release.md) for examples.
