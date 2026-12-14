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

The core tells a legitimate call from another by the caller's identity, not by trusting the driver.
A team's CI shows the
[workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md)
its CI signs, which plow verifies itself against the profile the CI's adapter publishes. Where the
CI signs no token that names the CI project, the run, the ref and its kind, and tells a fork, the
team's CI calls as a
[machine identity](../../features/FEAT-0-founding-the-product-family/glossary/machine-identity.md).
CI runs from forks are refused.

Three steps are privileged: validate, which signs a verdict; apply, which pushes; and merge. A
driver never makes these calls. It asks, and on every CI the core itself starts a CI run that makes
the one call, a step run. Whether the tests passed is as sensitive, and no driver and no job reports
it: the core starts the verify run in the same way and reads the result from that run itself. Only
where a repository has no runnable tests does a person record it. A step run runs in a trusted
repository whose top-level CI definition is the company's own, on a protected branch, so a team
cannot change the job that reports on its own code; how plow checks that is OQ-46 in
[FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md). The core starts it
through a launcher identity whose credential no CI job holds. The run first proves that it is the
run the core started, with its
[run proof](../../features/FEAT-0-founding-the-product-family/glossary/run-proof.md). It then gets
the single-use
[step ticket](../../features/FEAT-0-founding-the-product-family/glossary/step-ticket.md) the core
issues to it for that one step and one attempt or, as a verify run, the code it tests. Any driver,
such as the team's CI, a machine identity or the daemon, may ask for a step run, and the sweep asks
only for the verify run, so no CI needs the daemon. The core stays passive: it starts a run only
when asked. The trusted repository and the attempts repository keep their CI definition in
themselves, so that the commit the core reads back from the CI says which definition ran.

The run proof decides the rest. Where every run plow started for an attempt, one that got and gave
nothing aside, was proved by a token the CI signs (`signed`), a team may turn plow merge on. Where a run proved itself with a key of its
own (`read_back`), attempts and step runs work the same way, plow merge is off and a person merges.
Where a run can prove nothing (`none`), no attempt and no step run starts. An attempt's key is
bought in one way on every CI, with the
[attempt ticket](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md) the
core hands to the run it started. [0015](0015-one-api-over-code-hosts-and-cis.md) says why.

## Consequences

- A team's process is configuration, not code. plow's core must handle calls in any order and
  refuse the ones whose preconditions fail, with a reason a person can act on.
- Waiting for a person costs nothing: money is reserved per attempt, never per task.
- Without the daemon, a scheduled `sweepRepository` reconciles merges and applies `/plow` commands
  and plow markers, a sweep interval later, and the team's CI may still call `reconcileMerge` after
  a merge (FEAT-0's decision 0011, which answers OQ-10 and OQ-11).
