# 12. One writer to target projects

Status: accepted
Date: 2026-12-11

## Context

Many parts of the family would find it convenient to write to GitLab: the agent to push its branch,
the team's pipeline to open a merge request, a reviewer to post its comments, the daemon to set a
label. Each write path is a token somewhere, and each token is a way for untrusted text to act on a
code project.

An agent's text is untrusted too. A merge request description, a comment or a suggestion block an
agent wrote can carry hidden characters, mentions or a one-click change that bypasses the
validator.

## Decision

The [bot-applier](../../features/FEAT-0-founding-the-product-family/glossary/bot-applier.md) in
plow's core is the only writer to target projects. Everything else only asks.

- It pushes agent branches, opens and updates merge requests, writes comments, labels and status
  checks, ticks a unit's checkbox, and merges only when the team turned plow merge on
  ([0005](0005-merge-is-configurable.md)).
- It writes with a short-lived bot token, fetched from the secret manager for each write. Its
  rights are no higher than those of the person who asked for the task.
- It pushes only a patch with a valid signed verdict ([0009](0009-validate-before-push.md)).
- It cleans every text the agent wrote before publishing it: hidden Unicode removed, suggestion
  blocks neutralized, and nothing the agent asked for but may not do.
- It is never an approver.

The agent proposes a patch and a report. The driver calls steps. The client asks the core. None of
them holds a token that writes to a target project.

## Consequences

- One place to audit every write, and one identity to revoke.
- The identity that starts an attempt's pipeline is separate from the one that writes, and it
  writes nothing to target projects.
- This is the `single-writer` obligation, tagged on the bot-applier and its edge to GitLab.
