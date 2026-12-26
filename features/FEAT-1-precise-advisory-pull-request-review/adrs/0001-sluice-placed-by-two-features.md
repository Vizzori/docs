# 1. sluice and the code host are placed by two features

Status: accepted; rewritten on 2026-12-27 for the basic review (the code host joins, and the edges
to sluice are two)
Date: 2026-12-11

## Context

The review reaches models only through sluice, and it reads and writes pull requests on a code host.
So this feature draws edges to both. Both are introduced by FEAT-0, which designs sluice's interior
and is still in flight.

loam has no "pending" grace for an element that another in-flight feature introduces. Drawn as
context, an edge to `svc_sluice` or `codeHost` cannot be resolved, which is an error, and while it
stands none of this feature's flows is graded. FEAT-0 met the same problem the other way round, for
vizzori, and solved it in its own decision 0003, "vizzori's product element is placed by two
features".

## Decision

- `svc_sluice` and `codeHost` are tagged by both features, `#FEAT-0` and `#FEAT-1`, with FEAT-0's
  description of each, word for word. sluice is drawn at the product level only, with its
  `metadata { service 'sluice' }` binding. This feature draws no part of sluice's interior.
- This feature draws two edges to sluice: from `svc_vizzori.decider`, which opens and closes passes,
  and from `svc_vizzori.think.modelClient`, which sends model requests. Neither names an operation.
  Which calls of sluice they become is question R13 in [the intent](../intent.md).
- `svc_vizzori` carries FEAT-0's description of vizzori, word for word, although it still speaks of
  an API and a library. The two features change that text together.
- `submitReview` and `getReview` stay named in
  [openapi.yaml](../specs/vizzori/openapi.yaml), as not built, because FEAT-0 draws plow calling
  them. Without the file those calls are `c4-api.op-undefined`, an error.

**One change will end all of this,** made together with whoever rewrites FEAT-0:

1. FEAT-0 loses plow, and with it the calls to `submitReview` and `getReview`; this feature loses
   openapi.yaml.
2. Both features get a description of vizzori that fits what it is now.
3. sluice's contract gets the pass and the answers R13 asks about, and the two edges here name
   their operations.
4. FEAT-0 stops citing the old answers of this feature, Q13 to Q27, and the requirements that left
   it. Until then they are read at commit
   [fcdc3f6](https://github.com/Vizzori/docs/blob/fcdc3f6/features/FEAT-1-precise-advisory-pull-request-review/intent.md).

## Consequences

- This feature carries expected warnings: `c4.uncovered` and `service.no-requirement-delta` for
  sluice, because FEAT-0 writes sluice's requirements, and two `api.op-unconsumed`, one for each
  operation nobody builds.
- Neither feature archives cleanly alone, as before: archiving this one puts sluice on the map
  before `services/sluice/` exists, which is `landscape.binding-unknown`, an error, until FEAT-0 is
  archived. How the two are archived is FEAT-0's open question OQ-8, the family owner's to answer.
