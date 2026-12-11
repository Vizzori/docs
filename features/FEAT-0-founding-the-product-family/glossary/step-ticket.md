# Step ticket

A single-use credential that plow's core issues to a CI run it started itself, a step run, so that
below the strong tier the run can call one step for one attempt that at the strong tier only a CI
job with a strong token may call: validateAttempt, applyAttempt or recordVerification.

Below strong, a [workload identity token](workload-identity-token.md) cannot tell plow which job of
a run made a call, or which CI definition that job ran, so a call from a team's own CI could come
from any job the team configured. plow therefore takes those three steps below strong only from a
step run the core started through the CI port, and only with the step ticket the core issued to
that run for that one step and that attempt. The verify run that records a verify result is a step
run like the others. Any caller, the [driver](driver.md), the [sweep](sweep.md) or the daemon, may
ask the core to start a step run, so no tier needs the daemon. A step ticket is bound to one step
and one attempt, lives a short time and works once. It is not a [one-time ticket](one-time-ticket.md),
which sluice issues and which buys an attempt key. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
