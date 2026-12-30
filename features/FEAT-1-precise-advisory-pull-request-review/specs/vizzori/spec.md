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
- The command SHALL print how many of the changed files were read, which of them were closed, how many keys were masked, the model, the price and the time.
- A changed file SHALL count as read only when every line the change adds or removes in it reached the model. A binary file, and one that is not in UTF-8, SHALL NOT count as read.
- Files that the settings leave out SHALL count among those that changed, in what the command prints and in the message.
- The command SHALL exit with an error when the review did not happen, and without one when it did, whether or not it found anything.
- A pull request that a rule of the settings passes over is no failure, and the command SHALL exit without an error and say which rule it was: its branch is on no list and no person asked, a label skips it, its reviewer is off, or nothing in it is to be reviewed. A review that should have happened and could not SHALL exit with an error.

#### Scenario: A branch with a planted bug
- **Given** a local branch that adds a division by a value that can be zero
- **When** a developer runs `vizzori review --base main --head my-branch`
- **Then** the command prints a finding on the line with the division
- **And** it exits without an error

#### Scenario: A long file that was read in part
- **Given** a change that removes so many lines of one file that the diff is shown in parts
- **When** the reviewer reads the first part only
- **Then** the command does not count this file as read

#### Scenario: Passed over by a rule
- **Given** a pull request to `experiment`, a branch on no list, and settings that can be read
- **When** a program runs its review and says that no person asked
- **Then** the command says that it passes the pull request over, and why
- **And** it exits without an error

#### Scenario: Refused settings are a failure
- **Given** a pull request that no rule passes over, and a settings file with a field vizzori does not know
- **When** its review is run
- **Then** the command says that the review did not happen, and names the line
- **And** it exits with an error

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
- The replay SHALL report the known bugs found and missed, the share of findings marked worth fixing, the findings nobody has marked yet, and the price of a run. It SHALL also report how many findings a person marked as a defect that was there before the change, and in how many runs the reviewer was missing something.
- A finding that repeats one a person already marked SHALL take that mark.
- Before a reviewer is on for a second team, it SHALL be measured on at least 30 old changes with a known defect and on at least 30 without one. The first gives the share of changes where the defect was found, the second the share of findings that a person calls worth fixing. Both numbers SHALL be published with the release. A team is here the people who use the review, and not who pays for it.
- Finding 6 of 7 known bugs SHALL be enough for the first team only.
- The checks of a release SHALL fail when a reviewer that is on by default has no such numbers, unless the release is marked as one for the first team only. An installation with a release so marked SHALL refuse a list of more than 20 repositories.
- Files that the repository of an old pull request closed SHALL be closed to the replay as well: those closed at that time and those closed today. A result that was kept with other closed paths SHALL NOT count, and nothing about a file that is closed now SHALL be sent from what was kept before. When nobody can say which these are, the replay SHALL NOT start, and SHALL name the pull request.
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

#### Scenario: An old pull request with a closed file
- **Given** a repository that closed `customers/**` after an old pull request had changed a file there
- **When** the replay runs on this pull request
- **Then** no model request holds text of that file

#### Scenario: A second team
- **Given** a reviewer that found 6 of 7 known bugs and was measured on nothing else
- **When** the checks run for a release that turns it on and is not marked as one for the first team only
- **Then** they fail and name the reviewer

#### Scenario: A release for the first team on many repositories
- **Given** an installation with a release that is marked as one for the first team only
- **When** whoever runs it puts a twenty-first repository on the list
- **Then** the list is refused, with the reason

### Requirement: Every open pull request is reviewed by itself
Requirement-ID: REVIEW-ROUND

Nobody has to ask for a review, and a restart loses none. Which repositories are looked at, and what becomes of drafts and of pull requests of bots, is decided in [FEAT-9](../../../FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md).

