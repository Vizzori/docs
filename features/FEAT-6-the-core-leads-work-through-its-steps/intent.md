---
feature: FEAT-6
title: The core leads work through its steps
status: proposed
owner: ybotok
---

# The core leads work through its steps

## Why

A review is no longer the work of one agent. A team chooses how many reviewers look at a change, each
finding is checked by another agent, and a big change needs several of each. Somebody has to lead
them: start each one, know what to do when an answer is not enough, keep to the money, and lose
nothing when the server restarts.

[FEAT-1](../FEAT-1-precise-advisory-pull-request-review/intent.md) has a small part of this, a queue
of reviews. Built for one reviewer, it would have to be written again for the second one, and once
more for agents that write code. So the part that leads is built once. Review is the first work it
leads.

Two things matter to people here. **What follows an answer is theirs to configure,** and not hidden in
a prompt: a finding nobody is sure about, a file that was missing, an agent that failed. And **they
see what happened:** when eight agents worked, they see eight, and why each was started.

## Scope

**In this feature,** steps 1 to 8 of the [plan for building the core](../../research/core-plan.md):

- the engine that leads a task through its steps, and its journal in Postgres;
- the review of every open pull request by itself, many at once, with several reviewers;
- a big change in parts, with one more look at the joints between them;
- the rules for what follows an answer, their defaults, and a way to see what a rule would do;
- a plan of work that a program checks, as the first thing an agent builds;
- questions to a person, answered by a command;
- the graph of a task, as text.

**Not in this feature:**

- agents on machines, steps 9 and 10 of the plan. They get a feature of their own, together with the
  contract with shepherd. The proposal for that contract is section 5 of the plan;
- what a reviewer is and how it answers. That is FEAT-1, and what follows it;
- the settings store and the page. They use the same database, and their tables are described with them;
- flows that people write or build on a page, and schedules;
- asking and answering inside a pull request.

**Never:** approving, blocking or merging a pull request.

## How to read this feature

One product changes, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first: what people
get. Then [specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md): what keeps it honest. The view
`feat_6` in [delta.likec4](delta.likec4) shows the core among the parts of vizzori, and
`feat_6_decider` its inside. [One flow](specs/vizzori/usecases/core-review.likec4) walks through a
big change.

Four words are used in one meaning only: [core](glossary/core.md), [flow](glossary/flow.md),
[run](glossary/run.md) and [reaction](glossary/reaction.md). Four worked examples are in section 4 of
the plan.

## Which step needs what

| Step of the plan | Product requirements | Architecture requirements |
|---|---|---|
| 1. The engine | CORE-TASK, CORE-GRAPH as text, CORE-TRY with the default rules | ARCH-CORE-ENGINE, ARCH-CORE-DOOR, ARCH-CORE-MONEY |
| 2. The database | | ARCH-CORE-JOURNAL, ARCH-CORE-DATABASE |
| 3. Review by itself | CORE-TASK, CORE-REVIEWER-SET | ARCH-CORE-RESTART, ARCH-CORE-VERSIONS |
| 4. Many at once | CORE-STOP, CORE-BUDGET | ARCH-CORE-DOOR, ARCH-CORE-MONEY |
| 5. A big change | CORE-BIG-CHANGE | ARCH-CORE-PREPARE |
| 6. What follows an answer | CORE-MISSING, CORE-SECOND-OPINION, CORE-STRONGER-AGENT, CORE-RULES, CORE-TRY | ARCH-CORE-ANSWER, ARCH-CORE-PREPARE |
| 7. A check that is red | CORE-RED-CHECK | ARCH-CORE-ENGINE |
| 8. A person | CORE-PERSON | ARCH-CORE-RESTART |

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| A team decides how many reviewers work, and which | CORE-REVIEWER-SET | spec.md |
| A person decides what follows an answer, and an agent does not | CORE-RULES, CORE-TRY, ARCH-CORE-ANSWER | spec.md, arch.spec.md |
| When a simple agent is not enough, a stronger one takes over, and then a person | CORE-STRONGER-AGENT, CORE-RED-CHECK, CORE-PERSON | spec.md |
| A big change is reviewed as carefully as a small one, and nothing is left out silently | CORE-BIG-CHANGE, ARCH-CORE-PREPARE | spec.md, arch.spec.md |
| People see how many agents worked, and why | CORE-GRAPH, ARCH-CORE-JOURNAL | spec.md, arch.spec.md |
| Doubt leads to a second look, and not to noise | CORE-SECOND-OPINION, CORE-MISSING | spec.md |
| Money stays bounded, whatever agents ask for | CORE-BUDGET, ARCH-CORE-MONEY, ARCH-CORE-ENGINE | spec.md, arch.spec.md |
| A restart loses no work and pays for nothing twice | CORE-TASK, ARCH-CORE-JOURNAL, ARCH-CORE-RESTART | spec.md, arch.spec.md |
| A person can stop it | CORE-STOP, ARCH-CORE-DOOR | spec.md, arch.spec.md |
| Agents on machines can be added without a second core | ARCH-CORE-DOOR | arch.spec.md |

