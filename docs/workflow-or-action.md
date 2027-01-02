# Choose the workflow or the action

You can use Release Mate in two ways. Both do the same job.

| | Reusable workflow | Composite action |
|---|---|---|
| What it is | A whole job | One step in your own job |
| Best for | Most repositories | Adding steps to the same job |
| Runner | Set with the `runs-on` input | Your job's runner |
| Credentials go under | `secrets:` | `with:` |

If you are not sure, use the reusable workflow.

## Use the reusable workflow

```yaml
jobs:
  release:
    uses: release-mate/action/.github/workflows/release-please.yml@v1
    secrets:
      client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
      app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
```

To change a setting, add `with:`

```yaml
jobs:
  release:
    uses: release-mate/action/.github/workflows/release-please.yml@v1
    with:
      config-file: .github/release-please-config.json
      manifest-file: .github/.release-please-manifest.json
    secrets:
      client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
      app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
```

## Use the composite action

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - uses: release-mate/action@v1
        id: release
        with:
          client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
          app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
```

You do not need to check out your code first. release-please reads it through
the GitHub API.

If you add steps that use `GITHUB_TOKEN`, give the job the permissions those
steps need.

## Keep your own copy of the workflow

Some organizations only allow workflows from their own repositories. If yours
does:

1. Copy
   [`release-please.yml`](../.github/workflows/release-please.yml) into
   `.github/workflows/` in a repository you own.
2. If that repository is private, open its **Actions** settings and let your
   other repositories use its workflows.
3. Point to your copy:

   ```yaml
   jobs:
     release:
       uses: your-org/release-tooling/.github/workflows/release-please.yml@main
       secrets:
         client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
         app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
   ```

Your copy does not update itself. Check for new versions from time to time.

The workflow also uses `actions/create-github-app-token` and
`googleapis/release-please-action`. Your organization must allow both.

## See also

[Inputs and outputs](inputs-and-outputs.md) lists every setting.
