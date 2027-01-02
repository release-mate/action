# Maintainers

This page lists who runs the project and what they can access.

## People with access to sensitive resources

| Person | Role | Access |
|--------|------|--------|
| [@sgerrand](https://github.com/sgerrand) | Maintainer | Everything listed below |

Sensitive resources are:

- Owner access to the `release-mate` GitHub organization
- Admin access to this repository, including its settings and branch rules
- The organization's GitHub Actions secrets
- The Release Mate GitHub App and its private key
- Private security reports

## Roles

### Maintainer

Maintainers:

- Review and merge pull requests
- Make releases by merging the release pull request
- Answer issues and security reports
- Look after repository settings, secrets and the GitHub App
- Keep dependencies up to date
- Decide who else gets access

### Contributor

Anyone can be a contributor. Contributors open issues and pull requests, and
follow the [contributing guide](CONTRIBUTING.md). They do not need write access
and cannot see secrets.

### Bots

| Bot | What it does |
|-----|--------------|
| `release-mate[bot]` | Opens release pull requests, and creates tags and releases |
| `dependabot[bot]` | Opens pull requests that update dependencies |

A maintainer reviews and merges pull requests from bots.

## Change who has access

A maintainer gives each person the least access they need. Members of the
organization must use two-factor authentication. Update this page whenever
access changes.
