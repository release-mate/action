# Release many packages from one repository

Each package can have its own version, changelog and tag. You set this up in the
release-please config. The workflow stays the same.

## 1. List your packages

In `release-please-config.json`, add each package's folder:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "node",
  "include-component-in-tag": true,
  "packages": {
    "packages/api": {
      "component": "api"
    },
    "packages/web": {
      "component": "web"
    }
  }
}
```

`include-component-in-tag` puts the package name in the tag, such as
`api-v1.2.0`. This stops two packages from using the same tag. Set it in this
file. The workflow input with the same name has no effect.

## 2. Set the versions

In `.release-please-manifest.json`, add the current version of each package:

```json
{
  "packages/api": "1.2.0",
  "packages/web": "0.4.1"
}
```

## 3. Choose how many pull requests you want

By default, all packages share one release pull request. To get one for each
package, add this to the top level of the config:

```json
{
  "separate-pull-requests": true
}
```

## Run steps for each released package

Use `paths_released`. It lists the folders that were released.

To run a job once for each package:

```yaml
jobs:
  release:
    uses: release-mate/action/.github/workflows/release-please.yml@v1
    secrets:
      client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
      app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}

  publish:
    needs: release
    if: needs.release.outputs.releases_created == 'true'
    runs-on: ubuntu-latest
    permissions:
      contents: read
    strategy:
      matrix:
        path: ${{ fromJSON(needs.release.outputs.paths_released) }}
    steps:
      - uses: actions/checkout@v7
      - run: ./publish.sh
        working-directory: ${{ matrix.path }}
```

To run a job for one package only, change the `if` line:

```yaml
if: contains(fromJSON(needs.release.outputs.paths_released), 'packages/api')
```

### Get the tag or version of each package

Use `all_outputs`. It holds the details of each released package. Each name
starts with the package's folder, then two dashes, such as
`packages/api--tag_name`. Names for the root package (`.`) have no prefix, such as
`tag_name`.

This job checks out each package at its own tag. It works for the root package
too:

```yaml
  publish:
    needs: release
    if: needs.release.outputs.releases_created == 'true'
    runs-on: ubuntu-latest
    permissions:
      contents: read
    strategy:
      matrix:
        path: ${{ fromJSON(needs.release.outputs.paths_released) }}
    env:
      TAG: ${{ fromJSON(needs.release.outputs.all_outputs)[format(matrix.path == '.' && 'tag_name' || '{0}--tag_name', matrix.path)] }}
      VERSION: ${{ fromJSON(needs.release.outputs.all_outputs)[format(matrix.path == '.' && 'version' || '{0}--version', matrix.path)] }}
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ env.TAG }}
      - run: ./publish.sh "$VERSION"
        working-directory: ${{ matrix.path }}
```

For one package, write its folder in full:

```yaml
env:
  TAG: ${{ fromJSON(needs.release.outputs.all_outputs)['packages/api--tag_name'] }}
```

The separate `release_created` and `tag_name` outputs are only set for the root
package (`.`). Do not use them for packages in folders.

## Learn more

The [release-please guide](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md)
covers every config option.
