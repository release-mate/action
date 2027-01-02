# Security policy

## Supported versions

Only the latest release gets bug fixes and security updates.

| Version | Supported |
|---------|-----------|
| Latest release | Yes, until the next release comes out |
| Any older release | No |

Support for a release ends as soon as a newer one is published. We do not copy
fixes back to older releases. To get a fix, move to the latest release.

`@v1` always points to the latest 1.x release. When there is a 2.0 release, 1.x
stops getting updates, and so does `@v1`. The release notes will say so.

[How we handle security findings](docs/security-checks.md) says how soon we fix
problems. To check that a release is real, see [Check that a release is
real](docs/verify-a-release.md).

## Reporting a vulnerability

Report security issues privately via [GitHub's "Report a vulnerability"
form](https://github.com/release-mate/action/security/advisories/new).
Do not open a public issue.

You should expect an acknowledgement within five working days. If you have
not heard back in that window, escalate by opening a public issue that
states only that a security report is awaiting acknowledgement — do not
include vulnerability detail.

## Published vulnerabilities

We publish confirmed vulnerabilities as [GitHub security
advisories](https://github.com/release-mate/action/security/advisories). Each one
says which versions are affected, how to tell if you are affected, and how to fix
it. If the page is empty, we have not published any.

## Scope

Release Mate holds no secrets server-side. The GitHub App's private key
is generated and stored by the installing organization, and installation
tokens are minted at workflow time and expire when the job ends.

In scope:

- Credentials accidentally committed to this repository's history.
- Weaknesses in how the reusable workflow or composite action handles
  the minted installation token (logging, leakage to other steps, scope
  expansion beyond the caller repository).
- Supply-chain risks introduced by pinned third-party actions.
- Vulnerabilities in `bin/setup` that could allow code execution during
  contributor onboarding.

Out of scope:

- Issues in upstream `googleapis/release-please-action` or
  `actions/create-github-app-token` — report those to their respective
  maintainers.
- Misconfiguration in a consumer organization (for example, granting the
  app access to a wider set of repositories than intended). The app
  enforces what GitHub permissions it requests; consumers control where
  it is installed.
