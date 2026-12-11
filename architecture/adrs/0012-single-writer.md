# 12. One writer to target repositories

Status: accepted
Date: 2026-12-11

## Context

Many parts of the family would find it convenient to write to the code host: the agent to push its
branch, the team's continuous integration (CI) to open a pull request, a reviewer to post its
comments, the daemon to set a marker. Each write path is a token somewhere, and each token is a
way for untrusted text to act on a code repository.

An agent's text is untrusted too. A pull request description, a comment or a suggestion block an
agent wrote can carry hidden characters, mentions, a command the code host runs when it saves the
text, or a one-click change that bypasses the validator.

## Decision

The [bot-applier](../../features/FEAT-0-founding-the-product-family/glossary/bot-applier.md) in
plow's core is the only writer to target repositories. Everything else only asks.

- It pushes agent branches, opens and updates pull requests, writes comments, markers and status
  checks, ticks a unit's checkbox, and merges only when the team turned plow merge on
  ([0005](0005-merge-is-configurable.md)). It writes only through the code host port, whose write
  surface is the closed list its platform adapter publishes, with no operation to approve, to
  change an approval policy or to change a permission.
- It writes with a bot token whose life the platform adapter keeps short, by expiry or by rotation,
  to the lifetime the adapter declares, and fetches the token from the secret manager for each
  write. [0015](0015-one-api-over-code-hosts-and-cis.md) changed this from a short-lived token,
  because where a host's token expiry is only a date, expiry alone cannot keep a token's life short
  and rotation must. On GitLab the adapter rotates at least daily, so a bot token there lives up to
  a day; the ceiling on the lifetime an adapter declares is OQ-45 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md).
- It never does what the person who asked for the task could not: before each action it reads that
  person's [permission level](../../features/FEAT-0-founding-the-product-family/glossary/permission-level.md)
  in the target repository from the code host, and a level it cannot read counts as none.
- It pushes only a patch with a valid signed verdict ([0009](0009-validate-before-push.md)).
- It cleans every text the agent wrote before publishing it: hidden Unicode removed, the code
  host's active markup (commands the host runs, mentions, closing patterns and suggestion blocks)
  neutralized by the list its adapter publishes, and nothing the agent asked for but may not do.
  Through an adapter with no such list it writes templated text only, never text an agent wrote.
- It never approves and is never a counted approver.

The agent proposes a patch and a report. The driver calls steps. The client asks the core. None of
them holds a token that writes to a target repository.

## Consequences

- One place to audit every write, and one identity to revoke.
- The identities that start CI runs are separate from the one that writes, and they write nothing
  to target repositories: the launcher identities, which start attempts and, below the strong
  identity tier, the core's own step runs, and the trigger identity, which re-runs a team's CI.
- This is the `single-writer` obligation, tagged on the bot-applier and its edge to the code host.
