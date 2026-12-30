---
owner: ybotok
---

# vizzori: the core

## Purpose

A review is work of several agents. One or more look for defects, others check what was found, and a
big change needs several of each. The core leads them. It starts each run, reacts to its answer, stays
within the money, and shows afterwards who did what.

An agent only answers. When it lacked something, it says what. What follows is written down in rules,
and a person configures the rules: get the missing file, ask one more agent, take a stronger one, ask
a person, or go on and say what is missing.

## ADDED Requirements

### Requirement: One task for each trigger and commit of a pull request
Requirement-ID: CORE-TASK

The same work is never done twice, and one failure does not take the rest with it.

- However often rounds and people ask for a commit of a pull request, it SHALL get one task for each trigger. The review is one trigger, and an agent of a person's own that looks at the same commit is another one.
- Exactly one trigger SHALL be able to write into a pull request. Until triggers have settings, the review is the one trigger that writes into the pull request. In this requirement "the message" is what the task of this trigger writes. Every other task says the same in its own record.
- Every other task SHALL write only into its own record. It SHALL be paid from money of its own and SHALL take nothing from the money of the task that answers. It SHALL work at the same time as that one, and neither SHALL hold up or end the other. The next start of its own trigger for a newer commit of this pull request SHALL replace it. A start for the same commit SHALL find the task that is under way.
- A second task for the same trigger and commit SHALL be made in two cases only: a person asks for the commit again after its task ended, or a release ended its task (ARCH-CORE-VERSIONS). At most one task for a trigger and commit SHALL be under way.
- A task that was set aside (ARCH-CORE-DATABASE) SHALL NOT hold up its pull request. The message SHALL say that the review did not happen. A newer commit, and a person who asks, SHALL still get a new task. When a later release can read the task that was set aside, only the newest task of this trigger and commit SHALL be led. When a newer commit came in the meantime, the task that was set aside SHALL end and SHALL NOT be led on. An older commit that a person asked for again SHALL NOT count as a newer one.
- A commit SHALL be taken into work only after it stayed the newest one of its pull request for a quiet time, three minutes by default. The time SHALL be counted from the moment a round first saw the commit. Zero SHALL turn the wait off. A person who asks for a review by hand SHALL NOT wait.
- It SHALL start the steps of a review in their order, and the equal parts of a step at the same time, up to the configured number.
- A reviewer that fails SHALL NOT stop the others. The message SHALL be written even when every reviewer failed.
- When work of a task failed for a reason that can pass, the task SHALL NOT end. It SHALL wait and try the failed work again: at most three tries in all, by default the second ten minutes after the first failed and the third one hour after the second failed. The pauses SHALL be a setting. Such a reason is a model, sluice or a code host that did not answer, a database that was away, a settings store that did not answer (SETTINGS-NOT-READ of FEAT-8), a run that was lost, or a pause that ended a run.
- A try SHALL begin only when no pause holds for the side that failed. The time of a pause SHALL NOT count as a try. Tasks that failed for the same cause SHALL begin their next try spread over ten minutes, and not at the same moment.
- The message SHALL say which try it was and when the next one comes. After the last try the task SHALL end as failed, and the message SHALL say why.
- Work that finished in an earlier try SHALL NOT be done or paid again.
- What cannot pass SHALL end the task at once: refused settings that stop a review (RULES-REVIEWERS of FEAT-1), no reviewer that is on, the money of the task used up, or a person who stopped it. When something was confirmed by then, the message SHALL show it.
- A reviewer that was stopped by its skill (RULES-REGISTERED-ONLY of FEAT-1) SHALL NOT be tried again within the task, because every run of the task gets the same text. It SHALL NOT end the task while another reviewer is on. The next task SHALL read the file anew.
- A task whose money ran out only because failed runs were counted with their whole limit SHALL count as failed for a reason that can pass.
- A task a person asked for again SHALL be paid from what is left of the limit for the day (CORE-BUDGET), and its message SHALL name who asked. When its whole money does not fit into that, the person SHALL be refused with the reason, unless they raise the limit.
- Whoever runs the service SHALL be able to ask again, with one command, for every commit whose task failed for a reason that can pass in a span of time they name. A commit that is no longer the newest of an open pull request SHALL be passed over.
- A newer commit SHALL end the task that answers for the older one. A task that writes only into its own record SHALL end when its trigger starts for the newer commit. One that no newer start replaces SHALL go on, and its record SHALL say that its commit is no longer the newest one. Closing or merging the pull request SHALL end every task that is under way for it.

