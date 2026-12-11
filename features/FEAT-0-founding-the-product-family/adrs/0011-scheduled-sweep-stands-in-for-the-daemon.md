# 11. A scheduled sweep stands in for the daemon

Status: accepted
Date: 2026-12-11

## Context

plow's core is passive: it answers steps and starts nothing on its own. Some work has no step that
a team's CI would naturally call at the right moment: a merge to reconcile, a `/plow` comment or a
plow marker to apply, a reminder that is due, a task whose deadline passed, an attempt whose CI job
ended while nobody was waiting for it. The optional daemon does this from host webhooks and its
own timers. No host guarantees that a webhook arrives, a host may turn a webhook off after
repeated failed deliveries, and from a host that offers no way to authenticate a delivery the
daemon takes no webhook at all (PLOW-CAPABILITIES). A team may also run no daemon at all.

Below the strong identity tier, three steps may be called only from a CI run the core itself
started (PLOW-IDENTITY-TIERS). That must not make the daemon necessary either.

## Decision

- plow offers one more step, `sweepRepository`: for one repository, it does what webhooks and
  timers would. The design notes decide the pieces: reconciliation on a schedule as well as by
  webhook, a cron script with its own machine identity, and a marker or comment that re-runs the
  team's CI after a rights check. Gathering them into one scheduled call is this feature's own
  choice. It reconciles unreconciled merges, records ended attempts, applies new commands and
  the new markers whose setter the code host names, sends due reminders and escalations, stops
  tasks past their deadline, starts deep reviews held over by the team's daily ceiling once the
  next day has begun, finds orphaned units, checks the bot's posture and the hardening of the
  team's attempts repositories again, withdrawing from sluice an attempts repository that fails,
  and reports a webhook that the host turned off, and one whose state it cannot read as unknown,
  never as on.
- A driver calls the sweep on a schedule: a scheduled CI run of the repository, a cron script
  through its machine identity, or the daemon's timer. The daemon calls it too, so that a missed
  webhook delays an action but never loses it. The sweep acts only on what the hosts record, and
  starts no step run but the verify run requestStepRun would start for the same caller, so
  a scheduled CI run of the repository may call it on the run-level identity tier as well as the
  strong one, but only one started by the machine identity the config allows for the
  repository's sweep, as the run identity's `triggerActor` shows; where the CI's profile maps no
  `triggerActor`, and on any tier, that machine identity or the daemon calls it with its own
  token (PLOW-SWEEP, PLOW-IDENTITY-TIERS).
- The sweep handles no item twice and takes no artifact from its caller. It starts no plan, tests
  or code attempt, pushes nothing and merges nothing; every write it causes, a deep review that a
  reconciliation or a command it applies has run included, is one the core would make for the
  matching webhook, or is a verify run requestStepRun would start.
- When a command, or a plow marker whose setter the code host names, releases a waiting task, the
  core re-runs the team's CI for the task through the CI port, with the trigger identity, which
  holds less than maintain permission in the target repository, and only after it checked the
  person's right through the code host port (PLOW-PORT-CI, PLOW-PORT-CODE-HOST).
- The daemon stays optional on every identity tier. Below the strong tier, validateAttempt,
  applyAttempt and recordVerification are taken only from a step run: a CI run the core itself
  started through the CI port for that one step and that one attempt, presenting the single-use
  [step ticket](../glossary/step-ticket.md) the core issued to it (PLOW-IDENTITY-TIERS); mergeTask
  stays off there, and a person merges (PLOW-CAPABILITIES). Any driver the repository's steps
  accept, that is the repository's own CI with its token on a tier that accepts it for
  requestStepRun, or a machine identity or the daemon the config allows for the repository, may
  ask the core to start a step run, and the sweep itself asks only for the verify step run of an
  applied attempt; the step run,
  not its caller, then calls the step, under that step's own preconditions. Which repository and
  which identity start step runs is OQ-42 in [the intent](../intent.md); until it is answered, the
  core starts them in the team's trusted repository, through a launcher identity of their own that
  holds permission in the trusted repository only, apart from the one that starts attempts.

## Consequences

- `/plow` commands and reconciliation work without the daemon, a sweep interval later than with
  it, and below the strong tier a driver gets its step runs without it too. OQ-10 and OQ-11 are
  answered by this decision.
- The daemon is a latency and convenience switch on every identity tier, never a correctness one
  ([the step order decision](../../../architecture/adrs/0004-driver-sets-step-order.md)): no tier
  and no step needs it, and a host whose webhooks cannot be authenticated costs only latency.
- PLOW-SWEEP, PLOW-COMMANDS, PLOW-EVENTS, PLOW-IDENTITY-TIERS and PLOW-ARCH-DRIVER carry this
  decision.
