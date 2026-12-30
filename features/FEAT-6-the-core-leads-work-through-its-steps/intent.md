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
- the settings store ([FEAT-8](../FEAT-8-the-settings-store/intent.md)) and the page ([FEAT-7](../FEAT-7-the-start-page/intent.md)). They use the same database, and their tables are described with them;
- flows that people write or build on a page, triggers with a name, the pipeline of the team and a person's review of a pull request, which are steps 6a and 8a of the plan, and schedules. They are not in this feature yet. The rule that each trigger gets a task of its own is here already, because entries of the journal cannot be changed later. Until triggers have settings, the review is the one trigger that writes into the pull request;
- asking and answering inside a pull request.

**Never:** approving, blocking or merging a pull request.

## How to read this feature

One product changes, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first: what people
get. Then [specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md): what keeps it honest. The view
`feat_6` in [delta.likec4](delta.likec4) shows the core among the parts of vizzori, and
`feat_6_decider` its inside. [One flow](specs/vizzori/usecases/core-review.likec4) walks through a
big change.

Seven words are used in one meaning only: [core](glossary/core.md), [flow](glossary/flow.md),
[trigger](glossary/trigger.md),
[task](glossary/task.md), [try](glossary/try.md), [run](glossary/run.md) and
[reaction](glossary/reaction.md). Four worked examples are in section 4 of
the plan.

## Which step needs what

| Step of the plan | Product requirements | Architecture requirements |
|---|---|---|
| 1. The engine | CORE-TASK, CORE-GRAPH as text, CORE-TRY with the default rules | ARCH-CORE-ENGINE, ARCH-CORE-DOOR, ARCH-CORE-MONEY |
| 2. The database | | ARCH-CORE-JOURNAL, ARCH-CORE-DATABASE |
| 3. Review by itself | CORE-TASK, CORE-REVIEWER-SET | ARCH-CORE-RESTART, ARCH-CORE-VERSIONS |
| 4. Many at once | CORE-STOP, CORE-BUDGET | ARCH-CORE-DOOR, ARCH-CORE-MONEY, ARCH-CORE-WATCHED |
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
| A failure that can pass does not lose the review of a commit | CORE-TASK | spec.md |
| Nothing waits for ever, and silence approves nothing | CORE-PERSON | spec.md |
| A new release ends no work in silence | ARCH-CORE-VERSIONS, ARCH-CORE-RESTART | arch.spec.md |
| A restart loses no task and pays for no finished run twice | CORE-TASK, ARCH-CORE-JOURNAL, ARCH-CORE-RESTART | spec.md, arch.spec.md |
| A person can stop it | CORE-STOP, ARCH-CORE-DOOR | spec.md, arch.spec.md |
| Whoever runs the service learns of trouble before the teams do | ARCH-CORE-WATCHED | arch.spec.md |
| Agents on machines can be added without a second core | ARCH-CORE-DOOR | arch.spec.md |

## Decisions

The family's decision is
[0032](../../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md). C1 to C9 and C18
were made on 2026-12-30. C19 to C44, C46 and C47: Decided on 2026-12-30. The wording is not accepted yet. Every
number is a default that a person can change.