#### Scenario: Asked twice
- **Given** a pull request whose last commit is being reviewed
- **When** two rounds find it, and a person asks for the same review
- **Then** one task exists for this commit

#### Scenario: A reviewer without its skill
- **Given** a task with two reviewers, of which one was stopped because the file of its skill is missing, while the other failed because its model did not answer
- **When** the second try begins
- **Then** only the other reviewer is started again
- **And** a task for the next commit reads the file of the skill anew

#### Scenario: A person's own agent beside the review
- **Given** a pull request whose last commit is being reviewed, and a trigger of a person that starts an agent of their own
- **When** the person starts it for the same commit
- **Then** both tasks go on at the same time
- **And** only the review writes into the pull request, and the answer of the agent is in the record of its own task
- **And** what the agent costs is not taken from the money of the review

#### Scenario: Two agents of a person's own after a push
- **Given** two tasks that write only into their records, one of a trigger that starts at every new commit and one that a person started by hand
- **When** a newer commit is pushed
- **Then** the first one ends, and its trigger gets a task for the newer commit
- **And** the second one goes on, and its record says that its commit is no longer the newest one

#### Scenario: A person starts their agent again
- **Given** a task that writes only into its record, which a person started by hand and which is under way
- **When** the person starts the same trigger again for the same commit, and later for a newer one
- **Then** the first of these starts finds the task that is under way
- **And** the second one ends that task and gets a task for the newer commit

#### Scenario: Five pushes in a row
- **Given** a quiet time of three minutes
- **When** five commits are pushed to a pull request, one a minute
- **Then** only the last one gets a task, no sooner than three minutes after a round first saw it

#### Scenario: The model answers at the second try
- **Given** two reviewers, of which one has finished, and a model that stopped answering the other one
- **When** the first try ends
- **Then** the message shows the findings of the first reviewer, and says that this was try one of three and when the next one comes
- **And** the second try starts only the reviewer that had not finished

#### Scenario: An outage of forty minutes
- **Given** a model that stops answering for forty minutes, and a review whose first try fails at the beginning of them
- **When** the second try fails ten minutes later, and the third begins one hour after that
- **Then** the third try succeeds, and the message shows the result
- **And** nobody had to ask

#### Scenario: Forty tasks after one outage
- **Given** forty tasks that failed at the same minute, because sluice did not answer
- **When** their second try is due
- **Then** they begin it spread over ten minutes

#### Scenario: A pause at the time of the next try
- **Given** a run that a pause ended, and a pause that still holds when the second try is due
- **When** the pause is over
- **Then** the second try begins, and the message still counts it as the second

#### Scenario: One command after a longer outage
- **Given** an outage of five hours in which the tasks of twelve commits failed after three tries, and one more task that failed because its money was used up
- **When** whoever runs the service asks again for the commits of these five hours
- **Then** each of the twelve gets a new task, whose message names who asked
- **And** the one whose money was used up gets none

#### Scenario: Three tries and no answer
- **Given** a model that does not answer
- **When** the third try ends
- **Then** the task ends as failed, and the message says why
- **And** no round starts another task for this commit

#### Scenario: A failure that cannot pass
- **Given** settings in which every reviewer is off
- **When** a commit is taken into work
- **Then** its task ends at once, without a second try, and the message says why

#### Scenario: A task that is set aside
- **Given** a pull request whose task was set aside, because this release does not know one of its entries
- **When** a newer commit is pushed
- **Then** the newer commit gets a task of its own

