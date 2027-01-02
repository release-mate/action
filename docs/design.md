# Design

This page shows the parts of Release Mate, what each one does, and where the
private key and token go. For the risks, see the
[security assessment](security-assessment.md).

Release Mate is a set of steps that GitHub Actions runs in your repository. It
has no server and stores no data. It comes in two forms, a reusable workflow and
a composite action. Both run the same two steps.

## Who and what is involved

| Actor | What it does |
|-------|--------------|
| Organization owner | Registers the GitHub App, installs it, and saves its key as a secret |
| Maintainer | Merges changes and release pull requests in your repository |
| Your workflow | Starts Release Mate and passes it the secrets |
| GitHub Actions runner | Runs the steps |
| Release Mate | Runs the two actions below and passes back the results |
| `actions/create-github-app-token` | Uses the private key to get a token, then revokes the token when the job ends |
| `googleapis/release-please-action` | Uses the token to read commits and make releases |
| GitHub App | The identity that owns the changes. Its permissions limit what the token can do. |
| GitHub API | Issues the token and carries out each request |

## What happens in a run

```mermaid
sequenceDiagram
    participant M as Maintainer
    participant W as Your workflow
    participant T as create-github-app-token
    participant R as release-please-action
    participant G as GitHub API

    M->>W: Merge a change into main
    W->>T: Client ID and private key
    T->>G: Ask for a token for this repository
    G-->>T: Short-lived token
    T->>R: Token
    R->>G: Read commits, config and version file
    opt There are changes to release
        R->>G: Open or update the release pull request
    end
    opt A release pull request was merged
        R->>G: Create the tag and GitHub Release
    end
    R-->>W: Outputs, such as the new tag
    T->>G: Revoke the token when the job ends
```

Release Mate does not check out or run your code. release-please reads what it
needs through the GitHub API.

## Where secrets go

| Secret | Who sees it | How long it lasts |
|--------|-------------|-------------------|
| Private key | Your GitHub secrets, the runner and `create-github-app-token` | Until you replace it |
| Token | The runner, `create-github-app-token` and `release-please-action` | Until the job ends, or about an hour if it cannot be revoked |

- The token works only on the repository that runs the workflow.
- The token has every permission the app has.
- GitHub hides both values in logs.
- The token is not one of Release Mate's outputs.

Neither step uses the default `GITHUB_TOKEN`. The reusable workflow gives it no
permissions. With the composite action, your own job sets its permissions.

## How people connect to it

The inputs, outputs and secrets are the only interface. See
[Inputs and outputs](inputs-and-outputs.md).

## How we release Release Mate

1. A change is merged into `main`.
2. This repository runs its own reusable workflow, which opens or updates the
   release pull request.
3. A maintainer merges that pull request. The next run creates the version tag
   and GitHub Release. GitHub signs the release and locks its tag.
4. The Publish workflow moves the major version tag, such as `v1`, to the new
   release.
