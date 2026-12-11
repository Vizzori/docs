# Sweep

One scheduled call of plow's steps application programming interface (API), `sweepProject`, that
does for one project what webhooks and timers do when plow's daemon runs.

A sweep reconciles every merge that is not reconciled yet, records the end of every attempt whose
job has ended, applies the `/plow` commands and plow labels that people wrote since the last sweep,
sends the reminders and escalations that are due, stops the tasks whose deadline has passed,
starts the deep reviews held over until what held them back has passed, such as the team's daily ceiling once the next day has begun, finds orphaned units, and reports a webhook that GitLab turned off. It handles no item twice, and leaves
for the next sweep an item it cannot handle because GitLab or the gateway does not answer.

A [driver](driver.md) calls it on a schedule: a scheduled pipeline of the project, a cron script
through its service account, or the daemon's own timer. Because the sweep exists, the same
[steps](step.md) work with and without the daemon, and a missed webhook delays an action but never
loses it.
