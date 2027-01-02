# Set up the GitHub App

Release Mate needs a GitHub App that your organization owns. You set it up once.
Every repository can then share it.

You need to be an organization owner, or have permission to manage GitHub Apps.

## 1. Register the app

1. Open your organization's settings on GitHub.
2. Go to **Developer settings**, then **GitHub Apps**, then **New GitHub App**.
3. Give the app a name. Names must be unique across GitHub, so try
   `your-org-release-mate`.
4. Set the homepage URL to any page your team owns.
5. Leave the callback URL blank.
6. Under **Webhook**, clear **Active**.
7. Under **Repository permissions**, choose the permissions below.
8. Create the app.

| Permission | Access | Why it is needed |
|------------|--------|------------------|
| Contents | Read and write | To make branches, commits, tags and releases |
| Pull requests | Read and write | To open and update release pull requests |
| Issues | Read and write | To add labels to release pull requests |
| Workflows | Read and write | Only if a release changes files in `.github/workflows` |

Leave out Workflows unless you need it. The token gets every permission the app
has, so keep the list short.

## 2. Get the app's credentials

1. On the app's settings page, copy the **Client ID**. This is not the same as
   the App ID.
2. Under **Private keys**, generate a key. Your browser downloads a `.pem` file.

Keep the `.pem` file safe. Anyone who has it can act as the app. Never commit it
to a repository.

## 3. Install the app

1. On the app's settings page, choose **Install App**.
2. Pick your organization.
3. Choose **Only select repositories**, then pick the ones you want to release.

You can add more repositories later.

## 4. Save the credentials as secrets

In your organization's settings, go to **Secrets and variables**, then
**Actions**. Add these two secrets:

| Secret | Value |
|--------|-------|
| `RELEASE_MATE_CLIENT_ID` | The Client ID |
| `RELEASE_MATE_PRIVATE_KEY` | Everything in the `.pem` file, including the `BEGIN` and `END` lines |

Give the repositories you want to release access to both secrets. If your GitHub
plan does not share organization secrets with private repositories, add them as
repository secrets instead.

Once the secrets are saved, delete the `.pem` file from your computer or move it
to a password manager.

## Change the private key

1. Generate a new private key on the app's settings page.
2. Update the `RELEASE_MATE_PRIVATE_KEY` secret.
3. Run a release workflow to check that it works.
4. Delete the old key from the app's settings page.

## Next step

[Add Release Mate to a repository](getting-started.md).
