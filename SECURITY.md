# Security policy

forklift uses a GitHub token that can write to your repositories, so we take security reports
seriously.

## Supported versions

forklift is in early development and has no releases yet. Security fixes go into the `main`
branch only.

## Reporting a vulnerability

**Please don't open a public issue.** Report it privately through
[GitHub's private vulnerability reporting](https://github.com/fabelhaft-io/forklift/security/advisories/new).
If you can't use GitHub, email [forklift@fabelhaft.io](mailto:forklift@fabelhaft.io) instead.

Please include:

- what the problem is and what an attacker could do with it
- the steps or config to reproduce it (with secrets removed)
- the output of `forklift version`

We'll confirm that we received your report, keep you updated while we work on a fix, and
credit you in the advisory unless you'd rather stay anonymous.

## What counts

Examples of what we want to hear about:

- the token ending up in output or error messages
- the token being sent anywhere other than the GitHub API
- a fork being synced although the config file excludes it
- TLS or certificate checks being weakened or skipped

Vulnerabilities in GitHub itself should go to [GitHub](https://bounty.github.com).

## Protecting your token

forklift's token can change the contents and workflows of every repository it has access to.
Limit it to the forks you sync, give it an expiry date, and store it as a secret, never in the
config file or a repository. [README.md](README.md#token) lists the permissions it needs.