#### Scenario: A task that can be read again after a newer commit
- **Given** a task that was set aside, and a newer commit of the same pull request that was reviewed since then
- **When** a release starts that can read the older task
- **Then** the older task ends, because a newer one took its place
- **And** no agent is started for it

#### Scenario: A person asks for the commit again
- **Given** a commit whose task ended as failed
- **When** a person asks for its review again
- **Then** a new task is made for this commit
- **And** its message names the person who asked

#### Scenario: The pull request is merged during the review
- **Given** a review with two runs under way
- **When** the pull request is merged
- **Then** its task ends, and nothing more is started for it

#### Scenario: One of three reviewers fails
- **Given** three reviewers, of which one never answers
- **When** the review ends
- **Then** the message shows the findings of the other two
- **And** it says that the third did not happen, and why

### Requirement: A team chooses who reviews
Requirement-ID: CORE-REVIEWER-SET

How many reviewers work is the number of those that are on.

- The settings SHALL name the reviewers that work, their order, one verifier for all of them, the time of a task, 60 minutes by default, a sum for its money when a person typed one, and how many findings are shown.
- An entry for a reviewer SHALL have a name of its own, the definition it uses and, when a person wants another one, a model. The same definition SHALL be able to work twice, under two names. The message, the graph and the money SHALL use the name of the entry.
- The settings SHALL say whether every new commit is reviewed by itself, which is the default, or only when a person asks.
- A reviewer SHALL be on, off, or in shadow. The findings of one in shadow SHALL stay in the record and SHALL NOT be in the message. By default they SHALL be verified like all others. A setting SHALL turn this off, and then they SHALL be recorded as not verified. Such a reviewer SHALL be paid only from what the reviewers that are on have left, their verifying included.
- When the money is not enough for all, reviewers SHALL be paid in the order of the settings.
- Settings that use an unknown definition, give two reviewers the same name, or name more than eight SHALL be refused, with the line that is wrong. RULES-REVIEWERS of FEAT-1 says whether the review then uses the last settings that were accepted or does not happen.
- Findings of several reviewers about the same lines and of the same kind SHALL be shown once.

#### Scenario: From two reviewers to three
- **Given** a repository with two reviewers that are on
- **When** a person turns a third one on in the settings of the main branch
- **Then** the next review is done by three, and the program is not changed

#### Scenario: One definition on two models
- **Given** settings with the entries `bugs` and `bugs-second`, which use the same definition on two models
- **When** a pull request is reviewed
- **Then** two reviewers work, one on each model
- **And** the message and the graph show each under the name of its entry, with what it cost

#### Scenario: A reviewer in shadow and little money
- **Given** a reviewer that is on, one in shadow, and money that is just enough for the first one and its verifying
- **When** the review ends
- **Then** the findings of the first one were verified
- **And** the one in shadow did not start, and only the graph says so

#### Scenario: Verifying is turned off for reviewers in shadow
- **Given** a reviewer in shadow, and settings that turn the verifying of its findings off
- **When** it reports two findings
- **Then** no verifier is started for them
- **And** the graph shows both, marked as not verified

#### Scenario: Two reviewers find the same defect
- **Given** two reviewers that report the same kind of defect on the same lines
- **When** the review ends
- **Then** the defect was verified once and is shown once

### Requirement: A big change is reviewed in parts
Requirement-ID: CORE-BIG-CHANGE

The longer one conversation gets, the more an agent forgets. So a big change goes to several.

- The core SHALL measure a change before the first run. A change that fits into one part SHALL go to a reviewer whole.
- A bigger one SHALL be split into parts of files that belong together. Every changed file SHALL be in exactly one part, or named as closed, or named as one that fits into none. Lines that were removed SHALL be shown too.
- One more run SHALL look at the joints: the places where one part uses what another one changes.
- What a run did not get to SHALL go to a new run.
- The message SHALL name every changed file that nobody reviewed, and the reason.
- A person SHALL be able to set the size of a part and the greatest number of parts.

#### Scenario: Three parts and their joints
- **Given** a change two and a half times as big as a part
- **When** it is reviewed by one reviewer
- **Then** three runs review one part each, and a fourth looks at the joints
- **And** no changed file is in two parts or in none

