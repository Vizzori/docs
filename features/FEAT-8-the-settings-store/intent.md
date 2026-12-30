---
feature: FEAT-8
title: The settings store
status: proposed
owner: ybotok
---

# The settings store

## Why

How a review works is written today in one file of each repository. A company with forty repositories
changes a model in forty places, and whoever may write to a repository can turn a reviewer off there.
Nobody sees in one place who reviews what, for how much money, and who changed it.

The settings move into a store of vizzori's own. A company sets what holds for everybody, a team and
a repository change what they may, and a person does it on a page, on the graph of the review itself.

## Scope

**In this feature:**

- the settings of a review at three levels, company, team and repository, over what comes with the
  release;
- locks: what a company fixed, nobody below changes;
- a second person who confirms a weaker setting made on the page, with the rule that
  [FEAT-9](../FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md) gives;
- versions: who changed what, when and why, and the way back;
- the commands on the server, and the calls for the page;
- a review that reads the store, and does not happen when the store cannot be read;
- the page "Harnesses": the graph of the review of a pull request, where an administrator chooses how
  many agents review, with which models, skills and limits.

**Not in this feature:**

- changing what follows an answer, and drawing the graph anew. The page shows the rules and changes
  none. Each step of drawing is a feature of its own (step 8 of the
  [plan](../../research/admin-plan.md));
- agents, skills, harnesses and triggers that people make themselves, and the settings of one person.
  The store has room for them, and nothing else;
- learned rules, and with them RULES-CITED and all LEARN requirements that
  [FEAT-1](../FEAT-1-precise-advisory-pull-request-review/intent.md) set aside;
- deleting the words of agents after the set time. Only the setting is here;
- changing the settings of the [installation](../FEAT-9-a-company-turns-the-review-on-for-its-teams/glossary/installation.md) on the page: the
  repositories and the team of each, the allowed models, the closed paths for all, the limits for a
  month and the runs at once. They are decided in [FEAT-9](../FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md);
- a right to change settings for anybody but administrators.

**Never:** a setting that removes the verifying of a finding, lets an agent's words into a pull
request unchecked, or approves or merges anything.

## How to read this feature

Two products change. Start with [specs/vizzori/spec.md](specs/vizzori/spec.md): the levels, the locks,
the versions, and what a review does with them. [Its architecture](specs/vizzori/arch.spec.md) says
who may touch the store, and [openapi.yaml](specs/vizzori/openapi.yaml) holds the calls. What a
person sees is in [specs/vizzori-page/spec.md](specs/vizzori-page/spec.md). The view `feat_8` in
[delta.likec4](delta.likec4) shows the parts.

Two words are explained here and used in one meaning only: [level](glossary/level.md) and
[lock](glossary/lock.md). [Installation](../FEAT-9-a-company-turns-the-review-on-for-its-teams/glossary/installation.md),
[team](../FEAT-9-a-company-turns-the-review-on-for-its-teams/glossary/team.md) and
[weaker setting](../FEAT-9-a-company-turns-the-review-on-for-its-teams/glossary/weaker-setting.md)
mean what they mean in FEAT-9. A harness on the page is what the documents call a
[flow](../FEAT-6-the-core-leads-work-through-its-steps/glossary/flow.md).

The clickable mock-up, in Russian and with invented data, is in
[a private artifact](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn). Its graph can be redrawn in
full, so it shows more than this feature.

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| An administrator chooses how many agents review and which models they use | PAGE-HARNESS, PAGE-AGENT-CARD | vizzori-page spec.md |
| A company sets a value once for all its repositories, and others adjust it | RULES-LAYERS | vizzori spec.md |
| What the company fixed stays fixed | SETTINGS-LOCKS, ARCH-SETTINGS-ONE-GUARD | vizzori spec.md, arch.spec.md |
| People see how a review works, and where a value comes from | SETTINGS-HARNESS, SETTINGS-SOURCE, PAGE-LEVELS, PAGE-INSTALLATION | vizzori spec.md, vizzori-page spec.md |
| Nothing is lost, and every change can be taken back | SETTINGS-VERSIONS, ARCH-SETTINGS-TABLES, PAGE-HISTORY | vizzori spec.md, arch.spec.md, vizzori-page spec.md |
| Only administrators change anything on the page | SETTINGS-WHO, ARCH-SETTINGS-ONE-GUARD | vizzori spec.md, arch.spec.md |
| A mistake is found when it is saved, and nothing typed is lost | SETTINGS-REFUSED, PAGE-SAVE | vizzori spec.md, vizzori-page spec.md |
| A stolen session cannot raise a limit | SETTINGS-FRESH-SIGN-IN | vizzori spec.md |
| On the page nobody makes a review weaker alone, and what was changed on the server is marked | SETTINGS-CONFIRM, PAGE-SAVE, PAGE-HISTORY | vizzori spec.md, vizzori-page spec.md |
| An administrator sees why nothing is reviewed yet | PAGE-SETTINGS-NOTICE | vizzori-page spec.md |
| No change waits for ever, and whoever can confirm it hears of it | SETTINGS-CONFIRM, PAGE-SETTINGS-NOTICE | vizzori spec.md, vizzori-page spec.md |
| A change works from the next review on | SETTINGS-IN-FORCE, ARCH-SETTINGS-READ | vizzori spec.md, arch.spec.md |
| A lock never stops working silently | SETTINGS-NOT-READ | vizzori spec.md |
| It works on a phone and without a mouse | PAGE-HARNESS-LIST | vizzori-page spec.md |
| Everything can be done without the page | SETTINGS-COMMANDS | vizzori spec.md |
| vizzori still works without a server | SETTINGS-FILE-OR-STORE | vizzori spec.md |
| The page never says something else than the review does | ARCH-SETTINGS-ONE-DESCRIPTION, ARCH-PAGE-OWN-LISTS | vizzori arch.spec.md, vizzori-page arch.spec.md |

