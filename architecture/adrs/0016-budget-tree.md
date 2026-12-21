# 16. The budget tree: sluice holds the organisation's money, plow holds the work's

Status: proposed
Date: 2026-12-19

## Context

A team's monthly budget in sluice and a task budget in plow were enough for one team. A company
needs more: a limit for the whole company, a limit for each division inside it, a limit for each
team, and inside a team a limit for each kind of work and for each run of an agent. Money spent by
people, through the tools on their own machines, and money spent by agents also have to be kept
apart, because one can starve the other and because they are judged differently: a person's spend
is a cost of their day, an agent's spend is a cost of a task.

Meta's experience, as the press reported it in 2026, points the same way. A company of tens of
thousands of people spent tokens on a scale nobody had planned, staff tracked it on dashboards,
and the answer announced for January 2027 was a monthly budget for every employee by role group,
backed by larger pools that each organisation holds, covering contractors and automated agents
too, reviewed every month ([research](../../features/FEAT-2-spend-governance/intent.md)).

Two products could hold such a tree. sluice already holds the money: it reserves before every
request and refuses when it cannot, and it is the only place every request passes, a person's
included. plow knows the work: tasks, their stages, their attempts and how each ended, and it
already holds the task budget, the per-attempt limit and the team's daily ceiling. sluice knows no
tasks, and must not ([0002](0002-sluice-is-its-own-product.md), [0014](0014-dependency-direction.md)).

## Decision

The tree is split at the team:

| Level | Holds | Enforced by | When |
|---|---|---|---|
| Company | one monthly limit | sluice | every reservation |
| Division | a monthly limit; divisions may nest | sluice | every reservation |
| Team | the team's monthly limit, as before | sluice | every reservation |
| Lane | the team's `people` lane and its `agents` lane, each with its own monthly limit | sluice | every reservation |
| Person | a monthly allowance from the person's role group | sluice | every request of a person key |
| Workflow | a profile's monthly budget, and each task's budget | plow | before each attempt |
| Attempt | the attempt's key budget, reserved in full at registration | plow sets it, sluice reserves it | registration and every request |

- **sluice holds every level a request passes on its way to a provider.** A reservation fits the
  key's own budget, its lane, its team and every pool above the team, in one transaction, or it is
  refused with the level that could not cover it. A pool held by a person refuses too. sluice still
  knows no task, no profile and no CI.
- **plow holds every level that needs the work.** A profile's monthly budget and a task's budget
  are checked by plow before an attempt starts, beside the daily ceiling, in the same transaction.
- **The tree is configuration.** The company layer of plow's config holds the pools, the role
  groups and each team's place; plow's config resolver puts them to sluice. Where sluice runs
  without plow, another admin client puts them (FEAT-0's OQ-23).
- **Money is counted where it is spent.** sluice keeps the statements of every pool; plow keeps the
  cost of every task and joins it with sluice's statements for cost per successful task.

## Consequences

- One request can be refused by a division a person has never heard of. The refusal names the
  level and the pool, so the person knows whom to ask.
- Raising any limit is a change of the config. Through plow only an owner of a pool above, or a
  platform administrator, can raise one ([0022](0022-the-core-applies-the-changes-people-make.md)).
- A pool's limit may be lower than the sum of its children's: children are oversubscribed and the
  parent still holds. A company can give every team room and still cap the whole.
- sluice's reservation now touches every pool on the path. Its transaction locks the pools in one
  order, root first, so that two reservations cannot deadlock, and its latency grows with the
  depth of the tree, which is bounded.
- Without plow, sluice still gives a company the tree, people's allowances, forecasts, anomalies
  and statements; only the levels that need the work are missing.
