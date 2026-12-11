# Sweep

One scheduled call of plow's steps application programming interface (API), `sweepRepository`, that
does for one [repository](repository.md) what webhooks and timers do when plow's daemon runs.

A sweep reconciles every merge that is not reconciled yet, records the end of every attempt whose
CI job has ended, applies the `/plow` commands that people wrote and the plow [markers](marker.md)
they set since the last sweep, a marker only where the host names who set it,
sends the reminders and escalations that are due, stops the tasks whose deadline has passed,
starts the deep reviews held over until what held them back has passed, such as the team's daily ceiling once the next day has begun, finds orphaned units, below the strong identity tier asks the core for the verify step run of each applied attempt whose verify has not run, as `requestStepRun` would, and reports a webhook that the host turned off, and one whose state it cannot read as unknown. It
checks the bot's posture and the hardening of the team's attempts repositories again, and withdraws
from sluice an attempts repository that fails. It handles no item twice, and leaves
for the next sweep an item it cannot handle because the code host, the CI or the gateway does not answer.

A [driver](driver.md) calls it on a schedule: a scheduled CI run of the repository, a cron script
through its machine identity, or the daemon's own timer. Because the sweep exists, the same
[steps](step.md) work with and without the daemon, and a missed webhook delays an action but never
loses it.