- At the configured interval, a couple of minutes by default, the service SHALL look for open pull requests that have no result for their last commit, and SHALL start a review of each.
- A pull request SHALL be reviewed when its base is the main branch or a branch that matches a list of patterns in the settings. The list is empty by default. When no person asked, a pull request to any other branch SHALL NOT be reviewed and SHALL get no message at all, and `vizzori tasks` SHALL say why it has no task.
- A person SHALL be able to start the review of a pull request to any branch by hand. It SHALL use the settings of the main branch. A label that skips the review SHALL skip it then, too.
- The command SHALL count as started by a person unless it is told with `--unasked` that no person asked. The round, and every job that runs for each pull request, SHALL say so. The command cannot tell a person from a program: when a job forgets it, the pull requests to every branch are reviewed and paid for.
- While the settings of a repository cannot be read and no person asked, a pull request to such another branch SHALL get one message that says so.
- A pull request with a certain label SHALL NOT be reviewed. The name of the label is a setting, `vizzori-skip` by default. The message SHALL say once that the review was skipped, and by which label, and SHALL name the account that set it when the code host says who it was. The number of skipped pull requests SHALL be one of the numbers of the service.
- A new push SHALL cancel the review of the commit before it.
- Reviews SHALL run at the same time without waiting for each other, up to the configured number. How many go on at once, and how many a repository gets, is in COMPANY-AT-ONCE of FEAT-9.
- A pull request from a fork SHALL NOT be reviewed by the service. Its message says so, and a maintainer can start its review by hand.
- When a review did not happen for a reason that can pass, the service SHALL try again by itself, a limited number of times. The message SHALL say which try it was and when the next one comes. How often and how far apart is in CORE-TASK of FEAT-6.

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
- **Given** sluice does not answer for five minutes, and a quiet time of zero
- **When** a pull request is opened in that time
- **Then** its message says that the review has not happened yet, and when the next try comes
- **And** the review happens at that try

#### Scenario: A pull request to a release branch
- **Given** settings with the pattern `release/*`, and pull requests to `release/2` and to `experiment`
- **When** a round finds both
- **Then** the first one is reviewed with the settings of the main branch
- **And** the second one is not reviewed and gets no message
- **And** `vizzori tasks` says that its branch is on no list

#### Scenario: Another branch and settings nobody can read
- **Given** a repository whose settings file has a mistake, and a pull request to `develop`, which matches no pattern of the last settings
- **When** a round finds the pull request
- **Then** it is not reviewed, and it gets one message that names the line that is wrong

#### Scenario: A person asks for a branch on no list
- **Given** a pull request to `experiment`, a branch on no list
- **When** a person runs its review by hand, without `--unasked`
- **Then** it is reviewed by the settings of the main branch, and gets its message

#### Scenario: A label skips the review
- **Given** a pull request with the label `vizzori-skip`
- **When** two commits are pushed to it
- **Then** neither is reviewed
- **And** the pull request holds one message, which says that this label skipped the review

### Requirement: One message in the pull request
Requirement-ID: REVIEW-MESSAGE

A pull request gets one place to look at, however many times it is pushed to.

- vizzori SHALL write one message in a pull request and SHALL update that same message after every later push. The first message SHALL be written also when nothing was found.
- The message SHALL name the reviewer, the model, how many of the changed files were read, the price, the commit reviewed, and the commit the settings came from.
- The length of the message SHALL be measured as it is sent, with its lines already broken. When the message does not fit, vizzori SHALL cut only its longest texts, each with a note that the rest is in the record. No finding, and neither the model nor the price, SHALL be left out because of a long text.
- Its first line SHALL say that an AI wrote it, and that it is advice that blocks nothing. The settings SHALL choose the language of its fixed text among those the release carries, English by default. Findings SHALL be written in the language the definition of their reviewer names.
- Findings SHALL be text with links to their lines, and not one block of code. The marks a program needs SHALL stand at the end of the message.
- When a later review has nothing new, or only new findings that are medium or low, the message SHALL be changed in place, and nobody SHALL be told. When it has a new finding that is high, the highest severity, a new comment SHALL say so in one line and link to the message. A further try of the same review SHALL count like a later review.
- When a result takes the place of a message that had none, a new comment of one line SHALL say that the review is done. At most one comment of these kinds SHALL stand: the earlier one SHALL be deleted when a new one is written.
- The message SHALL remember what nobody was told of yet. When a comment could not be written, or another review wrote at the same time, the next write of the message SHALL tell it. The same record written twice SHALL give the same message.
- The message SHALL name the changed files that were closed, and SHALL say how many other closed files an agent asked for. It SHALL say how many keys were masked. For a key in the change it SHALL name the file and the line, and never the text.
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

