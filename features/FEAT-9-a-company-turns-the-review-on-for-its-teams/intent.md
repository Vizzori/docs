---
feature: FEAT-9
title: A company turns the review on for its teams
status: proposed
owner: ybotok
---

# A company turns the review on for its teams

## Why

FEAT-1 describes a review for one pull request, and FEAT-6 the core that leads it. Both are written
for one team. When one service works for many teams, somebody has to answer questions that neither of
them asks:

- **Which repositories?** Without a list it is every repository the key can read. Connecting a group
  would start a review of everything that is open there, also of what was forgotten months ago.
- **What may leave the company?** Models differ in how long their provider keeps a request. Today one
  line in a repository can choose any of them.
- **Who pays?** One busy team can use up the money of all others, and nobody hears of it before the
  reviews stop.
- **Who may make a review weaker?** The author of a change can also be the one who turns the reviewer
  off.
- **How much at once?** One repository can take every place, and one provider key that needs a pause
  stops everybody.

This feature answers them, so that whoever runs the service can turn it on for a company and know what
will happen on the first day and what a month can cost at most.

## Scope

**In this feature:**

- the list of repositories, with patterns, and what happens to pull requests that were open before;
- drafts and pull requests of bots;
- the list of allowed models;
- who sets the list of paths that are never sent to a model;
- one team for each repository, limits for a month, a warning before they are used up, and what a pull
  request says when they are;
- the record of every weaker setting, and a second person for one that is made on the page;
- numbers for runs at once, and a pause that holds for one key;
- the load the service is built for, and the trial that shows it.

**Not in this feature:**

- what a reviewer and its tools do with a closed path, and the masking of keys. Both are in FEAT-1;
- how good a reviewer has to be before a second team gets it. FEAT-1 measures
  it (R35). Here is only what an installation does with a release that has no such numbers;
- the settings store with its levels and locks, which is [FEAT-8](../FEAT-8-the-settings-store/intent.md),
  and sign-in, which is [FEAT-5](../FEAT-5-sign-in/intent.md). This feature says what has to hold once
  they are there;
- changing the settings of the installation on the page;
- shares of machines for each team, which come with stage 5 of the roadmap;
- bills, and prices that a team pays inside the company.

**Never:** a rule here that only a review obeys. The core knows agents, flows and triggers. The review
is the first work that is held by these rules, and a flow that is no review is held in the same way.

## How to read this feature

One product changes, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first: what whoever
runs the service, a team and a developer get. Then
[specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md): what keeps it honest. The view `feat_9` in
[delta.likec4](delta.likec4) shows the one new part, the settings of the installation, and who reaches
it. [One flow](specs/vizzori/usecases/company-first-push.likec4) walks from a repository that is added
to the first task in it.

Three words are used in one meaning only: [installation](glossary/installation.md),
[team](glossary/team.md) and [weaker setting](glossary/weaker-setting.md). Task, run and flow mean
what they mean in FEAT-6. [Level](../FEAT-8-the-settings-store/glossary/level.md) and
[lock](../FEAT-8-the-settings-store/glossary/lock.md) mean what they mean in FEAT-8.

**The numbers are provisional until the first measurement on a real model.**

## Which stage needs what

The stages are those of the [roadmap](../../research/roadmap.md), the steps those of the
[plan for building the core](../../research/core-plan.md).

| Stage | Product requirements | Architecture requirements |
|---|---|---|
| 1a, step 3 of the core: review by itself | COMPANY-REPOSITORIES, COMPANY-FROM-NOW-ON, COMPANY-NOT-BY-ITSELF, COMPANY-MODELS, COMPANY-CLOSED-PATHS | ARCH-COMPANY-SETTINGS, ARCH-COMPANY-GATE, ARCH-COMPANY-SEEN, ARCH-COMPANY-ROUND |
| 1a, step 4 of the core: many at once | COMPANY-AT-ONCE. COMPANY-TEAM, COMPANY-MONTH and COMPANY-WARNED with "no team" and the one limit of the installation. COMPANY-WEAKER for files | ARCH-COMPANY-MONEY, ARCH-COMPANY-PAUSE, ARCH-COMPANY-WEAKER |
| 1c, GitLab | The same, with groups of GitLab as patterns | |
| Before the first company | | ARCH-COMPANY-LOAD |
| The [settings store](../../research/admin-plan.md), right after the review service | COMPANY-TEAM, COMPANY-MONTH and COMPANY-WARNED for each team. COMPANY-SECOND-PERSON | ARCH-COMPANY-WEAKER for the database |

## The first day

1. Whoever runs the service takes over the settings of the installation by the command: the repositories,
   the models, the limit for a month. Until all three are there, nothing starts (ARCH-COMPANY-SETTINGS).
   They take effect at once.
