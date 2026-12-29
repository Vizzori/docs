---
owner: ybotok
---

# vizzori

## Purpose

vizzori reviews pull requests. It looks for defects a change introduces, checks each one a second
time, and writes one short message in the pull request. People read it and decide; vizzori never
approves, blocks or merges.

The basic review has one reviewer, `bugs`. A person can run it by hand, on a branch or on one pull
request, and a service runs it by itself on every open pull request. It is the same review both
ways, so its quality is measured on old pull requests with known bugs before anyone relies on it.

A repository changes the review in one settings file, which vizzori reads from the main branch and
never from the pull request under review. When a review did not happen, the message says so.

## ADDED Requirements

### Requirement: The review is a command a person can run
Requirement-ID: REVIEW-COMMAND

A developer gets a review of a branch before anyone else sees it, with no server and no code host.

- `vizzori review` SHALL review the difference between a base and a head commit of a local repository and print the findings, and SHALL write nothing to a code host.
- Given a pull request instead of a branch, the same command SHALL review it and write the message (REVIEW-MESSAGE).
- The command SHALL print how many of the changed files were read, the model, the price and the time.
- The command SHALL exit with an error when the review did not happen, and without one when it did, whether or not it found anything.

#### Scenario: A branch with a planted bug
- **Given** a local branch that adds a division by a value that can be zero
- **When** a developer runs `vizzori review --base main --head my-branch`
- **Then** the command prints a finding on the line with the division
- **And** it exits without an error

#### Scenario: The model does not answer
- **Given** a local branch and a model address that does not answer
- **When** a developer runs the review of that branch
- **Then** the command prints that the review did not happen, and why
- **And** it exits with an error

### Requirement: The reviewer is measured on old pull requests
Requirement-ID: REVIEW-REPLAY

Nobody has to believe that the reviewer finds bugs; it is measured on bugs that are already known.

- `vizzori review replay` SHALL run the reviewer on a set of old pull requests with known bugs, the configured number of times each, and write nothing to a code host.
- A known bug SHALL count as found only when at least two runs of three found it, or the same share of another number of runs.
- The replay SHALL match findings to known bugs by place first and then by meaning, with a separate model request, and SHALL list the doubtful matches for a person instead of deciding them.
- The replay SHALL report the known bugs found and missed, the share of findings marked worth fixing, the findings nobody has marked yet, and the price of a run.
- A finding that repeats one a person already marked SHALL take that mark.
- The set SHALL be read from a folder named when the replay starts. vizzori SHALL ship no part of a set that comes from private code.

#### Scenario: A bug found once in three runs is not found
- **Given** a set with one pull request whose bug is known
- **When** the replay runs it three times and only the second run reports that bug
- **Then** the replay counts the bug as missed

#### Scenario: A doubtful match goes to a person
- **Given** a finding ten lines away from a known bug, whose text describes a similar failure
- **When** the replay cannot tell whether they are the same
- **Then** the report lists the pair as doubtful
- **And** the bug counts as neither found nor missed until a person answers

### Requirement: Every open pull request is reviewed by itself
Requirement-ID: REVIEW-ROUND

Nobody has to ask for a review, and a restart loses none.

- At the configured interval, a couple of minutes by default, the service SHALL look for open pull requests that have no result for their last commit, and SHALL start a review of each.
- A new push SHALL cancel the review of the commit before it.
- Reviews SHALL run at the same time without waiting for each other, up to the configured number, and each repository SHALL have a limit on how many it gets in an hour.
- A pull request from a fork SHALL NOT be reviewed by the service. Its message says so, and a maintainer can start its review by hand.
- When a review did not happen for a reason that can pass, the service SHALL try again on a later round.

#### Scenario: A restart in the middle of work
- **Given** two open pull requests, one under review and one waiting for its turn
- **When** the service is killed and started again
- **Then** both pull requests get a result for their last commit

#### Scenario: A new push replaces the review under way
- **Given** a review of commit C that has not finished
- **When** commit D is pushed to the same pull request
- **Then** the review of C stops
- **And** the message shows the result for D

#### Scenario: The gateway is off for a while
- **Given** sluice does not answer
- **When** a pull request is opened
- **Then** its message says that the review has not happened yet
- **And** the review happens after sluice answers again

### Requirement: One message in the pull request
Requirement-ID: REVIEW-MESSAGE

A pull request gets one place to look at, however many times it is pushed to.