## Decisions

All made on 2026-12-30. The family's decision is
[0032](../../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md).

| ID | Decision | Applied in |
|---|---|---|
| C1 | Step 5 of the [review plan](../../research/review-plan.md) is built as the first piece of the core | Scope |
| C2 | An agent answers and names what it was missing. The core reacts, by rules a person configures | CORE-RULES, ARCH-CORE-ANSWER |
| C3 | An unsure verifier leads to one more verifier. When that one is unsure too, the finding stays in the record. This is the default | CORE-SECOND-OPINION |
| C4 | When a reviewer needs the whole repository, the core starts the more expensive run by itself, once for a pull request and within its money | CORE-STRONGER-AGENT |
| C5 | A big change is split into parts of related files, with one light agent for each and one more look at the joints. The sizes can be set | CORE-BIG-CHANGE |
| C6 | The work of every agent is shown in a graph | CORE-GRAPH |
| C7 | Postgres from the start, one database for the core, the page, the settings of every person and the descriptions of harnesses | ARCH-CORE-DATABASE |
| C8 | Findings of a reviewer in shadow are verified by default, and a setting turns this off | CORE-REVIEWER-SET |
| C9 | Findings that are not in the pull request are kept with the reason, so that the page can show them | CORE-GRAPH |

## What this changes in FEAT-1

FEAT-1 is not archived yet, so its requirements cannot be marked as changed here. Until they are,
these places say two different things, and this feature is the newer one.

| In FEAT-1 | Here |
|---|---|
| ARCH-ROUND: the queue lives in memory | The journal in Postgres keeps it (ARCH-CORE-JOURNAL, ARCH-CORE-RESTART) |
| REVIEW-LIMITS, ARCH-RUN-LIMITS: verifying shares the limits of the review it belongs to | Verifying a finding is a run of its own, with a limit of its own. A part of the money of the pull request is kept for it (CORE-BUDGET) |
| ARCH-PIPELINE-ORDER: the runner takes a finding through its path | The path is the same. The core leads it |
| RULES-REVIEWERS: a definition has a place for `ladder` | The ladder is a rule of the core, and the place goes (CORE-RULES) |
| REVIEW-MISSING, written on the branch of the reviewer: the message says what a reviewer was missing | The message says what was still missing at the end. What the core got for the reviewer is only in the graph (CORE-MISSING) |
| REVIEW-ROUND: every open pull request is reviewed by itself | That is the default. A team can choose to be asked by hand only (CORE-REVIEWER-SET) |
| REVIEW-BUDGET: three new findings per review | One limit for all reviewers of a pull request (CORE-REVIEWER-SET). See C14 |

FEAT-1 is archived first. If it still says the old thing then, this feature marks these requirements
as changed before it is archived itself.

## Open questions

Work can begin without the answers. The last column is what is built until somebody answers.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| C10 | How big is a part, and how much may a pull request cost? | CORE-BIG-CHANGE, CORE-BUDGET | vizzori owner, after the first measurement on a real model | A part has at most 40,000 tokens of the change, a change at most 8 parts. 4 dollars for a pull request, 10 when it was split |
| C11 | Does a code host still give out a commit that a forced push replaced? | CORE-MISSING | Whoever builds the core, by trying it on GitHub and GitLab | It is asked for by its hash. When it is not there, the review goes on and the message says so |
| C12 | Can a pass open one model only? | CORE-STRONGER-AGENT, CORE-RED-CHECK | Whoever builds sluice | A fake gateway does. sluice does not yet, so on a real model the limit of money is what holds an agent back |
| C13 | How long is the journal of a finished task kept? | ARCH-CORE-JOURNAL, CORE-GRAPH | vizzori owner | The journal is not deleted. How long the records with texts and names of files are kept is a question of the page of a run |
| C14 | How many findings does a message show when several reviewers work? | CORE-REVIEWER-SET | vizzori owner | Five for a pull request, over all reviewers. One reviewer alone shows three, as in FEAT-1 |
| C15 | Who may stop a task or answer a question before people can sign in? | CORE-STOP, CORE-PERSON | vizzori owner | Whoever may run commands on the server. The answer names the person, and nothing proves it |
| C16 | How long does a question wait? | CORE-PERSON | vizzori owner | One day, then the next person is asked. When there is none, it waits. A question about findings waits four hours, and then the message shows what was confirmed. Questions about security, data loss, money, rights and changed checks wait for as long as it takes. A newer commit ends a question. Reminders come with stage 2 |
| C17 | What does the pull request say while a person looks at the findings? | CORE-PERSON | vizzori owner | That the review is done and who is being asked, without the findings |
| C18 | A person says "a defect" about a finding the verifiers were unsure about. Is it shown as one? | CORE-PERSON; REVIEW-VERIFIED in FEAT-1 | vizzori owner | No. It stays in the record with the answer, and one about security or data loss has its line in the message. Proposed: show it, as confirmed by that person |