2. What is open in these repositories stays as it is. The next push gets the first task
   (COMPANY-FROM-NOW-ON).
3. Once there is the page, whoever runs the service makes the first administrator by a command
   ([FEAT-5](../FEAT-5-sign-in/intent.md)). What this administrator changes first is often weaker: a
   reviewer in shadow for the first week, a higher limit for a run, a second administrator. There is no
   second administrator yet,
   so whoever runs the service confirms it by the command on the server (COMPANY-SECOND-PERSON).

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| Nothing is reviewed that nobody chose | COMPANY-REPOSITORIES, ARCH-COMPANY-GATE | spec.md, arch.spec.md |
| Turning it on costs nothing for what was open before | COMPANY-FROM-NOW-ON, COMPANY-NOT-BY-ITSELF, ARCH-COMPANY-SEEN | spec.md, arch.spec.md |
| Code goes only to models the company has allowed | COMPANY-MODELS, ARCH-COMPANY-GATE | spec.md, arch.spec.md |
| What the company closed stays closed in all work of the service | COMPANY-CLOSED-PATHS, ARCH-COMPANY-GATE | spec.md, arch.spec.md |
| A month costs no more than was agreed, and it is known who spent it | COMPANY-TEAM, COMPANY-MONTH, ARCH-COMPANY-MONEY | spec.md, arch.spec.md |
| Nobody is surprised when the money ends | COMPANY-WARNED, COMPANY-MONTH | spec.md |
| Nobody can make their own review weaker unseen | COMPANY-WEAKER, COMPANY-SECOND-PERSON, ARCH-COMPANY-WEAKER | spec.md, arch.spec.md |
| One team does not slow down the others | COMPANY-AT-ONCE, COMPANY-MONTH, ARCH-COMPANY-PAUSE, ARCH-COMPANY-ROUND | spec.md, arch.spec.md |
| It is known before the first day whether the service can carry a company | ARCH-COMPANY-LOAD | arch.spec.md |

## Decisions

Decided on 2026-12-30. The wording is not accepted yet. Every number is a default that a person can change.

| ID | Decision | Applied in |
|---|---|---|
| CO1 | Nothing is reviewed until its repository is on a list. The list is a setting of whoever runs the service, and a pattern for a group is allowed | COMPANY-REPOSITORIES |
| CO2 | After a repository is added, only a pull request that is opened later or gets a new push is reviewed. What is open already is reviewed when a person asks | COMPANY-FROM-NOW-ON, ARCH-COMPANY-SEEN |
| CO3 | Drafts and pull requests of bots are off by default, each with a setting. The mark "changed the check" is written all the same | COMPANY-NOT-BY-ITSELF |
| CO4 | Whoever runs the service names the allowed models. A repository chooses among them, and another one is refused with the line that is wrong | COMPANY-MODELS |
| CO5 | A repository belongs to one team from stage 1, and "no team" is a team. Until the settings hold teams, one limit for the whole installation does the work | COMPANY-TEAM, COMPANY-MONTH |
| CO6 | A team has a limit for a month, and the company has one, too. People are told at 80 percent. When a limit is used up, new tasks do not start, and each pull request says why | COMPANY-MONTH, COMPANY-WARNED |
| CO7 | A change that makes a review weaker is recorded with the person. In a file of the repository it is a pull request with the mark "changed the check". On the page it needs a second person, from the day the settings store is there (CO19). By a command on the server it takes effect at once (CO36) | COMPANY-WEAKER, COMPANY-SECOND-PERSON |
| CO8 | At most 60 runs at once in the installation, 12 in a repository and 4 for one piece of work, which for a review is one pull request. The parts of a split change count among those 4, so it goes four parts at a time. A pause holds for the key that got it | COMPANY-AT-ONCE, ARCH-COMPANY-PAUSE |
| CO9 | The service is built for 600 reviewed commits in a working day of eight hours, with 60 runs at once and 200 repositories. It passes a trial on the fake model before the first company, and the numbers of the trial are kept with the release. No commit waits longer than 30 minutes for its first run. Until then 60 is provisional: by a rough estimate a commit with two reviewers takes 25 minutes of runs, and one with a split change 60. With a quarter of split changes that is about 42 at once on average, and the rest is for the busy hours | ARCH-COMPANY-LOAD |
| CO18 | An account of the server counts as another person than every account of the page. Whoever can run the command is trusted like whoever runs the service. The history marks a confirmation by the command as such, with the account of the server. So one person who has both can confirm their own change. This is accepted, and the history shows it | COMPANY-SECOND-PERSON |
| CO19 | A weaker setting that an administrator makes on the page waits until another administrator confirms it on the page, or whoever runs the service confirms it by the command on the server. With one administrator, on the first day too, the command is the way. The page says next to the change who can confirm it, and writes the command out. Stopping work needs nobody | COMPANY-SECOND-PERSON |
| CO24 | Whoever runs the service sets the list of closed paths for the installation. A repository can add paths and can take none away | COMPANY-CLOSED-PATHS |
| CO25 | A task that waits for money longer than an hour says so. After a raise or a new month only pull requests with a push in the last seven days start by themselves | COMPANY-MONTH |
| CO26 | The limit of the installation for a month is not higher than the one sluice holds for the provider key | COMPANY-MONTH |
| CO27 | Taking a closed path away is a weaker setting | COMPANY-WEAKER |
| CO28 | Looking for work takes fewer than half of the requests a code host allows | ARCH-COMPANY-ROUND |
| CO30 | An installation whose release is marked as one for the first team only takes at most 20 repositories | COMPANY-REPOSITORIES |
| CO32 | The closed paths of the installation are added to those of the release. A pattern means what it means in `.gitignore`, and one that is not understood is refused | COMPANY-CLOSED-PATHS |
| CO33 | What the installation set for a definition holds for every entry that uses it. The file with its settings lies outside every repository on the list | ARCH-COMPANY-SETTINGS |
| CO34 | The settings of the installation are values of the company level of the settings store that no level below can set. What they fix for a definition is a lock of the company | ARCH-COMPANY-SETTINGS |
| CO35 | Removing a lock is a weaker setting | COMPANY-WEAKER |
| CO36 | The settings of the installation, and whatever else is changed by a command on the server, take effect at once and need no second person, because whoever has the server can change everything there anyway. Each such change is recorded and marked as made on the server | COMPANY-WEAKER, COMPANY-SECOND-PERSON, ARCH-COMPANY-SETTINGS |
| CO37 | Both limits for a month, that of the installation and that of a team, are settings of the installation. Whoever runs the service sets and raises them, and the message in the pull request says so | COMPANY-MONTH, COMPANY-WARNED |
| CO38 | Giving a person or a group the right of an administrator is a weaker setting. So one administrator cannot make the second person alone | COMPANY-WEAKER, COMPANY-SECOND-PERSON |

