---
owner: ybotok
---

# vizzori: for a whole company

## Purpose

One vizzori service works for many teams. Whoever runs it decides five things for all of them: which
repositories it works for, which models may read their code, which paths no model ever gets, how much a
month may cost, and how many agents work at the same time. A team decides the rest in the settings of its repository, and only
within what is allowed for all.

Nothing begins by accident. A new service works for no repository, and a repository that is added gets
no flood of work for what was open before. When the money of a month ends, every pull request that
waits for it says so.

These rules hold for all work that vizzori starts. The review of pull requests is the first.

## ADDED Requirements

### Requirement: Only repositories on a list get work
Requirement-ID: COMPANY-REPOSITORIES

A key that can read a repository is no decision to work for it.

- The service SHALL start work only for a repository that is on the list in the settings of the installation, also when a person asks for the work. The list SHALL be empty until a person fills it.
- An entry SHALL name one repository, or a pattern for a whole group or organisation. A pattern SHALL also cover a repository that is made later.
- An entry for one repository SHALL count before a pattern, and SHALL be able to turn that repository off. It SHALL hold the repository by the identifier the code host gives it, so that a new name changes nothing.
- `vizzori repositories` SHALL list every repository that is on, since when, and by which entry. It SHALL also name those that the key of the service can read and that are not on. For each repository that is on it SHALL say whether what was open there is noted, and since when it could not be.
- When a repository leaves the list, vizzori SHALL start nothing new for it and SHALL stop its tasks under way.
- An installation whose release is marked as one for the first team only (REVIEW-REPLAY of FEAT-1) SHALL refuse a list that covers more than 20 repositories, and SHALL name the reason. When a pattern comes to cover one more later, that one SHALL get no work, and `vizzori repositories` SHALL say why.
- The service SHALL write nothing into a repository that is not on the list. Only the message of a task that was stopped because its repository left the list SHALL still say so.

#### Scenario: A repository nobody named
- **Given** a key that can read three repositories, and a list that names two of them
- **When** somebody pushes to a pull request in the third
- **Then** no task starts, and the pull request gets no message
- **And** `vizzori repositories` names the third as not on the list

#### Scenario: A group with one exception
- **Given** a list with the pattern `payments/*`, and an entry that turns `payments/archive` off
- **When** a new repository `payments/refunds` is made, and pull requests are opened there and in `payments/archive`
- **Then** the one in `payments/refunds` gets a task, and the one in `payments/archive` gets none

#### Scenario: A repository that is off gets a new name
- **Given** a list with the pattern `payments/*`, and an entry that turns `payments/archive` off
- **When** `payments/archive` is renamed to `payments/old`, and a pull request is opened there
- **Then** no task starts

#### Scenario: A release for the first team only
- **Given** an installation with a release that is marked as one for the first team only, and a list of 20 repositories
- **When** a person takes over settings with a twenty-first
- **Then** they are refused, and the reason names the mark of the release
- **And** the 20 go on getting work

#### Scenario: A repository leaves the list
- **Given** a repository on the list with one task under way
- **When** a person takes it off the list
- **Then** the task is stopped, and its passes are closed
- **And** a later push there starts nothing

### Requirement: What was open before waits for a push or a person
Requirement-ID: COMPANY-FROM-NOW-ON

A repository can have hundreds of open pull requests. Turning vizzori on does not pay for all of them.

- After a repository was added, vizzori SHALL start work by itself only for a pull request that was opened after that moment or got a new push after it.
- For a pull request that was open before, vizzori SHALL start work when a person asks for it.
- A repository that left the list and is added again SHALL count as added anew.
- A pull request that waits for this reason SHALL get no message. `vizzori tasks` SHALL say why it has no task.

#### Scenario: Forty open pull requests
- **Given** a repository with forty open pull requests
- **When** it is put on the list, and one of the forty gets a new push
- **Then** one task starts, for that push
- **And** the other thirty-nine get no task and no message

