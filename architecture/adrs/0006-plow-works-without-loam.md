# 6. plow works without loam

Status: accepted
Date: 2026-12-11

## Context

loam is the strongest task source the family has: stable unit ids, changes that span several
services, calls checked against OpenAPI, and a strict gate after merge. But most teams that would
try plow keep their requirements elsewhere: in OpenSpec, Kiro or Spec Kit, or in nothing more than
an issue. Tying plow to loam would shut them out.

Teams also differ in who does what. Some want an agent at every stage; some write the tests
themselves and let an agent write the code; some want a person to take one unit by hand.

## Decision

- **A task's input is `{source, change, repository, sha}`**, not "a loam feature". A
  [spec-source adapter](../../features/FEAT-0-founding-the-product-family/glossary/spec-source-adapter.md)
  turns a change into units.
- **The adapters live in vizzori.** plow already depends on vizzori, and review needs the same spec
  context. Adapters exist for loam, OpenSpec, Kiro, Spec Kit and an issue template.
- **What an adapter does:** list the changes ready for work; split a change into units (id, text,
  acceptance criteria, order, whether it can run in parallel, a hint about files); give the context
  for an agent's brief and for review; check the spec's structure; and name its spec folders, which
  become protected paths.
- **With no spec tool at all**, a team uses plow's issue template: what is needed, done when, where
  to look, what not to touch, and an optional check (a command or a test that fails now). plow
  guarantees what the task gives it: text alone gets a draft pull request; acceptance criteria add
  a model review, point by point; a failing test or command is the strongest gate. plow reads the
  issue through its tracker port; where a team has no tracker, this source is off
  ([0015](0015-one-api-over-code-hosts-and-cis.md)).
- **A person can do any stage.** The stages are source, plan, tests, implement, verify and review,
  and each names who does it: a tool, an agent, a person, or nobody. A person brings the artifact
  through the provide step, and it passes the same checks as an agent's. Every artifact carries its
  provenance: agent, person or tool.
- **A checkbox is not proof.** A unit is done when verify and vizzori have passed, not when a
  `tasks.md` box is ticked; the agent could tick it itself. A unit is keyed by change, number and a
  hash of its text, so a regenerated plan makes the task stale instead of silently renumbering it.

## Consequences

- loam's extras are an upgrade, not a precondition: changes across services, calls checked against
  contracts, and the strict gate after merge.
- plow reads tasks from loam through vizzori's loam adapter, never directly
  ([0014](0014-dependency-direction.md)).
- Each spec tool's version is pinned, as loam's is, and each adapter is tested against fixtures from
  real repositories.
- Whether to accept text-only tasks at all becomes a per-team setting.