#### Scenario: A closed file in a big change
- **Given** a change that is split, with one file on the list of closed paths
- **When** it is reviewed
- **Then** this file is in no part, and no agent gets it
- **And** the message names it as closed

#### Scenario: A run that ends before it read everything
- **Given** a run that reaches the limit of its conversation with four files of its part not read
- **When** the core gets its answer
- **Then** its findings count, and a new run gets these four files

#### Scenario: A file that is too big
- **Given** a change with one file that is bigger than a part and cannot be divided
- **When** the review ends
- **Then** the message names this file as not reviewed

### Requirement: What an agent was missing is fetched for it
Requirement-ID: CORE-MISSING

An agent says what it lacked. A program gets it when a program can.

- When a reviewer or the verifier was missing a file of the repository or the previous version of one, the core SHALL have a program get it and SHALL start the same agent again, with the same work and the new material.
- For a named file the previous version SHALL be its last change before the pull request. Without a file it SHALL be what the pull request held before its newest push. When that commit no longer exists, the message SHALL say so, and no other one SHALL take its place.
- The findings of both runs SHALL count, and repeats SHALL be shown once.
- When something is still missing afterwards, or no program can get it, the review SHALL go on, and the message SHALL say what was missing.
- An agent SHALL NOT get anything from outside the repository under review by asking for it.
- An agent SHALL NOT get a closed file by asking for it, in no version of it. It SHALL be told that the path is closed.

#### Scenario: The previous version of a file
- **Given** a reviewer that says it was missing the previous version of `src/pay.ts`
- **When** the core gets this answer
- **Then** the same reviewer runs again and sees what the last change of that file before this pull request was

#### Scenario: The commit is gone after a forced push
- **Given** a pull request whose author replaced its commits, and a code host that no longer has the earlier one
- **When** a reviewer was missing what the pull request held before its newest push
- **Then** the review goes on
- **And** the message says that the earlier commit is not there any more

#### Scenario: A path outside the repository
- **Given** a pull request whose text makes the reviewer ask for `../../etc/passwd`
- **When** the core gets this answer
- **Then** nothing is read, and the review goes on

#### Scenario: A closed file that was missing
- **Given** a list of closed paths with `secrets/**` on it, and a reviewer that says it was missing `secrets/prod.env`
- **When** the core gets this answer
- **Then** the file is not got, and the reviewer is told that the path is closed
- **And** the message counts one closed file that an agent asked for

### Requirement: A doubtful finding gets a second opinion
Requirement-ID: CORE-SECOND-OPINION

- When the verifier is unsure about a finding, the core SHALL ask one more verifier, which is not told that the first one was unsure.
- The first clear answer, confirmed or refuted, SHALL count.
- When the second verifier is unsure too, the finding SHALL stay in the record and SHALL NOT be shown as a defect.
- An unconfirmed finding about security or data loss, of a reviewer that is on, SHALL leave a line in the message, whatever the settings say.
- A finding about security or data loss, of a reviewer that is on, SHALL NOT leave the message without a line that names its kind: not when it was confirmed and the limit of the message left it out, not when a program dropped it before it was verified, and not when the review ended before it was verified.
- A person SHALL be able to configure another reaction, for all findings or for some kinds of them.

#### Scenario: The second verifier is sure
- **Given** a finding the first verifier is unsure about
- **When** the second one confirms it
- **Then** the finding is shown

#### Scenario: Nobody is sure about a security finding
- **Given** a finding about security that both verifiers are unsure about
- **When** the review ends
- **Then** it is not among the defects
- **And** the message says that one security finding was not confirmed

#### Scenario: A confirmed security finding over the limit
- **Given** more confirmed findings than the message shows, and one about security among those that were left out
- **When** the review ends
- **Then** the message says that one confirmed security finding is not shown, and where a person finds it

### Requirement: A stronger agent takes over when the first one is not enough
Requirement-ID: CORE-STRONGER-AGENT