#### Scenario: A person asks for an old one
- **Given** a pull request that was open before its repository was added
- **When** a person asks for its review
- **Then** the review starts

### Requirement: Drafts and pull requests of bots do not start work by themselves
Requirement-ID: COMPANY-NOT-BY-ITSELF

- vizzori SHALL NOT start work by itself for a draft or for a pull request whose author is a bot. Each of the two SHALL have a setting that turns it on, for the installation and for a repository. A repository SHALL be able to turn it on only where the installation allows that.
- An author SHALL count as a bot when the code host says so, or when the settings name the account.
- A draft that is marked as ready SHALL be treated like a pull request that is opened at that moment.
- When a person asks for the work, it SHALL start for these pull requests, too.
- A pull request that is left out for this reason SHALL get no review and no findings. When it changes the check itself, it SHALL get a message with the mark "changed the check" all the same (REVIEW-CHECK-CHANGED of FEAT-1). Otherwise it SHALL get no message. `vizzori tasks` SHALL say why it has no task.

#### Scenario: A draft becomes ready
- **Given** a repository on the list, and a draft with three pushes and no task
- **When** its author marks it as ready and pushes nothing
- **Then** a task starts for its last commit

#### Scenario: Fifty updates of dependencies
- **Given** a bot that opens fifty pull requests in one night, and default settings
- **When** vizzori looks for work
- **Then** none of the fifty gets a task

#### Scenario: A bot that changes the check
- **Given** default settings, and a bot that opens a pull request which changes the definition of continuous integration (CI)
- **When** vizzori looks for work
- **Then** no agent runs for it
- **And** its message carries the mark "changed the check" and names the file, and holds no findings

### Requirement: Only allowed models read the code
Requirement-ID: COMPANY-MODELS

Models differ in how long their provider keeps what it was sent. So the choice is made once for all, by whoever answers for it.

- The settings of the installation SHALL name every model that is allowed, by its provider and its exact name, with its prices. The list SHALL be empty until a person fills it.
- A repository SHALL be able to choose any of them for its agents, and no other.
- Settings that name another model, directly or through an alias, SHALL be refused, with the line that is wrong and the models that are allowed. Work SHALL then go on with the last settings that could be read (RULES-REVIEWERS of FEAT-1).
- No run SHALL start on a model that is not on the list, also when the settings of the repository were accepted before the list was changed.
- An allowed model SHALL get no more than any other. A closed path stays closed for it, and a key stays masked.

#### Scenario: A repository names a model of its own choice
- **Given** two allowed models
- **When** the settings of a repository on the main branch name a third one in line 7
- **Then** the settings are refused, and the message names line 7 and the two models that are allowed
- **And** the gateway receives no request for the third model

#### Scenario: A model is taken off the list
- **Given** a repository whose reviewer works on an allowed model
- **When** whoever runs the service takes that model off the list, and somebody pushes
- **Then** no run starts on that model
- **And** the message says that the reviewer did not work, because its model is not allowed any more

### Requirement: A repository cannot open a path that was closed for all
Requirement-ID: COMPANY-CLOSED-PATHS

Some files never go to a model. Which ones is decided once for all, and a team can only be stricter.

- The settings of the installation SHALL hold the list of closed paths, which are never sent to a model. Only whoever runs the service SHALL be able to change it, and it SHALL hold for every repository. It SHALL be added to the closed paths a release brings, and SHALL NOT replace them.
- A pattern SHALL mean what it means in `.gitignore`. One that is not understood SHALL be refused, with its line, here and in the settings of a repository.
- A repository SHALL be able to add closed paths in its own settings. They SHALL hold for this repository only.
- A repository SHALL NOT be able to take away a path that the installation closed. Settings with an entry that opens such a path SHALL be refused, with the line that is wrong.
- Settings that are refused or cannot be read SHALL NOT make the list of closed paths shorter. When they may close more than vizzori understands, no work SHALL start in this repository (RULES-REVIEWERS of FEAT-1).
- Every run SHALL get both lists as one. A path that is on either of them is closed.

