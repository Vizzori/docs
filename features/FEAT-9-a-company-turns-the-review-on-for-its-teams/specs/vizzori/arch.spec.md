---
owner: ybotok
---

# vizzori: for a whole company, architecture

## Purpose

What holds for the whole company is asked in one place, before anything starts: is the repository on
the list, is the model allowed, does the money of the month hold it, is a place free. The Decider asks,
and it answers from the settings of the installation, from its journal and from what sluice says. It
does not take a word from an agent, from a repository or from a process that reads a stranger's text.

What is missing or cannot be read stops new work. It never opens the way.

## ADDED Requirements

### Requirement: The settings of the installation have one way in
Requirement-ID: ARCH-COMPANY-SETTINGS

- Only `vizzori settings import`, run on the server, SHALL change the settings of the installation. A file that was edited and not taken over SHALL have no effect. A later way in, such as a page, SHALL make a version by the same check and with the same record, and there a weaker setting SHALL wait for a second person.
- The command SHALL check the whole file first. A file with a wrong line SHALL be refused whole, with that line, and the version before it SHALL stay in force.
- Every version SHALL be kept with its time and the account that took it over. No version SHALL be changed or deleted.
- An entry about a task or a run SHALL name the version of the settings of the installation it was started with.
- A new version SHALL hold from the next start of a task or a run. It SHALL need no restart of the service and no second person, also when it makes something weaker. The history SHALL mark it as made on the server.
- When the repositories, the allowed models or the limit for a month are missing, or the settings cannot be read, nothing new SHALL start. The service SHALL name each thing that is missing in its answer to whether it can work.
- At its start and at every new version of the settings the service SHALL name, in the same answer, each agent that is on by default and whose model is not on the list. For a review these are its reviewers and its verifier.
- What the installation set for a definition SHALL hold for every entry of a repository that uses it, whatever its name: off stays off, a limit is not raised, and a path that was left out stays out. Once the settings store is there (FEAT-8), each of these values SHALL be a locked value of the company.
- The file that is taken over SHALL be named by an absolute path and SHALL NOT lie in a repository on the list.
- A setting of a repository SHALL NOT change a setting of the installation. No agent and no process that reads code under review SHALL be able to read or write them.

Covers: vizzori, operator, svc_vizzori.installation, svc_vizzori.cli, operator -> svc_vizzori.cli, svc_vizzori.cli -> svc_vizzori.installation

#### Scenario: A file with one wrong line
- **Given** settings that are in force, and a file with three changes of which one names a team that does not exist
- **When** a person takes the file over
- **Then** the command refuses it and names the line
- **And** none of the three changes is in force

#### Scenario: The first start
- **Given** a new installation whose settings are empty
- **When** the service starts and somebody asks whether it can work
- **Then** the answer is no, and it names the repositories, the models and the limit for a month as missing

#### Scenario: A release with another default model
- **Given** an installation that allows one model, and a release that moves a reviewer that is on by default to another one
- **When** the service starts with this release
- **Then** its answer to whether it can work names the reviewer and the model that is not allowed

#### Scenario: A second entry with a higher limit
- **Given** an installation that lets a run of one definition cost 1 dollar
- **When** a repository adds an entry of another name that uses this definition and asks for 5
- **Then** a run of this entry costs at most 1 dollar

### Requirement: Every start passes the same gate
Requirement-ID: ARCH-COMPANY-GATE

A rule for the company that only the review obeys is none.

- Before the Decider starts a task, it SHALL check the repository and the money of the month. Before it opens a pass for a run, it SHALL check the repository, the model and the free places. It SHALL do so for every flow and every trigger, and also when a person asked.
- The gate SHALL NOT know what a flow is about. What starts work by itself SHALL be a property of the trigger, and not of the gate.
- A run whose model is not allowed SHALL get no pass. The Decider SHALL compare the provider and the exact name after every alias was resolved.
- The Decider SHALL join the closed paths of the installation with those of the repository itself, and SHALL hand the whole list to every run. Without the list of the installation it SHALL start no run. For the list of the repository RULES-REVIEWERS of FEAT-1 holds.
- When the gate says no, the journal SHALL say which of the checks it was, and with which version of the settings.