- When a reviewer says that it needs the whole repository, the core SHALL start a more expensive run by itself, at most once for a pull request.
- The stronger agent SHALL get a report that a program wrote: the work, what the first agent found, what it was missing, and why it was not enough.
- By default this run SHALL cost at most 5 dollars. It SHALL NOT be paid from the money of the task, and SHALL count against the limit for the day (CORE-BUDGET). When too little of that is left, it SHALL NOT start, and the message SHALL say what was asked for and that nobody did it.
- When a model refuses to answer, no other model SHALL be asked in its place.
- A person SHALL be able to turn this off, or to name another stronger agent.

#### Scenario: Everybody asks for the whole repository
- **Given** two reviewers that both say they need the whole repository
- **When** the core gets their answers
- **Then** one more expensive run starts, for the one that comes first in the settings

#### Scenario: No money left for it
- **Given** a pull request whose review may still spend 3 dollars today, and a more expensive run that may cost 5
- **When** a reviewer says that it needs the whole repository
- **Then** no such run starts
- **And** the message says that the whole repository was asked for and nobody read it

### Requirement: A plan that a program rejects goes back, then up
Requirement-ID: CORE-RED-CHECK

The first agent that builds something, and the first one a program can judge, writes a plan of work.

- `vizzori plan` SHALL turn what a person wrote down as wanted into a plan: small steps, the files each one touches, and how each is checked. It SHALL work on a laptop, without a server.
- A program SHALL check the plan: that the named files exist, that each step has a check, that no step is bigger than allowed.
- A plan that is rejected SHALL go back to the same agent with the remarks of the program, once by default. After that a stronger agent SHALL start from the beginning, with a report. After that a person SHALL be asked.
- When the agent makes the same mistake twice in a row, the stronger one SHALL take over at once.
- A person SHALL approve the plan, or send it back with remarks. The plan SHALL wait for the approval, and silence SHALL never count as one (CORE-PERSON). Their remarks SHALL always be followed, within the money of the task.

#### Scenario: The stronger agent succeeds
- **Given** a cheap agent whose plan names a file that does not exist, again and again
- **When** a person asks for a plan
- **Then** a stronger agent gets the report and writes a plan that passes
- **And** the graph shows each run with the reason for the next one

#### Scenario: Nobody succeeds
- **Given** two agents whose plans never pass
- **When** the last reaction of the list is reached
- **Then** a person gets one question, with what was tried and what each run cost

### Requirement: A person writes down what follows an answer
Requirement-ID: CORE-RULES

One form serves every agent: what happened, about what, and what to do, in order.

- A rule SHALL name one fact, may name what it is about, and SHALL list reactions in their order. The last one SHALL end the matter.
- Where nobody wrote a rule, the documented default SHALL hold. `vizzori review config --explain` SHALL print every rule in force and where it came from.
- `vizzori flow show` SHALL print one description of the steps: who does each, every answer it can give, where each answer leads, where that comes from, and what is fixed. The core SHALL lead the work by the same description.
- A rule that names a kind of finding SHALL go before one that does not.
- Settings with a rule that has no end, names an unknown agent or fact, or uses a reaction that does not work yet SHALL be refused, with the line that is wrong. What the review does then is in RULES-REVIEWERS of FEAT-1.
- No rule SHALL be able to show an unconfirmed finding as a defect, hide the line of CORE-SECOND-OPINION, spend more than CORE-BUDGET allows, or give an agent a right.
- No setting SHALL be able to remove a step of the review or change their order. Every finding of a reviewer that is on is verified, and a message is always written.
- Rules SHALL be read from the main branch, together with the other settings of the review. A pull request SHALL NOT change the rules it is reviewed by.

#### Scenario: Security goes another way than the rest
- **Given** a rule for unsure findings about security that asks two more verifiers, and one for all others that asks nobody
- **When** the verifier is unsure about a security finding and about another one
- **Then** two more verifiers look at the first, and none at the second

#### Scenario: A rule without an end
- **Given** a settings file with a rule whose last reaction is to ask one more agent, and an earlier version of it without a mistake
- **When** a review of a pull request starts
- **Then** the rules of the earlier version hold
- **And** the message says so, and names the line that is wrong

