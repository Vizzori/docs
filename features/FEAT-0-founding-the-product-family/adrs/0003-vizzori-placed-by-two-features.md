# 3. vizzori's product element is placed by two features

Status: accepted
Date: 2026-12-11

## Context

vizzori is introduced by FEAT-1, which designs its interior: seven bounded contexts and its review
contract. FEAT-0 needs to draw vizzori's place in the family now, while FEAT-1 is still in flight:
plow calls vizzori's review operations and its library, vizzori calls sluice and loam.

loam has no "pending" grace for an element that another in-flight feature introduces. An edge to
such an element is `delta.merge-refused`, an error, and while that error stands none of the
feature's flows is graded. A call to an operation another in-flight feature defines is only a
warning (`c4-api.op-pending`).

## Decision

- `svc_vizzori` is tagged by both features, `#FEAT-0` and `#FEAT-1`, at the product level only, with
  its `metadata { service 'vizzori' }` binding. FEAT-0 draws no part of vizzori's interior.
- Whichever feature archives first places the element on the map; the other finds it there.
- **Archive FEAT-1 first, and FEAT-0 in the same change.** `loam dependencies` orders FEAT-1
  first, because FEAT-0 calls `submitReview` and `getReview`, which FEAT-1 defines. FEAT-1 places
  sluice the way this decision places vizzori, so neither feature archives cleanly alone. An archive
  rehearsal on a scratch copy of the docs repo, with loam 0.2.0-alpha.22, measured it: archiving
  FEAT-1 alone leaves `landscape.binding-unknown` for sluice, archiving FEAT-0 alone leaves the
  same error for vizzori, and both archived together, FEAT-1 first, leave no errors. The order is
  the default of OQ-8 in [the intent](../intent.md), which the family owner decides.

## Consequences

- FEAT-0 carries one expected `c4.uncovered` warning ("Covers: vizzori"), because FEAT-0 writes no
  requirement for vizzori; FEAT-1's architecture requirements cover it.
- FEAT-0 carries two `c4-api.op-pending` warnings and two `c4.op-ungoverned` warnings, for
  `submitReview` and `getReview`, and one `service.no-requirement-delta` warning for vizzori, until
  FEAT-1 is archived.
- The description of `svc_vizzori` says what the whole family expects of vizzori, including parts
  FEAT-1 does not design (the library and command-line tool, which a later vizzori feature brings).
  FEAT-1 was edited to match the family design and carries the same description word for word.
  Where FEAT-1 and the family design still differ, the difference is an open question in
  [the intent](../intent.md).
