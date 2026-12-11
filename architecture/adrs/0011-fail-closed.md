# 11. Every gate fails closed

Status: accepted
Date: 2026-12-11

## Context

The family is a chain of gates: a budget reservation before a model call, a signed verdict before a
push, a journal entry before a step counts, a metric before a deploy is called healthy. Each gate
can be unable to decide: its store is down, its input is missing, its answer did not come in time.

A gate that passes by default when it cannot decide is no gate. An outage, or an attacker who can
cause one, turns it off.

## Decision

When a check, a budget reservation, a record or a metric cannot be done, the step refuses. Nothing
passes by default.

- **Budget store down:** sluice refuses the request before anything is sent to the provider, and
  says so (`store_unavailable`). With no
  [reservation](../../features/FEAT-0-founding-the-product-family/glossary/reservation.md) there
  is no key and no attempt.
- **Budget exhausted:** the request is refused and must not be retried (`budget_exceeded`). This is
  different from a busy key (`rate_limited`), which may retry.
- **Unknown usage in a provider's answer:** sluice charges the full reservation and raises an
  alert, rather than charging nothing.
- **Verdict missing:** apply refuses (`verdict_missing`).
- **Journal unwritable:** a step plow's core cannot record fails; an unrecorded step did not
  happen ([journal](../../features/FEAT-0-founding-the-product-family/glossary/journal.md)).
- **Metric missing:** the metrics gate fails. An empty query result is a failure, not a pass.
- **No review verdict in time:** the review level goes up, never down.

## Consequences

- Outages become visible as refusals with a reason, and a person sees them, instead of silent
  passes nobody notices.
- Availability of sluice's store and plow's journal is part of the family's safety, not only of its
  uptime.
- This is the `fail-closed` obligation, tagged on sluice's core and its store edge, plow's core and
  its journal edge, and the metrics gate and its metrics edge.