**What was filled in while writing.** These follow from the decisions, and a person can change them:

| ID | Filled in | Why |
|---|---|---|
| CO10 | A limit is used up when the money of one more task does not fit any more, and not only at the last cent | So a month never costs more than its limit |
| CO11 | Without a list of repositories, a list of models or a limit for a month, nothing starts, and the service names what is missing | [Decision 0011](../../architecture/adrs/0011-fail-closed.md): what cannot be checked does not go on |
| CO12 | At stage 1 the settings of the installation are a file on the server, which a command takes over as a version | So there is a record of who changed what before the settings store exists |
| CO13 | A pull request that is left out as old, as a draft or as one of a bot gets no message, except for the mark "changed the check" on a draft or on one of a bot. A command says why | A message in each of them would be the noise this avoids |
| CO14 | Putting an agent that judges in shadow counts as weaker, like turning it off | Its findings are not in the message any more |

## What this leans on and changes elsewhere

FEAT-1 and FEAT-6 are not archived yet, so their requirements cannot be marked as changed here. Until
they are, this feature is the newer one where they differ.

| There | Here |
|---|---|
| FEAT-1, REVIEW-ROUND: the service reviews every open pull request that has no result for its last commit | Only in a repository on the list, not when it was open before the repository was added, and by default not a draft or one of a bot. How many go on at once, and how many in one repository, is here (COMPANY-AT-ONCE) |
| FEAT-1, MODEL-CHOICE: a repository can change the model of a reviewer to an allowed one | Leaned on. Here is who allows a model (COMPANY-MODELS) |
| FEAT-1: what a reviewer and its tools do with a closed path | Leaned on. Here is who sets the list (COMPANY-CLOSED-PATHS) |
| FEAT-1, ARCH-PAUSE-PASSED-ON: until a pause that a model provider asked for is over, no run starts on the key that got it | Leaned on. Here is how the Decider knows the key (ARCH-COMPANY-PAUSE). While the review has one key, that is still every review. A pause of a code host stays as it is there |
| FEAT-1, REVIEW-CHECK-CHANGED: a pull request that changes the settings gets the mark "changed the check" | Leaned on as it is, also for a draft and for a pull request of a bot, which get no review (COMPANY-NOT-BY-ITSELF). The record of who merged it is new (COMPANY-WEAKER) |
| FEAT-1, REVIEW-REPLAY: an installation with a release for the first team only refuses more than 20 repositories | The same, and what happens when a pattern grows (COMPANY-REPOSITORIES) |
| FEAT-1, RULES-REVIEWERS: a settings file with a wrong value gives way to the last one that was accepted, any other mistake stops the review, and none makes the list of closed paths shorter | Leaned on, also for a model that is not allowed (COMPANY-MODELS, COMPANY-CLOSED-PATHS) |
| FEAT-1, REVIEW-MESSAGE: one message in a pull request | Leaned on. The line about a limit that is used up stands in it (COMPANY-MONTH) |
| FEAT-6, CORE-BUDGET, ARCH-CORE-MONEY: the money of a task is set aside from the limit for a day, which holds for one trigger and one pull request, when the task begins, and the limit of a run from the money of the task | The same, and before it the money of the task within the month. The more expensive run, which the task does not pay, is set aside from the month by itself (ARCH-COMPANY-MONEY) |
| FEAT-6, CORE-TASK: a second task for a commit only when a person asks or a release ended the first | The same. What did not start for lack of money has not ended either, so its start after a raise is no second task (COMPANY-MONTH) |
| FEAT-6, CORE-TASK: equal parts of a step start at the same time, up to the configured number | The numbers are named (COMPANY-AT-ONCE). A split change goes four parts at a time, as the flow in FEAT-6 shows |
| FEAT-6, CORE-GRAPH: `vizzori tasks` lists the tasks of a pull request | It also says why a pull request has none, and what a run waits for |
| FEAT-6, CORE-STOP: a person can stop everything of one repository | Used when a repository leaves the list (COMPANY-REPOSITORIES) |
| FEAT-6, ARCH-CORE-JOURNAL: the first entry of a task names the repository | It names the team, too. While teams do not exist the field is empty, and that is read as "no team" |
| FEAT-6, ARCH-CORE-WATCHED: whether the service can work, and its numbers | The list, the models and the limit are among what can be missing. The money of a month is among the numbers |
| ADR 29 and the roadmap: the share of a team in the money comes with stage 5 | A team has a limit for a month once the settings store is there (COMPANY-MONTH). The share of machines stays at stage 5 |
| ADR 30: the company level comes with the settings store, right after the review service | Its values for repositories, models, closed paths, money and runs at once are built at stage 1a as the settings of the installation, in the tables the store takes over |
| FEAT-8, SETTINGS-FRESH-SIGN-IN: a weaker setting made on the page needs a fresh sign-in | Both hold. The person who makes the change signs in afresh, and a second person confirms it (COMPANY-SECOND-PERSON) |
| FEAT-8, SETTINGS-CONFIRM: how a second person confirms, and how a version that waits ends | Leaned on |