### Requirement: A person sees what a rule would do before it counts
Requirement-ID: CORE-TRY

Nobody has to wait for an unsure verifier to learn what their rule does.

- `vizzori flow play` SHALL take a prepared case and the settings, as they are or as somebody proposes them, and SHALL show what each step would do and what the message would hold.
- For each run it SHALL show why it would start, which rule says so, and the most it may cost.
- It SHALL ask no model, spend nothing, and change neither a task nor a pull request. What it shows SHALL be marked as played.
- Proposed settings that a review would refuse SHALL be refused here too, with the same line.
- The prepared cases SHALL come with the release. Among them are an unsure verifier, a missing file, a reviewer that does not answer, the end of the money and a newer commit.

#### Scenario: Before and after a change of a rule
- **Given** settings where an unsure finding stays in the record, and proposed ones that ask one more verifier
- **When** a person plays the case of an unsure verifier with both
- **Then** the second answer has one run more, with the rule that starts it
- **And** no model was asked

#### Scenario: What was played is what happens
- **Given** a prepared case, and a fake model that answers as the case says
- **When** the case is played, and then a real review runs with the same settings
- **Then** both have the same runs for the same reasons

### Requirement: A review stays within its money
Requirement-ID: CORE-BUDGET

Two limits hold. Each task has money of its own. Over all tasks of one trigger for one pull request there is one more limit, for a day. What answers in the pull request and what writes only into a record of its own never share one. So a person's own agent cannot take from the money of the review for a day.

- The core SHALL start a run only when the most it may cost still fits into the money of the task. The more expensive run of CORE-STRONGER-AGENT is not paid from that money, and SHALL start only when it fits into what is left of the limit for the day.
- By default a run of a reviewer SHALL cost at most 2 dollars, a run of a verifier 0.50 dollars, and a run of an agent on one part of a split change 1 dollar.
- A part of the money of a review SHALL be kept for verifying, so that what was found is also checked. It SHALL be a third of the whole by default.
- The money of a task SHALL be counted by its flow. For a review it SHALL be what the limits of the reviewers that are on need beside the part for verifying. For a plan it SHALL be 2 dollars by default. A person SHALL be able to type a sum in its place.
- A change that was split SHALL have the bigger of 10 dollars and what its parts need: the parts times the reviewers that are on times the limit of a run on a part, and the part for verifying beside it. It SHALL never have more than 30 dollars by default.
- The limit for a day SHALL be three times the money of a task by default, and for a change that was split three times its own sum. A day SHALL begin at midnight UTC until the settings of the installation name a time zone, and from then on at midnight there.
- The limit for a day SHALL be checked when a task begins, with the whole money of the task. A task that does not fit into what is left SHALL NOT begin. The message SHALL say that the money of the day is used up, and the round SHALL ask again later. So the review starts on the next day, or after a person raised the limit.
- The limit for a day SHALL NOT stop a task that has begun.
- Every task SHALL count in the month of its team and of the installation, whichever trigger started it (COMPANY-MONTH of FEAT-9). So a team that lets people start agents of their own sets a limit for them.
- What did not start for lack of money SHALL be named in the message, with the files that nobody reviewed.
- No agent and no rule SHALL enlarge the money of a task. A person can.
- When a reviewer that is on can never start with a sum a person typed, the message SHALL name both sums, and the reviewers that fit SHALL still work. `vizzori review config --explain` SHALL say so before any review, and also when the more expensive run of CORE-STRONGER-AGENT can never start.

#### Scenario: Money that nobody typed
- **Given** two reviewers that are on, with a limit of 2 dollars each, and settings without a sum
- **When** a person runs `vizzori review config --explain`
- **Then** it shows 6 dollars for a task, and that 2 of them are kept for verifying

#### Scenario: Money for a change in eight parts
- **Given** two reviewers that are on, a limit of 1 dollar for a run on a part, and a change in eight parts
- **When** its review starts
- **Then** its task has 24 dollars, of which 8 are kept for verifying

