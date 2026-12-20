---
feature: FEAT-2
title: "Spend governance: a budget tree for people and agents, forecasts and statements"
status: proposed
owner: ybotok
---

# Spend governance: a budget tree for people and agents, forecasts and statements

## Why

FEAT-0 stops money from running away inside one team: a task budget and a per-attempt limit in
plow, a daily ceiling per team, and a monthly budget per team in sluice that refuses rather than
passes. A company that runs coding agents and gives its people coding tools needs more than that:

- **The money belongs to an organisation, not to a list of teams.** A company caps its total spend
  and each division's, and moves money between teams without changing every team's limit.
- **People and agents spend differently.** A person's spend is part of their working day and is
  bounded by their role; an agent's spend is the price of a task. One must not starve the other,
  and a person must not need a model provider key of their own to use a coding tool.
- **A limit that runs out on the 23rd should be known on the 10th**, and an hour of spend far
  above the usual should reach its owner within the hour, not on the monthly bill.
- **The question that matters is the price of a result.** What did one task that reached a merged
  pull request cost, failed attempts and failed tasks included? A ranking of who spent most
  answers nothing and rewards spending.
- **Finance needs one figure per team and month that never changes**, booked to a cost center.

Meta's experience in 2026 shows the same needs at scale, as the press reported it. Staff tracked
their AI token use on internal dashboards; an employee's unofficial leaderboard of consumption,
with titles for the heaviest users, was taken down two days after it reached the press, and it
reported more than 60 trillion tokens in 30 days across about 85,000 people
([Habr, citing Fortune and The Information](https://habr.com/ru/articles/1021826)). In December
2026 The Information reported, from an internal memo, monthly token budgets for full-time
employees from January in five role groups, layered over larger pools that organisations such as
Instagram and Reality Labs hold, covering contractors and automated agents too, tracked on an
internal dashboard and reviewed every month, with an AI gateway that tracks use and spending
([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/meta-employees-monthly-ai-token-183235260.html),
[FourWeekMBA](https://fourweekmba.com/ai-meta-sets-ai-token-budgets-in-5-role-groups-from-january/)).
These are press reports of an internal memo, not statements by Meta; this feature takes from them
the shape (a hierarchy of pools, role groups, people and agents both covered, a monthly cadence,
alerts on spikes) and the lesson (rank results, not consumption), not their numbers.

## Scope

What this feature does:

- **A budget tree in sluice**: one company pool, division pools that may nest, each team's
  monthly budget under them, and inside each team a `people` lane and an `agents` lane. Every
  reservation fits every pool on its path in one transaction, or is refused with the level that
  refused. A person can hold any pool. Requirements in [specs/sluice/](specs/sluice/).
- **People through sluice**: a third edge, the person edge, and a person key a person gets by
  signing in with the company's identity provider, which spends their monthly allowance from their
  role group, then, where the team allows it, the team's people lane.
- **The ledger in sluice**: a forecast of every pool's month, anomaly alerts, threshold alerts, and
  a closed monthly statement per pool, by cost center, for showback and chargeback. It only reads
  money.
- **In plow**: the tree comes from the config's company layer and a raised limit needs another
  owner's approval; a profile's monthly budget caps one kind of work in a team; and the cost of a
  task and the cost per successful task are read from what sluice metered. Requirements in
  [specs/plow/](specs/plow/).
- **Three system decisions**:
  [0016](../../architecture/adrs/0016-budget-tree.md),
  [0017](../../architecture/adrs/0017-people-reach-models-through-sluice.md) and
  [0018](../../architecture/adrs/0018-spend-shown-by-outcome.md).

What it leaves out:

- the console where people read all this and act on it, which is FEAT-3; this feature gives it
  every operation it reads;
- currency conversion: the whole tree is in the company pool's currency;
- moving unspent money into the next month (OQ-2);
- any automatic action on an anomaly: an anomaly alerts, and a person decides (OQ-8);
- booking a statement in a finance system, which is the company's act;
- budgets per repository or per person outside a role group.

## How to read this feature

Start with the decision [0016](../../architecture/adrs/0016-budget-tree.md): its table is the
whole tree, level by level, with who enforces each. Then the `feat_2` view in
[delta.likec4](delta.likec4) for who spends through which edge, and `feat_2_sluice` for sluice's
two new parts, the person edge and the ledger. The flow
[usecases/budget-tree.likec4](usecases/budget-tree.likec4) walks one month: the tree is put, a
person spends through it, a division refuses, an owner holds a lane, the month closes.

Then [specs/sluice/spec.md](specs/sluice/spec.md), in the order of its requirements: the tree,
the reservation through it, holds, role groups, person keys, people's spend, pool spend, the
forecast, anomalies, alerts, statements, and no ranking. Its
[arch.spec.md](specs/sluice/arch.spec.md) says how the reservation stays one transaction, what the
person edge may reach, and why the ledger cannot move money. Then
[specs/plow/spec.md](specs/plow/spec.md) and its [arch.spec.md](specs/plow/arch.spec.md). The
words this feature brings are in [glossary/](glossary/), starting with
[budget pool](glossary/budget-pool.md), [lane](glossary/lane.md) and
[cost per successful task](glossary/cost-per-successful-task.md).

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| Spend is capped at every level: company, division, team, workflow and attempt | SLUICE-POOLS, SLUICE-POOL-RESERVE, SLUICE-TEAMS, SLUICE-ARCH-TREE-RESERVE, PLOW-PROFILE-BUDGET, and FEAT-0's PLOW-BUDGETS for the task and the attempt, `flow_budget_tree` | [sluice](specs/sluice/spec.md), [plow](specs/plow/spec.md), [0016](../../architecture/adrs/0016-budget-tree.md) |
| People and agents have budgets of their own | SLUICE-ROLE-GROUPS, SLUICE-PERSON-KEYS, SLUICE-PERSON-SPEND, the `people` and `agents` lanes of SLUICE-TEAMS, SLUICE-ARCH-PERSON-EDGE | [sluice](specs/sluice/spec.md), [0017](../../architecture/adrs/0017-people-reach-models-through-sluice.md) |
| Nobody holds a provider key, people included | SLUICE-PERSON-KEYS, SLUICE-ARCH-PERSON-EDGE, SLUICE-ARCH-KEYS-IN-CORE | [sluice](specs/sluice/arch.spec.md) |
| The month's end is known before it comes | SLUICE-FORECAST, SLUICE-POOL-SPEND, SLUICE-ALERTS | [sluice](specs/sluice/spec.md) |
| Unusual spend reaches its owner within the hour, and stops when a person decides | SLUICE-ANOMALIES, SLUICE-ALERTS, SLUICE-HOLD | [sluice](specs/sluice/spec.md) |
| The price of a result is known, failures included | PLOW-TASK-COST, PLOW-COST-REPORT, PLOW-ARCH-SPEND-FROM-METER | [plow](specs/plow/spec.md) |
| Each team sees its spend, and finance can book it to a cost center | SLUICE-STATEMENTS, SLUICE-POOL-SPEND | [sluice](specs/sluice/spec.md), [0018](../../architecture/adrs/0018-spend-shown-by-outcome.md) |
| Nobody is ranked by consumption, and a person's spend stays narrow | SLUICE-NO-RANKING, SLUICE-STATEMENTS, PLOW-COST-REPORT | [0018](../../architecture/adrs/0018-spend-shown-by-outcome.md) |
| Nobody raises their own limit | PLOW-BUDGET-TREE, PLOW-ARCH-GATEWAY-ADAPTER | [plow](specs/plow/spec.md) |
| Spending stops before the money runs out, and never passes by default, at every level | SLUICE-POOL-RESERVE, SLUICE-ARCH-TREE-RESERVE, SLUICE-ARCH-BROKER, SLUICE-ARCH-LEDGER, `flow_budget_tree` | [sluice](specs/sluice/arch.spec.md) |

## Decisions

| # | Decision |
|---|---|
| [0016](../../architecture/adrs/0016-budget-tree.md) | The budget tree: sluice holds the organisation's money, plow holds the work's |
| [0017](../../architecture/adrs/0017-people-reach-models-through-sluice.md) | People reach models through sluice, with a person key from the company's sign-in |
| [0018](../../architecture/adrs/0018-spend-shown-by-outcome.md) | Spend is shown by outcome, and nobody is ranked by consumption |

## Before FEAT-2 archives

FEAT-2 changes parts of sluice's and plow's design that only FEAT-0, still in flight, introduces.
loam orders it after FEAT-0 (`loam dependencies`), and three things wait for FEAT-0's archive:

1. `loam rebase FEAT-2` pins the four MODIFIED requirements (SLUICE-TEAMS, SLUICE-ARCH-KEYS-IN-CORE,
   SLUICE-ARCH-BROKER, PLOW-ARCH-GATEWAY-ADAPTER) to the living text.
2. sluice's contract delta then restates what it changes of FEAT-0's contract, pinned the same way:
   `putTeam` and the `Team` schema with the team's parent, lanes, identity provider groups,
   owners, cost center, overflow and thresholds; the five data-plane operations with the
   `personKey` and `personBearer` schemes; and the `Error` schema with the level, the pool and the
   seven new codes, which then replaces the interim `TreeRefusal`. Restating them earlier would
   make FEAT-0 and FEAT-2 both add the same operations, which loam reports as a conflict.
3. The key broker's description in the map, which says it accepts two edges, says three.

## Open questions

Each row states the default that is built if nobody answers it.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| OQ-1 | When a person's allowance is spent, may they draw on their team's people lane, as Meta's employees reportedly may draw on their organisation's pool? | SLUICE-PERSON-SPEND, SLUICE-TEAMS (`peopleOverflow`) | family owner | no: overflow is none unless a team sets an amount per person per month; what a team allows is recorded as overflow on its statement |
| OQ-2 | Does unspent budget carry into the next month (Meta reportedly considered up to half of a budget)? | SLUICE-PERSON-SPEND, SLUICE-POOLS, SLUICE-STATEMENTS | family owner | no carry-over at any level: every pool, lane and allowance starts the month from zero, as FEAT-0's team budget does |
| OQ-3 | A person in groups of several role groups gets which allowance? | SLUICE-ROLE-GROUPS | sluice owner | the smallest, so that a missing group never gives more money |
| OQ-4 | How does a person's tool get the ID token: a sign-in page on the person edge, a `sluice login` command, or the identity provider's own tooling? | SLUICE-PERSON-KEYS, `createPersonKey` | sluice owner | a `sluice login` command in sluice's one binary, with the OAuth 2.0 device authorization grant against the issuer the deployment names; `createPersonKey` takes a token from any of them |
| OQ-5 | How long does a person key live, and how many may one person hold? | SLUICE-PERSON-KEYS | sluice owner | 12 hours, 24 at most, set per deployment; three live keys, a fourth revoking the oldest |
| OQ-6 | May the children of a pool be given more than the pool? | SLUICE-POOLS | family owner | yes: the parent's limit still holds, so children are oversubscribed and the parent caps them |
| OQ-7 | Is a weekday-weighted mean of the last 28 days the right forecast, or should it follow a trend? | SLUICE-FORECAST | sluice owner | the weekday-weighted mean, because two engineers build it the same way and a test can pin it; a trend method is a later, named change |
| OQ-8 | Should an anomaly hold a pool by itself, at least the agents lane, instead of only alerting? Meta reportedly started with alerts and planned hard quotas later. | SLUICE-ANOMALIES, SLUICE-HOLD | family owner | never: an anomaly alerts, and only a person holds a pool; the budgets are the only automatic gate |
| OQ-9 | Are six spreads above the median and a floor of 0.5 percent of the monthly limit the right anomaly thresholds? | SLUICE-ANOMALIES | sluice owner | yes, as product defaults a deployment may change per pool once real data shows how often they fire |
| OQ-10 | Is an alert receiver a webhook only, or does sluice also send chat or email itself? | SLUICE-ALERTS | sluice owner | one signed webhook per deployment and the record `listAlerts` reads; sluice sends no chat or email itself |
| OQ-11 | Where does the gap between what sluice metered and what a provider billed go in a statement: to the team whose requests it was, split in proportion, or kept on the company? | SLUICE-STATEMENTS | family owner | the company pool, as an adjustment line in the open month that names the month it corrects; no team is charged for it |
| OQ-12 | How long after a task is done is its success settled, for the cost per successful task? | PLOW-COST-REPORT | plow owner | seven days, set per config; a reconcile mismatch or a failed metrics gate within the window makes the task not successful |
| OQ-13 | Should the trusted edge's spend for a task (the level 0 review, the model patch check) be charged to the task, by a reference plow or plumb sends with the request? | PLOW-TASK-COST, PLOW-COST-REPORT | plumb owner, plow owner, sluice owner | no: it stays in the team's agents lane and shows only in the fully loaded cost per successful task |
| OQ-14 | Who may see one person's spend? | SLUICE-NO-RANKING, FEAT-3 | family owner | the person and the owners of their team's pool; owners of a division or the company and finance see only totals per role group |
| OQ-15 | Does plow keep its own alerts at 50, 80 and 100 percent of a team's monthly budget (FEAT-0's PLOW-BUDGETS) now that sluice alerts on every pool, or leave them to sluice? | PLOW-BUDGETS | plow owner | both: plow's counts only attempts, sluice's counts everything the team spent |
| OQ-16 | What does "workflow" mean in the tree: a profile (a kind of work, with a monthly budget) or a task (one run of the work, with its task budget)? | PLOW-PROFILE-BUDGET | family owner | both levels exist: a profile's monthly budget over its tasks, and FEAT-0's task budget over each task's attempts |
| OQ-17 | Does sluice keep a person's request log rows, which name the person, as long as the rest of the request log? | SLUICE-ARCH-METERING, SLUICE-NO-RANKING | sluice owner | yes, for the deployment's retention period, readable only through `getPersonSpend` totals; no operation returns a person's request rows |
