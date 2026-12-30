---
feature: FEAT-1
title: Precise advisory pull request review
status: proposed
owner: ybotok
---

# Precise advisory pull request review

## Why

AI review bots were meant to take load off human reviewers. In practice most of them add to it.
The research behind vizzori ([open-source AI code review, November 2026](https://github.com/Vizzori/vizzori/blob/main/research/2026-11-23-oss-ai-code-review.md))
found the same picture across tools:

- **Their comments are mostly ignored.** Across 16 open-source review tools that run in continuous
  integration (CI), in 178 repositories, code changed after only 0.9–19.2% of valid AI comments,
  against 60% of human ones (arXiv 2508.18771).
- **The same complaints recur in every tracker:** duplicate comments, comments on the wrong lines,
  and green checks with no review behind them.
- **What works is the machinery around the model:** verifying findings, not repeating them, and
  staying silent when there is nothing to say.
- **A reviewer is an attack surface.** Crafted pull request text made AI reviewers miss
  re-introduced vulnerabilities in 32 of 33 attempts (arXiv 2603.18740), and a hosted reviewer that
  ran a repository's linter configuration exposed a key with write access to about a million
  repositories.

A trial on 2026-12-21 showed that a review of this kind is worth having: on 10 old pull requests of
the owner's private code it found 6 of 7 known bugs, and 38% of its findings had been fixed later in
the project's history. It ran a ready-made tool, Claude Code, not a reviewer of ours. Nobody has yet
measured ours, so this feature measures it before anything is built around it.

## Scope

**The basic review**, piece 1a of the [roadmap](../../research/roadmap.md), in the seven steps of
the [plan for building the review](../../research/review-plan.md), which the owner accepted on
2026-12-27:

- one reviewer, `bugs`, that reads the change and any file of the repository, and runs nothing;
- a second agent that verifies every finding before it is shown;
- one message in the pull request, updated after each push;
- a command to run the review by hand, and a replay that measures it on old pull requests;
- a service that reviews every open pull request by itself, on GitHub first;
- settings in one file, read from the main branch.

**Not in this feature.** Each of these gets a feature of its own, in the order of the roadmap:

- the `naming` reviewer, and with it a glossary and shadow mode (1b);
- GitLab (1c);
- reading the description and the discussion of a pull request, answering people, and asking one
  named person a question (1d). One fixed answer of a developer, "not a defect", is in this feature:
  a program reads it, and no model does (R28);
- turning the review on for the teams of a company: which repositories, which models, who pays.
  That is [FEAT-9](../FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md), "A company
  turns the review on for its teams";
- the settings store with its locks, which is [FEAT-8](../FEAT-8-the-settings-store/intent.md), a team's
  own reviewers, and learning from replies (stage 2);
- audits of a whole project or an area, and choosing how deep to look;
- a page to look at.

**Never, whatever the feature:** running the code under review, and approving, blocking or merging
a pull request.

## How to read this feature

One product changes, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first: what a
person gets from the review. Then [specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md): the
obligations that keep it safe and honest. The pictures are the views in
[delta.likec4](delta.likec4): `feat_1` shows who vizzori talks to, `feat_1_vizzori` its parts and
which key each holds, and `feat_1_think` the path of a finding.
[The review flow](specs/vizzori/usecases/review.likec4) walks through one pull request.

[specs/vizzori/openapi.yaml](specs/vizzori/openapi.yaml) describes nothing we build: it names two
operations only until FEAT-0 stops calling them (R9).

## Which step needs what

A step is done when its requirements hold. The steps are in the
[plan](../../research/review-plan.md), section 3.

| Step | Product requirements | Architecture requirements |
|---|---|---|
| 1. A command on a laptop | REVIEW-COMMAND for a branch, REVIEW-SILENCE, REVIEW-MISSING, REVIEW-FAILURE-SCENARIO, REVIEW-INTRODUCED-ONLY, REVIEW-CATEGORIES, REVIEW-ANCHOR, REVIEW-FAIL-LOUD, REVIEW-LIMITS, MODEL-CHOICE | ARCH-NO-EXECUTION, ARCH-SINGLE-EGRESS, ARCH-GATEWAY-RETRIES, ARCH-RUN-LIMITS, ARCH-RUN-RECORD |
| 2. Replay and comparing | REVIEW-REPLAY | ARCH-SAME-REVIEW |
| 3. Verification | REVIEW-VERIFIED, REVIEW-BUDGET | ARCH-PIPELINE-ORDER |
| 4. A message in the pull request | REVIEW-MESSAGE, REVIEW-CHECK-CHANGED, REVIEW-INCREMENTAL, REVIEW-ADVISORY, REVIEW-UNTRUSTED, RULES-REVIEWERS, RULES-REGISTERED-ONLY | ARCH-SETTINGS-AT-BASE, ARCH-FINDING-IDENTITY, ARCH-PUBLISH-CHECKS, ARCH-NOT-A-DEFECT, ARCH-PAUSE-PASSED-ON without the queue |
| 5. By itself | REVIEW-ROUND | ARCH-ROUND, ARCH-PAUSE-PASSED-ON for the queue, ARCH-KEYS-SPLIT, ARCH-PROJECT-ISOLATION, ARCH-RETENTION |
| 6. Harmful pull requests | all of them, on a test repository | all of them |

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| We know how good the reviewer is before we rely on it | REVIEW-REPLAY, ARCH-SAME-REVIEW, ARCH-RUN-RECORD | spec.md, arch.spec.md |
| A reader gets few findings, and each one is worth reading | REVIEW-SILENCE, REVIEW-FAILURE-SCENARIO, REVIEW-VERIFIED, REVIEW-INTRODUCED-ONLY, REVIEW-CATEGORIES, REVIEW-BUDGET, ARCH-PIPELINE-ORDER | spec.md, arch.spec.md |
| A finding points exactly where the problem is, and does not come back as new | REVIEW-ANCHOR, REVIEW-INCREMENTAL, ARCH-FINDING-IDENTITY | spec.md, arch.spec.md |
| A pull request has one place to look at | REVIEW-MESSAGE | spec.md |
| Reviews happen without anyone asking, and by hand when somebody does | REVIEW-ROUND, REVIEW-COMMAND, ARCH-ROUND | spec.md, arch.spec.md |
| People decide, and a missing review never looks like a clean one | REVIEW-ADVISORY, REVIEW-FAIL-LOUD, REVIEW-MISSING | spec.md |
| A team tunes its review, and a pull request cannot | RULES-REVIEWERS, RULES-REGISTERED-ONLY, REVIEW-CHECK-CHANGED, ARCH-SETTINGS-AT-BASE | spec.md, arch.spec.md |
| Cost and time stay bounded | REVIEW-LIMITS, ARCH-RUN-LIMITS, ARCH-GATEWAY-RETRIES, ARCH-PAUSE-PASSED-ON | spec.md, arch.spec.md |
| Text written by an attacker gets nothing | REVIEW-UNTRUSTED, ARCH-NO-EXECUTION, ARCH-KEYS-SPLIT, ARCH-PUBLISH-CHECKS, ARCH-NOT-A-DEFECT, ARCH-PROJECT-ISOLATION | spec.md, arch.spec.md |
| The model is the team's choice, and no key of its provider leaves sluice | MODEL-CHOICE, ARCH-SINGLE-EGRESS | spec.md, arch.spec.md |
| Code and records are not kept for ever | ARCH-RETENTION | arch.spec.md |

## Decisions

Made on 2026-12-27, when the owner accepted the plan. The family's decisions behind them are
[0024](../../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) (a set of
reviewers), [0026](../../architecture/adrs/0026-triggers-wake-one-trusted-service.md) (one trusted
service) and [0029](../../architecture/adrs/0029-every-model-call-goes-through-sluice.md) (every
model call through sluice). R27 to R66 are from 2026-12-30 and have a
[section of their own](#decisions-of-2026-12-30).

| ID | Decision | Applied in |
|---|---|---|
| R1 | This feature is the basic review only. What waits is listed below | Scope |
| R2 | Everything is built and tested on a fake model. The reviewer is measured on a real one at integration, after the service and through sluice (decided on 2026-12-28; until then: before the service). If it finds a known bug in fewer than 6 of the 7 changes that have one after three rounds of tuning, `bugs` runs Claude Code on a machine of its own, and the review waits for shepherd | REVIEW-REPLAY; the plan, step 6 |
| R3 | No separate provider key is needed: before integration nothing asks a real model. The service never gets a key (changed on 2026-12-28; until then a developer could use one before sluice passed its gate) | ARCH-SINGLE-EGRESS, ARCH-KEYS-SPLIT |
| R4 | Every finding is verified by an agent, whatever confidence the reviewer states. The confidence is recorded, so that a cheaper way can be chosen once there are numbers | REVIEW-VERIFIED |
| R5 | The description and the discussion of a pull request are read together with replies, in 1d. Until then the reviewer sees code only | Scope |
| R6 | The service looks for pull requests every couple of minutes. Events of the code host come later, if that is too slow | REVIEW-ROUND, ARCH-ROUND |
| R7 | Findings go into the one message, with links to lines. Comments on lines come together with replies | REVIEW-MESSAGE |
| R8 | The code is TypeScript, in the `review/` folder of vizzori ([decision 0020](../../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), [decision 0023](../../architecture/adrs/0023-new-code-goes-into-vizzori.md)) | |
| R9 | The two operations FEAT-0 calls, `submitReview` and `getReview`, stay named in openapi.yaml as not built, until one change removes them from both features | openapi.yaml; [decision 0001](adrs/0001-sluice-placed-by-two-features.md) |
| R14 | The connections to GitHub and to GitLab are built together, in step 4, each against a stand-in for the host (decided on 2026-12-28; until then: GitLab after 1b). Where this feature says pull request, it means a merge request of GitLab, too | REVIEW-COMMAND, REVIEW-MESSAGE; the plan, step 4 |
| R15 | The settings come from the newest commit of the main branch at the time of the review, and not from the commit the branch began at: that one the author chooses, and could take one from the time when the reviewer was off (decided on 2026-12-28) | RULES-REGISTERED-ONLY, ARCH-SETTINGS-AT-BASE |
| R16 | A reviewer that the settings turn off is no error of the command: the exit code is 0, and the message says that nothing was reviewed (decided on 2026-12-28) | RULES-REVIEWERS |
| R19 | An earlier finding counts as "found again" only when the second agent confirmed it again (decided on 2026-12-28) | REVIEW-INCREMENTAL |
| R20 | The same wrong lines in two places of one file are one finding, which names both places. By their identity they are one, so otherwise nobody would ever hear of the second place (decided on 2026-12-28) | ARCH-FINDING-IDENTITY, REVIEW-BUDGET |
| R21 | When somebody changed the record in the message and a person starts the review by hand, it happens at once, and the message says that what was shown before is not known. The service says "did not happen", and reviews on its next round (decided on 2026-12-28) | REVIEW-MESSAGE |
| R22 | A review that began earlier does not write over the result of a later one. Whoever started it still gets it printed (decided on 2026-12-28) | REVIEW-MESSAGE |
| R25 | When a code host or the model gets too many requests, the agent that hears it pauses or stops, the next ones do not start, and whatever runs the queue is told (decided on 2026-12-28) | ARCH-PAUSE-PASSED-ON, REVIEW-MESSAGE |

## What waits, and what is gone

The old text of every requirement below is in git at commit
[fcdc3f6](https://github.com/Vizzori/docs/tree/fcdc3f6e65591ce81248576c9d35dbe4688151bc/features/FEAT-1-precise-advisory-pull-request-review).
Whoever writes the feature that brings one back starts from that text.

**Waiting, 22 product requirements:**

| For | Which |
|---|---|
| 1b, `naming` | RULES-CONVENTIONS |
| 1d, the conversation | REVIEW-CONTEXT-TRUST, REVIEW-EXPECTATIONS, DIALOG-REVERIFY, REVIEW-FIX-CHECK |
| The settings store, [FEAT-8](../FEAT-8-the-settings-store/intent.md) | RULES-LAYERS, which is written there in new words |
| Stage 2, learning | RULES-CITED, LEARN-OUTCOMES, LEARN-REPLIES, LEARN-METRIC, LEARN-RULE-CANDIDATES, LEARN-RULE-VALIDATION, LEARN-RULE-LIFECYCLE, LEARN-RULE-EFFECTS, LEARN-GATE, LEARN-MISSED |
| Ideas, not planned yet | DEPTH-CONFIDENCE, DEPTH-BANDS, DEPTH-EXTENDED, AUDIT-REQUEST, AUDIT-ON-ESCALATION, LEARN-DEPTH-CALIBRATION |

**Waiting with them, 6 architecture requirements:** ARCH-ASYNC-AUDIT, ARCH-OUTCOMES-FROM-FACTS,
ARCH-FIX-CHECK, ARCH-REVERIFY-ONCE, ARCH-LEARNING-PIPELINE, ARCH-REPLAY-ISOLATION.

**Gone with the old service and its API:** CONTRACT-REVIEW-REQUEST, CONTRACT-REVIEW-RESULT,
CONTRACT-CONTEXT, CONTRACT-FEEDBACK, CONTRACT-REFUSALS, ARCH-CONTRACT-BOUNDARY,
ARCH-DATA-OWNERSHIP, ARCH-PORTS-ONLY, ARCH-PURE-ENGINE.

**Replaced under a new name:**

| Was | Is |
|---|---|
| RULES-PARAMETERS | RULES-REVIEWERS |
| ARCH-LIMITS-AT-GATEWAY | ARCH-RUN-LIMITS |
| ARCH-RULE-RESOLUTION | ARCH-SETTINGS-AT-BASE |
| ARCH-IMMUTABLE-RECORDS | ARCH-RUN-RECORD |

**What a kept requirement no longer asks for:**

- REVIEW-VERIFIED: a verifier from another provider family, and a second verdict at low confidence.
- REVIEW-ANCHOR: a list of findings that could not be placed. They are dropped and counted.
- REVIEW-INCREMENTAL: reviewing only what changed since the last push. The whole change is reviewed.
- REVIEW-UNTRUSTED: quoting in the result every text addressed to a reviewer, and cutting out
  hidden HTML comments. The second is for descriptions, which are not read yet; in code it would
  change what is reviewed.
- MODEL-CHOICE: connection profiles. There is one address, and it is sluice's.

**The earlier decisions, Q1 to Q27,** answered questions about the old service. Two still hold:
Q13, vizzori never blocks a merge, and Q18, sluice is the only way to a model. Q14 chose Rust and is
replaced by R8. The others go with the requirements they were applied in, and are read again when
those come back. FEAT-0 still cites several of them; that goes with the change in
[decision 0001](adrs/0001-sluice-placed-by-two-features.md).

## Decisions of 2026-12-30

A [review](../../research/review-2026-12-30.md) left questions open. These are the
decisions about the review of one pull request. Decided on 2026-12-30. The wording is not accepted yet.
Every number is a default that a person can change. R38 to R54 come from the second review of the code, and R55 to R58 from the check of the fixes. R59 and R60 come from the work on
what a reviewer [leaves to the core](../../research/reviewer-contract.md), R61 from the note about
[agents and triggers](../../research/agents-and-triggers.md), R62 from a review of the documents, and R63 to R66 from
checks that were run against the code from outside.

| ID | Decision | Applied in |
|---|---|---|
| R27 | A pull request has one message, and the first one is always written. Nothing new, or a new finding that is medium or low: it is changed in place and nobody is told. A new finding of the highest severity, or a result after a message without one: a new comment of one line links to it. At most one such comment stands | REVIEW-MESSAGE |
| R28 | A developer can answer "not a defect" to a finding, with a reason. It is recorded with the account, the finding is not shown again in that pull request, and no model learns from it. Only an account that may write to the repository can answer so, and the message counts the answers | REVIEW-INCREMENTAL, ARCH-NOT-A-DEFECT |
| R29 | A label skips the review of a pull request, `vizzori-skip` by default. The message says so once and names the account that set the label. The mark "changed the check" stays | REVIEW-ROUND, REVIEW-CHECK-CHANGED |
| R30 | A wrong value in a settings file does not stop the review. The last file that was accepted is used, or the defaults when there never was one, and the message names the line. No mistake makes the list of closed paths shorter. Which mistakes stop the review is in R47. This answers R12, which was an open question here | RULES-REVIEWERS, RULES-REGISTERED-ONLY, REVIEW-FAIL-LOUD, ARCH-SETTINGS-AT-BASE |
| R31 | The first line of the message says that an AI wrote it and that it is advice that blocks nothing. The language of its fixed text is a setting, English by default. Findings are text with links, and the marks for programs stand at the end. A finding is "not found again" and never "fixed" | REVIEW-MESSAGE, REVIEW-INCREMENTAL |
| R32 | A pull request is reviewed when its base is the main branch or matches a list of patterns, empty by default. The settings always come from the main branch. Any other pull request gets no message, unless the settings cannot be read. `vizzori tasks` says why it has no task, and a person can start its review | REVIEW-ROUND, RULES-REGISTERED-ONLY, ARCH-SETTINGS-AT-BASE |
| R33 | Files that say who must review, hooks, and the settings of linters and scanners belong to the check, too | REVIEW-CHECK-CHANGED |
| R34 | Closed paths hold for the diff, for every tool and for everything the core hands to an agent. Keys are masked before a request leaves. The message names the changed files that were closed and the places of the masked keys in the change. Whoever runs the service sets the list of closed paths for the installation. A repository can add paths and take none away | RULES-REVIEWERS, ARCH-NO-EXECUTION, ARCH-SINGLE-EGRESS, REVIEW-UNTRUSTED, REVIEW-MESSAGE |
| R35 | Before a reviewer is on for a second team, it is measured on at least 30 old changes with a known defect and 30 without, and both numbers are published with the release. 6 of 7, as in R2, is enough for the first team only. A release without the numbers is marked so, and an installation with it takes at most 20 repositories | REVIEW-REPLAY |
| R36 | Records and fetched code are deleted after 90 days, by a command that a scheduler runs | ARCH-RETENTION |
| R37 | The oldest git the review works with is 2.45, and it says so at its start. An address with plain `http://` to another machine is refused | ARCH-NO-EXECUTION, ARCH-SINGLE-EGRESS |
| R38 | A finding belongs to the reviewers that found it. It is "not found again" only when none of them finds it any more | REVIEW-INCREMENTAL |
| R39 | What nobody was told of is told by the next write of the message. The comment itself is the proof that people were told, so whoever deletes it before the next review gets it once more | REVIEW-MESSAGE |
| R40 | The message is measured as it is sent. What does not fit is cut, with a note | REVIEW-MESSAGE |
| R41 | A finding moved to another file only when git says that the file was renamed. When git cannot tell, it is new | REVIEW-INCREMENTAL |
| R42 | Git is never taken from the folder under review, and it writes only beside the kept code | ARCH-NO-EXECUTION |
| R43 | Only `localhost`, `127.0.0.1` and `[::1]` are this machine, and no request to them goes through a proxy. Plain `http://` to any other one needs a setting | ARCH-SINGLE-EGRESS |
| R44 | When git at the code host is behind, the pull request is read three times, with pauses of 3 and 9 seconds. Then the message says that there was no review | REVIEW-FAIL-LOUD |
| R45 | What a run cost is noted while it runs, and the note survives a full disk | ARCH-RUN-LIMITS |
| R46 | The command that deletes old code also packs what stays, and removes commits that were pushed over | ARCH-RETENTION |
| R47 | A refused settings file fails closed. The review happens only when the file is well-formed, every field is known and its closed paths are valid. Then its closed paths are added to those of the last accepted file | RULES-REVIEWERS, REVIEW-FAIL-LOUD, ARCH-SETTINGS-AT-BASE |
| R48 | A pattern of closed paths means what it means in `.gitignore`. One that is not understood is refused | RULES-REVIEWERS |
| R49 | Closed paths hold in the diff, in every tool, for moved and copied files and in a replay. A model never hears the name of a closed file | ARCH-NO-EXECUTION, REVIEW-REPLAY |
| R50 | What the installation set for a definition holds for every entry that uses it. Its settings lie outside every repository under review | RULES-REVIEWERS, ARCH-SETTINGS-AT-BASE |
| R51 | The mask is bounded in time, hides a private key line by line and leaves hashes visible. The record and the message name the file and the line of each masked key | ARCH-SINGLE-EGRESS, REVIEW-MESSAGE |
| R52 | No request is sent that could cost more than is left. So a run may stop with some money left | REVIEW-LIMITS, ARCH-RUN-LIMITS |
| R53 | The findings of a reviewer that is off or no longer in the settings leave the message, and one line says so | REVIEW-INCREMENTAL |
| R54 | A conversation ends by the count of its reminders. No field of a request is needed for that, so the list of fields stays as it is | ARCH-SINGLE-EGRESS |
| R55 | A settings file under a name close to the right one, and a file in `.vizzori/` that vizzori does not know, stop the review. The message names the right name | RULES-REVIEWERS |
| R56 | What a change adds to an open file is compared with the closed files, also with those the change does not touch. Closed paths close files and their copies, not every text that was once in them | ARCH-NO-EXECUTION |
| R57 | A kept result of a replay counts only with the same closed paths | REVIEW-REPLAY |
| R58 | A git from a network path is never used | ARCH-NO-EXECUTION |
| R59 | A reviewer only reviews. When something is missing for its judgement it names it, and the core decides what happens next. Until there is a core, the message says it and nobody acts on it | REVIEW-MISSING |
| R60 | After a push the model often points at a line more or less. A finding of the same file and kind that shares at least half of its lines with an earlier one counts as that one | ARCH-FINDING-IDENTITY |
| R61 | A skill that lies as a file in a repository is read before every start, from the same commit of the main branch that the settings are read from, and never from the branch of the pull request under review. So a pull request cannot change the skill that reviews it. It holds once skills work | RULES-REGISTERED-ONLY, ARCH-SETTINGS-AT-BASE |
| R62 | A start is the start of a task: every run of a task gets the text of the commit its settings came from. When the file of a skill is missing there, is longer than 4 KB or is not text, the reviewer that names it does not work, the others do, and the message names the skill. A pull request that changes such a file carries the mark "changed the check" | RULES-REGISTERED-ONLY, REVIEW-CHECK-CHANGED, ARCH-SETTINGS-AT-BASE |
| R63 | A pull request that a rule of the settings passes over is no failure: the command ends without an error. A review that should have happened and could not ends with one. R16 said it for a reviewer that is off | REVIEW-COMMAND |
| R64 | The command counts as started by a person unless `--unasked` says that no person asked. A person gets the review of a pull request to any branch, by the settings of the main branch. The label skips it all the same. The round and every job that runs for each pull request say that no person asked. A job that forgets it has every branch reviewed and paid for | REVIEW-ROUND, ARCH-ROUND |
| R65 | While `skills` and `ladder` do not work, a value in one of them stops the review like an unknown field, in a definition, in the settings of a repository and in those of the service. Empty they are fine. The message says that the field comes later. R61 and R62 hold from the day skills work | RULES-REVIEWERS, ARCH-SETTINGS-AT-BASE |
| R66 | A part of each limit is kept for verifying: a third. An agent that uses its share by reading and never answers has reached a limit. The message and the record say so | REVIEW-LIMITS, REVIEW-FAIL-LOUD, ARCH-RUN-LIMITS |

## Open questions

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| R10 | Are pull requests from forks reviewed? In a public repository anyone can open one, and each costs money | REVIEW-ROUND | vizzori owner | Not by themselves. The message says so, and a maintainer can start the review by hand |
| R11 | What does the message do with a finding from an earlier push, while nothing checks whether it was fixed? | REVIEW-INCREMENTAL | vizzori owner | It stays in the message once, with "found again" or "not found again", and is never called fixed |
| R13 | Which of sluice's calls opens a pass for a review, and which of its two edges takes the requests? FEAT-0 gives review a caller certificate at the trusted edge, and decision 0029 gives it a pass per run. FEAT-0 also answers a spent budget with 422, and decision 0029 with 402 | ARCH-GATEWAY-RETRIES, ARCH-ROUND; step 5 | vizzori owner, sluice owner | A pass per run, 402 for a spent budget and 403 for a closed pass, as in decision 0029 |
| R17 | What are the ceilings besides 10 dollars for one run and 10 findings? | RULES-REVIEWERS | vizzori owner | 60 minutes and 200 answers of the model |
| R18 | Publish drops a finding that passed the same checks in Think. Then vizzori is broken, or somebody took Think over. What do people see? | ARCH-PUBLISH-CHECKS, REVIEW-FAIL-LOUD | vizzori owner | The message says how many findings did not pass the last check, without a word of theirs, and the exit code is 1 |
| R23 | How does vizzori know that the record in the message is its own? Whoever may write to the repository may change the message. The part that starts the rounds reads the records as well, and holds no key that writes | REVIEW-MESSAGE, ARCH-FINDING-IDENTITY, ARCH-KEYS-SPLIT; step 5 | vizzori owner | The record is signed with the key that writes, and for one pull request. So no key more is needed for the command, and after that key was changed, what was shown before counts as not known, once. For the service: a key of its own for the signature |
| R24 | Which files are "the check"? A path tells most of it. It does not tell that `package.json` changed the command that runs the tests, and nearly every pull request adds a test | REVIEW-CHECK-CHANGED | vizzori owner | Paths only. A test that is only added sets no mark, because a mark on nearly every pull request is one nobody reads. `package.json` and its like set none either |
| R26 | How long does a review wait by itself when somebody gets too many requests, and what happens to the reviews that are under way already? | ARCH-PAUSE-PASSED-ON; step 5 | vizzori owner | For a code host five minutes in all for one request, for the model as long as the run has left. Longer pauses end the work. Reviews under way go on, and each waits when it is refused itself |
