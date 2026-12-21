# 10. One version set for the whole family

Status: accepted
Date: 2026-12-11

## Context

Four products in four repositories release on their own schedules. plow calls vizzori as a library
and over its application programming interface (API), calls sluice over the Hypertext Transfer Protocol (HTTP), and reads loam
through vizzori's adapter. Any pair of versions can disagree about a schema, a status code or a
meaning, and the disagreement shows up only when they run together.

There is no shared contracts package ([0014](0014-dependency-direction.md)), so nothing at build
time keeps the four in step.

## Decision

- plow's [rig](../../features/FEAT-0-founding-the-product-family/glossary/rig.md) pins one version
  of each of the four products and runs them together with their contract tests.
- A [version set](../../features/FEAT-0-founding-the-product-family/glossary/version-set.md) is
  tagged only when the full rig passes, and so does an upgrade from the previous set. The tagged
  sets are the compatibility matrix.
- Images and packages enter a trusted zone only by digest from a tagged version set, with their
  signatures and provenance checked first.
- Pull requests, including those from forks, run unit and contract tests and the rig with a mock
  model only: no secrets and no real code host or continuous integration (CI) system.

## Consequences

- A user upgrades the family by moving to the next version set, not product by product.
- A product can still release alone; it just joins a version set only once the rig is green with
  it.
- sluice's mock provider and its conformance tests exist for the rig; the mock is off in
  production.
