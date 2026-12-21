# 2. sluice is its own product

Status: accepted
Date: 2026-12-11

## Context

Two parts of the family hold rights that matter outside it. The model gateway holds every model
provider's key and decides how much money each caller may spend. plow's core holds the key that
signs verdicts and the bot token that writes to code repositories.

The gateway has users who never install plow. vizzori calls it to review a change, and a team can
call it from any continuous integration (CI) job that needs a model. plow's core has no such users:
every driver, including a team's own CI script, talks to it through plow's steps protocol.

Code that holds provider keys needs its own owners, review by someone other than the author, and
an audit of its own. That is easier to give to a small repository with a narrow contract than to a
corner of a larger one.

## Decision

- sluice is a separate product with its own repository from the first day. It depends on nothing
  else in the family.
- plow's core holds no model provider key. Every model call from plow, from an attempt or from the
  validator goes through sluice, and so does vizzori's: FEAT-1 gives vizzori no provider key and no
  way to a model but sluice (its Q18, which answers FEAT-0's open question OQ-1).
- plow's core stays inside plow's repository and is sealed there
  ([0003](0003-plow-core-sealed.md)), because it has no users without plow.
- The contract between plow and sluice is narrow: the three model request formats passed through
  unchanged, and an admin interface for teams, attempt registrations and their
  [attempt tickets](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md),
  the spend of one attempt and revoking an attempt's key. plow sees the gateway only through a thin
  adapter over that contract.
- sluice knows no code host and no CI, and it verifies no CI token. Whoever asks it for an attempt's
  ticket has already checked the CI job that gets the ticket: in plow, the core
  ([0015](0015-one-api-over-code-hosts-and-cis.md)).

## Consequences

- sluice can be installed, audited and released on its own, and used by vizzori or any CI job with
  no plow at all. A product that serves such jobs checks each job itself and asks sluice for its
  ticket as an admin client (OQ-6 and OQ-23 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md)).
- Another gateway can stand behind plow's adapter. A pilot bridge on LiteLLM
  ([0007](0007-own-narrow-gateway.md)) is one more adapter, not a second architecture.
- Keys, budgets and metering have one home. A cost no gateway recorded is invisible to plow's own
  limits as well, so sluice's metering must be right on its own.
