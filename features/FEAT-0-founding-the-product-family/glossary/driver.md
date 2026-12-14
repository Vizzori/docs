# Driver

Whatever calls plow's [steps](step.md) in the order it chooses: a CI definition in a team's own
continuous integration (CI), a cron script, or plow's optional daemon.

The driver is where a team's process lives: test-first with a gate, code first and tests after, or code and
tests in two CI runs with two gates are different orders of the same calls. A driver holds no
right that the steps lack. The rules that keep a team safe are held by plow's core and by sluice,
which answer whatever driver calls them and refuse a call that breaks an invariant.

On every CI a driver does not call validate, apply, verify or merge itself: it asks plow's core to
start a step run, a CI run the core starts in the team's trusted [repository](repository.md) for
that one step and that one attempt, which calls the step with its [step ticket](step-ticket.md).
Below the strong identity tier no attempt starts until the later feature that adds such a CI
answers OQ-34 in [the intent](../intent.md). At the ticket tier, whose token cannot name the run,
no step run starts until that feature also decides how it gets its step ticket (OQ-42).

The daemon is a driver like any other. It adds host webhooks, a queue and waiting for a person
without re-running the team's CI; without it, the team's CI and the scheduled [sweep](sweep.md) do
that work, on every identity tier.