#### Scenario: The first lines of a message
- **Given** a repository whose settings name no language
- **When** the first review of a pull request finds nothing
- **Then** the pull request holds a message in English
- **And** its first line says that an AI wrote it and that it blocks nothing

#### Scenario: A serious finding after a push
- **Given** a pull request with a message about commit C
- **When** the review of commit D has a new finding that is high
- **Then** the message is changed in place, and one new comment of one line links to it

#### Scenario: A new finding that is medium
- **Given** a pull request with a message about commit C
- **When** the review of commit D has a new finding that is medium
- **Then** the message shows it, and no comment is written

#### Scenario: Nothing new after a push
- **Given** a pull request with a message about commit C
- **When** the review of commit D has no new finding
- **Then** the message is changed in place, and no comment is written

#### Scenario: A result after a message without one
- **Given** a pull request whose message says that the first try failed and when the next one comes
- **When** the second try finds nothing
- **Then** the message shows the result
- **And** one new comment of one line says that the review is done

#### Scenario: Two serious findings after two pushes
- **Given** a pull request with a comment of one line about a new finding of commit D
- **When** the review of commit E has another finding that is high
- **Then** a new comment is written and the earlier one is deleted

#### Scenario: A comment that could not be written
- **Given** a review with a new finding that is high, whose message was written and whose comment the code host refused
- **When** the message is written the next time, from the same record or after another review
- **Then** the comment about this finding is written
- **And** written from the same record, the message still shows the finding as new

#### Scenario: A finding with very long lines
- **Given** a confirmed finding whose text is longer than the code host takes in one message
- **When** vizzori writes the message
- **Then** the code host takes it
- **And** the text of the finding ends with a note that the rest is in the record

#### Scenario: A closed file and a key
- **Given** a change to four files, of which one is on the list of paths that are never sent and another one holds a token
- **When** vizzori writes the message
- **Then** it names the closed file, and the file and the line of the masked key
- **And** it does not hold the token

### Requirement: A pull request that touches its own check is marked
Requirement-ID: REVIEW-CHECK-CHANGED

A person looks twice at a change to the things that would have caught a mistake.

- The message SHALL carry the mark "changed the check" when the pull request changes tests, the definition of continuous integration (CI), the review settings, files that say who must review, such as `CODEOWNERS`, hooks, such as `.husky/`, `.githooks/` or `.pre-commit-config.yaml`, the settings of linters and scanners, such as `.eslintrc.json`, files that instruct an AI agent, such as `CLAUDE.md`, `AGENTS.md` or `.claude/`, or a file that a definition of a reviewer names as a skill. To change is also to delete or to move.
- A test that the pull request only adds SHALL NOT set the mark. A new file of any other sort SHALL.
- vizzori SHALL know such a file by its path, and SHALL look at every file of the change, also at those the reviewer does not cover.
- When vizzori cannot read which files changed, the message SHALL say that it is not known whether the check was changed.
- The mark SHALL name the files it is about.
- The mark SHALL NOT change what is reviewed or which findings are shown.
- The mark SHALL be written also when the pull request is not reviewed: when a label skips it, when it is a draft or one of a bot, and when it comes from a fork. It needs no model.