#### Scenario: A repository tries to open a closed path
- **Given** an installation that closed `secrets/**`, and a repository that closed `customers/**` as well
- **When** new settings of the repository try to open `secrets/**`
- **Then** they are refused, and the message names the line
- **And** no run starts in this repository until they are mended

#### Scenario: Closed paths of the release and of the installation
- **Given** a release that closes `*.pem`, and an installation that closes `customers/**`
- **When** a run starts
- **Then** it gets both patterns as closed

### Requirement: Every repository has one team that pays
Requirement-ID: COMPANY-TEAM

- Every repository on the list SHALL belong to exactly one team. One that nobody gave to a team SHALL belong to the team "no team", which is counted and limited like any other.
- Settings that give a repository to two teams SHALL be refused, with both lines.
- What a task cost SHALL be counted for the team its repository belonged to when the task began, also when the repository goes to another team later.
- `vizzori spend` SHALL show for a month what each team and each repository has cost, what tasks under way can still cost, and how much of each limit is left.
- Until the settings of the installation can hold teams, every repository SHALL belong to "no team".

#### Scenario: A repository moves to another team
- **Given** a repository of team A whose tasks cost 40 dollars this month
- **When** it is given to team B, and one more task costs 6 dollars
- **Then** `vizzori spend` shows the 40 dollars for team A and the 6 for team B

#### Scenario: Nobody named a team
- **Given** a repository on the list without a team
- **When** a task there costs 5 dollars
- **Then** `vizzori spend` shows them for "no team"

### Requirement: A month has a limit for the company and for each team
Requirement-ID: COMPANY-MONTH

- The installation SHALL have a limit for a calendar month. Without one, vizzori SHALL start no task and SHALL say that the limit is missing.
- A team SHALL have a limit for a month of its own. A team without one SHALL be held by the limit of the installation only, and `vizzori spend` SHALL say so.
- A new task SHALL start only when its whole money fits into what is left of both limits, after what was spent and what tasks under way can still cost. When it would fit after they have ended, it SHALL wait for them. A task that has waited for money longer than an hour SHALL say so where its result would be.
- When it does not fit even then, the limit is used up. No new task of that team SHALL start, by itself or by hand. When it is the limit of the installation, this holds for every team.
- A task under way SHALL go on to its end within its own money, and the tasks of other teams SHALL NOT be held up by the limit of one.
- A task that does not start SHALL say so where its result would have been, for a pull request in its message: whose limit is used up, and that whoever runs the service can raise it.
- Both limits are settings of the installation. Only whoever runs the service SHALL be able to set and to raise them. No administrator, no agent, no rule and no setting of a repository can.
- After a limit was raised or a new month has begun, what did not start SHALL start without anyone asking, but only for the newest commit of a pull request that is still open and got a push in the last seven days. The others SHALL wait for a push or a person.
- The limit of the installation SHALL NOT be higher than the limit sluice holds for the provider key of the work for the month. `vizzori settings import` SHALL refuse a higher one and name both sums. When sluice does not say its limit, the command SHALL say that the two were not compared.
- When sluice refuses a run because its month is used up, vizzori SHALL treat that as the limit of the installation.
- Until teams have limits, the limit of the installation SHALL do this work alone.

#### Scenario: One team has used up its month
- **Given** team A with a limit that is used up, team B with money left, and an installation with money left
- **When** a pull request of each team gets a push
- **Then** the one of team B gets a task
- **And** the one of team A gets a message that the limit of team A for this month is used up, and that whoever runs the service can raise it

#### Scenario: The limit is raised
- **Given** four open pull requests of team A that got no task because its limit was used up. Three had a push in the last seven days, and the last push of the fourth was ten days ago
- **When** whoever runs the service raises the limit of team A far enough
- **Then** three tasks start, each for the newest commit of its pull request
- **And** the fourth waits for a push or a person

