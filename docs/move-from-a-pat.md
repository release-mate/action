# Move from a PAT

Follow this guide if you already run release-please with a personal access token
(PAT).

## If you have release-please config files

1. Check that the [GitHub App is set up](app-setup.md) and installed on the
   repository.
2. Replace your release job with this one:

   ```yaml
   jobs:
     release:
       uses: release-mate/action/.github/workflows/release-please.yml@v1
       secrets:
         client-id: ${{ secrets.RELEASE_MATE_CLIENT_ID }}
         app-private-key: ${{ secrets.RELEASE_MATE_PRIVATE_KEY }}
   ```

3. Merge the change and check that the workflow passes.
4. Check that no other workflow uses the PAT secret, then delete the secret.
5. Revoke the PAT in the settings of the account that owns it.

Keep your config files as they are. Your versions, tags and changelog carry on
from where they were.

## If you set `release-type` in the workflow

Release Mate has no `release-type` input. It needs config files. Before you
change the workflow, [add both files](getting-started.md) and:

- Move `release-type` from the workflow into `release-please-config.json`.
- Put your latest version in `.release-please-manifest.json`.
- Match your current tags. If they look like `v1.2.0`, set
  `include-component-in-tag` to `false` in the config.

Then follow the steps above.

## If you use other release-please inputs

Release Mate passes on only the inputs in
[Inputs and outputs](inputs-and-outputs.md). Some others, such as `release-as`,
can go in the config file.

The same is true for outputs. If a later job uses one that is not listed, such as
`version` or `upload_url`, change that job first.
