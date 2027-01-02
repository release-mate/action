# How we handle security findings

Tools check this project for security problems. This page says what they check,
what stops a merge, and how soon we fix what they find.

To report a problem yourself, follow the [security policy](../SECURITY.md).

## What we check

| Check | What it looks for | When it runs | What stops a merge |
|-------|-------------------|--------------|--------------------|
| Dependency Review | Known problems in new or changed dependencies | Each pull request | Moderate or higher |
| CodeQL | Weak spots in our workflows | Each pull request, and weekly | Security problems rated high or higher, and other errors |
| Scorecard | Weak spots in how we look after the project | Each push to `main`, weekly, and when branch rules change | Does not run on pull requests |
| arbitre | Mistakes in our workflows | Each pull request | Any error |
| shellcheck | Mistakes in our shell scripts | Each pull request | Warning or higher |
| gitleaks | Secrets | Each pull request | Any secret |
| Dependabot alerts | New problems in dependencies we already use | All the time | Does not run on pull requests |

CodeQL is turned on in the repository settings, so it has no workflow file here.

## Why we do not use fuzzing

Fuzzing feeds random data to a program to find bugs. It works best on code that
reads data from people you do not trust.

Release Mate has no code like that. It uses `runs-on` to pick the runner, and
passes your other inputs to other actions. It never passes them to a script of
its own. The scripts in `bin` are only for work on this project, and do not run
in your workflow.

This is why the OpenSSF Scorecard gives us no points for fuzzing. If we add code
that reads untrusted data, we will add fuzzing for it.

## How soon we fix problems

The time starts when we learn of the problem. It covers our own code and our
dependencies.

| Severity | Fixed or removed within |
|----------|-------------------------|
| Critical | 7 days |
| High | 30 days |
| Moderate | 90 days |
| Low | When we next work on that part |

A problem that affects people who use Release Mate comes before one that only
affects work on this project. If there is no fix yet, we look for a way to
remove the risk, such as replacing the dependency.

## Dependencies

- We do not add a dependency with a known problem rated moderate or higher.
- We never use a dependency that is known to be malicious. If we find one, we
  remove it right away.
- Each dependency needs a license approved by the
  [Open Source Initiative](https://opensource.org/licenses). We check this by
  hand when we add one. If a license changes to one that is not approved, we
  replace the dependency before the next release.

See [Dependencies](dependencies.md) for how we choose and pin them.

## Before each release

Before merging the release pull request, a maintainer checks that:

1. All checks on the pull request pass.
2. There are no open Dependabot or CodeQL alerts that break the rules on this
   page.

If there are, we fix them first. We may release sooner if the release itself
fixes a more serious problem.

## When a finding does not affect us

Sometimes a tool is wrong, or a problem cannot be reached in the way we use the
code. Then a maintainer:

1. Dismisses the alert and writes down why. To let a pull request through, they
   add the advisory to the Dependency Review settings, with a comment.
2. If the problem is in a dependency that runs in your workflow, publishes a
   [VEX](https://openvex.dev/) file in a `vex` folder in this repository. It says
   that Release Mate is not affected, and why.

There is no `vex` folder until we have something to put in it.
