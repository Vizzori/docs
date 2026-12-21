# 2. Process, library and command-line edges carry no operation

Status: accepted
Date: 2026-12-11

## Context

Not every call in the family goes over an application programming interface (API) with an
operation id:

- vizzori's loam adapter runs loam's command-line tool (CLI) as a read-only process and reads its
  JavaScript Object Notation (JSON) envelope.
- plow reads tasks from loam only through that adapter.
- plow's validator calls vizzori's model-free checks and spec-source adapters in process, as a
  library.
- A team's continuous integration (CI) runs plow's steps through the plow CLI.

loam joins a `calls` edge to a contract through `metadata { op }`. These calls have no operation
to name. loam also reads a `calls` edge without an operation whose title starts with "Call" as a
missing operation link (`spine.op-link-missing`).

## Decision

- A process, library or CLI call is a `calls` edge with no `metadata { op }`, and its title does
  not start with "Call". The title says how the call is made ("runs loam read-only, as a process";
  "in process, as a library").
- Where the CLI only fronts an API (the team CI running plow's steps), the edge from the team CI to
  plow is drawn once per step operation, with `metadata { op }`, because the CLI calls the steps API.
- A fleet flow hop over such an edge stays unlinked on purpose. Its title describes the call in
  words, not with an operation id it does not have.

## Consequences

- `loam validate` warns once per hop over these edges in a fleet flow: `usecase.step-unlinked`
  where the edge is the only one between the two products (plow to loam, in `flow_task_from_source`
  and `flow_review`), and
  `usecase.step-contested` where operation edges run beside it (plow to vizzori, where
  `submitReview` and `getReview` share the pair). These warnings are inherent, not debts.
- A step title can pick one of several edges only by opening with the operation id it carries. A
  library edge carries none, so no title can pick it, and the contested warning stays on the two
  flows that walk plow's library call into vizzori (`flow_validate_and_apply`,
  `flow_protected_path_refused`).
- Once vizzori's model is living, plow's own validate flow (`uc_plow_validate_apply`) warns
  `usecase.step-unlinked` on its validator-to-vizzori hop for the same reason.
- When vizzori publishes a schema for its library or loam an operation-like contract for its
  envelope, these edges can gain a join in a later feature.
