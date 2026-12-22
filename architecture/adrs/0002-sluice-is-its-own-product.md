# 2. sluice is its own product

Status: accepted; amended on 2026-12-21 (review goes to the provider without sluice; sluice serves our agents from stage 3); amended on 2026-12-22 (review runs the reviewers a team configures, with one model key per key slot, [0024](0024-review-is-a-set-of-configurable-reviewers.md)); amended by [0026](0026-triggers-wake-one-trusted-service.md) on 2026-12-22 (review's model key lives in the trusted service, not in CI; sluice serves heavy agents); amended by [0029](0029-every-model-call-goes-through-sluice.md) on 2026-12-22 (every model call goes through sluice, review included; a person may hold a key of their own)
Date: 2026-12-11; amended 2026-12-21 and 2026-12-22

## Context

Two parts of the family hold rights that matter outside it. The model gateway holds a model
provider's key and decides how much money each caller may spend. Another part holds the key that
writes to code repositories: until 2026-12-21 it was plow's core, which also signed verdicts; now it
is vizzori's closed part ([0023](0023-new-code-goes-into-vizzori.md)).

Code that holds provider keys needs its own owners, review by someone other than the author, and
an audit of its own. That is easier to give to a small repository with a narrow contract than to a
corner of a larger one.

The 2026-12-11 version sent every model call in the family through sluice, the review's too. On
2026-12-21 the owner decided to run agents with our own runner, and the plan was split into stages
([services we need](../../research/services-we-need.md), section 4). The review comes first, at
stage 1, as three jobs in the code host's continuous integration (CI) with no server of ours. Our
own agents come at stage 3. sluice was archived and returned on the same day: half of it is
written, but no request has reached a model through it yet
([own agents](../../research/own-agents.md), section 5). For the review, the provider's own
spending limit is enough.

## Decision

- **sluice is a separate product with its own repository.** It depends on nothing else in the
  family.
- **The review of stage 1 does not need sluice.** Replaced on 2026-12-22 by [0029](0029-every-model-call-goes-through-sluice.md): review reaches the model through sluice too. The review runs as three CI jobs. The one that
  calls a model, the think job, runs a ready-made AI tool such as Claude Code or sends a plain model
  request. It reaches the model provider directly, with its own model key, under the provider's
  monthly limit.
- **From 2026-12-22, the think job runs each reviewer the team has configured**
  ([0024](0024-review-is-a-set-of-configurable-reviewers.md)). Each reviewer names its tool, a
  ready-made AI tool or a plain model request, and its model. Review may hold one model key per key
  slot. A key slot is one provider key in CI, under that provider's monthly limit, and it has a
  think job of its own. By default, stage 1 has one slot. The spend of each reviewer comes from our
  run records.
- **Review and agents use separate model keys with separate monthly limits.** However many key
  slots review has, none of its keys is the agents' key. sluice holds a separate key, used only by
  agents. Agents cannot spend the review's money, so the review does not
  stop when they run out ([own agents](../../research/own-agents.md), section 9).
- **sluice serves our own agents from stage 3.** An agent's virtual machine (VM) holds no model key,
  only a pass for one run, and reaches the model only through sluice. sluice reserves money before
  each request and counts what was spent. Its first version serves one provider, one request
  format, one limit per task and one per month ([own agents](../../research/own-agents.md),
  section 5).
- **The closed part talks to sluice through four calls**: open a run, issue a pass, read spend,
  close. It holds the key that manages sluice; the runner has none and cannot manage sluice. Until
  the closed part exists, in pieces 3a and 3b (the first two steps of stage 3), the owner and a
  small command beside sluice stand in for it ([own agents](../../research/own-agents.md),
  section 8).
- **sluice knows no code host and no CI**, and it verifies no CI token. Only the closed part asks
  sluice for a pass, and it has already checked who the run is for.
- **Personal keys for people wait.** The record that gave people keys through sluice,
  [0017](https://github.com/Vizzori/docs/blob/0382362/architecture/adrs/0017-people-reach-models-through-sluice.md),
  was withdrawn on 2026-12-21.

What the 2026-12-11 version decided and no longer holds:

- that every model call, vizzori's included, goes through sluice, and that vizzori holds no
  provider key (FEAT-1's Q18, which answered FEAT-0's open question OQ-1);
- plow's core inside plow's repository, sealed there ([0003](0003-plow-core-sealed.md)): plow is
  archived;
- the contract between plow and sluice: the three model request formats passed through unchanged,
  and an admin interface for teams, attempt registrations and their
  [attempt tickets](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md),
  the spend of one attempt and revoking an attempt's key. The four calls replace it;
- plow's core as the part that checks each CI job before sluice issues its ticket
  ([0015](0015-one-api-over-code-hosts-and-cis.md)): our agents do not run in a CI;
- the premise of [0007](0007-own-narrow-gateway.md) that every model call in the family passes a
  gateway: the review's does not. 0007 is not edited yet; it is edited with stage 3, and until then
  this record wins where they differ;
- the team's CI starting the agent's VM ([0008](0008-attempt-in-disposable-vm.md)): our own runner
  starts it instead, and 0008 is edited with stage 3.

## Consequences

- sluice can be installed, audited and released on its own.
- The review's model keys live in CI, and anyone who can write to the repository can read them.
  While the owner is alone, a small limit is enough. Before a second person or the first agent
  arrives, each key is replaced by short-lived access. The provider grants it only to runs from the
  main branch ([services we need](../../research/services-we-need.md), section 5, rule 3).
- sluice's ledger counts the agents' money only; the review's spend is seen at the provider, per key
  slot. The spend of each reviewer comes from our run records.
- Another gateway can stand behind the four calls. If sluice cannot be finished, a pinned LiteLLM
  takes its place ([0007](0007-own-narrow-gateway.md); the stop rule is in
  [own agents](../../research/own-agents.md), section 5).
- Keys, limits and metering for agents have one home. A cost sluice did not record is invisible to
  the agents' limits, so its metering must be right on its own.
