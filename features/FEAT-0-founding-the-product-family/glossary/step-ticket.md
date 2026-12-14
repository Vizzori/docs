# Step ticket

A single-use credential that plow's core issues to a CI run it started itself, a step run, so that
the run can call one privileged step for one attempt: validateAttempt, applyAttempt,
recordVerification or mergeTask.

A call from a team's own CI could come from any job the team configured, and the team can edit that
job, the one that reports its own test results included. plow therefore takes those four steps, on
every identity tier, only from a step run the core started through the CI port in the team's trusted
[repository](repository.md), and only with the step ticket the core issued to that run. Any
[driver](driver.md), such as the team's CI, a [machine identity](machine-identity.md) or the daemon,
may ask the core to start a step run through `requestStepRun`, and the [sweep](sweep.md) asks only
for the verify run, so no tier needs the daemon. A step ticket is bound to one step and one attempt,
works once, and lives until its step run ends or a short time after the run fetches it, whichever
comes first.

The core starts a step run only on a protected branch of the trusted repository, and binds the
ticket to the run reference the CI port gave for that run. It hands the ticket only
to that run, never through the CI's own variables, run parameters, inputs or logs, which people
and other jobs can read: the step run fetches it from the core with its own workload identity
token, and sends that token beside the ticket when it calls the step, so that a ticket presented
from any other run is refused. For a CI whose token cannot name the run, how the ticket reaches
the step run is decided by the later feature that adds that CI. It is not a
[one-time ticket](one-time-ticket.md),
which sluice issues and which buys an attempt key. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