FEAT-1 is archived first, then FEAT-6, then FEAT-5, FEAT-7 and FEAT-8, then this feature: its second
person and its limits for each team need the settings store. The parts for stage 1a are built before
that.

## Open questions

Work can begin without the answers. The last column is what is built until somebody answers.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| CO17 | In which way are people told that money runs low? vizzori sends no mail and no chat message | COMPANY-WARNED | vizzori owner | A line of a fixed form and a number that the company's own monitoring reads. The warning also stands in `vizzori spend` and in the answer to whether the service can work. Messages to people come with the reminders of stage 2 |
| CO20 | Which other changes are weaker: another model, `start` by hand only, a rule that lets doubtful findings go? | COMPANY-WEAKER, ARCH-COMPANY-WEAKER | vizzori owner | None of these. The store keeps them as versions like every change, and they need no second person |
| CO21 | Does the command on a laptop obey the list of repositories, the models, the month and the closed paths of the installation? It needs no server, so it cannot ask | COMPANY-REPOSITORIES, COMPANY-MODELS, COMPANY-CLOSED-PATHS | vizzori owner, with whoever builds sluice | No. It obeys the closed paths in the file of the repository, and prints that the list of the installation was not applied. It reaches a model only through sluice, and what sluice allows for the person is what holds there |
| CO22 | How many provider keys does the review get? With one, a pause holds for every review | COMPANY-AT-ONCE, ARCH-COMPANY-PAUSE | Whoever runs the service | One, apart from the key of other agents, as in ADR 29 |
| CO23 | How high is the limit for a month? | COMPANY-MONTH | Whoever runs the service | There is no number in a release. Without one nothing starts |
| CO29 | Does sluice say how high its limit for a month is, and whether it was the month or the run that was used up when it refuses? | COMPANY-MONTH | Whoever builds sluice | Not known. While it does not say the first, the two limits are not compared, and the command says so. While it does not say the second, a refusal ends the run as money used up |
| CO31 | What happens when an installation with more than 20 repositories is updated to a release that is marked as one for the first team only? | COMPANY-REPOSITORIES | vizzori owner | It goes on with the repositories it has and takes no new one. `vizzori repositories` says so |
