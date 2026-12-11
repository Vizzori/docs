# 4. An attempt is registered with sluice before its job can have a key

Status: accepted
Date: 2026-12-11

## Context

An attempt's model requests are paid with an attempt key, which the key broker issues to the
attempt edge in exchange for the CI job's identity token, or for a one-time ticket where the CI
issues no identity token sluice can trust. The family's design asks three things of that exchange:

1. The broker matches the job against plow's record of the attempt: its project, pipeline and job,
   the account that launched it, its pipeline source and the CI configuration it runs. A token that
   passes a general claim policy but belongs to some other job of the same attempts project must buy
   nothing.
2. The key's budget is the smaller of the attempt limit and what is left of the task's budget, or
   for a review attempt no more than what is left of the budget its deep review is charged to,
   which only plow knows.
3. The attempt's whole budget is reserved when the attempt is created: no reservation, no attempt
   and no key.

sluice cannot see plow's record. Before this decision, the id_token path bound the key to the CI
job alone, used the job identifier as the attempt's identifier and the team's attempt budget as the
key's budget, which could be more than the task had left (OQ-17 in [the intent](../intent.md)). The
ticket path already did what the design asks: `createTicket` names the attempt, its team and its
budget, and reserves that budget before the ticket exists.

## Decision

- plow registers every attempt whose job has an identity token through a new admin operation,
  `registerAttempt` (`PUT /v1/admin/attempts/{attemptId}`), before the job can exchange the token.
  The registration names the team, the attempt's budget, the key's lifetime (the job's timeout)
  and the job: project, pipeline, job, the launching account, the pipeline source and the SHA of
  the CI configuration. The runner is not registered: the broker checks it against the agent runner
  pool, and does not match `runner_environment`, which is the same for every runner of a
  self-managed instance.
- sluice reserves the attempt's whole budget from the team's monthly budget before the
  registration exists. When it cannot, it registers nothing, and the broker never issues a key.
- plow may register before it creates the pipeline, and bind the job with a second, otherwise equal
  registration once the pipeline exists. Registering is otherwise idempotent: the same registration
  answers 200 and reserves nothing more; any other difference is a conflict.
- The broker issues a key only for a token whose claims equal the registered job's values, once per
  job. A registration no job exchanges lapses when its key lifetime has passed, and its reservation
  goes back to the team.
- The ticket path keeps `createTicket`: a ticket registers its attempt. An attempt is registered by
  one route, never both.

## Consequences

- The attempt identifier is plow's on both paths, so `getAttemptSpend` and `revokeAttemptKey` name
  the same attempt plow charges.
- plow's thin gateway adapter grows from four admin calls to five (team, register, ticket, spend,
  revoke), and the LiteLLM pilot bridge has to implement the fifth as it does the other four.
- Without plow there is no one to register attempts yet, so sluice's id_token path needs plow, or
  another admin client (OQ-23 in [the intent](../intent.md)).
- A registration holds money while the job waits for a runner. A job that never starts gives it back
  only when the key lifetime has passed, unless plow revokes the attempt first.