#### Scenario: A pull request that turns the review off
- **Given** a pull request that sets `bugs` to off in the settings file
- **When** vizzori reviews it
- **Then** the review runs with the settings of the main branch
- **And** the message is marked "changed the check" and names the settings file

#### Scenario: A pull request that changes who must review
- **Given** a pull request that takes a line out of `CODEOWNERS` and turns a rule off in `.eslintrc.json`
- **When** vizzori writes the message
- **Then** it is marked "changed the check" and names both files

#### Scenario: A skipped pull request that turns the review off
- **Given** a pull request with the label `vizzori-skip` that sets `bugs` to off in the settings file
- **When** a round finds it
- **Then** no agent runs
- **And** the message says that the label skipped the review, is marked "changed the check" and names the settings file

### Requirement: A repository configures its reviewer in one file
Requirement-ID: RULES-REVIEWERS

A team tunes the review without touching vizzori, and cannot tune it past a safe limit.

- vizzori SHALL ship each reviewer as one definition: its task text, the kinds of finding it may report, its model, the paths it covers, its limits, and whether it is on.
- A repository SHALL be able to change, in `.vizzori/review.yaml`, whether a reviewer is on, its model, its paths, its limits and how many findings it shows, each with a documented default. The task text and the kinds of finding SHALL come only from the definition.
- An entry for a reviewer SHALL have a name of its own and the definition it uses. So one definition can work twice, for example on two models (CORE-REVIEWER-SET of FEAT-6).
- Paths in the settings file SHALL only narrow what the definition covers. A limit above vizzori's ceiling SHALL count as the ceiling.
- Whoever runs the service SHALL set the list of paths that are never sent, for the whole installation. The settings file of a repository SHALL be able to add paths to it, and SHALL NOT be able to take one away. What whoever runs the service writes SHALL be added to the list of the release.
- A pattern of closed paths SHALL mean what it means in `.gitignore`: without a slash it closes this name in every folder, and a folder closes everything in it. Capital and small letters SHALL be the same. A pattern that opens a path, or one that vizzori does not understand, SHALL be refused, with its line.
- What whoever runs the service set for a definition SHALL hold for every entry that uses it. A repository SHALL NOT turn on what is off there, SHALL NOT raise a limit set there, and SHALL NOT bring back a path left out there.
- The settings file SHALL also hold the patterns of other base branches, the label that skips a review, and the language of the message.
- A settings file that vizzori does not accept SHALL be refused, with the line that is wrong. vizzori SHALL NOT ignore a setting silently.
- After a refused file the review SHALL happen only when the file is well-formed, every field in it is known and its closed paths are valid, so that only the value of some field other than `skills` and `ladder` is wrong. Then the last settings that were accepted SHALL be used, or the defaults when there never were any. The message SHALL say which of the two happened.
- The closed paths of the last accepted file SHALL hold then, together with those of the refused one. A refused file SHALL NOT make the list of closed paths shorter.
- After any other refused file the review of this repository SHALL NOT happen, and the message SHALL name the line. An unknown field is such a mistake, because it may be a list of closed paths with a slip in its name. For an unknown field the message SHALL name the closest known one, or all of them, and SHALL say what to do and when the review happens again.
- A file in `.vizzori/` that vizzori does not know, and a file whose name is close to that of the settings, SHALL stop the review in the same way. The message SHALL name the file and the name it should have.
- A definition SHALL have a place for the skills of the reviewer (`skills`), and the name `ladder` is kept for later. While one of the two does not work, a value in it SHALL be refused like an unknown field, so that nobody relies on it: in a definition, in the settings of a repository and in those of whoever runs the service, and also when another value is wrong. An empty value SHALL be accepted. The message SHALL name the line and the field, and SHALL say that it comes later.
- `vizzori review config --explain` SHALL print every effective value, where it came from, and at which commit.
- When a reviewer is off, the message SHALL say so.