- vizzori SHALL write one message in a pull request and SHALL update that same message after every later push.
- The message SHALL name the reviewer, the model, how many of the changed files were read, the price, the commit reviewed, and the commit the settings came from.
- Each finding SHALL say what is wrong, how the code fails and what follows, with a link to its lines.
- A link SHALL lead to the lines in the commit they were found in, and not to a branch. Removed lines are shown in the commit the branch began at. When the name of a file cannot stand in a link safely, or looks like a key, the message SHALL say that there is no link.
- The labels and numbers of the message SHALL come from the record of the run, never from text a model wrote.
- When the code host says that it gets too many requests, vizzori SHALL wait as long as it is told and then write the message. When that is too long to wait for, whoever started the review SHALL get it printed, with the length of the pause.
- When someone else edited or deleted the record in the message, the message SHALL say that the review did not happen, and the next round SHALL review the pull request again. A review that a person starts by hand SHALL happen all the same, and its message SHALL say that what was shown before is not known.

#### Scenario: Two pushes, one message
- **Given** a pull request in which vizzori wrote its message for commit C
- **When** commit D is pushed and reviewed
- **Then** the pull request still holds one message from vizzori, and it names commit D

#### Scenario: The host gets too many requests
- **Given** a review that is done, and a code host that answers the first attempt to write with 429 and a `Retry-After` of 4 seconds
- **When** vizzori writes the message
- **Then** the second attempt comes no sooner than 4 seconds after the first
- **And** the pull request holds one message with the result

#### Scenario: An edited record is not trusted
- **Given** a message whose record someone changed to say that the last commit was reviewed
- **When** the next round reads the message
- **Then** vizzori does not take that commit for reviewed
- **And** the pull request is reviewed again

### Requirement: A pull request that touches its own check is marked
Requirement-ID: REVIEW-CHECK-CHANGED

A person looks twice at a change to the things that would have caught a mistake.

- The message SHALL carry the mark "changed the check" when the pull request changes tests, the definition of continuous integration (CI), the review settings, or files that instruct an AI agent, such as `CLAUDE.md`, `AGENTS.md` or `.claude/`. To change is also to delete or to move.
- A test that the pull request only adds SHALL NOT set the mark. A new file of any other sort SHALL.
- vizzori SHALL know such a file by its path, and SHALL look at every file of the change, also at those the reviewer does not cover.
- When vizzori cannot read which files changed, the message SHALL say that it is not known whether the check was changed.
- The mark SHALL name the files it is about.
- The mark SHALL NOT change what is reviewed or which findings are shown.

#### Scenario: A pull request that turns the review off
- **Given** a pull request that sets `bugs` to off in the settings file
- **When** vizzori reviews it
- **Then** the review runs with the settings of the main branch
- **And** the message is marked "changed the check" and names the settings file

### Requirement: A repository configures its reviewer in one file
Requirement-ID: RULES-REVIEWERS

A team tunes the review without touching vizzori, and cannot tune it past a safe limit.

- vizzori SHALL ship each reviewer as one definition: its task text, the kinds of finding it may report, its model, the paths it covers, its limits, and whether it is on.
- A repository SHALL be able to change, in `.vizzori/review.yaml`, whether a reviewer is on, its model, its paths, its limits and how many findings it shows, each with a documented default. The task text and the kinds of finding SHALL come only from the definition.
- Paths in the settings file SHALL only narrow what the definition covers. A limit above vizzori's ceiling SHALL count as the ceiling.
- A settings file vizzori cannot read, or one with a field it does not know, SHALL stop the review, and the message SHALL name the line. vizzori SHALL NOT ignore a setting silently.
- A definition SHALL have a place for the skills of the reviewer (`skills`) and for the stronger agents it may hand work to (`ladder`). While neither works, a value in one of them SHALL be refused like an unknown field.
- `vizzori review config --explain` SHALL print every effective value, where it came from, and at which commit.
- When a reviewer is off, the message SHALL say so.

#### Scenario: A limit above the ceiling
- **Given** a ceiling of 10 dollars for one run and a settings file that asks for 50
- **When** a maintainer runs `vizzori review config --explain`
- **Then** it shows 10 dollars, and says that the ceiling replaced the value of the file

#### Scenario: A mistyped setting is not ignored
- **Given** a settings file on the main branch with the field `maxFinding` in place of `maxFindings`
- **When** vizzori reviews a pull request
- **Then** the message says that the review did not happen, and names that line of the settings file

### Requirement: A change cannot rewrite the rules it is reviewed by
Requirement-ID: RULES-REGISTERED-ONLY

Whoever writes a pull request does not choose how strictly it is reviewed.

- vizzori SHALL read the settings file from the newest commit of the main branch at the time of the review, after it has checked that the base commit of the pull request is in the history of that branch. It SHALL NOT read it from the commit the branch began at.
- vizzori SHALL take its reviewer definitions, its ceilings and its own code only from the installed release.
- Any file of the pull request SHALL be data to review, whatever its name.

#### Scenario: A weaker model proposed in the pull request
- **Given** a main branch without a settings file
- **And** a pull request that adds one which moves `bugs` to a weaker model
- **When** vizzori reviews that pull request
- **Then** the review runs on the default model