| ID | Decision | Applied in |
|---|---|---|
| C1 | Step 5 of the [review plan](../../research/review-plan.md) is built as the first piece of the core | Scope |
| C2 | An agent answers and names what it was missing. The core reacts, by rules a person configures | CORE-RULES, ARCH-CORE-ANSWER |
| C3 | An unsure verifier leads to one more verifier. When that one is unsure too, the finding stays in the record. This is the default | CORE-SECOND-OPINION |
| C4 | When a reviewer needs the whole repository, the core starts the more expensive run by itself, once for a pull request and within what is left of the limit for the day of the review of this pull request (C44) | CORE-STRONGER-AGENT |
| C5 | A big change is split into parts of related files, with one light agent for each and one more look at the joints. The sizes can be set | CORE-BIG-CHANGE |
| C6 | The work of every agent is shown in a graph | CORE-GRAPH |
| C7 | Postgres from the start, one database for the core, the page, the settings of every person and the descriptions of flows | ARCH-CORE-DATABASE |
| C8 | Findings of a reviewer in shadow are verified by default, and a setting turns this off | CORE-REVIEWER-SET |
| C9 | Findings that are not in the pull request are kept with the reason, so that the page can show them | CORE-GRAPH |
| C18 | When the verifiers are unsure and the person who was asked says "a defect", the finding is shown with the name of that person | CORE-PERSON |
| C19 | A failure that can pass is tried again inside the same task: three tries in all, the second ten minutes after the first failed, the third one hour after the second failed. The pauses are a setting. No try begins during a pause, and tasks that failed together begin theirs spread over ten minutes. A failed run counts with what sluice says it cost. The core asks for that for a day at most, then the whole limit counts. What cannot pass ends the task at once | CORE-TASK, ARCH-CORE-MONEY |
| C20 | A person can ask for a commit again after its task ended. That is a new task, and its message names who asked. After a longer outage whoever runs the service asks with one command for every commit whose task failed for a reason that can pass in a span of time | CORE-TASK |
| C21 | A release carries at least the flow before its own while tasks of it are under way. A task whose flow is not carried ends with "vizzori was updated", and the commit gets a new task. At an orderly end the runs under way have ten minutes | ARCH-CORE-VERSIONS, ARCH-CORE-RESTART |
| C22 | A run of a reviewer costs at most 2 dollars, one of a verifier 0.50, one on a part of a split change 1. The money of a task is counted from the reviewers that are on, with a third of the whole for verifying: 6 dollars with two reviewers. A person can type a sum instead. A split change has at least 10 dollars and, when its parts need more, up to 30. A plan has 2. The more expensive run costs at most 5, outside the money of the task | CORE-BUDGET, CORE-STRONGER-AGENT |
| C23 | One more limit holds over all tasks of a pull request for a day (since C44: over those of one trigger): three times the money of a task. It is checked when a task begins, with the whole money of the task. A task that does not fit does not begin, and the round asks again later. So this limit stops no task in the middle. A day begins at midnight UTC until the settings of the installation name a time zone. A commit waits for a quiet time of three minutes before its review starts | CORE-BUDGET, CORE-TASK, ARCH-CORE-MONEY |
| C24 | Everything that waits has an end: four hours for a question about findings, seven days for every other one. Silence approves nothing. A newer commit, and closing or merging the pull request, end the task and its questions. The core holds the limit on the time of a task | CORE-PERSON, CORE-RED-CHECK, CORE-TASK, ARCH-CORE-MONEY |
| C25 | An entry of the settings has a name of its own and names the definition it uses, so one definition can work twice, for example on two models | CORE-REVIEWER-SET |
| C26 | After three losses in a row no rule starts a run a fourth time. The count begins anew with each try of the task. Three restarts of the service in a row inside one try are final for the run | ARCH-CORE-RESTART |
| C27 | An entry of the journal carries the version of its form. What a release does not know sets one task aside and stops no other. Such a task is counted, its message says that the review did not happen, and a newer commit gets a new one | ARCH-CORE-DATABASE, ARCH-CORE-WATCHED, CORE-TASK |
| C28 | Every write checks the number of the shift. A core that was replaced stops leading and stops no run. The service does not start behind a pooler that cannot hold a lock for a session | ARCH-CORE-DATABASE |
| C29 | The journal has fields of their own for the repository, for what started the task and for the team. Names of people are in a table of their own that can be emptied | ARCH-CORE-JOURNAL |
| C30 | Until the first release the tables and the form of an entry may change without a way for old data | ARCH-CORE-DATABASE |
| C31 | A task may work for 60 minutes. Waiting for a person, a pause, a free place or the next try does not count | CORE-REVIEWER-SET, ARCH-CORE-MONEY |
| C32 | Closed paths hold for everything the core hands to an agent: the parts, the joints, what was missing and the reports | ARCH-CORE-PREPARE, CORE-BIG-CHANGE, CORE-MISSING |
| C33 | A core leaves a sign of life every five seconds. What a task worked under a core that died counts up to the last one, so at most about five seconds are lost | ARCH-CORE-JOURNAL |
| C34 | A task ends without waiting for a price. The core asks for it afterwards, also after a restart, and the money of the day follows. A task nobody can read counts with its whole money | ARCH-CORE-MONEY |
| C35 | Three restarts in a row in one try are final for every kind of run, the step that writes the message among them | ARCH-CORE-RESTART |
| C36 | A program that runs again gets the results that count now. An agent that is tried again has the same work as before | ARCH-CORE-JOURNAL |
| C37 | The check for a pooler ends in a bounded time. One with too few connections is refused like one that cannot hold a lock | ARCH-CORE-DATABASE |
| C38 | A task that was set aside ends when a newer commit came, as soon as a release can read it | CORE-TASK |
| C39 | A cancelled run without a price is asked for like a failed one | ARCH-CORE-MONEY |
| C40 | A commit has one task for each trigger, and exactly one trigger may write into the pull request. So a person's own agent may look at a commit at the same time as the review. It writes into its own record, spends its own money and is replaced by its own next start for a newer commit | CORE-TASK, CORE-BUDGET |
| C41 | The first entry of a task names its trigger by the name, as a field of its own. Two tasks are the same work only when the trigger, what the task is about and its commit are the same | ARCH-CORE-JOURNAL |
| C42 | Only a start for a newer commit replaces a task. A start for the same commit finds the task under way. Until triggers have settings, the review is the one trigger that writes into the pull request | CORE-TASK |
| C43 | A newer commit, and closing or merging the pull request, end the questions of every task that they end. A task that goes on keeps its question. This makes C24 more exact, which spoke of the review | CORE-PERSON |
| C44 | The limit for a day holds over all tasks of one trigger for one pull request, so a person's own agent cannot take from the money of the review for a day. This changes C23, by which it held over all tasks of a pull request. Such an agent counts in the month of its team like all other work, so a team that lets people start agents of their own sets a limit for them | CORE-BUDGET, CORE-TASK, ARCH-CORE-MONEY |
| C46 | A settings store that does not answer is a reason that can pass, like a database that was away. The task tries again as after any other such reason | CORE-TASK |
| C47 | A reviewer stopped by its skill (R62 in FEAT-1) is not tried again within the task. The next task reads the file anew | CORE-TASK |

