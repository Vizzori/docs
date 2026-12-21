# 1. sluice's product element is placed by two features

Status: accepted
Date: 2026-12-11

## Context

vizzori reaches models only through sluice, the family's model gateway, so this feature has to draw
vizzori's one way out: an edge from Model access's sluice client to sluice. sluice is introduced by
FEAT-0, which designs its interior and is still in flight.

loam has no "pending" grace for an element that another in-flight feature introduces. Drawn as
context, an edge to `svc_sluice` cannot be resolved, which is an error, and while it stands none of
this feature's flows is graded. FEAT-0 met the same problem the other way round, for vizzori, and
solved it in its own decision 0003, "vizzori's product element is placed by two features".

## Decision

- `svc_sluice` is tagged by both features, `#FEAT-0` and `#FEAT-1`, at the product level only, with
  its `metadata { service 'sluice' }` binding and FEAT-0's description of it, word for word. This
  feature draws no part of sluice's interior and calls none of its operations by name.
- The only edge this feature draws to sluice runs from `svc_vizzori.gateway.sluiceClient` to
  `svc_sluice`, with no operation: a connection profile picks one of the three request formats
  sluice passes through. FEAT-0 draws vizzori's product-level edges to sluice, the trusted edge and
  its `createMessage` operation among them.
- Whichever feature archives first places the element on the map; the other finds it there. The
  order FEAT-0's decision 0003 sets stands: this feature first, because FEAT-0 calls `submitReview`
  and `getReview`, which this feature defines.

## Consequences

- This feature carries one expected `c4.uncovered` warning for sluice ("Covers: sluice") and one
  `service.no-requirement-delta` warning for sluice, because it writes no requirement for sluice;
  FEAT-0's sluice requirements cover it.
- Neither archive order is clean in between. Archiving this feature alone puts sluice on the map
  before `services/sluice/` exists, which is `landscape.binding-unknown`, an error, until FEAT-0 is
  archived; archiving FEAT-0 alone does the same for vizzori. Only after both is the map clean:
  rehearsed on a scratch copy on 2026-12-11, this feature first, `validate --all` then reports no
  errors. How the two are archived is FEAT-0's open question OQ-8, the family owner's to answer.
- `svc_vizzori` here also carries FEAT-0's description of vizzori, word for word, so that both features
  say the same thing about the element they share.