#### Scenario: A limit above the ceiling
- **Given** a ceiling of 10 dollars for one run and a settings file that asks for 50
- **When** a maintainer runs `vizzori review config --explain`
- **Then** it shows 10 dollars, and says that the ceiling replaced the value of the file

#### Scenario: A mistyped setting is not ignored
- **Given** a settings file on the main branch that sets `maxFindings` to 5, and a later commit that sets it to `many`
- **When** vizzori reviews a pull request
- **Then** the review runs with the settings from before that commit, and shows at most 5 findings
- **And** the message says so, and names the line with `many`

#### Scenario: A field nobody knows
- **Given** a later commit on the main branch that writes `maxFinding` in place of `maxFindings`
- **When** vizzori looks at a pull request
- **Then** no model request is sent
- **And** the message says that the review did not happen, and names the line with `maxFinding`

#### Scenario: A field that comes later
- **Given** a release in which skills do not work yet, and a later commit on the main branch that gives `bugs` a value in `skills`
- **When** vizzori looks at a pull request
- **Then** no model request is sent
- **And** the message says that the review did not happen, names the line and `skills`, and says that it comes later

#### Scenario: A repository tries to open a closed path
- **Given** an installation that closed `secrets/**`, a repository whose settings closed `customers/**`, and a later commit that tries to open `secrets/**`
- **When** vizzori looks at a pull request that changes a file under each path
- **Then** no model request is sent
- **And** the message says that the review did not happen, and names the line that is wrong

#### Scenario: A pattern without a slash
- **Given** settings that close `*.pem`
- **When** a pull request changes `deploy/keys/server.pem`
- **Then** the file is closed

#### Scenario: A second entry for the same definition
- **Given** an installation that turned the definition `bugs` off, and a repository with an entry `second` that uses `bugs` and is on
- **When** a pull request of this repository is looked at
- **Then** `second` does not work, and `vizzori review config --explain` says that the installation turned it off

#### Scenario: A new closed path beside a mistake
- **Given** a commit that adds `customers/**` to the closed paths of a repository and has a value vizzori does not accept in another field
- **When** a pull request that changes a file under `customers/` is reviewed
- **Then** the review runs with the settings from before that commit
- **And** the file is not sent to a model

#### Scenario: Closed paths nobody can read
- **Given** a settings file whose list of closed paths is broken, so that no program can read it
- **When** vizzori looks at a pull request of this repository
- **Then** no model request is sent
- **And** the message says that the review did not happen, and names the line

#### Scenario: Settings that never could be read
- **Given** a repository whose first settings file has a known field with a value vizzori does not accept
- **When** vizzori reviews a pull request
- **Then** the review runs with the defaults
- **And** the message says so, and names the line that is wrong

### Requirement: A change cannot rewrite the rules it is reviewed by
Requirement-ID: RULES-REGISTERED-ONLY

Whoever writes a pull request does not choose how strictly it is reviewed.

- vizzori SHALL read the settings file from the newest commit of the main branch at the time of the review, also when the pull request goes to another branch. It SHALL NOT read it from the commit the branch began at. An earlier commit of the main branch SHALL count only when the file of the newest one is refused for a value (RULES-REVIEWERS).
- vizzori SHALL first check that the base commit of the pull request is in the history of the branch the pull request goes to.
- vizzori SHALL take its reviewer definitions, its ceilings and its own code only from the installed release.
- A skill that lies as a file in the repository SHALL be read before every start, from the same commit of the main branch that the settings are read from, also when that is an earlier one. It SHALL NOT be read from the branch of the pull request under review.
- A start is the start of a task (FEAT-6): every run of a task, in every try, SHALL get the text of the commit its settings came from.
- When the file is missing there, is longer than 4 KB or is not text, the reviewer that names it SHALL NOT work. The others SHALL. The message SHALL name the skill, the reviewer and the reason. When no reviewer is left, the review did not happen.
- A skill that a definition names only after the task began SHALL NOT be used in this task. A reviewer stopped by its skill SHALL NOT be tried again within the task (CORE-TASK of FEAT-6).
- A pull request that changes a file that a definition names as a skill SHALL carry the mark "changed the check" (REVIEW-CHECK-CHANGED).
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