## What this changes in FEAT-1

FEAT-1 is not archived yet, so its requirements cannot be marked as changed here. Until they are,
these places say two different things, and this feature is the newer one.

| In FEAT-1 | Here |
|---|---|
| ARCH-ROUND: the queue lives in memory | The journal in Postgres keeps it (ARCH-CORE-JOURNAL, ARCH-CORE-RESTART) |
| REVIEW-LIMITS, ARCH-RUN-LIMITS: verifying shares the limits of the review it belongs to | Verifying a finding is a run of its own, with a limit of its own. A part of the money of the task is kept for it (CORE-BUDGET) |
| ARCH-PIPELINE-ORDER: the runner takes a finding through its path | The path is the same. The core leads it |
| REVIEW-MISSING: the message says what a reviewer was missing | The message says what was still missing at the end. What the core got for the reviewer is only in the graph (CORE-MISSING) |
| REVIEW-VERIFIED: only what a verifier confirmed is shown | A person who was asked about an unsure finding can confirm it, too (CORE-PERSON) |
| REVIEW-ROUND: every open pull request is reviewed by itself | That is the default. A team can choose to be asked by hand only (CORE-REVIEWER-SET) |
| REVIEW-BUDGET: three new findings per review | One limit for all reviewers of a pull request (CORE-REVIEWER-SET). See C14 |
| ARCH-PUBLISH-CHECKS: Publish checks again that the verdict is confirmed | A finding that a person confirmed passes too, with the name of that person (CORE-PERSON, C18) |
| ARCH-NO-EXECUTION: the tools read at the exact commit under review | The programs that prepare the work also read one commit before it (ARCH-CORE-PREPARE) |
| REVIEW-VERIFIED: every finding goes to a verifier | Findings of a reviewer in shadow stay unverified when a setting says so, and are recorded as not verified (CORE-REVIEWER-SET, C8) |
| ARCH-RUN-RECORD, ARCH-RUN-LIMITS, ARCH-GATEWAY-RETRIES: a run is the whole review, its verifying included | A [run](glossary/run.md) is one start of one agent, and each has a record and limits of its own |
| REVIEW-ROUND: a review that did not happen for a reason that can pass is tried again on a later round | Kept, but not by a round: the task of the commit stays open and tries again by itself, three times in all, after ten minutes and after one hour more (CORE-TASK, C19) |
| REVIEW-ROUND: a round starts a review of each commit without a result | It does so after the quiet time, and while the limit of the review of this pull request for the day is not used up (CORE-TASK, CORE-BUDGET, C23, C44) |
| ARCH-ROUND: several triggers for one commit start one review | Kept for everything that asks for the review: a round, a press, a comment. Another [trigger](glossary/trigger.md), such as a person's own agent, gets a task of its own and writes nothing into the pull request (CORE-TASK, C40) |

FEAT-1 is archived first. If it still says the old thing then, this feature marks these requirements
as changed before it is archived itself.

## Open questions

