# 14. Machines have one limit for all teams, and tasks stand in a fair line

Status: proposed
Date: 2026-12-15

## Context

Each attempt and each verify run takes a fresh virtual machine that is thrown away afterwards
([the system's decision 0008](../../../architecture/adrs/0008-attempt-in-disposable-vm.md)). A team
may have four tasks with an attempt at once by default, but nothing limits all teams together: twenty
teams could start eighty attempts, and their verify runs come on top. A task may now also start by
itself when its spec is merged (PLOW-INTAKE), so no person's pace holds this back.

A load balancer in the usual sense does not help. It spreads requests over machines that are already
there, while here each request creates one. What is missing is a limit, and a rule for who goes next.

| Answer | What it gives | What it costs |
|---|---|---|
| Leave it to the CI's own queue | nothing to build | a pool that grows by itself has no limit; a waiting job already holds its budget; whoever asks most goes first |
| Reuse machines between attempts | fewer starts | what one attempt leaves behind reaches the next, which decision 0008 exists to prevent |
| A limit and a plain refusal | simple | whoever happens to ask at the right moment wins, and a small team can wait forever |
| A limit, and a line each driver keeps its place in by asking again | a fair order | the team's CI run hangs while it waits, and a task loses its place when that run times out |
| A limit, and a line that calls the task | a known ceiling and a fair order, and nobody waits beside it | the core keeps the line and re-runs the team's CI |

## Decision

- plow takes the last answer. The company sets the most machines for each runner pool, ten by
  default, and no layer can switch the limit off.
- Attempts and verify runs take a place. The short trusted step runs, which validate, apply and
  merge, take none.
- Work that is nearly done goes first: verify runs, then work on an open pull request, then new tasks.
  Among equals the team with the fewest machines running goes first, then the longest wait.
- The core stays passive ([the system's decision 0004](../../../architecture/adrs/0004-driver-sets-step-order.md)):
  it puts the task in line and the driver's run ends. When the turn comes, the core keeps the place for
  a short time and re-runs the team's CI for the task, as it does after a person's answer. No money is
  reserved while a task stands in line.
- A CI that misses its call twice in a row makes the task wait for a person, so that plow does not call
  a broken one forever.

## Consequences

- On a busy day tasks take longer, and nobody is called for it: a full pool is no reason for a person.
- The limit counts what plow starts. How many machines a pool really has, and whether it keeps clean
  ones ready, stays with the platform that runs the pool; a limit above that leaves the rest to the
  CI's own queue.
- plow notices a free place only when something calls it: the end of a run it records, or a sweep. The
  sweep of any repository does it for every team, so a sweep every few minutes keeps the line moving.
- Ten is a starting value. The company sets its own from what its pool can carry.
- PLOW-CAPACITY carries this decision. It also proposes the answer to OQ-36.
