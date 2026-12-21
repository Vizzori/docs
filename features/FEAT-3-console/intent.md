---
feature: FEAT-3
title: "The console: people steer the conveyor and set its bounds"
status: proposed
owner: ybotok
---

# The console: people steer the conveyor and set its bounds

## Why

The conveyor is meant to run on its own: a task goes from its source to a pull request, and a
person is asked only where plow cannot decide. Today the places a person is asked, and the places
a person looks, are scattered: a `needs-human` marker on one pull request, a digest in a team's
chat, a `/plow` command in a comment, the steps command-line interface (CLI), a JSON answer of
`explainConfig`, sluice's figures that only plow's admin client can read, and a pull request to
the company's config repository for every change of a bound. Each works; together they make a
person do the searching.

That costs the autonomy it is meant to protect. A wait nobody sees holds a task for days. A
developer whose feature agents work on in two repositories has to open each pull request and each CI
run to learn what is done and what an agent tried. A team
lead who answers for five repositories has no one list of what waits for them. Somebody who owns a
budget pool cannot see its forecast without asking a platform engineer. Finance cannot book what a
team spent without a script against an API it may not call. A person who wants to raise a limit
has to know which file of which layer to edit, and finds out only after review that the company
bound overrides it.

People also need to trust what they see. A console that shows a zero when sluice did not answer, or
ranks people by what they spent, does harm: the first hides an outage, and the second rewards
spending rather than results, which is the lesson of the leaderboard Meta's staff built in 2026
and took down ([decision 18](../../architecture/adrs/0018-spend-shown-by-outcome.md)).

So plow gets a console: one place where a person sees what waits for them and answers it, sees the
work, the money and the config they answer for, and proposes a change of the config, without the
console ever holding a right a person does not have.

## Scope

What this feature does:

- **Adds the console** to plow, a web application with no right of its own, outside the sealed
  core ([decision 19](../../architecture/adrs/0019-the-console-holds-no-right.md)). A person signs
  in with the company's identity provider and the console calls plow's core with that person's own
  token.
- **Adds the reads the console shows** to plow's steps application programming interface (API),
  each filtered by one policy (PLOW-CONSOLE-ACCESS): the inbox of waits (`listWaiting`), the tasks,
  one feature's among them (`listTasks`), what an agent did in an attempt (`getAttemptWork`), the budget pools with their forecasts and alerts (`getBudgetView`,
  `listBudgetAlerts`), the monthly statements for showback and chargeback (`getSpendStatement`),
  the health of the installation (`getInstallationHealth`) and the journal (`listAuditEntries`),
  and who the caller is to plow (`getMyAccess`).
- **Adds two actions**, both a person's: holding and releasing a budget pool (`holdBudget`,
  `releaseBudget`), which the core records in its journal and asks sluice to do; and the dry run of
  a config change (`proposeConfigChange`), which writes nothing.
- **Answers waits through the existing command**: an answer from the console is the person's own
  `postCommand` call, checked by the same policy as the same command in a comment.

What it leaves alone:

- sluice. The console reaches sluice only through plow's core, and every sluice operation the core
  reads for it (`getPoolSpend`, `listAlerts`, `getStatement`, `getPersonSpend`, `holdPool`,
  `releasePool`) is defined by FEAT-2, which also draws plow's calls to them.
- The rights of a command, the routing of waits, the config layers and their bounds, all as
  FEAT-0 defines them. The console adds sight, never a right.
- How the console looks: its pages, its layout and its words are the console's own and change
  without a feature, as long as the requirements here hold.

Out of scope:

- notifications of the console's own, such as e-mail or push; the call and the reminders stay
  where PLOW-WAITING puts them (OQ-7);
- applying a config change, which is FEAT-4's, and any write to a target repository;
- reading sluice's admin log, which no sluice operation serves yet (OQ-6).

## How to read this feature

Start with the picture: the `feat_3` view in [delta.likec4](delta.likec4) shows where a person
meets plow, and `feat_3_console` shows the console inside plow, calling only the core. Then read
[decision 19](../../architecture/adrs/0019-the-console-holds-no-right.md), which says why the
console holds no right. Then [specs/plow/spec.md](specs/plow/spec.md), whose first requirement,
PLOW-CONSOLE-ACCESS, holds the one table of who sees what; the others refer to it. The contract of
the new operations is [specs/plow/openapi.yaml](specs/plow/openapi.yaml), and the three obligations
that keep the console without rights are in [specs/plow/arch.spec.md](specs/plow/arch.spec.md).
The fleet flow [usecases/answer-a-wait.likec4](usecases/answer-a-wait.likec4) walks one answer from
the inbox to a task that is open again. The words are in [glossary/](glossary/): the
[console](glossary/console.md), the [inbox](glossary/inbox.md), the
[work log](glossary/work-log.md) and the [config proposal](glossary/config-proposal.md).

