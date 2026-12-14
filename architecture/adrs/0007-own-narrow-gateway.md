# 7. Our own narrow gateway; LiteLLM only as a pilot bridge

Status: accepted
Date: 2026-12-11

## Context

Every model call in the family passes a gateway that holds the model providers' keys, issues a key
with a budget for each attempt, and counts the money. That makes the gateway part of the chain of
trust, as sensitive as an identity provider.

plow needs only a narrow slice of a gateway: a key with a budget and a time to live (TTL), a budget
per team, the list of models a team may use, the spend of one key, and the three request formats
passed through without conversion (Anthropic Messages, OpenAI Responses, OpenAI Chat Completions).
It does not need a user interface, caching, guardrails or fallback between models.

General-purpose gateways such as LiteLLM do far more than that. A large upstream that changes
quickly brings its code, its release lines and its security channel into the trust chain, along
with any gap in its budget accounting. Forking one does not remove those ties; it keeps them and
adds the work of carrying the fork.

## Decision

- **The target is our own narrow gateway, sluice.** Its scope is written down and kept: no user
  interface, no single sign-on, no fallback, caching, guardrails, batch, realtime or format
  conversion.
- **LiteLLM is only a pilot bridge**, used if a pilot cannot wait for sluice. It is built from
  source at the recorded commit of a release tag, never taken from a tag or an image alone, is not
  forked as a base, and carries at most two emergency patches. Before it serves a
  pilot it passes the same gateway test suite that sluice must pass.
- **Bridge and sluice are two adapters behind one thin application programming interface (API).**
  plow sees the gateway only through its adapter: register an attempt, issue its
  [attempt ticket](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md),
  read the spend of its key and revoke it; create and update a team. Changing the gateway changes
  one adapter, not plow.
- **Kill criterion for the bridge:** it is switched off once sluice passes a canary. One team moves
  to sluice first, and its metered spend is reconciled with the provider's billing every day; when
  the gap and the overspend stay below the recorded thresholds for the whole canary, the other
  teams move and the bridge is turned off. Before the canary, sluice passes the same gateway test
  suite as the bridge and plow's gateway-adapter contract tests. (The thresholds are open question
  OQ-14 in FEAT-0.)
- **Stop criterion for sluice:** if the sluice core prototype runs at roughly twice its estimated
  size or effort, or fails thresholds of the gateway test suite that LiteLLM passes, work on our
  own core stops, the bridge stays (still at most two patches), and this decision is made again and
  written down.

## Consequences

- The hardest risks move to us: metering of broken streams, correct prices, reconciliation with
  the provider's billing, and the security of our own code. sluice's requirements and its
  conformance tests carry them.
- The same adapter seam lets other users put another gateway behind plow.
- A cost the gateway failed to record is invisible to plow's own limits too, so a daily
  reconciliation with each provider's billing is needed with either gateway.
