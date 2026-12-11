# 2. sluice is its own product

Status: accepted
Date: 2026-12-11

## Context

Two parts of the family hold rights that matter outside it. The model gateway holds every model
provider's key and decides how much money each caller may spend. plow's core holds the key that
signs verdicts and the bot token that writes to code repositories.

The gateway has users who never install plow. plumb calls it to review a change, and a team can
call it from any continuous integration (CI) job that needs a model. plow's core has no such users:
every driver, including a team's own Jenkins script, talks to it through plow's steps protocol.

Code that holds provider keys needs its own owners, review by someone other than the author, and
an audit of its own. That is easier to give to a small repository with a narrow contract than to a
corner of a larger one.

## Decision

- sluice is a separate product with its own repository from the first day. It depends on nothing
  else in the family.
- plow's core holds no model provider key. Every model call from plow, from an attempt or from the
  validator goes through sluice, and so does plumb's: FEAT-1 gives plumb no provider key and no
  way to a model but sluice (its Q18, which answers FEAT-0's open question OQ-1).
- plow's core stays inside plow's repository and is sealed there
  ([0003](0003-plow-core-sealed.md)), because it has no users without plow.
- The contract between plow and sluice is narrow: the three model request formats passed through
  unchanged, and an admin interface for teams, attempt registrations and their one-time tickets, the spend of
  one attempt and revoking an attempt's key. plow sees the gateway only through a thin adapter over that contract.

## Consequences

- sluice can be installed, audited and released on its own, and used by plumb or any CI job with
  no plow at all.
- Another gateway can stand behind plow's adapter. A pilot bridge on LiteLLM
  ([0007](0007-own-narrow-gateway.md)) is one more adapter, not a second architecture.
- Keys, budgets and metering have one home. A cost no gateway recorded is invisible to plow's own
  limits as well, so sluice's metering must be right on its own.