#### Scenario: A long wait for money
- **Given** a pull request whose task would fit into the month only after another task has ended
- **When** the other one is still under way an hour later
- **Then** the message of the pull request says that its task waits for money

#### Scenario: More than sluice allows
- **Given** a provider key for which sluice holds a limit of 3,000 dollars for the month
- **When** a person takes over settings with a limit of 5,000 dollars for the installation
- **Then** the command refuses them and names both sums

#### Scenario: A new service without a limit
- **Given** an installation with repositories and models, and no limit for a month
- **When** somebody pushes to a pull request
- **Then** no task starts
- **And** the service says that the limit for a month is missing

### Requirement: People are told before the money ends
Requirement-ID: COMPANY-WARNED

- When what was spent in a month reaches 80 percent of the limit of a team, vizzori SHALL tell the people who administer that team. For the limit of the installation it SHALL tell whoever runs the service. The share SHALL be a setting.
- It SHALL tell them again when the limit is used up.
- What it tells SHALL name the limit, what was spent, what happens when the limit is used up, and that whoever runs the service can raise it.
- Each of the two SHALL be told once for a limit in a month, and once more only after the limit was changed and is reached again.
- When a team names nobody, whoever runs the service SHALL be told in their place.
- Until vizzori can send a message to a person, it SHALL tell by writing one line of a fixed form and raising a number a monitoring system can read, and SHALL show the warning in `vizzori spend` and in its answer to whether it can work.

#### Scenario: Four fifths of the month's money
- **Given** a vizzori that cannot send messages to people, and a team with a limit of 1,000 dollars, of which 798 are spent
- **When** a task that costs 5 dollars ends, and then another one
- **Then** one line with both sums is written, and not a second one
- **And** `vizzori spend` shows the warning
- **And** new tasks of the team still start

### Requirement: A weaker setting is recorded with the person who made it
Requirement-ID: COMPANY-WEAKER

Whoever is judged by an agent can also want it to look away. That is allowed, and it is seen.

- These changes SHALL count as weaker: an agent that judges is turned off or put in shadow, a limit is raised, the paths that are looked at are narrowed, the list of repositories or the list of allowed models gets longer, a closed path is taken away, a lock is removed, or a person or a group is given the right of an administrator.
- For each of them the record SHALL hold who made it, when, the value before and the value after.
- Where the settings are a file of the repository, such a change SHALL count only once it is on the main branch. The pull request that brings it SHALL carry the mark "changed the check". The record SHALL name the account that merged it, as the code host gives it, or say that it is not known.
- A weaker setting that reached the main branch without a pull request SHALL be recorded as such.
- What is changed by a command on the server, the settings of the installation among them, SHALL take effect at once and SHALL need no second person. The record SHALL mark it as made on the server and SHALL name the account of the server that did it. What counts as made on the server is said by ARCH-SETTINGS-ONE-GUARD of FEAT-8.
- `vizzori settings history` SHALL list these changes for a repository, a team and the installation.

#### Scenario: A reviewer is turned off by a pull request
- **Given** a repository with two reviewers, and a pull request that turns one of them off in the settings
- **When** the pull request is reviewed, and then merged
- **Then** both reviewers worked on it, and its message carries the mark "changed the check"
- **And** `vizzori settings history` shows who merged it, and that the reviewer was on before and is off now

#### Scenario: A push straight to the main branch
- **Given** a repository with a reviewer that is on
- **When** somebody turns it off with a push to the main branch, without a pull request
- **Then** `vizzori settings history` lists the change, and says that no pull request brought it

#### Scenario: One repository more
- **Given** an installation with ten repositories on its list
- **When** whoever runs the service takes over a list with an eleventh
- **Then** it is in force at once, and nobody has to confirm it
- **And** `vizzori settings history` lists it as a weaker setting made on the server, with the account

#### Scenario: A stricter setting
- **Given** a repository with one reviewer
- **When** a second reviewer is turned on
- **Then** `vizzori settings history` does not list it as a weaker setting