Covers: svc_vizzori.decider, svc_vizzori.decider -> svc_vizzori.installation

#### Scenario: Work that is no review
- **Given** a trigger that starts one agent without a flow, and a repository that is not on the list
- **When** the trigger fires for this repository
- **Then** no task starts, and no pass is opened

#### Scenario: An alias that was moved
- **Given** an alias that leads to an allowed model
- **When** a new version of the settings lets it lead to a model that is not on the list
- **Then** that version is refused
- **And** no pass is opened for that model

### Requirement: What was open is written down when a repository is added
Requirement-ID: ARCH-COMPANY-SEEN

Clocks of two servers differ, and a restart may come at any time. So vizzori compares commits and not times.

- When the Decider first finds a repository on the list, it SHALL note every piece of work of a trigger that is open there, with the commit it is at, before it starts any task there. For a review a piece of work is one pull request, with its last commit.
- A piece of work SHALL count as open before for as long as its commit is the noted one and it was not marked as ready since.
- When not all of them could be read, nothing SHALL be noted and no task SHALL start in this repository. The next round SHALL try again.
- The note SHALL outlive a restart, and SHALL be made once for each time a repository is added.

Covers: svc_vizzori.decider -> svc_vizzori.collect, svc_vizzori.collect, svc_vizzori.decider -> svc_vizzori.journal

#### Scenario: Killed while the note is made
- **Given** a repository with forty open pull requests that was just added
- **When** the service is killed after it has read twenty of them, and is started again
- **Then** all forty are noted, and none of them gets a task

### Requirement: The money of a month is set aside before a task
Requirement-ID: ARCH-COMPANY-MONEY

- Before a task starts, the Decider SHALL set its whole money aside from the month of the team and from the month of the installation, in one transaction. Two tasks SHALL NOT be able to take the same money.
- When a task turns out to need more, as for a change that is split, the difference SHALL be set aside in the same way before the first run that is paid. When it does not fit, the task SHALL go on with the money it has.
- A run that is not paid from the money of its task SHALL be set aside from both months in the same way before it starts. When it does not fit, it SHALL NOT start.
- A task that waits for a person SHALL keep set aside only what its runs can still cost.
- After a task has ended, only what it cost SHALL count. A run whose price is not known SHALL count in the month as it counts in its task (ARCH-CORE-MONEY).
- What a task costs SHALL count for the month in which it began. A month SHALL begin at midnight of the time zone the settings name, UTC when they name none.
- The sums SHALL be counted from the journal, so that a restart and a count from the beginning give the same.
- The Decider SHALL compare its sum for a month with what sluice counted, once a day, and SHALL show the difference to whoever runs the service.
- The limits for a month and what was spent and set aside SHALL be among the numbers a monitoring system can read, by team.

Covers: svc_vizzori.decider -> svc_vizzori.journal, svc_vizzori.journal

#### Scenario: Money for one task, and two that want it
- **Given** a team with 8 dollars left in its month, and tasks that may cost 6 dollars each
- **When** two pull requests get a push at the same moment
- **Then** one task starts, and the other waits
- **And** the second starts when the first has ended and has cost 2 dollars or less

#### Scenario: The month turns while a task is under way
- **Given** a task that began on the last day of a month
- **When** it ends on the first day of the next one
- **Then** its whole cost counts for the month in which it began

### Requirement: A program decides whether a setting is weaker
Requirement-ID: ARCH-COMPANY-WEAKER

- A program SHALL compare the settings before and after, value by value, and SHALL say what became weaker. No agent SHALL be asked, and the person who makes the change SHALL NOT be the one who says it.
- For every field of the settings the release SHALL say which direction is the weaker one, or that there is none. A check of the release SHALL fail when a field has no such line.
- The comparison SHALL use the values in force after all levels were merged, so that a value that disappears counts, too. A lock that is removed SHALL count also when no value in force changes.
- The record of a weaker setting SHALL be stored before the setting takes effect. When it cannot be stored, the setting SHALL NOT take effect.
- When Collect hands on settings from a new commit of the main branch, the Decider SHALL compare them with the ones it had before, also when several commits lie between them.

Covers: svc_vizzori.cli -> svc_vizzori.installation, svc_vizzori.decider