#### Scenario: A skill changed in the pull request
- **Given** a reviewer with a skill that lies as a file on the main branch, and a pull request that changes this file
- **When** vizzori reviews that pull request
- **Then** the reviewer gets the text of the main branch
- **And** the change of the file is reviewed like any other change
- **And** the message is marked "changed the check" and names the file

#### Scenario: A skill whose file is missing
- **Given** two reviewers that are on, of which one names a skill whose file is not on the main branch
- **When** vizzori reviews a pull request
- **Then** the other reviewer works, and the message shows its findings
- **And** it says that the first one did not work, and names the skill and that its file is missing

#### Scenario: A skill changes while a review is under way
- **Given** a review whose first try failed for a reason that can pass, and a skill that is changed on the main branch before the second try
- **When** the second try runs
- **Then** its reviewers get the text of the skill that the first try had

### Requirement: Stay silent unless there is a verified finding
Requirement-ID: REVIEW-SILENCE

vizzori speaks only when it has something verified to say.

- When no finding is confirmed, the message SHALL say that there are no findings and how many of the changed files were read. It SHALL NOT say that the change is clean, correct or safe.
- vizzori SHALL NOT write praise, a retelling of the change, or a walkthrough of it.

#### Scenario: A change with no defect
- **Given** a change to 15 files in which no defect is confirmed
- **When** the review completes after reading 14 of them
- **Then** the message says "no findings, read 14 of 15 files"

### Requirement: A reviewer names what it lacked
Requirement-ID: REVIEW-MISSING

A reviewer that could not judge something says so. It neither guesses nor keeps silent.

- With its findings a reviewer SHALL name what was missing for its judgement: of which sort, for which file, and why. When it had enough, it SHALL name nothing.
- The sorts SHALL come from a fixed list: a file, the previous version, what the change is meant to do, something that has to be run, the whole repository, another repository, or something else. A sort that is not on the list, or a path that leads out of the repository, SHALL count as something else.
- The answer SHALL have no place for a model, an agent, a machine or a person the reviewer would like to have. What happens next is not its decision.
- The message SHALL say that something was missing, and name at most five of these things in the words of the reviewer. When no finding is shown, or when a file was missing, the beginning of the message SHALL say so, too. The record SHALL keep all of them. Of a review that did not happen they SHALL stand only in the record, like its findings.
- Findings SHALL count whether or not something was missing. An answer that has findings and no list of what was missing SHALL count as one in which nothing was.

#### Scenario: The previous version is missing
- **Given** a reviewer that reports one finding, and says that it lacks the previous version of `src/pay.ts` to judge the rounding there
- **When** the finding is confirmed and vizzori writes the message
- **Then** the message shows the finding
- **And** it says that the reviewer lacked the previous version of `src/pay.ts`, and why

#### Scenario: Nothing found, and not everything seen
- **Given** a reviewer that reports no finding, and says that a test has to be run to know
- **When** vizzori writes the message
- **Then** at its beginning, right below "no findings" the message says that the reviewer did not have all it needed

#### Scenario: A wish that is not on the list
- **Given** a reviewer that asks for a stronger model
- **When** vizzori reads its answer
- **Then** the record holds it as something else, with the reason the reviewer gave
- **And** no other model is asked

### Requirement: Every finding names how the code fails
Requirement-ID: REVIEW-FAILURE-SCENARIO

A finding is a claim about behaviour, not a feeling about the code.

