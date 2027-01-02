# How we handle secrets

This page covers the secrets that this project uses to release itself. To look
after your own app's key, see [Set up the GitHub App](app-setup.md).

## What we have

| Secret | What it is for |
|--------|----------------|
| `RELEASE_MATE_PRIVATE_KEY` | Gets a short-lived token for the Release Mate app |
| `RELEASE_MATE_CLIENT_ID` | Says which app to use. It is not sensitive, but we keep it with the key. |
| `GITLEAKS_LICENSE` | Lets the secret scan run in CI |

## Where we keep them

- Secrets live in the organization's GitHub Actions secrets, which GitHub
  encrypts.
- If a maintainer needs another copy, it goes in a password manager.
- Secrets never go in code, issues, pull requests, logs or chat.
- We use short-lived tokens where we can, rather than ones that last.

Gitleaks looks for secrets before each commit and on each pull request. GitHub
also scans the repository, and blocks pushes that hold secrets it recognizes.

## Who can use them

- Only [maintainers](../MAINTAINERS.md) can add, change or remove secrets.
- A workflow gets only the secrets it needs.
- Pull requests from forks do not get our secrets.

## When we replace them

We replace the app's private key:

- At least once a year
- When someone who could read it no longer needs access
- Right away, if it may have leaked

To replace it, follow [Change the private key](app-setup.md#change-the-private-key).

## If a secret leaks

1. Replace the secret, then delete the old one. Do this first. Removing it from
   Git is not enough.
2. Check the app's recent activity, releases and tags for changes we did not
   make.
3. If users could be affected, publish a
   [security advisory](https://github.com/release-mate/action/security/advisories).
