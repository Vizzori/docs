# 4. An attempt is registered with sluice before its job can have a key

Status: accepted
Date: 2026-12-11

## Context

An attempt's model requests are paid with an attempt key, which the key broker issues to the
attempt edge in exchange for the CI job's
[workload identity token](../glossary/workload-identity-token.md), or for a one-time ticket where
the CI is below the strong identity tier: its token does not prove everything that tier requires,
the exact CI job, the commit of the CI definition it ran and a protected ref among them, or it
issues none. The family's design asks three things of that exchange:

1. The broker matches the job against plow's record of the attempt: its repository, CI run and CI
   job, the trigger actor (the launcher identity that started the run), the trigger kind and the
   commit of the CI definition it runs. A token that passes a general claim policy but belongs to
   some other job of the same attempts repository must buy nothing.
2. The key's budget is the smaller of the attempt limit and what is left of the task's budget, or
   for a review attempt no more than what is left of the budget its deep review is charged to,
   which only plow knows.
3. The attempt's whole budget is reserved when the attempt is created: no reservation, no attempt
   and no key.

sluice cannot see plow's record. Before this decision, the identity-token path bound the key to
the CI job alone, used the job identifier as the attempt's identifier and the team's attempt budget
as the key's budget, which could be more than the task had left (OQ-17 in
[the intent](../intent.md)). The ticket path already did what the design asks: `createTicket` names
the attempt, its team and its budget, and reserves that budget before the ticket exists.

## Decision

- plow registers every attempt whose CI is on the strong identity tier through a new admin
  operation, `registerAttempt` (`PUT /v1/admin/attempts/{attemptId}`), before the job can exchange
  its token. The registration names the team, the attempt's budget, the key's lifetime (the job's
  timeout) and the job's run identity (`runIdentity`), as the workload identity profile of its CI
  will give it: the profile, the repository, the CI run, the CI job, the trigger actor, the trigger
  kind and the commit of the CI definition, each by the CI's stable id and never by a path. The
  runner is not registered: where the profile maps a runner, the broker checks it against the agent
  runner pool, and it never takes a claim that is the same for every runner of a self-hosted
  installation as proof of the runner. Where the profile maps none, plow's hardening check proves
  that the attempts repository runs only on the agent pool; plow registers the repository with
  sluice as an attempts repository only while that check passes, runs it again before it registers
  each attempt and in every sweep, and withdraws a repository that fails (PLOW-PORT-CI,
  PLOW-CAPABILITIES).
- sluice reserves the attempt's whole budget from the team's monthly budget before the
  registration exists. When it cannot, it registers nothing, and the broker never issues a key.
- plow may register before its CI port starts the CI run, and bind the run identity with a second,
  otherwise equal registration once the run exists. Registering is otherwise idempotent: the same
  registration answers 200 and reserves nothing more; any other difference is a conflict.
- The broker issues a key only for a token whose run identity equals the registered values, once
  per CI job. A registration no job exchanges lapses when its key lifetime has passed, and its
  reservation goes back to the team.
- The ticket path keeps `createTicket`: a ticket registers its attempt. It is the only path for a
  CI below the strong identity tier, whose attempts sluice never registers by a run identity. An
  attempt is registered by one route, never both.

## Consequences

- The attempt identifier is plow's on both paths, so `getAttemptSpend` and `revokeAttemptKey` name
  the same attempt plow charges.
- plow's thin gateway adapter grows from four admin calls to five (team, register, ticket, spend,
  revoke), and the LiteLLM pilot bridge has to implement the fifth as it does the other four.
- The registration has one shape for every CI: the workload identity profile that sluice publishes
  for a CI says which of its token's claims fill the run identity and which tier the CI reaches
  (SLUICE-ARCH-WORKLOAD-IDENTITY,
  [the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)). A
  token that lacks a field its profile requires, or carries it as null, buys nothing, so the
  attempts repository keeps its top-level CI definition itself, where its tokens can carry the
  commit of that definition (PLOW-ARCH-GITLAB-ADAPTER).
- Without plow there is no one to register attempts yet, so sluice's identity-token path needs
  plow, or another admin client (OQ-23 in [the intent](../intent.md)).
- A registration holds money while the job waits for a runner. A job that never starts gives it back
  only when the key lifetime has passed, unless plow revokes the attempt first.