## Decisions

The family's decision is
[0030](../../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md).
Decided on 2026-12-30. The wording is not accepted yet.

| ID | Decision | Applied in |
|---|---|---|
| T1 | Everyone signs in. Administrators change all three levels on the page, except the settings of the installation | SETTINGS-WHO |
| T2 | A lock on a number is a ceiling. A lock on a mode or a model means exactly that value | SETTINGS-LOCKS |
| T3 | A weaker setting made on the page needs a fresh sign-in: a limit is raised, a lock is removed, a reviewer is turned off or put in shadow, the right of an administrator is given, and whatever else FEAT-9 counts as weaker | SETTINGS-FRESH-SIGN-IN |
| T4 | Reviewers differ by task and by model, and one task may run on two models. The second one starts in shadow mode | PAGE-HARNESS |
| T5 | The number of reviewers is the size of the set, those in shadow mode or off included | PAGE-HARNESS |
| T6 | The page is the graph and nothing else. Details open when a card is clicked | PAGE-HARNESS, PAGE-AGENT-CARD |
| T7 | How long the words of agents are kept is a setting, 90 days after the pull request is closed by default | RULES-LAYERS |
| T9 | Which teams there are and which repositories belong to them is a setting of the installation (CO5 and CO12 in FEAT-9). A repository without a team belongs to "no team" and has the company above it | RULES-LAYERS |
| T10 | A command on the server needs no fresh sign-in. Whoever can run it is trusted like whoever runs the service (CO18 in FEAT-9) | SETTINGS-COMMANDS |
| T11 | A weaker setting made on the page needs a second person as well, at every level (CO7 and CO19 in FEAT-9). The fresh sign-in does not stand in for that person | SETTINGS-CONFIRM |
| T13 | The settings of the installation are values of the company that no level below sets. Only whoever runs the service changes them, by the command. The page shows them to an administrator, read only | SETTINGS-WHO, RULES-LAYERS, PAGE-INSTALLATION |
| T14 | A skill that lies as a file in a repository is read from the main branch also when the settings are in the store | SETTINGS-FILE-OR-STORE |
| T15 | The person who confirms a weaker setting on the page needs the same fresh sign-in with a second factor as the one who saves it | SETTINGS-FRESH-SIGN-IN, SETTINGS-CONFIRM |
| T16 | The second person is another administrator on the page, or whoever runs the service by the command on the server (CO18 and CO19 in FEAT-9). What is changed by a command on the server is in force at once, at every level, and the history marks it. One person who has both an account of the page and one of the server can confirm their own change. This is accepted, and the history shows it | SETTINGS-CONFIRM, SETTINGS-COMMANDS, SETTINGS-WHO, ARCH-SETTINGS-ONE-GUARD, PAGE-SAVE, PAGE-HISTORY |
| T17 | A version that waits ends as never in force when another version of its level comes into force, when the person who made it takes it back, when the second person refuses it, or after seven days. An administrator is told how many wait and at which level | SETTINGS-CONFIRM, PAGE-HISTORY, PAGE-SETTINGS-NOTICE |
| T18 | Of two changes made from the same version at most one comes into force. A version that waits does not count until it is confirmed | SETTINGS-VERSIONS, ARCH-SETTINGS-ONE-GUARD |
| T19 | Such a skill is read once at the start of a task, and every run of the task gets this text. With the store it comes from the newest commit of the main branch at that moment. A file that is missing or cannot be used, and a pull request that changes it, are treated as in R62 of FEAT-1 | SETTINGS-FILE-OR-STORE, SETTINGS-IN-FORCE |
| T20 | Settings that cannot be read are a reason that can pass. The task tries again as CORE-TASK of FEAT-6 says, and no other way starts it again by itself | SETTINGS-NOT-READ |
| T21 | Until there are more roles, a person who administers a team in FEAT-9 is any administrator. Both limits for a month, that of the installation and that of a team, are set and raised by whoever runs the service (CO37 in FEAT-9) | SETTINGS-WHO |
| T23 | A lock that keeps a reviewer on holds for its own entry and for the definition this entry uses. A lock that comes from the settings of the installation is removed only by whoever runs the service | SETTINGS-LOCKS |
| T25 | A change, a confirmation or a refusal counts as made on the server only when it comes in by a way that no other machine can reach. The account comes from the operating system of the server. Every call with a session counts as made on the page | ARCH-SETTINGS-ONE-GUARD |
| T26 | Who has the right of an administrator is a setting of the company. Giving it is a weaker one, and waits like every other (CO38 in FEAT-9) | RULES-LAYERS, SETTINGS-FRESH-SIGN-IN |
| T27 | A version that no longer passes the checks when it is confirmed is refused and goes on waiting until it ends | SETTINGS-CONFIRM |
| T28 | A skill that a definition names only after the task began is not used in this task. A version of the company that is brought back leaves the settings of the installation alone, on the page and by the command | SETTINGS-FILE-OR-STORE, SETTINGS-VERSIONS |
| T24 | While the repositories, the models or the limit for a month are missing, the page says so to an administrator, and that whoever runs the service sets them by the command | PAGE-SETTINGS-NOTICE |