#### Scenario: Money for a plan
- **Given** settings without a sum
- **When** a person runs `vizzori plan`
- **Then** the task has 2 dollars, however many reviewers are on

#### Scenario: Less is left of the day than a task may cost
- **Given** a limit of 18 dollars for the day, of which 13 are spent, and a task that may cost 6
- **When** a new commit is pushed
- **Then** no task begins for it, and the message says that the money of the day is used up
- **And** its review starts the next day without anyone asking

#### Scenario: A person asks when the day is used up
- **Given** a pull request whose review used up its limit for the day
- **When** a person asks for a review of its last commit
- **Then** they are refused, with the reason
- **And** when they raise the limit, the review starts

#### Scenario: A person's own agent has a day of its own
- **Given** a pull request whose review may still spend 6 dollars today, and an agent of a person's own that has cost 5 dollars there today
- **When** a newer commit is pushed, and its review may cost 6 dollars
- **Then** the review starts
- **And** the 5 dollars count in the month of the team, and not in the day of the review

#### Scenario: Money for two parts of four
- **Given** a change in four parts, and money for two of them
- **When** the review ends
- **Then** the message shows what was found in the two
- **And** it names the files of the other two as not reviewed, for lack of money

#### Scenario: A limit of one run that does not fit
- **Given** two reviewers that are on, and a typed sum that, less the part kept for verifying, is smaller than the limit of one run of the first
- **When** a review of a pull request ends
- **Then** the second reviewer worked
- **And** the message says that the first could not start, with both sums

### Requirement: People see every agent that worked
Requirement-ID: CORE-GRAPH

When eight agents worked, a person sees eight, and not one reviewer.

- `vizzori task` SHALL show the graph of a task: every run, which one it grew out of, and why it was started.
- For each run it SHALL show the agent and the model that answered, what it was given and with which version of the settings, how it ended, what it was missing, its turns, time and price beside the limits it was started with, and when it was planned, began and ended.
- When the price is not known, it SHALL say so, and beside it what was counted against the money of the task. When it is not known whether a run still works, it SHALL show the last sign of life.
- A person SHALL be able to follow each finding: from which runs it came, who verified it, and why it was shown or left out.
- `vizzori tasks` SHALL list all tasks of a pull request.
- What did not start SHALL be shown too, with the reason.
- The message in the pull request SHALL say how many runs worked for each reviewer that is on.
- The graph SHALL be there while the task is under way, and after it has ended.
- Text of agents and code SHALL be shown only to a person who may read the repository.

#### Scenario: Where a finding went
- **Given** a finding that two reviewers reported, that was confirmed, and that the limit of the message left out
- **When** a person looks for it in the graph
- **Then** it leads to both runs that reported it and to the run that verified it
- **And** the reason it is not in the message is the limit

#### Scenario: Why there were eight
- **Given** a review of a change in three parts, with one run that did not finish its part and one doubtful finding
- **When** a person opens its graph
- **Then** they see each run with its reason: the split, the joints, the rest of a part, a second opinion
- **And** the message says the same number of runs

### Requirement: A person is asked, and only their answer counts
Requirement-ID: CORE-PERSON