#### Scenario: A line that was deleted
- **Given** a repository that has lowered the limit of a task from 6 dollars to 3
- **When** a change deletes this line
- **Then** the record says that the limit was raised from 3 dollars to 6

#### Scenario: A new field without a direction
- **Given** a release in which a field of the settings was added and nothing says which direction is weaker
- **When** the checks of the release run
- **Then** they fail and name the field

### Requirement: A pause belongs to a key
Requirement-ID: ARCH-COMPANY-PAUSE

- The Decider SHALL name the provider key when it opens a pass (decision 0029), and SHALL keep that name with the run. It knows the name of a key, and never the key.
- When a pause is reported for a run, it SHALL hold for the key of that run, and SHALL hold up no run on another key.
- The Decider SHALL NOT take the name of a key from the process of the run, because that process reads a stranger's text.
- After a pause the runs that waited SHALL start one after another within the numbers for runs at once, those that waited longest first.

Covers: svc_vizzori.decider

#### Scenario: A process that names another key
- **Given** a run on the first key whose process was taken over by the text of a pull request
- **When** it reports a pause for the second key
- **Then** the pause holds for the first key only

#### Scenario: One key for all
- **Given** an installation whose review has one provider key
- **When** one run is told to pause for a minute
- **Then** no run of the review starts for a minute
- **And** `vizzori tasks` says that all of them wait for this key

### Requirement: Looking for work leaves room at the code host
Requirement-ID: ARCH-COMPANY-ROUND

Looking at many repositories every couple of minutes can use up what a code host allows. Then nothing can be read for a review either.

- The round SHALL send fewer than half of the requests the code host allows its token in an hour.
- When it cannot look at every repository in its interval with these, it SHALL look less often, and SHALL leave out no repository.
- While it looks less often, `vizzori tasks` SHALL say so, with the time between two looks.
- Collect SHALL hand on what the code host says it allows. When the code host does not say it, the settings of the installation SHALL give the number.

Covers: svc_vizzori.decider -> svc_vizzori.collect, svc_vizzori.collect

#### Scenario: Two hundred repositories and one token
- **Given** 200 repositories on the list, an interval of two minutes, one request for each look at a repository, and a code host that allows 5,000 requests in an hour
- **When** the service has looked for work for an hour
- **Then** the round has sent fewer than 2,500 requests, and has looked at every repository
- **And** `vizzori tasks` says that it looks less often than every two minutes

### Requirement: The service has passed a trial under the load it is built for
Requirement-ID: ARCH-COMPANY-LOAD

- vizzori SHALL be built for 600 reviewed commits in a working day of eight hours, with 60 runs at once and 200 repositories.
- Before the first company works with it, a release SHALL pass a trial under this load on a fake model and a stand-in for the code host. The 600 commits SHALL come within eight hours, half of them in ten of the repositories, and a quarter of them with a change that is split.
- In the trial the fake model SHALL take as long for a run as the last measurement on a real model says. Until there is one, that is 5 minutes for a reviewer and 2 for a verifier.
- The stand-in for the code host SHALL refuse more than 5,000 requests in an hour. The fake model SHALL ask for a pause three times, and once it SHALL NOT answer for twenty minutes. The service SHALL be killed and started again once in the middle.
- The trial SHALL be passed when every commit that stayed the newest of its pull request has exactly one result, none of them waited longer than 30 minutes for its first run, never more than 60 runs went on at once, and no limit of money was passed.
- The numbers of the trial SHALL be kept with the release: how long a commit waited until its first run and until its message, for half of them, for nineteen of twenty and at most; the memory and the size of the database; the requests to the code host in an hour; and how long the fake model took for a run.
- A release that changes the engine, the journal, the gate or the round SHALL pass the trial again. Its numbers SHALL stand beside those of the release before.

Covers: vizzori, svc_vizzori.decider

#### Scenario: A day of a company
- **Given** a release, 200 repositories on the list, and a fake model that takes 5 minutes for a reviewer and 2 for a verifier
- **When** 600 commits are pushed within eight hours, half of them in ten repositories, with three pauses, an outage of twenty minutes and one restart
- **Then** each commit that stayed the newest has one result, and none has two
- **And** none of them waited longer than 30 minutes for its first run
- **And** the numbers of the trial are stored with the release
