# 3. plumb's product element is placed by two features

Status: accepted
Date: 2026-12-11

## Context

plumb is introduced by FEAT-1, which designs its interior: seven bounded contexts and its review
contract. FEAT-0 needs to draw plumb's place in the family now, while FEAT-1 is still in flight:
plow calls plumb's review operations and its library, plumb calls sluice and loam.

loam has no "pending" grace for an element that another in-flight feature introduces. An edge to
such an element is `delta.merge-refused`, an error, and while that error stands none of the
feature's flows is graded. A call to an operation another in-flight feature defines is only a
warning (`c4-api.op-pending`).

## Decision

- `svc_plumb` is tagged by both features, `#FEAT-0` and `#FEAT-1`, at the product level only, with
  its `metadata { service 'plumb' }` binding. FEAT-0 draws no part of plumb's interior.
- Whichever feature archives first places the element on the map; the other finds it there.
- **Archive FEAT-1 first.** `loam dependencies` already orders it so, because FEAT-0 calls
  `submitReview` and `getReview`, which FEAT-1 defines. Both orders were rehearsed on a scratch copy
  and both end with no errors; archiving FEAT-0 first leaves `landscape.binding-unknown` for plumb
  until FEAT-1 lands.

## Consequences

- FEAT-0 carries one expected `c4.uncovered` warning ("Covers: plumb"), because FEAT-0 writes no
  requirement for plumb; FEAT-1's architecture requirements cover it.
- FEAT-0 carries two `c4-api.op-pending` warnings and two `c4.op-ungoverned` warnings, for
  `submitReview` and `getReview`, and one `service.no-requirement-delta` warning for plumb, until
  FEAT-1 is archived.
- The description of `svc_plumb` in FEAT-0 says what the whole family expects of plumb, including
  parts FEAT-1 does not yet design (the library and command-line tool). Where that differs from
  FEAT-1, the difference is an open question in FEAT-0's intent, never an edit to FEAT-1.
