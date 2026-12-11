# 4. The driver sets the order of steps

Status: accepted
Date: 2026-12-11

## Context

Teams work differently, even inside one company. One writes tests first and gates on them. One
writes the code, then the tests, then gates once. One keeps code and tests apart, in two pipelines
with two gates, sometimes in two repositories owned by two teams. A tool that fixes one order is
wrong for most of them.

The rules that keep a team safe must not depend on that order. If the limit on attempts or the
check for a signed verdict lived in the team's pipeline, a team could switch it off by editing its
own pipeline.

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
   rounds, attempts and budget are preconditions in the core, not logic in the pipeline. A
   repeated continuous integration (CI) job creates no new attempt and no new reservation.
3. **[Drivers](../../features/FEAT-0-founding-the-product-family/glossary/driver.md).** The
   driver decides which steps run and in what order: a GitLab CI pipeline, a Jenkinsfile, a cron
   script, or plow's optional daemon. A driver holds no right the steps lack.

The processes above become different orders of the same calls. A person can stand in for an agent
at any step by bringing the artifact instead (the provide step). Presets generate a pipeline
template for a team that does not want to write one.

| | Script driver | Daemon driver |
|---|---|---|
| Started by | the team's pipeline or cron | GitLab webhooks and a queue |
| Order of steps | in the team's pipeline | in plow's state machine |
| Retries and timeouts | the CI's own | the daemon's own |
| Waiting days for a person | a label or comment restarts the pipeline | the daemon waits |
| What to install | sluice and plow's core | the same; the daemon is a switch in the core's chart |

The core tells a legitimate call from another by the caller's identity, not by trusting the
driver. On GitLab that is the job's OpenID Connect (OIDC) id_token. Privileged steps (signing,
apply, merge) run in the core or in a trusted project whose top-level pipeline file is the
company's own, on a protected branch. Pipelines from forks are refused. A CI whose id_tokens cannot
be trusted gets a one-time ticket from the core instead
([one-time ticket](../../features/FEAT-0-founding-the-product-family/glossary/one-time-ticket.md)).

## Consequences

- A team's process is configuration, not code. plow's core must handle calls in any order and
  refuse the ones whose preconditions fail, with a reason a person can act on.
- Waiting for a person costs nothing: money is reserved per attempt, never per task.
- Without the daemon, a scheduled `sweepProject` reconciles merges and applies `/plow` commands and
  plow labels, a sweep interval later, and a pipeline may still call `reconcileMerge` after a merge
  (FEAT-0's decision 0011, which answers OQ-10 and OQ-11).
