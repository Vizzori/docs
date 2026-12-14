# Machine identity

An account that is neither a person nor a [CI job](ci-job.md), which the config allows for one
[repository](repository.md), and with which a [driver](driver.md) calls plow's [steps](step.md)
when it has no [workload identity token](workload-identity-token.md) plow takes: a cron script, the
daemon, or a team's CI whose tokens do not name the CI project, the run, the ref and its kind, or
cannot tell a fork. It calls with the `machineToken` scheme, holds no plow right beyond the
unprivileged steps it calls, and never calls validateAttempt, applyAttempt or mergeTask, nor reports
a verify result: it asks plow's core to start a step run for them. A CI keeps a machine token in a
secret that no run of an unmerged commit can read.

It is neither a launcher identity, which starts attempt runs and step runs, nor the trigger
identity, which starts a new run of a team's CI for a released task, and it writes no code, pull
request, comment or marker: those stay with the [bot-applier](bot-applier.md). Where a CI runs a
schedule as a code host account, the config names the account that stands for the machine identity
of the [sweep](sweep.md). That account is a bot or a service that holds no more than `write`, which
the core checks in every such sweep, and its approvals count as a bot's (PLOW-SWEEP). Who issues a
machine identity's token, and how plow's core verifies it, is OQ-43 in [the intent](../intent.md).
See [the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
