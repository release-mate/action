# Security assessment

This page is our threat model. It shows where someone could attack Release Mate,
the most likely and most harmful problems, and what we do about them. Read the [design](design.md) first to see how
the parts fit together.

To report a problem, follow the [security policy](../SECURITY.md).

## What we protect

- **The app's private key.** Anyone who has it can get a token for every
  repository where the app is installed.
- **The token.** It can change code, pull requests and releases in one
  repository.
- **Your releases.** People trust that your tags and releases are yours.
- **Release Mate itself.** Its code runs with access to your private key.

## What we trust

We trust GitHub, the organization owner, and the two actions that Release Mate
runs. We do not trust commit messages, pull request text, or code from forks.

## Where an attack could start

| Way in | Who controls it | What protects it | Risk |
|--------|-----------------|------------------|------|
| The private key secret | Your organization | GitHub secrets, and who can push to your repositories | [Stolen key](#the-private-key-is-stolen) |
| The `runs-on` input | Whoever edits your workflow | The job uses a GitHub-hosted runner unless you change it | [Stolen key](#the-private-key-is-stolen) |
| The other inputs | Whoever edits your workflow | They are passed to the actions, never to a script | [Too much access](#the-app-has-too-much-access) |
| Commit and pull request text | Anyone whose change you merge | Release Mate never runs it | [Output text](#output-text-runs-as-code) |
| The two actions we run | Their maintainers | Pinned to a full commit SHA | [Action taken over](#an-action-we-use-is-taken-over) |
| This repository and its tags | Our maintainers | Pull requests, CI, two-factor authentication and locked releases | [Release Mate taken over](#release-mate-is-taken-over) |
| Pull requests to this repository | Anyone | Code from forks gets no secrets and a read-only token | [Release Mate taken over](#release-mate-is-taken-over) |
| Other steps in the same job | Whoever edits your workflow | The reusable workflow has a job of its own | [Leaked token](#the-token-leaks) |
| Downloads in `bin/setup` | The tools' maintainers | Hashes kept in this repository | [Changed download](#a-setup-download-is-changed) |

Release Mate has no server, no open ports and no webhooks.

### The most sensitive steps

1. **Getting the token.** This is the only step that sees the private key. It
   asks for a token that works on one repository.
2. **Making the release.** This step can change code, tags and releases. It gets
   the token, but not the key.
3. **Moving `v1`.** Our Publish workflow does this after each release. It decides
   what code `@v1` users run.

## Main risks

| Risk | Likelihood | Impact |
|------|------------|--------|
| [The private key is stolen](#the-private-key-is-stolen) | Medium | High |
| [An action we use is taken over](#an-action-we-use-is-taken-over) | Low | High |
| [Release Mate is taken over](#release-mate-is-taken-over) | Low | High |
| [The app has too much access](#the-app-has-too-much-access) | Medium | Medium |
| [Output text runs as code](#output-text-runs-as-code) | Medium | Medium |
| [The token leaks](#the-token-leaks) | Low | Medium |
| [A setup download is changed](#a-setup-download-is-changed) | Low | Medium |

### The private key is stolen

Anyone who can push a workflow to a repository that has the secret could use it
to read the key. The key could also leak from the `.pem` file, or from the runner
that does the job. The `runs-on` input picks that runner.

**What we do:** Release Mate passes the key only to the step that gets the
token. The [setup guide](app-setup.md) tells owners to share the secret only
with repositories that need it, and how to replace the key.

**What is left:** One key covers every repository where the app is installed. You
control who can push to those repositories, and which runner the job uses. Anyone
who controls a self-hosted runner could take the key and the token, so only use
one you trust. If you think the key has leaked, [replace
it](app-setup.md#change-the-private-key) right away.

### An action we use is taken over

Both actions could misuse the token, and `create-github-app-token` also sees the
private key.

**What we do:** We pin both to a full commit SHA, so a moved tag cannot change
what runs. We review each update. See [Dependencies](dependencies.md).

**What is left:** We could still accept a bad update without spotting it.

### Release Mate is taken over

Someone who can change this repository or move its tags could ship code that
steals your key.

**What we do:** Changes to `main` go through a pull request and CI. Members of
our organization must use two-factor authentication. Few people have access, and
they are listed in [Maintainers](../MAINTAINERS.md). From `v1.3.0` on, releases
are immutable: GitHub signs each one and locks its tag.

**What is left:** `v1` moves with each release, and tags older than `v1.3.0` are
not locked. An organization owner can bypass the branch rules. For the most
protection, pin Release Mate to a full commit SHA.

### The app has too much access

The token gets every permission the app has. An app with extra permissions, or
installed on too many repositories, makes any other problem worse.

**What we do:** The token covers only the repository that runs the workflow. The
setup guide lists the permissions needed, and says to pick only the repositories
you want to release.

**What is left:** Release Mate does not check the app's permissions. The owner
must keep them short.

### Output text runs as code

The `pr` and `all_outputs` outputs hold text from commits and pull requests. If
your workflow pastes them into a `run` script, that text could run as a command.

**What we do:** Release Mate never puts outputs in a script. The
[outputs guide](inputs-and-outputs.md#what-is-in-all_outputs) warns against it.

**What is left:** We cannot control how your workflow uses outputs. Pass them to
scripts as environment variables.

### The token leaks

The token could show up in a log or be read by another step.

**What we do:** GitHub hides the token in logs. Release Mate does not offer it as
an output. It is revoked when the job ends, and lasts about an hour at most.

**What is left:** With the composite action, other steps run on the same runner.
Only add steps you trust to that job. The reusable workflow avoids this by using
a job of its own.

### A setup download is changed

`bin/setup` downloads tools to a contributor's computer. A changed download could
run harmful code there. This does not affect people who only use Release Mate.

**What we do:** Each tool is checked against a hash kept in this repository
before it is unpacked or run.

**What is left:** A bad hash could be merged by mistake.

## Related pages

- [How we handle secrets](secrets.md)
- [How we handle security findings](security-checks.md)

## Keep this up to date

Review this page when a change affects the private key, the token, permissions,
inputs, outputs or dependencies. Also review it after any confirmed security
problem.