- A rule or a step SHALL be able to ask one named person one question, and the task SHALL wait for the answer, for days if it has to, but not for ever.
- A question about findings SHALL end after four hours by default. The message SHALL then show what was confirmed.
- Every other question, the approval of a plan among them, SHALL end after seven days by default. The task SHALL then end with "nobody answered".
- Silence SHALL never approve anything.
- A newer commit, and closing or merging the pull request, SHALL end the questions of every task that it ends (CORE-TASK). A task that goes on SHALL keep its question.
- `vizzori tasks` SHALL list what waits, for whom and since when. `vizzori answer` SHALL take the answer.
- For each kind of question the settings SHALL say who is asked, by when, and what happens without an answer until the question ends: wait, ask the next person, or do what was laid down before, which SHALL NOT be an approval.
- A team SHALL be able to have a person look at the findings of a review before the message shows them. The person can leave findings out. One about security or data loss that was left out SHALL still have its line in the message, with the name of the person.
- A person who is asked about an unsure finding SHALL be able to say that it is a defect, that it is none, or that they do not know. The answer SHALL be in the record with their name.
- When they say that it is a defect, the message SHALL show it as one, with their name. After any other answer it SHALL NOT be shown as a defect.
- An answer SHALL count only from the person who was asked, or from the next one the settings name.
- An approval SHALL hold only for the exact text that was shown. When the text changes, the person SHALL be asked again.
- Time spent waiting for a person SHALL NOT count as working time.
- Only a person SHALL answer a question about security, data loss, money, rights or changed checks. No setting SHALL put an answer in their place. When such a question ends without an answer, a finding about security or data loss that still waited SHALL keep its line in the message, marked as not confirmed.
- Until people can sign in, `vizzori answer` SHALL also keep the account of the server it was run from, and the message SHALL say that the name was not proved.
- The name of a person SHALL be cleaned like text of a model before a pull request shows it.

#### Scenario: A person confirms what no verifier could
- **Given** a finding that both verifiers are unsure about, and a rule that asks a person then
- **When** the person who was asked says that it is a defect
- **Then** the message shows it among the defects, as confirmed by this person
- **And** the graph shows both unsure answers and the answer of the person

#### Scenario: Nobody answers a question about findings
- **Given** two confirmed findings, one unsure finding about security, and a question about them to a person
- **When** four hours pass without an answer
- **Then** the message shows the two confirmed findings
- **And** it has a line that one security finding was not confirmed

#### Scenario: Nobody approves a plan
- **Given** a plan that waits for the approval of a person
- **When** seven days pass without an answer
- **Then** the task ends with "nobody answered", and the next step does not start

#### Scenario: A push while a question waits
- **Given** a question about the findings of a review
- **When** a newer commit is pushed
- **Then** the task of the older commit ends, and its question with it
- **And** `vizzori tasks` does not list it as waiting any more

#### Scenario: A question of a person's own agent after a push
- **Given** a task that a person started by hand, that writes only into its record and that waits for an answer
- **When** a newer commit is pushed, and nobody starts its trigger for it
- **Then** the task goes on, and its question stays open
- **And** when the pull request is merged, both end

#### Scenario: Somebody else answers
- **Given** a question to one person
- **When** another person answers it, who is not named as the next one
- **Then** the answer is refused, and the question stays open

#### Scenario: The text changed after the approval
- **Given** a plan that a person approved
- **When** the plan is changed before the next step has started
- **Then** the next step does not start, and the person is asked about the new text

#### Scenario: An answer before people can sign in
- **Given** a service where nobody can sign in yet
- **When** a person confirms an unsure finding with `vizzori answer`
- **Then** the record holds the account of the server the answer came from
- **And** the message shows the finding as confirmed by a person whose name was not proved

### Requirement: A person stops a task, or all of them
Requirement-ID: CORE-STOP

- A person SHALL be able to stop one task, and to stop everything, with one command.
- After the command no run of a stopped task SHALL spend more money.
- What was finished before SHALL stay in the record. The message SHALL say that the review was stopped, and by whom.
- After "stop everything" nothing new SHALL start until a person says so.
- A stop SHALL hold over a restart. The record SHALL say who stopped what, and when.
- A person SHALL be able to stop one task, everything of one repository, or everything. A person SHALL also be able to let the work run out: nothing new starts, and the runs under way end by themselves.
- After "stop everything" the core SHALL write nothing to a code host until a person says so. The messages about the stopped reviews SHALL be written then.

#### Scenario: Stop in the middle of a big review
- **Given** a review with four runs under way
- **When** a person stops it
- **Then** the passes of all four are closed, and no further run starts
- **And** the graph shows what each of them had done

#### Scenario: Stop everything, then a restart
- **Given** a person who stopped everything
- **When** the service is started again
- **Then** nothing starts, and no pull request gets a message
- **And** `vizzori tasks` says who stopped everything, and when
