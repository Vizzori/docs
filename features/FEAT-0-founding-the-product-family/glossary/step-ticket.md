# Step ticket

A single-use credential that plow's core issues to a CI run it started itself, a step run, so that
the run can call one privileged step for one attempt: validateAttempt, applyAttempt or mergeTask.

A call from a team's own CI could come from any job the team configured, and the team can edit that
job. plow therefore takes those three steps, on every CI, only from a step run the core started
through the CI port in the team's trusted [repository](repository.md), and only with the step ticket
the core issued to that run. Any [driver](driver.md), such as the team's CI, a
[machine identity](machine-identity.md) or the daemon, may ask the core to start a step run through
`requestStepRun`, so no CI needs the daemon. A verify run gets no step ticket, because it calls no
step: it gets the code it tests, and the core reads its result from the run.

The core starts a step run only on a protected branch of the trusted repository, and binds the
ticket to the run reference the CI port gave for that run. The run claims its ticket with
`claimRun`, after it has given its [run proof](run-proof.md). The ticket is never in the CI's own
variables, run parameters, inputs or logs, which people and other jobs can read. It is bound to one
step and one attempt, says what the step acts on and works once. It lives until its step run ends or
a short time after the core hands it over, whichever comes first, and never lapses while the run
waits in the CI's queue. The run sends its proof again beside the ticket when it calls the step, so
a ticket presented from any other run is refused.

It is not an [attempt ticket](attempt-ticket.md), which sluice issues and which buys an attempt key.
See [the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