## What this changes in FEAT-1, FEAT-6 and FEAT-9

None of them is archived yet, so their requirements cannot be marked as changed here. Until they are,
these places say two different things. Without a server the old text stays true; with the store the right
column holds.

| There | Here, once an installation has the store |
|---|---|
| FEAT-1, RULES-REVIEWERS: a repository changes its reviewer in `.vizzori/review.yaml` | In the store, at three levels. What can be changed is the same, also the other base branches, the label that skips a review, the language and the closed paths that a repository adds (RULES-LAYERS) |
| FEAT-1, RULES-REVIEWERS: after a wrong value the last accepted settings hold | A wrong value is not saved, so the last version simply stays in force. Settings that cannot be read stop the review, and its task tries again (SETTINGS-REFUSED, SETTINGS-NOT-READ) |
| FEAT-1, RULES-REVIEWERS: a limit above the ceiling counts as the ceiling | It is refused when somebody saves it. It counts as the ceiling only when the ceiling came later (SETTINGS-REFUSED, RULES-LAYERS) |
| FEAT-1, RULES-REGISTERED-ONLY, ARCH-SETTINGS-AT-BASE: the settings file is read at the newest commit of the main branch | No settings file is read. A skill that lies as a file is still read from the main branch, at its newest commit when a task starts. A pull request cannot change what judges it (SETTINGS-FILE-OR-STORE) |
| FEAT-1, REVIEW-MESSAGE and ARCH-RUN-RECORD: the message and the record name the commit the settings came from | They name the version of each level (SETTINGS-IN-FORCE) |
| FEAT-1, the mark "changed the check": it also stands for a change of the settings file | A change of that file changes nothing, and gets no mark. A change of a file that is a skill still gets it (SETTINGS-FILE-OR-STORE) |
| FEAT-6, CORE-RULES: rules are read from the main branch | From the store, together with the other settings (SETTINGS-IN-FORCE) |
| FEAT-6, CORE-REVIEWER-SET: wrong settings are refused, with the line | They are refused when somebody saves them, with the field (SETTINGS-REFUSED) |
| FEAT-9, COMPANY-SECOND-PERSON: a weaker setting made on the page needs a second person | The same. Here is how it is asked and given (SETTINGS-CONFIRM) |
| FEAT-9, ARCH-COMPANY-SETTINGS: what the installation set for a definition holds for every entry that uses it | It is a [lock](glossary/lock.md) of the company, and a lock holds for every such entry (SETTINGS-LOCKS) |
| FEAT-9, ARCH-COMPANY-SETTINGS: only `vizzori settings import` changes the settings of the installation | The same command, and it names the level it is for. Without a name it takes over the settings of the installation, as before (SETTINGS-COMMANDS) |
| FEAT-9, COMPANY-WEAKER: `vizzori settings history` lists what became weaker | It lists every version, and marks what became weaker (SETTINGS-COMMANDS) |
| FEAT-9, the store of the settings of the installation | Its tables become part of the settings, with the same history. They are still changed only by the command on the server, and need no second person. The Decider then asks the closed part for them, too (ARCH-SETTINGS-ONE-GUARD, ARCH-SETTINGS-READ) |

FEAT-1, FEAT-6 and [FEAT-7](../FEAT-7-the-start-page/intent.md) are archived first; the page and its
first calls come from the last one. FEAT-9 is archived after this feature, because its second person and
its limits for each team need the store. Its settings of the installation are built long before.
If FEAT-1 and FEAT-6 still say the old thing then, this feature marks these requirements as changed
before it is archived itself.

## Open questions

Work can begin without the answers. The last column is what is built until somebody answers.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| T8 | Which settings does a person see who is not an administrator? | SETTINGS-WHO | vizzori owner | Those of the company, without the settings of the installation and without who is an administrator. Who may read which repository is not known before the roles are decided, and the name of a private repository is not shown to everybody |
| T12 | How long may a review that waits go on with settings that cannot be read? | SETTINGS-NOT-READ | vizzori owner | Not at all. What has not started does not start, the message says so, and the task tries again (T20) |
| T22 | May an administrator later raise the limit of a team for a month on the page? | SETTINGS-WHO, PAGE-INSTALLATION | vizzori owner | No. Whoever runs the service raises it by the command, and the page shows it |