### Requirement: A weaker setting made on the page needs a second person
Requirement-ID: COMPANY-SECOND-PERSON

A change in a file is seen by whoever reviews it. A change in a database is seen by nobody, unless somebody has to confirm it.

- A weaker setting that an administrator makes on the page SHALL take effect only after a second person has confirmed it: another administrator on the page, or whoever runs the service by the command on the server.
- On the page the second person SHALL be another one than the person who made the change. An account of the server SHALL count as another person than every account of the page. So one person who has both can confirm their own change. This is accepted, and the record shows it.
- What is changed by a command on the server SHALL need no second person (COMPANY-WEAKER).
- The page SHALL say next to a change that waits who can confirm it, with the command written out.
- Until then the settings before it SHALL hold, whole. A version that is weaker in one place and stricter in another SHALL wait as one.
- A confirmation SHALL hold only for the exact version that was shown. A version that waits SHALL NOT wait for ever: how it ends is in SETTINGS-CONFIRM of FEAT-8.
- A version that makes nothing weaker SHALL take effect at once.
- The record SHALL name both people, and SHALL say when the confirmation came by the command.
- Stopping work SHALL need no second person.

#### Scenario: One person alone
- **Given** an administrator
- **When** they turn a reviewer off on the page, and then try to confirm it there themselves
- **Then** the confirmation is refused, and the reviewer still works

#### Scenario: A second person confirms
- **Given** a change that raises the limit of a reviewer and waits for a second person
- **When** another administrator confirms it
- **Then** the next task is started with the new limit
- **And** `vizzori settings history` names both people

#### Scenario: One administrator makes a second one
- **Given** an installation with one administrator, who has turned a reviewer off on the page, so that this waits for a second person
- **When** they create another own account on the page and give it the right of an administrator
- **Then** giving the right waits for a second person, too
- **And** until whoever runs the service confirms it by the command, the new account can confirm nothing

#### Scenario: The first day with one administrator
- **Given** a new installation whose first and only administrator puts a reviewer in shadow on the page
- **When** whoever runs the service confirms this version by the command on the server
- **Then** the reviewer is in shadow from the next task on
- **And** `vizzori settings history` names the administrator and the account of the server, and marks the confirmation as made by the command

### Requirement: So many runs go on at once, and no more
Requirement-ID: COMPANY-AT-ONCE

One busy repository does not take the places of all others.

- By default at most 60 runs SHALL go on at once in the installation, at most 12 in one repository and at most 4 for one piece of work of a trigger. For a review that is one pull request. Each number SHALL be a setting of the installation.
- Every run for a piece of work SHALL count among its 4, also the runs on the parts of a change that was split.
- A repository SHALL be able to lower its own numbers and SHALL NOT be able to raise them.
- A run that finds no free place SHALL wait and SHALL NOT be lost. A free place SHALL go to the run that has waited longest among those whose repository and piece of work have a place, too.
- What waits for a person or for a pause SHALL take no place.
- `vizzori tasks` SHALL say for each run that waits which of the numbers holds it up.
- When a model provider asks for a pause, it SHALL hold for the key that got it. Runs on another key SHALL go on. While the review has one provider key, a pause SHALL hold for every run of it, and `vizzori tasks` SHALL say so.

#### Scenario: One repository with twenty pushes
- **Given** default settings, a repository with twenty pull requests that get a push at once, and another repository with one
- **When** vizzori looks for work
- **Then** no more than 12 runs go on in the first repository
- **And** the run of the second one does not wait for those of the first

#### Scenario: A change in eight parts
- **Given** default settings, free places in the installation and in the repository, and a change that was split into eight parts for one reviewer
- **When** its review starts
- **Then** four parts are reviewed at once
- **And** the next run of this pull request starts when one of the four has ended

#### Scenario: Two keys and one pause
- **Given** two provider keys, each with runs that wait for a place
- **When** the provider asks for a pause of ten minutes for the first key
- **Then** no run starts on the first key for ten minutes
- **And** runs on the second key start in the meantime