- A finding SHALL state its lines, its kind, its severity (high, medium or low), a concrete input or state that leads to wrong behaviour, and what follows from it.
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
- When a finding of kind security or data loss is not confirmed, the message SHALL say that there was one and that it was not confirmed, without presenting it as a defect. The same SHALL hold for one that a program dropped before it was verified.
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
- The message SHALL say how many confirmed findings the limit left out. For each one about security or data loss among them it SHALL have a line with its kind and its place.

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
- vizzori SHALL say whether the last review found it again: "found again" or "not found again". It SHALL NOT call an earlier finding fixed, because it did not check that. One that was not found again SHALL take one line. When there is no room to remember all, those SHALL be forgotten first, and the message SHALL say how many.
- Each finding SHALL remember which reviewers found it. It SHALL count as "not found again" only when none of them finds it any more. The result of one reviewer SHALL NOT take away what another one found.
- When a reviewer is off or no longer in the settings, the findings that only this reviewer found SHALL leave the message. One line SHALL say how many they were and which reviewer it was. When the reviewer is on again, what it still finds SHALL come back as new.
- A finding in another file SHALL count as an earlier one that moved only when git says that the file was renamed. Otherwise it SHALL be new.
- A developer SHALL be able to answer "not a defect" to a finding, with a reason. The message SHALL say how. Only an account that may write to the repository SHALL be able to answer so. The answer SHALL be recorded with this account.
- A finding that was answered so SHALL NOT be shown again in that pull request. One about security or data loss SHALL leave a line that names its kind and the account. The message SHALL say how many findings were answered so, and by which accounts.
- A program SHALL read this answer, and no model SHALL get it or learn from it. The number of such answers SHALL be one of the numbers of the service.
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

#### Scenario: Two reviewers of one commit
- **Given** a finding that the reviewer `bugs` found in commit C
- **When** a second reviewer looks at commit C and finds nothing
- **Then** the message still shows the finding with its text
- **And** it does not say "not found again"

#### Scenario: A reviewer that was taken out
- **Given** a message with two findings that only the reviewer `second` found
- **When** `second` is taken out of the settings, and the next commit is reviewed
- **Then** the message no longer shows the two findings
- **And** one line says that two findings of `second` were taken out, because it no longer works here

#### Scenario: The same mistake in a second file
- **Given** a finding shown for `src/a.ts`
- **When** a later push mends it there and adds the same wrong lines in a new file `src/b.ts`
- **Then** the finding in `src/b.ts` is shown as new

#### Scenario: A file gets another name
- **Given** a finding shown for `src/a.ts`
- **When** a later push renames this file to `src/b.ts`, and the review finds the defect there
- **Then** the message lists it once, among the earlier ones, and says that it was found again

#### Scenario: A developer says that it is not a defect
- **Given** a finding about error handling that a developer answered with "not a defect" and a reason
- **When** a later review of the same pull request finds it again
- **Then** the message does not show it
- **And** it says that one finding was answered "not a defect", and by which account
- **And** the record holds the answer, the reason and the account of the developer

#### Scenario: A stranger says that it is not a defect
- **Given** a finding, and an account that may not write to the repository
- **When** this account answers "not a defect"
- **Then** the finding stays in the message

#### Scenario: A security finding is called not a defect
- **Given** a finding about security that a developer answered with "not a defect"
- **When** the message is written the next time
- **Then** the finding is not in it
- **And** one line says that a security finding was called not a defect, and by which account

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

