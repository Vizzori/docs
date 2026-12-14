# Machine identity

An account that is neither a person nor a [CI job](ci-job.md), which the config allows for one
[repository](repository.md), and with which a [driver](driver.md) calls plow's [steps](step.md)
when it has no [workload identity token](workload-identity-token.md) the step accepts: a cron
script, the daemon, or a team's CI below the tier a step needs. It calls with the `machineToken`
scheme, holds no plow right beyond the unprivileged steps it calls, and never calls
validateAttempt, applyAttempt, recordVerification or mergeTask: it asks plow's core to start a step
run for them.

It is neither a launcher identity, which starts attempt runs and step runs, nor the trigger
identity, which starts a new run of a team's CI for a released task, and it writes no code, pull request, comment or marker: those
stay with the [bot-applier](bot-applier.md). On GitLab a code host account that the config names
for it owns the pipeline schedule that runs the [sweep](sweep.md), so a scheduled run's token names
that account as the run's trigger actor. GitLab requires that account to hold the Developer role
and merge permission on the protected branch, so it is a service account capped at write, which
the core checks in every sweep, and its approvals count as a bot's (PLOW-SWEEP,
PLOW-ARCH-GITLAB-ADAPTER). Who issues its token, and how plow's core verifies it, is OQ-43 in
[the intent](../intent.md). See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
