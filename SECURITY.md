# Security Policy

This policy applies to the open-source projects Entigo maintains on GitHub. Much
of our tooling provisions and manages cloud infrastructure with high-privilege
credentials, so we take security reports seriously and would rather hear about a
problem early and informally than not at all.

## Reporting a vulnerability

**Please do not open a public issue or pull request for a security problem.**

Instead, either:

- use GitHub's private vulnerability reporting on the affected repository
  (**Security** tab → **Report a vulnerability**), or
- email **security@entigo.com**.

Helpful things to include, as far as you have them: the repository and version
or release involved, what an attacker could achieve, and steps to reproduce or
a proof of concept. You do not need a working exploit — a clear description of
the weakness is enough.

## What happens next

- We aim to acknowledge your report within a few business days.
- We will let you know whether we consider it in scope and keep you updated
  while we work on a fix.
- When a fix ships we publish a GitHub Security Advisory and request a CVE
  where relevant.

We credit reporters by the name or handle they choose, unless they ask us not
to. We do not currently run a paid bug bounty.

## Coordinated disclosure

Please give us a reasonable amount of time to release a fix before disclosing
publicly, and we will work to be as fast as we can. If you believe an issue is
being actively exploited, say so in your first message and we will treat it as
urgent.

## Scope

In scope: the code, configuration, and container images we maintain in our
repositories, and — for tools that provision infrastructure — the cloud
resources and IAM policies they generate, including anything over-permissive in
what we produce.

Out of scope, but still worth telling us about: known vulnerabilities in the
upstream open-source components our projects package or depend on. Those belong
to their upstream projects, but if you think we are shipping a known-vulnerable
version, we want to know.

Also out of scope: findings against Entigo's corporate systems or customer
environments, automated scanner output with no demonstrated impact, and issues
that require a level of access the design already assumes — some of our tools
legitimately run with administrative cloud credentials.

## Safe harbour

We will not pursue legal action against anyone who reports a vulnerability in
good faith under this policy, who avoids privacy violations, data destruction,
and service disruption, and who tests only against infrastructure they own or
are permitted to test. If you are unsure whether something is permitted, ask us
first.

## Supported versions

Unless a repository states otherwise, security fixes go into its latest stable
release, and the practical advice is to stay current. If you are pinned to an
older release and cannot move, tell us when you report and we will discuss
options.

## Non-security bugs

Ordinary bugs and feature requests belong in the issue tracker of the relevant
repository.

