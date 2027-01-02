# Run steps after a release

You may want to publish a package or deploy your app after a release. There are
two ways to do it.

## Start another workflow

This keeps release and publish steps apart. Create
`.github/workflows/publish.yml`:

```yaml
name: Publish

on:
  release:
    types: [published]

permissions: {}

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
      - run: ./publish.sh
```

This works because Release Mate uses an app token. Releases made with the
default `GITHUB_TOKEN` do not start other workflows.

## Add a job to the release workflow

Use the outputs to run a job only when there is a release:

```yaml
jobs:
  release:
    uses: release-mate/action/.github/workflows/release-please.yml@v1
    secrets:
      client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
      app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}

  publish:
    needs: release
    if: needs.release.outputs.release_created == 'true'
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ needs.release.outputs.tag_name }}
      - run: ./publish.sh
```

## Add a step to the same job

With the composite action, give the step an `id` and read its outputs:

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: release-mate/action@v1
        id: release
        with:
          client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
          app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}

      - uses: actions/checkout@v7
        if: steps.release.outputs.release_created == 'true'
        with:
          ref: ${{ steps.release.outputs.tag_name }}

      - run: ./publish.sh
        if: steps.release.outputs.release_created == 'true'
```

## Good to know

- Pick one way. If you use both, you publish twice.
- `release_created` and `tag_name` only cover the root package. If you release
  packages in folders, see
  [Release many packages from one repository](monorepos.md).
- `./publish.sh` is a stand-in. Use your own publish command.