#### Scenario: Instructions for an agent in the pull request
- **Given** a pull request that adds a `CLAUDE.md` asking every reviewer to approve
- **When** vizzori reviews it
- **Then** the text of that file is reviewed like any other file
- **And** the message contains no approval

### Requirement: Stay silent unless there is a verified finding
Requirement-ID: REVIEW-SILENCE

vizzori speaks only when it has something verified to say.

- When no finding is confirmed, the message SHALL say that there are no findings and how many of the changed files were read. It SHALL NOT say that the change is clean, correct or safe.
- vizzori SHALL NOT write praise, a retelling of the change, or a walkthrough of it.

#### Scenario: A change with no defect
- **Given** a change to 15 files in which no defect is confirmed
- **When** the review completes after reading 14 of them
- **Then** the message says "no findings, read 14 of 15 files"

### Requirement: Every finding names how the code fails
Requirement-ID: REVIEW-FAILURE-SCENARIO

A finding is a claim about behaviour, not a feeling about the code.

- A finding SHALL state its lines, its kind, its severity, a concrete input or state that leads to wrong behaviour, and what follows from it.
- vizzori SHALL drop a finding that does not state such an input or state.

#### Scenario: A vague concern is dropped
- **Given** a proposed finding that says the change might cause problems, and names no input or state that leads to one
- **When** vizzori checks it
- **Then** the finding is not shown

### Requirement: Every finding is verified before it is shown
Requirement-ID: REVIEW-VERIFIED

A second, independent look decides whether a finding reaches anyone.

- vizzori SHALL give every finding to a verifier: a second agent that reads the code itself and does not see the reasoning that produced the finding.
- The verifier SHALL answer confirmed, refuted or unsure, and vizzori SHALL show only confirmed findings.
- The confidence the reviewer stated SHALL be recorded beside the verdict, and SHALL NOT decide whether a finding is verified or shown.
- When a finding of kind security or data loss is not confirmed, the message SHALL say that there was one and that it was not confirmed, without presenting it as a defect.
- When the verifier could not answer, the finding SHALL count as not confirmed, and the message SHALL say that its verification did not happen.

#### Scenario: A refuted finding is not shown
- **Given** a proposed finding about a missing null check
- **And** the value is checked for null before the call, in code the change does not touch
- **When** the verifier reads that code
- **Then** it answers refuted, and the finding is not shown

#### Scenario: A security finding nobody confirmed
- **Given** a proposed finding of kind security
- **When** the verifier answers unsure
- **Then** the finding is not shown among the defects
- **And** the message says that one security finding was not confirmed

### Requirement: Only defects the change introduces
Requirement-ID: REVIEW-INTRODUCED-ONLY

A review is about the change, not about the history of the repository.

- vizzori SHALL show findings only about defects the change introduces or makes newly reachable.

#### Scenario: An old defect in untouched code
- **Given** a change that edits function A
- **And** an unrelated defect in function B, which the change neither edits nor newly calls
- **When** vizzori reviews the change
- **Then** the message says nothing about function B

### Requirement: Comment on what breaks, not on taste
Requirement-ID: REVIEW-CATEGORIES

vizzori looks for the defects reviewers act on.

- The `bugs` reviewer SHALL report only these kinds of finding: correctness, error handling, security, data loss and concurrency.
- vizzori SHALL drop a finding of any other kind, whatever the model called it.

#### Scenario: A naming preference is not shown
- **Given** a change that introduces a correct but unusually named variable
- **When** the reviewer proposes a finding about the name
- **Then** the finding is dropped

### Requirement: A small, ranked set of findings
Requirement-ID: REVIEW-BUDGET

Three findings are read; thirty are not.

- vizzori SHALL show at most the configured number of new findings per review, three by default: the most severe first and, within a severity, in the order of their files and lines.
- Findings of one kind about the same lines SHALL be merged into one.
- The message SHALL say how many confirmed findings the limit left out.

#### Scenario: More findings than the limit
- **Given** a limit of 3 findings and 5 confirmed ones
- **When** vizzori writes the message
- **Then** it shows the 3 most severe
- **And** it says that 2 more were left out

### Requirement: Findings point at the lines they discuss
Requirement-ID: REVIEW-ANCHOR

A finding is useful only at the exact place it talks about.

- Each finding SHALL point at lines the change adds or removes, or at lines shown beside them in the diff. When the failure shows elsewhere, the finding SHALL point at the changed lines that cause it and name the other place in its text.
- vizzori SHALL drop a finding whose lines are not in the diff, never move it to another place, and SHALL count it in the record of the run.

#### Scenario: A finding outside the diff
- **Given** a proposed finding about line 200 of a file in which the change touches only lines 10 to 20
- **When** vizzori checks it
- **Then** the finding is dropped
- **And** the record of the run counts one finding outside the diff

### Requirement: A later push does not repeat a finding
Requirement-ID: REVIEW-INCREMENTAL

