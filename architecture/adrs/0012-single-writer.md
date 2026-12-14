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
- It writes with a short-lived bot token, fetched from the secret manager for each write. The token
  never leaves the bot-applier's process, and it ends when the write, or a short batch of writes,
  ends: where the host offers it, the bot-applier revokes the token, or rotates it and gives the new
  one to the secret manager; otherwise the host's shortest expiry ends it. What can issue a bot token
  out of nothing, such as the account's password, stays with the secret manager. The ceiling on that
  time is OQ-45 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md).
- Its rights are no higher than those of the person who asked for the task: before each action it
  reads that person's [permission level](../../features/FEAT-0-founding-the-product-family/glossary/permission-level.md)
  in the target repository from the code host, and before a merge whether that person may merge to
  the branch. What it cannot read counts as no right.
- It pushes only a patch with a valid signed verdict ([0009](0009-validate-before-push.md)).
- It cleans every text the agent wrote before publishing it: hidden Unicode removed, the code host's
  active markup (commands the host runs, mentions, closing patterns, suggestion blocks, title
  prefixes that change a pull request's state, strings that make a CI skip a run and time-tracking
  text) neutralized by the list its adapter publishes, and nothing the agent asked for but may not
  do. Through an adapter with no such list it writes templated text only, never text an agent wrote.
- It never approves. plow does no work in a repository where an approval by the bot would count on a
  pull request the bot itself opened, and the reconciler counts every approval by the bot's account
  as a mismatch.

The agent proposes a patch and a report. The driver calls steps. The client asks the core. None of
them holds a token that writes to a target repository.

## Consequences

- One place to audit every write, and one identity to revoke.
- The identities that start CI runs are separate from the one that writes, and they write nothing
  to target repositories: the launcher identities, one for attempts and one for the core's own step
  runs, and the trigger identity, which re-runs a team's CI. A launcher identity can only start and
  read the runs of the one CI project it is for.
- This is the `single-writer` obligation, tagged on the bot-applier and its edge to the code host.
