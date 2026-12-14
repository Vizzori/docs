# Driver

Whatever calls plow's [steps](step.md) in the order it chooses: a CI definition in a team's own
continuous integration (CI), a cron script, or plow's optional daemon.

The driver is where a team's process lives: test-first with a gate, code first and tests after, or code and
tests in two CI runs with two gates are different orders of the same calls. A driver holds no
right that the steps lack. The rules that keep a team safe are held by plow's core and by sluice,
which answer whatever driver calls them and refuse a call that breaks an invariant.

A team's CI calls with the [workload identity token](workload-identity-token.md) its CI signs or,
where that token does not say enough, as a [machine identity](machine-identity.md), like a cron
script and the daemon.

On every CI a driver does not call validate, apply or merge itself: it asks plow's core to start a
step run, a CI run the core starts in the team's trusted [repository](repository.md) for that one
step and that one attempt, which calls the step with its [step ticket](step-ticket.md). It does not
report a verify result either: it asks for the verify run in the same way, and the core reads the
result from that run. Where a CI run can give no [run proof](run-proof.md), no attempt and no step
run starts.

The daemon is a driver like any other. It adds host webhooks, a queue and waiting for a person
without re-running the team's CI; without it, the team's CI and the scheduled [sweep](sweep.md) do
that work, on every CI.