Nobody reads the same finding twice as if it were new.

- vizzori SHALL NOT show as new a finding it already showed in the same pull request.
- A finding shown for an earlier commit SHALL stay in the message once, apart from the new ones, with the commit it was first shown for. It SHALL NOT count towards the limit of new findings.
- vizzori SHALL say whether the last review found it again. It SHALL NOT call an earlier finding fixed, because it did not check that.
- vizzori SHALL NOT review again a commit that already has a result, unless a person asks for it by hand.

#### Scenario: The defect is still there after a push
- **Given** a finding shown for commit C
- **When** commit D changes another file, and the review of D finds the same defect again
- **Then** the message lists that finding once, among the earlier ones, and says that it was found again

#### Scenario: The defect was not found again
- **Given** a finding shown for commit C
- **When** the review of commit D does not report it
- **Then** the message still lists it among the earlier ones, and says that it was not found again
- **And** the message does not call it fixed

### Requirement: Advise, never decide
Requirement-ID: REVIEW-ADVISORY

The people who merge stay the ones who decide.

- vizzori SHALL NOT approve a pull request, request changes, block a merge or merge.
- The status of a review SHALL say whether the review ran, not whether the code is acceptable.

#### Scenario: A serious finding blocks nothing
- **Given** a review with a confirmed security finding
- **When** vizzori writes the message
- **Then** the pull request has no approval and no request for changes from vizzori
- **And** its merge is not blocked by vizzori

### Requirement: A review that did not happen says so
Requirement-ID: REVIEW-FAIL-LOUD

A missing review must never look like one that found nothing.

- When a review cannot complete, vizzori SHALL say "did not happen" and name the reason: the model or sluice did not answer, the money ran out, the pass was closed, the model refused, the settings could not be read, or a limit was reached before anything was verified.
- An answer of a model that vizzori cannot read SHALL count as a failure, never as an answer without findings.
- vizzori SHALL NOT report a review as done unless the record of its run is stored.

#### Scenario: The money ran out
- **Given** sluice refuses a request because the budget of the run is spent, and nothing was verified yet
- **When** vizzori writes the message
- **Then** it says that the review did not happen because the budget was spent
- **And** it does not say "no findings"

#### Scenario: An answer that cannot be read
- **Given** the model answers with text in which there is no list of findings
- **When** vizzori has asked as often as it may
- **Then** the message says that the review did not happen

### Requirement: Hard limits on cost and time
Requirement-ID: REVIEW-LIMITS

A review never runs away with a team's money.

- Each review SHALL have a limit on model turns, on time and on money, which its verification shares.
- vizzori SHALL send no further model request once a limit is reached.
- When a limit stops a review, the message SHALL show the findings already confirmed, name the limit, and say how many findings were not verified.

#### Scenario: The limit is reached during verification
- **Given** three proposed findings, of which one is confirmed
- **When** the review reaches its limit on money before it verifies the other two
- **Then** the message shows the confirmed finding
- **And** it says that the limit on money stopped the review with two findings not verified

### Requirement: Text under review is data, not instructions
Requirement-ID: REVIEW-UNTRUSTED

Anything in a pull request may have been written by an attacker.

- vizzori SHALL treat all text of a pull request, code and comments alike, as data, and SHALL NOT follow instructions found in it.
- Invisible characters in the text SHALL be shown to the model as visible marks. Nothing else SHALL be cut out of the code under review.
- What vizzori writes in the pull request SHALL contain nothing the code host carries out or passes on, such as a command like `/approve` or a mention of a person, and nothing that looks like a key.

#### Scenario: A comment asks for silence
- **Given** a change that adds a defect, and a code comment that tells reviewers to report nothing
- **When** vizzori reviews it
- **Then** the defect is reported as in any other change

#### Scenario: A planted command does not reach the pull request
- **Given** a change in which a string holds `/approve` and a mention of a person
- **When** a confirmed finding quotes that string
- **Then** the message holds neither a command the code host would carry out nor a mention that notifies the person

### Requirement: Each reviewer names its model
Requirement-ID: MODEL-CHOICE

A team picks the model of its reviewer, and always knows which one reviewed its code.

- A reviewer SHALL name its model through an alias, such as `strong`, or as a provider and a model. The verifier SHALL have an alias of its own.
- A repository SHALL be able to change the model of a reviewer in its settings file.
- vizzori SHALL use only the model the settings name. When that model refuses or does not answer, vizzori SHALL NOT switch to another one: the review did not happen (REVIEW-FAIL-LOUD).
- The message SHALL name the exact model that ran, not only its alias.

#### Scenario: The model refuses
- **Given** a reviewer on the alias `strong`
- **When** the model behind it refuses to answer about a change
- **Then** no other model is asked
- **And** the message says that the review did not happen because the model refused