Work can begin without the answers. The last column is what is built until somebody answers.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| C10 | How big is a part, and how much may a pull request cost? | CORE-BIG-CHANGE, CORE-BUDGET | vizzori owner, after the first measurement on a real model | A part has at most 40,000 tokens of the change, a change at most 8 parts. The sums are those of C22 and C23. All of these numbers are provisional until the measurement |
| C11 | Does a code host still give out a commit that a forced push replaced? | CORE-MISSING | Whoever builds the core, by trying it on GitHub and GitLab | It is asked for by its hash. When it is not there, the review goes on and the message says so |
| C12 | Can a pass open one model only? | CORE-STRONGER-AGENT, CORE-RED-CHECK | Whoever builds sluice | A fake gateway does. sluice does not yet, so on a real model the limit of money is what holds an agent back |
| C13 | How long is the journal of a finished task kept? | ARCH-CORE-JOURNAL, CORE-GRAPH | vizzori owner | The journal is not deleted. The records with texts and names of files are kept 90 days after the pull request is closed, and this is a setting (answered on 2026-12-30, [the page of a run](../../research/run-page.md), question 21). Until the program knows when a pull request was closed, it counts from the day the record was written (ARCH-RETENTION of FEAT-1) |
| C14 | How many findings does a message show when several reviewers work? | CORE-REVIEWER-SET | vizzori owner | Five for a pull request, over all reviewers. One reviewer alone shows three, as in FEAT-1 |
| C15 | Who may stop a task or answer a question before people can sign in? | CORE-STOP, CORE-PERSON | vizzori owner | Whoever may run commands on the server. The answer names the person, and nothing proves it |
| C16 | How long does a question wait? | CORE-PERSON | vizzori owner | As C24 says: a question about findings four hours, every other one seven days. After one day the next person is asked, when the settings name one. Questions about security, data loss, money, rights and changed checks get no answer but that of a person. Reminders come with stage 2 |
| C17 | What does the pull request say while a person looks at the findings? | CORE-PERSON | vizzori owner | That the review is done and who is being asked, without the findings |
| C45 | A person is asked with a button to review a pull request. Is that a part of the task of the review, or a trigger of its own that may write into the pull request? As a second task of the review for the same commit, and as a second trigger that writes, CORE-TASK does not allow it | CORE-TASK, CORE-PERSON; step 8a of the plan | vizzori owner | Such a button is not in this feature, and nothing is built for it |

## Added by a review on 2026-12-30

A review of this feature, of the plan and of the code of steps 1 and 2 added what follows. What was found is in the [note of the review](../../research/review-2026-12-30.md).

| Added to | What |
|---|---|
| CORE-SECOND-OPINION | A finding about security or data loss keeps its line when the limit left it out, when a program dropped it, and when the review ended early |
| CORE-BUDGET | A reviewer that can never start is named with both sums, and the others still work |
| CORE-STOP | A stop holds over a restart. It has three reaches and a way to let the work run out, and "stop everything" also stops writing to code hosts |
| CORE-PERSON | Until people sign in, an answer records the account of the server, and the message says that the name was not proved |
| ARCH-CORE-JOURNAL | The repository and what started a task are fields of their own. A person is named by an identifier that says nothing about them. Times are read back, and time while the service did not run does not count as working time |
| ARCH-CORE-DATABASE | Entries of earlier and of later releases are read. A task that cannot be read is set aside. No name of a run is used twice after a restore |
| ARCH-CORE-RESTART | An orderly end. A run that restarts interrupted three times in a row counts as failed |
| ARCH-CORE-DOOR | A stop works while the database does not answer, and still holds over a restart |
| ARCH-CORE-VERSIONS | The flow and its version are compared before a task is led further |
| ARCH-CORE-WATCHED, new | Whether the service can work, numbers for monitoring, lines of one form, a page for whoever runs it |

The review also left six questions, RV1 to RV6. The
decisions are C19 to C32 in the table "Decisions" above. C33 to C39 come from the second review of the code, C40 from the [note about agents and triggers](../../research/agents-and-triggers.md), and C41 to C44, C46 and C47 from a review of the documents. Decided on 2026-12-30. The wording is not
accepted yet. Every number is a default that a person can change. All of them stay provisional until
the first measurement on a real model.

| Question | Decided in |
|---|---|
| RV1, a commit whose review failed | C19, C20 |
| RV2, a release with another version of the flow | C21 |
| RV3, the sums of a release | C22 |
| RV4, money for a pull request or for a push | C23 |
| RV5, what silence means | C24 |
| RV6, one definition twice | C25 |

Which repositories are reviewed, which models are allowed, who pays, and how many runs work at once
are decided in [FEAT-9](../FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md), "A company
turns the review on for its teams".