FEAT-3 builds on two features in flight: FEAT-0, which defines plow, its steps API, `postCommand`,
`getTask`, `getAttempt` and `explainConfig`, and FEAT-2, which defines the budget tree and the sluice operations
the core reads for the console. It archives after both.

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| A person finds what waits for them in one place, with the way to answer it | PLOW-CONSOLE-INBOX, PLOW-CONSOLE-ANSWER, `flow_answer_wait` | [spec.md](specs/plow/spec.md), [answer-a-wait.likec4](usecases/answer-a-wait.likec4) |
| The console never gives a person more than they have | PLOW-CONSOLE-ACCESS, PLOW-ARCH-CONSOLE-PARITY, PLOW-ARCH-CONSOLE-NO-RIGHT | [spec.md](specs/plow/spec.md), [arch.spec.md](specs/plow/arch.spec.md) |
| Taking the console yields no right | PLOW-ARCH-CONSOLE-NO-RIGHT, [decision 19](../../architecture/adrs/0019-the-console-holds-no-right.md) | [arch.spec.md](specs/plow/arch.spec.md) |
| A person sees the work of their repositories and what it cost | PLOW-CONSOLE-TASKS | [spec.md](specs/plow/spec.md) |
| A developer sees the agents' work on their feature, across its repositories | PLOW-CONSOLE-FEATURE | [spec.md](specs/plow/spec.md) |
| A developer sees what an agent did, and why it failed | PLOW-CONSOLE-ATTEMPT-WORK | [spec.md](specs/plow/spec.md) |
| An owner sees the money of their pools, with forecasts and alerts | PLOW-CONSOLE-BUDGETS | [spec.md](specs/plow/spec.md) |
| Spend is never turned into a contest | PLOW-CONSOLE-BUDGETS, [decision 18](../../architecture/adrs/0018-spend-shown-by-outcome.md) | [spec.md](specs/plow/spec.md) |
| Finance books each team's spend from a statement nobody changes | PLOW-CONSOLE-STATEMENTS | [spec.md](specs/plow/spec.md) |
| An owner stops runaway spend at once, on record | PLOW-CONSOLE-HOLD | [spec.md](specs/plow/spec.md) |
| A person sees what a config change would do before anyone makes it | PLOW-CONSOLE-PROPOSE, PLOW-CONSOLE-CONFIG-PATCH, PLOW-ARCH-CONSOLE-WRITES-NOTHING | [spec.md](specs/plow/spec.md), [arch.spec.md](specs/plow/arch.spec.md) |
| A number nobody could read is never shown as a number | PLOW-CONSOLE-FRESHNESS | [spec.md](specs/plow/spec.md) |
| Somebody sees when the conveyor stops running on its own | PLOW-CONSOLE-HEALTH | [spec.md](specs/plow/spec.md) |
| Who did what can be read by the people of the repository | PLOW-CONSOLE-AUDIT | [spec.md](specs/plow/spec.md) |

## Open questions

Each row states the default that is built if nobody answers it.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| OQ-1 | Who may see one person's allowance and spend besides that person? The same question as FEAT-2's OQ-14; one answer serves both, and the console only shows what sluice and the core allow | PLOW-CONSOLE-ACCESS, PLOW-CONSOLE-BUDGETS | family owner | as FEAT-2's OQ-14: the owners of the person's team's pool, and nobody else; finance and the owners of a division or the company see totals per role group, and statements hold no row for a single person |
| OQ-2 | May the console open a pull request in the company's config repository as the person, or should it only hand the person the patch? | PLOW-CONSOLE-CONFIG-PATCH | plow owner | **Answered** (2026-12-20): neither. The core applies a change of the company's config for the person, which FEAT-4 adds ([decision 22](../../architecture/adrs/0022-the-core-applies-the-changes-people-make.md)); the patch stays for a layer in a target repository |
| OQ-3 | Should the core take `/plow review deep`, `/plow review skip`, `/plow fix` and `/plow wontfix` from a person's own postCommand call, as it takes the five commands of PLOW-COMMANDS? | PLOW-CONSOLE-ANSWER, PLOW-COMMANDS | plow owner | no: they stay comments only, because a review wait always has a pull request; the console shows the command and links to the pull request |
| OQ-4 | Which roles does the company layer give, and how is a team lead named? | PLOW-CONSOLE-ACCESS | plow owner | the six roles PLOW-CONSOLE-ACCESS lists, each to the stable id of an identity provider group or of a person; a team lead is the role `team_lead` with the team's scope, the same people PLOW-COMMANDS and PLOW-WAITING call the team lead |
| OQ-5 | Does the steps CLI get a command for each new read? | PLOW-ARCH-CONSOLE-PARITY, PLOW-CLI-COMMANDS | plow owner | no command in this change: each read is a call of the steps API that a person makes with their own token; PLOW-CLI-COMMANDS keeps one command per step |
| OQ-6 | Should the console show entries of sluice's admin log, such as who changed a team? | PLOW-CONSOLE-AUDIT | sluice owner, plow owner | no: sluice serves no operation that reads it; an operator reads it |
| OQ-7 | Does the console send notifications of its own, by e-mail or push, beyond PLOW-WAITING's call, reminders and chat digest? | PLOW-CONSOLE-INBOX, PLOW-WAITING | plow owner | no: the console is where a person looks; the call stays where PLOW-WAITING puts it |
| OQ-8 | How old may a figure from sluice be before the core reads it again? | PLOW-CONSOLE-FRESHNESS | plow owner | 60 seconds; every answer carries the time of its oldest figure |
| OQ-9 | Who may release a held pool: any owner of the pool or of a pool above it, or only the person who held it and the owners above? | PLOW-CONSOLE-HOLD | family owner | any owner of the pool or of a pool above it |
| OQ-10 | Where is the console deployed: beside the core on the trusted side, or apart, with the client? | PLOW-ARCH-CONSOLE-NO-RIGHT | plow owner | apart from the core, as its own image released with the client, with a network path to the core only |
| OQ-11 | Should a person see an agent's work while it runs, and not only its spend? | PLOW-CONSOLE-ATTEMPT-WORK, PLOW-ARCH-NO-KEY-IN-VM | plow owner | no: only a patch and a report leave the machine, both at the end. A third, live channel is one more way out for whatever a hostile text made the agent do |
| OQ-12 | How long can an attempt's work be read? | PLOW-CONSOLE-ATTEMPT-WORK | plow owner | as long as the CI system keeps the run artifact; plow keeps no copy of its own, and says when it is gone |
