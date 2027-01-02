# Contributing

Thank you for helping with Release Mate. This guide covers how to set up, what
we check, and what a change needs before we can merge it.

Found a security problem? Do not open an issue or pull request. Follow the
[security policy](SECURITY.md) instead.

## Set up

You need macOS or Linux, with `git`, `curl` and `bash`. Clone the repository,
then run:

```bash
./bin/setup
```

This installs the tools below and turns on the git hooks. Tools you already have
are left alone.

| Tool | What it does |
|------|--------------|
| lefthook | Runs the git hooks |
| arbitre | Checks the workflow files |
| gitleaks | Looks for secrets |
| shellcheck | Checks the shell scripts |
| mado | Checks the Markdown |
| committed | Checks commit messages |
| uv | Installs Python and `check-jsonschema`, which checks the config files |

Most tools go in `~/.local/bin`. Make sure that folder is on your `PATH`.

## Build

There is nothing to build. GitHub runs `action.yml` and
`.github/workflows/release-please.yml` as they are.

## Make a change

1. Create a branch from `main`. If you do not have write access, fork the
   repository first.
2. Make your change. Keep it to one topic.
3. Run the checks:

   ```bash
   lefthook run pre-commit --all-files
   ```

4. Commit, push and open a pull request. Fill in the template.

For a large change, open an issue first so that we can agree on the approach.

## What a change needs

- **Passing checks.** All CI checks on the pull request must pass.
- **Matching inputs and outputs.** The action and the reusable workflow offer
  the same ones. If you change one file, change the other. CI compares their
  names.
- **Tests.** Major changes must add or update tests. See [Tests](#tests).
- **Docs.** Update the [user guides](docs/README.md) when you change how
  something works. Use short words and short sentences.
- **Design and security docs.** Update the [design](docs/design.md) and the
  [security assessment](docs/security-assessment.md) when you change how the key
  or token is handled, or what the action talks to.
- **Pinned dependencies.** Follow the [dependency rules](docs/dependencies.md).
- **Safe workflows.** Give each job only the permissions it needs. Do not put
  `${{ }}` inside a `run` script. Pass the value as an environment variable.
- **No secrets.** Never commit a key or token, even an old one.

## Tests

Release Mate has no code of its own to unit test. Our tests check that its files
are correct and agree with each other, and that it can get a token.

| Test | What it checks | When it runs |
|------|----------------|--------------|
| Action/workflow contract | The action and the workflow have the same inputs and outputs | Each pull request |
| Schemas | The config and workflow files are valid | Each commit, if you change those files, and each pull request |
| Lint | Mistakes in workflows, scripts and Markdown, and secrets | Each commit, for the files you change, and each pull request |
| Token mint | The app can get a token that works | Every Monday, and when a maintainer starts it |

The pull request tests also run on each push to `main`.

### Run them yourself

```bash
lefthook run pre-commit --all-files
```

This runs the Schemas and Lint checks. It needs internet access. The other two
run only on GitHub.

### Read the results

A green tick means that the test passed. If one fails, open it from the pull
request to see the file and the problem. Contract failures list the names that
do not match: `<` is only in the action, and `>` is only in the workflow. Fix the
problem and push again.

### When to add a test

A major change must add or update a test in `.github/workflows/ci.yml`. A change
is major if it:

- Adds, removes or changes an input, output or secret
- Changes how the key or token is handled
- Adds a step, or changes what a step does
- Changes how `bin/setup` downloads or checks tools

If GitHub cannot test it on a pull request, say why, and how you tested it, in
the pull request. Fixes for bugs should add a test that would have caught the
bug, where that is possible.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/), such as
`fix: Handle an empty config file`. Start the subject with a capital letter and
keep each line to 72 characters. A git hook checks this.

We squash pull requests, so the pull request title needs the same format.
release-please uses it to choose the next version and write the changelog. Do
not edit `CHANGELOG.md` by hand.

## Review

A [maintainer](MAINTAINERS.md) reviews each pull request. They check it against
this guide, then merge it.

## Your right to contribute

Only send work that you have the right to share. By contributing, you agree that
your work is released under this project's [license](LICENSE). This is also part
of [GitHub's terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#6-contributions-under-repository-license).