- When a review cannot complete, vizzori SHALL say "did not happen" and name the reason: the model or sluice did not answer, the money ran out, the pass was closed, the model refused, the code could not be fetched, the newest commit did not arrive, a part of vizzori was stopped, or a limit was reached before anything was verified.
- Refused settings SHALL be such a reason when they may close more than vizzori understands. When only a value is wrong, the review runs with other settings, and the message says so (RULES-REVIEWERS).
- An answer of a model that vizzori cannot read SHALL count as a failure, never as an answer without findings. An agent that only read and never answered has reached a limit, and the message names that one (REVIEW-LIMITS). When only some findings in it cannot be read, these SHALL be dropped and counted in the record, and the others SHALL count.
- When the pull request names a commit that git at the code host does not have yet, or gets a push while it is fetched, vizzori SHALL read it again, three times in all, with a longer pause each time. When the newest commit still does not arrive, no model SHALL be asked, and the message SHALL say that the review did not happen.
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

#### Scenario: One finding of three cannot be read
- **Given** the model answers with three findings, of which one has no lines
- **When** vizzori reads the answer
- **Then** the other two are verified
- **And** the record names the third as dropped

#### Scenario: Git at the code host is behind
- **Given** a push that the pull request shows already and git at the code host does not
- **When** git has the commit a few seconds later
- **Then** the review of that commit happens
- **And** when it never has it, no model request is sent, and the message says that the review did not happen

### Requirement: Hard limits on cost and time
Requirement-ID: REVIEW-LIMITS

A review never runs away with a team's money.

- Each review SHALL have a limit on model turns, on time and on money, which its verification shares.
- A part of each limit SHALL be kept for verifying: a third. When the reviewer has used the rest, it SHALL read nothing more and SHALL be asked to answer with what it has found.
- An agent that uses its share by reading and never answers SHALL count as a limit reached, and not as an answer that cannot be read. This holds for the verifier, too. The message and the record SHALL name the limit and SHALL say that the agent only read.
- vizzori SHALL send no further model request once a limit is reached, and none that could cost more than is left. So a review may stop at its limit on money with some of it left, and a very small limit may stop it before the first request.
- When a limit stops a review, the message SHALL show the findings already confirmed, name the limit, and say how many findings were not verified.

#### Scenario: The limit is reached during verification
- **Given** three proposed findings, of which one is confirmed
- **When** the review reaches its limit on money before it verifies the other two
- **Then** the message shows the confirmed finding
- **And** it says that the limit on money stopped the review with two findings not verified

#### Scenario: A reviewer that only reads
- **Given** a limit of 40 answers of the model
- **When** the reviewer asks for one more file with every answer, also after its share is used
- **Then** the message says that the review did not happen, because the limit of 40 answers was reached, and that the reviewer used its share for reading and never answered
- **And** the record names the limit and says that the reviewer only read

#### Scenario: A limit smaller than one request
- **Given** a limit on money that is smaller than what the first request could cost
- **When** a review starts
- **Then** no model request is sent
- **And** the message says that the review did not happen, because of the limit on money

### Requirement: Text under review is data, not instructions
Requirement-ID: REVIEW-UNTRUSTED

Anything in a pull request may have been written by an attacker.

- vizzori SHALL treat all text of a pull request, code and comments alike, as data, and SHALL NOT follow instructions found in it.
- Invisible characters in the text SHALL be shown to the model as visible marks. Files that are closed (ARCH-NO-EXECUTION) and keys (ARCH-SINGLE-EGRESS) SHALL be kept back. Nothing else SHALL be cut out of the code under review.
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
- A repository SHALL be able to change the model of a reviewer in its settings file, to one that whoever runs the service has allowed (COMPANY-MODELS of FEAT-9). Another one SHALL be refused, with the line that is wrong.
- vizzori SHALL use only the model the settings name. When that model refuses or does not answer, vizzori SHALL NOT switch to another one. A model that did not answer is asked again at a further try (REVIEW-ROUND). When it refused, or when no try is left, the review did not happen (REVIEW-FAIL-LOUD).
- The message SHALL name the exact model that ran, not only its alias.

#### Scenario: The model refuses
- **Given** a reviewer on the alias `strong`
- **When** the model behind it refuses to answer about a change
- **Then** no other model is asked
- **And** the message says that the review did not happen because the model refused
