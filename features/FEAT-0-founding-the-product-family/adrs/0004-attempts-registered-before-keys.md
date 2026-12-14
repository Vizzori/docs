# 4. An attempt is registered with sluice before its job can have a key

Status: accepted
Date: 2026-12-11

## Context

An attempt's model requests are paid with an [attempt key](../glossary/attempt-key.md), which is
never inside the attempt's virtual machine (VM). sluice's key broker issues it to the attempt edge,
and the edge adds it to each request outside the VM. The family's design asks three things of that
exchange:

1. The key goes only to the run plow started for the attempt. Another job of the same attempts
   repository, a run from a fork and a run somebody started by hand buy nothing.
2. The key's budget is the smaller of the attempt limit and what is left of the task's budget, or
   for a review attempt no more than what is left of the budget its deep review is charged to,
   which only plow knows.
3. The attempt's whole budget is reserved when the attempt is created: no reservation, no attempt
   and no key.

sluice cannot see plow's record of the attempt (OQ-17 in [the intent](../intent.md)). What a CI job
can prove about itself differs too: some CIs sign a token that proves the exact job, some sign one
that proves only the run, and some sign none (OQ-34). But plow's core starts the run itself, so it
can check that a caller is that run, by a token the CI signs or by a key the run publishes
([run proof](../glossary/run-proof.md)).

## Decision

There is one route, the same on every CI:

1. **Register.** Before it starts anything, plow registers the attempt through the admin operation
   `registerAttempt` (`PUT /v1/admin/attempts/{attemptId}`). The registration names the team, the
   attempt's budget, how long the reservation may wait for a key (`reservedFor`) and, optionally, an
   opaque `reference` for the admin log. sluice reserves the attempt's whole budget from the team's
   monthly budget before the registration exists. When it cannot, it registers nothing, and plow
   starts no attempt.
2. **Start.** plow's core starts the attempt's CI run through the CI port, in an attempts repository
   that passes plow's hardening check (PLOW-PORT-CI).
3. **Prove.** The run proves that it is the run the core started, and claims its ticket through
   `claimRun` (PLOW-RUN-PROOF).
4. **Mint.** The core runs the hardening check again and asks sluice for an
   [attempt ticket](../glossary/attempt-ticket.md) through `createTicket`
   (`POST /v1/admin/attempts/{attemptId}/ticket`). It names how long the unused ticket lives and the
   time the key stops, which is the end of the job's timeout, and, where there is more than one, the
   attempt edge the ticket is for. Minting reserves nothing. The core
   hands the ticket to the run as the answer to its claim, never through the CI's variables,
   parameters, artifacts or logs. While the attempt has no key, plow may ask again, and each new
   ticket voids the one before.
5. **Exchange.** The VM sends the ticket in the key header of its first call to the attempt edge,
   before it installs the first dependency. The edge exchanges it at the key broker for the
   attempt's key and keeps the key in memory. One attempt gets one key: the same ticket from the
   same edge gets the same key while the key lives. A ticket from anything but the attempt edge it
   names buys nothing.

- Registering is idempotent: the same registration answers 200 and reserves nothing more; any other
  difference is a conflict (`attempt_exists`).
- A registration that has no key when its waiting time has passed lapses, and its reservation goes
  back to the team.
- plow revokes the attempt's key when the job ends. When the sweep finds an attempts repository that
  fails its hardening check, plow revokes that repository's open attempts.
- sluice reads no CI token and knows no CI. The `reference` means nothing to it.

## Consequences

- The attempt identifier is plow's, so `getAttemptSpend` and `revokeAttemptKey` name the same
  attempt plow charges.
- plow's thin gateway adapter has five admin calls (team, register, ticket, spend, revoke), and the
  LiteLLM pilot bridge has to implement all five.
- The ticket passes through the VM, where untrusted code can read it. It spends only its own
  attempt's budget, only through the attempt edge, only from the address that first used it and only
  until the key stops. Whatever else would show the edge which attempt asks, a CI's token included,
  would be worth the same in the same place.
- sluice makes no second check of the job, so plow's proof alone decides who gets a ticket. plow's
  conformance suite holds a refusal test for each case: a run from a fork, an unprotected ref, a
  runner outside the pool, another job, a second execution and a changed CI definition
  (PLOW-ARCH-ADAPTER-CONFORMANCE).
- Without plow there is no one to register attempts and ask for tickets yet, so sluice needs plow, or
  another admin client that checks the CI job itself (OQ-6 and OQ-23 in [the intent](../intent.md)).
- A registration holds money while the job waits for a runner. A job that never starts gives it back
  only when the waiting time has passed, unless plow revokes the attempt first.
