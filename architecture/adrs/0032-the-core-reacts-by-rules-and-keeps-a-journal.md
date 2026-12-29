# 32. The core reacts by rules and keeps its journal in the closed part's database

Status: accepted on 2026-12-30 by the owner. Amends [0024](0024-review-is-a-set-of-configurable-reviewers.md) (the field `ladder` leaves the definition of a reviewer), [0026](0026-triggers-wake-one-trusted-service.md) (a database from the start), [0028](0028-work-is-a-flow-the-decider-runs.md) (when the engine comes, what a step may say, what "agents do not start agents" covers) and [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) (what else lives in that database). The names of fields, the default lists and every number are proposals the owner can change
Date: 2026-12-30

## Context

The decider leads a piece of work through its steps ([0028](0028-work-is-a-flow-the-decider-runs.md)).
Its engine was to arrive with stage 3. The review service needs most of it at stage 1: a queue, a pass
for each run, a budget over several reviewers, stop, pauses and a restart that loses nothing.

Three things were not settled. Who decides what follows when an agent is unsure, lacks something or
fails: a ladder stood in the profile of the agent. What happens with a change that is too big for one
agent. And where the state of the work is kept before stage 3.

## Decision

**The core of vizzori is built now, as step 5 of the [review plan](../../research/review-plan.md).**
Review is its first flow.

**An agent only answers.** It returns a result in the form it was asked for, and names what it was
missing in words of a closed list. It does not name the next agent, a model, a machine or a person.

**The core reacts by rules that a person configures.** A rule names one fact, what it is about, and a
list of reactions in their order. The last one ends the matter. Facts and reactions are closed lists in
the code. The ladder to a stronger agent is such a list, and no property of an agent. Two defaults are
decided: an unsure verifier leads to one more verifier and then to the record; a reviewer that needs
the whole repository leads to a more expensive run, once for a pull request and within its budget.

**A floor stands in the code, under every setting.** No rule shows an unconfirmed finding as a defect,
hides an unconfirmed finding about security or data loss, enlarges a budget, or grants a right. What an
agent says about its own work can never close a step.

**A big change is split.** The core measures a change before the first run. A big one goes in parts of
related files to one light agent each, and one more run looks at the joints between the parts. A heavy
harness is for what cannot be split sensibly or has to be run.

**The work of every agent is shown.** The journal keeps for each run which one it grew out of and why.
A harness on a machine may start agents of its own. For the core that is one run, with one pass, one
limit and one result; the inner runs are shown as the harness reports them, or as not reported.
"Agents do not start agents" is a rule about the runs of the core.

**One Postgres database of the closed part, from the start.** It holds the journal of the core, the
settings of every level and every person, the descriptions of harnesses, and the data of the page. Each
part has its own tables and an account that writes only there. sluice keeps a database of its own.

**The contract with shepherd is agreed before its code is written.**

The shape of all this, with four worked examples and the steps, is in the
[plan for building the core](../../research/core-plan.md).

## Consequences

- The review service needs a database from its first day. When it is off, nothing new starts. The
  command on a laptop needs none.
- After a restart a run that had finished is not paid again. A light run that was under way starts anew and is paid again.
- The field `ladder` leaves the definition of a reviewer, and later `escalates` does too
  ([0024](0024-review-is-a-set-of-configurable-reviewers.md)).
- Verifying becomes a step of its own, with a run for each finding.
- Splitting costs more than one pass over the same change. Whether it finds more is not measured.
- One form of a rule serves light and heavy agents, so settings that teams write now stay valid later.
- The first tables, the way they are changed, and the checks on a real Postgres come before the
  service. The settings store and the page add their tables to the same database.
