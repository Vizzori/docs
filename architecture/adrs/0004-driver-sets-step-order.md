# 4. The driver sets the order of steps

Status: accepted
Date: 2026-12-11

## Context

Teams work differently, even inside one company. One writes tests first and gates on them. One
writes the code, then the tests, then gates once. One keeps code and tests apart, in two continuous
integration (CI) definitions with two gates, sometimes in two repositories owned by two teams. A
tool that fixes one order is wrong for most of them.

The rules that keep a team safe must not depend on that order. If the limit on attempts or the
check for a signed verdict lived in the team's CI, a team could switch it off by editing its own CI
definition.

## Decision

There are three layers.

1. **[Steps](../../features/FEAT-0-founding-the-product-family/glossary/step.md).** Each step is a
   command of plow's command-line tool (CLI), and the same action over the core's steps
   application programming interface (API): intake, attempt (of kind plan, tests or code),
   provide, validate, verify, review, apply, merge and reconcile. Each step takes and returns
   artifacts by schema, is idempotent, is addressed by task and unit id, and exits with a stable
   code. One of those codes means "waiting for a person". The CLI is a contract, as loam's is.
2. **A passive core.** sluice and plow's core start nothing on their own. They answer calls and
   refuse a call that would break an invariant. plow's core checks each step's preconditions
   against its journal: apply only with a signed verdict for the same patch digest; limits on
   rounds, attempts and budget are preconditions in the core, not logic in the CI definition. A
   repeated CI job creates no new attempt and no new reservation.
3. **[Drivers](../../features/FEAT-0-founding-the-product-family/glossary/driver.md).** The
   driver decides which steps run and in what order: the team's CI definition, a cron script, or
   plow's optional daemon. A driver holds no right the steps lack.

The processes above become different orders of the same calls. A person can stand in for an agent
at any step by bringing the artifact instead (the provide step). Presets in plow's CI package
generate a CI definition for a team that does not want to write one.

| | Script driver | Daemon driver |
|---|---|---|
| Started by | the team's CI or cron | host webhooks and a queue |
| Order of steps | in the team's CI definition | in plow's state machine |
| Retries and timeouts | the CI's own | the daemon's own |
| Waiting days for a person | a marker or comment, whose author the code host names, re-runs the team's CI | the daemon waits |
| What to install | sluice and plow's core | the same; the daemon is a switch in the core's chart |

The core tells a legitimate call from another by the caller's identity, not by trusting the
driver. A CI job's identity is its
[workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md),
which plow verifies itself against the profile for that CI that sluice publishes and plow pins; the
profile is set per adapter and gives the CI its identity tier. Privileged steps (signing, apply,
merge) run in the core or in a trusted repository whose top-level CI definition is the company's
own, on a protected branch; how plow checks that a team cannot change it is OQ-46 in
[FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md). The trusted repository
and the attempts repository keep that definition in themselves, so that the token can prove which commit of it ran. CI runs from forks
are refused. At the strong tier, where the token proves the exact job and the commit of the CI
definition it ran, validate and apply take only such a CI job, verify takes only the isolated
verify runner's job, and a machine identity calls only unprivileged steps. Below the strong tier,
no attempt starts until the later feature that adds such a CI answers OQ-34 in
[FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md), and then an
attempt's key goes only through the
[one-time ticket](../../features/FEAT-0-founding-the-product-family/glossary/one-time-ticket.md)
the core gets for the run it started; validate, apply and verify are called only from a run the
core itself started through the CI port, which presents the single-use
[step ticket](../../features/FEAT-0-founding-the-product-family/glossary/step-ticket.md) the core
issued to that run for that one step and that attempt, and at the ticket tier, whose token cannot
name the run, no such run starts until that feature also decides how it gets its step ticket
(OQ-42); and plow merge is off, so a person merges.
Any driver, such as the team's CI, a machine identity or the daemon, may ask the core to start such
a run, and the sweep asks only for the verify run, so no tier needs the daemon.
[0015](0015-one-api-over-code-hosts-and-cis.md) changed this decision from GitLab's job identity
token alone to a workload identity profile per adapter, with these tiers.

## Consequences

- A team's process is configuration, not code. plow's core must handle calls in any order and
  refuse the ones whose preconditions fail, with a reason a person can act on.
- Waiting for a person costs nothing: money is reserved per attempt, never per task.
- Without the daemon, a scheduled `sweepRepository` reconciles merges and applies `/plow` commands
  and plow markers, a sweep interval later, and the team's CI may still call `reconcileMerge` after
  a merge (FEAT-0's decision 0011, which answers OQ-10 and OQ-11).
