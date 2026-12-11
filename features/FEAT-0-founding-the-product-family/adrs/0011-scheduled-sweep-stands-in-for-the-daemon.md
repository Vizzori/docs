# 11. A scheduled sweep stands in for the daemon

Status: accepted
Date: 2026-12-11

## Context

plow's core is passive: it answers steps and starts nothing on its own. Some work has no step that
a pipeline would naturally call at the right moment: a merge to reconcile, a `/plow` comment or a
plow label to apply, a reminder that is due, a task whose deadline passed, an attempt whose job
ended while nobody was waiting for it. The optional daemon does this from GitLab webhooks and its
own timers. GitLab does not guarantee that a webhook arrives, and turns a webhook off after
repeated failed deliveries. A team may also run no daemon at all.

## Decision

- plow offers one more step, `sweepProject`: for one project, it does what webhooks and timers
  would. The design notes decide the pieces: reconciliation on a schedule as well as by webhook,
  a cron script with its own service account, and a label or comment that restarts a pipeline
  after a rights check. Gathering them into one scheduled call is this feature's own choice. It reconciles unreconciled merges, records ended attempts, applies new commands and
  labels, sends due reminders and escalations, stops tasks past their deadline, starts deep
  reviews held over by the team's daily ceiling once the next day has begun, finds orphaned
  units, and reports a webhook that GitLab turned off.
- A driver calls the sweep on a schedule: a scheduled pipeline of the project, a cron script
  through its service account, or the daemon's timer. The daemon calls it too, so that a missed
  webhook delays an action but never loses it.
- The sweep handles no item twice and takes no artifact from its caller. It starts no plan, tests
  or code attempt, pushes nothing and merges nothing; every write it causes, a deep review that a
  reconciliation or a command it applies has run included, is one the core would make for the
  matching webhook.
- When a command releases a waiting task, the core restarts the task's pipeline through a pipeline
  account that holds no Maintainer role in the target project, after it checked the person's right
  through the GitLab API.

## Consequences

- `/plow` commands and reconciliation work without the daemon, a sweep interval later than with
  it. OQ-10 and OQ-11 are answered by this decision.
- The daemon is a latency and convenience switch, never a correctness one
  ([the step order decision](../../../architecture/adrs/0004-driver-sets-step-order.md)).
- PLOW-SWEEP, PLOW-COMMANDS, PLOW-EVENTS and PLOW-ARCH-DRIVER carry this decision.
