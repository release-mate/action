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

## Make releases safely

Only make releases by merging the release pull request.

Never create a GitHub Release for a major version tag, such as `v1` or `v2`.
Releases are immutable, so that would lock the tag for good. We could not move it
to newer versions.

## Change who has access

We review each person before they get write access, access to secrets, or any
other resource listed above. This applies to everyone.

1. A maintainer checks that the person:
   - Has made good contributions to this project, or is well known for similar
     work
   - Follows the [contributing guide](CONTRIBUTING.md) and the
     [rules for secrets](docs/secrets.md)
   - Needs the access for work they have agreed to do
   - Uses two-factor authentication, which the organization requires
2. A maintainer opens a pull request that adds the person to this page, and says
   why they need access.
3. All the other maintainers agree, if there are any.
4. A maintainer gives the person the least access they need.

Remove access when someone no longer needs it, or has not been active for a
year. Update this page, and [replace any secrets](docs/secrets.md#when-we-replace-them)
they could read.
