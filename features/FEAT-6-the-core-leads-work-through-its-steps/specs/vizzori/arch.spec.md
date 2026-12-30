---
owner: ybotok
---

# vizzori: the core, architecture

## Purpose

The core decides, and everything around it only does or answers. Four things keep it honest. It
writes down what it is about to do before it does it. It sets the money aside before a run. It
believes what a program measured, and treats what an agent says as words. And it never does more
than its lists allow, so every task ends.

The core is the process that is called the Decider in the diagrams.

## ADDED Requirements

### Requirement: The engine decides, and does nothing else
Requirement-ID: ARCH-CORE-ENGINE

What the core does next can be tested without a clock, a network or a model.

- The engine SHALL take the journal of a task and what just happened, and SHALL return the next entries and actions. The same input SHALL give the same output.
- It SHALL have no clock, no network, no files and no part of the review inside it.
- A prepared case SHALL be played by the same engine that leads a task. Playing SHALL write no entry, open no pass and start no run.
- For any rules the settings allow and any answers of agents, a task SHALL end.
- In one list of reactions, at most two SHALL be of the same kind. The place in the list SHALL only move forward.
- What agents say they are missing SHALL lead to at most one stronger agent in a task, whatever the rules say.

Covers: svc_vizzori.decider.engine, svc_vizzori.decider.door -> svc_vizzori.decider.engine

#### Scenario: Agents that ask for everything, always
- **Given** made-up rules, and agents whose every answer names everything as missing
- **When** the engine leads a task with them
- **Then** the task ends
- **And** one stronger agent was started at most, and beside its limit no more money was set aside than the task has

### Requirement: An entry comes before its action
Requirement-ID: ARCH-CORE-JOURNAL

- The core SHALL write an entry about a run before it opens a pass for it and starts it.
- Every run SHALL have a number, and every action of the core SHALL carry it, so that doing it again after a crash changes nothing.
- A step SHALL take a result only from its newest run. The pass of an older run SHALL be closed before the next one starts.
- Entries SHALL be added and read. Nothing SHALL change or delete one while its task is kept.
- An entry about a run SHALL name the runs it grew out of, the reason, and the rule with its place in the list. An entry SHALL also say what was not started, and why.
- The first entry of a task SHALL name, each as a field of its own, the code host, the repository by the identifier the code host gives it, the trigger by its name, what the task is about, its commit when it has one, in which way it was started, and the team. The field of the team SHALL stay empty until there are teams.
- Two tasks SHALL be the same work only when the trigger, what the task is about and its commit are the same.
- An entry SHALL name a person only by an identifier that says nothing about the person. The name, and the account an answer came from, SHALL be kept in a table of their own, where they can be changed and emptied.
- The time of every entry SHALL be read back from the journal, so that a limit of time and a wait for a person go on after a restart and do not begin anew. Time while the service did not run SHALL NOT count against a limit of working time.
- Time in which a core led SHALL count up to its last sign of life. A core SHALL leave one with every entry and at least every five seconds, also when nothing happens.
- A program that runs again in a new try SHALL get the results that count now, and not what it got or said before. A result that was replaced SHALL be handed to nobody.

Covers: svc_vizzori.journal, svc_vizzori.decider.door -> svc_vizzori.journal

#### Scenario: Killed after every kind of entry
- **Given** a review with two reviewers and one finding
- **When** the service is killed after each kind of entry in turn, and started again
- **Then** each time the review ends with the same message
- **And** no run that had finished is started again

#### Scenario: Two triggers for one commit
- **Given** a review of a commit that is under way
- **When** an agent of a person's own is started by another trigger for the same commit
- **Then** the journal takes the first entry of the second task, and both name their trigger
- **And** a second start of the review for this commit makes no new task

#### Scenario: A late answer
- **Given** a run that was silent and was replaced by a new one
- **When** the old one delivers its result
- **Then** the result is refused, and the journal says so

#### Scenario: A core that dies while an agent works
- **Given** a task with a limit of sixty minutes, and a core that wrote its last entry in minute ten and died in minute fifty
- **When** another core takes over an hour later
- **Then** the task has about ten minutes left

#### Scenario: The findings are sorted again
- **Given** a first try in which one reviewer finished, one failed, and a program sorted what there was
- **When** the second reviewer finishes in the second try, and the program sorts again
- **Then** it gets the results of both reviewers, and not its own result of the first try
- **And** the next step gets only the new result

#### Scenario: A wait that is longer than the life of the service
- **Given** a question to a person that has waited twenty hours of its one day
- **When** the service is started again
- **Then** the next person is asked four hours later, and not a day later

#### Scenario: The name of a person is emptied
- **Given** a journal in which a person answered a question
- **When** the name of this person is emptied
- **Then** no entry has changed, and none holds the name
- **And** the graph still shows that a person answered, and when

### Requirement: The journal lives in the closed part's one database
Requirement-ID: ARCH-CORE-DATABASE

One Postgres database serves the core, the settings and the page, and none of them can touch the others' data.

- The core SHALL have tables of its own and an account that can write only there.
- That account SHALL NOT be able to change or delete an entry.
- The journal SHALL NOT hold a key, a pass, code under review, the name of a file in it, or text an agent wrote. It SHALL name the record where they are, with its hash. So they can be deleted later, and the graph stays.
- When the database does not answer, nothing new SHALL start. A run under way may end.
- One core SHALL work at a time. A second one that is started SHALL wait. The time one core leads is a shift, and every shift SHALL have a number.
- Every write to the journal SHALL check, inside the same transaction, that the newest shift belongs to this core.
- A core that learns that another one took its place SHALL stop leading. It SHALL NOT stop a run, because the runs belong to the newer core.
- Inside a process, a task SHALL have one leader at a time.
- When the service sits behind a connection pooler that cannot hold a lock for a session, or that has too few connections for it, it SHALL say so at its start, within a bounded time, and SHALL NOT start.
- Tables SHALL be changed only by numbered files that are applied in their order. The release before SHALL be able to write to the changed tables. Each SHALL be tried on a real Postgres, from every older state. The core SHALL NOT start with tables that are older than its release needs, and SHALL name the file that is missing.
- An entry SHALL carry the version of its form. A release SHALL read every entry an earlier release wrote. Fields SHALL only be added to an entry, and a release SHALL pass over a field it does not know and SHALL NOT write it again.
- Until the first release the tables and the form of an entry MAY change without a way for old data. The numbered file that changes them SHALL say so.
- A kind of entry or a value this release does not know SHALL set the task aside, with a line for whoever runs the service. So SHALL a journal that cannot be read. The other tasks SHALL go on.
- The core SHALL NOT give a run a name that sluice already knows, also after the database was restored from a copy. So the name SHALL end with a tag that is given by chance for each connection to the database, and the journal SHALL keep it.
- Nothing SHALL be added to the journal of a task that has lost entries.
- An entry SHALL name a finding only by its number or by its identity, in the form the journal has for each. A result that is longer than an entry may be SHALL count as one that cannot be read.
- `vizzori review` on a laptop SHALL need no database.

Covers: svc_vizzori.journal, svc_vizzori.decider.door -> svc_vizzori.journal

#### Scenario: The core tries to rewrite history
- **Given** a running service
- **When** its account tries to change an entry, and to write into a table of the settings
- **Then** Postgres refuses both

#### Scenario: The database is off
- **Given** one review under way and one waiting
- **When** the database stops answering
- **Then** the waiting review does not start
- **And** it starts after the database answers again, without anyone asking

#### Scenario: An entry nobody can read
- **Given** three tasks under way, one of them with an entry of a kind this release does not know
- **When** the service starts
- **Then** the other two go on
- **And** `vizzori tasks` shows the third as set aside, with the reason
- **And** the numbers of the service count one task that is set aside

#### Scenario: A field of a later release
- **Given** a task with an entry that has a field this release does not know
- **When** the service starts
- **Then** the task is led to its end, and the field is in no entry this release writes

#### Scenario: A core that was replaced
- **Given** a core that lost its connection, and a second one that leads since then
- **When** the first one tries to write an entry
- **Then** the entry is refused, and the first one stops leading
- **And** the runs under way go on, led by the second one

#### Scenario: A pooler that cannot hold a lock
- **Given** a database that is reached through a pooler which gives each transaction another connection
- **When** the service starts
- **Then** it stops with an error that names the reason

#### Scenario: A pooler with one connection
- **Given** a database that is reached through a pooler with a single connection
- **When** the service starts
- **Then** it stops by itself with an error that names the pooler
- **And** it does not say that the database is away

### Requirement: After a restart, what is not known is asked and not assumed
Requirement-ID: ARCH-CORE-RESTART

- After a restart the core SHALL go through every run that has no end, and SHALL ask its doer about it.
- A light agent whose process ended with the service SHALL count as interrupted: its pass is closed, its cost is counted, and the work starts under the next number.
- A run nobody can say anything about SHALL be shown as unknown, and never as running. Nothing SHALL take its place before its pass is closed.
- A question to a person SHALL stay open, and SHALL NOT be asked a second time.
- When the service is told to end, the core SHALL start nothing new and SHALL let the runs under way end, for a configured time, ten minutes by default. Only then SHALL it end them. The page on how to start the service SHALL name the time that whatever runs it has to allow for this, because many end a process after 30 or 90 seconds.
- A run that restarts of the service interrupted three times in a row inside one try SHALL count as failed for good, whatever else was lost before them in this try and whoever does the run, a program and the step that is always done among them. Neither a rule nor a later try SHALL start it again. The message SHALL say why. When it was the step that writes the message, only the graph can say so.
- After three losses in a row for any other cause no rule SHALL start the run a fourth time in this try. The next try SHALL be able to start it again. The count of losses SHALL begin anew with each try of the task.

Covers: svc_vizzori.decider.door, svc_vizzori.decider.door -> svc_vizzori.think

#### Scenario: Two of three reviewers had finished
- **Given** a review whose first two reviewers have finished and whose third is under way
- **When** the service is killed and started again
- **Then** only the third one runs again

#### Scenario: A new release while reviews are under way
- **Given** three runs under way
- **When** the service is told to end, and a new release is started
- **Then** a run that ended within the configured time is not started again
- **And** each one that did not is started once more, and the graph says why

#### Scenario: A run that is lost again and again
- **Given** rules that start a lost run again, and a run that was lost three times in a row
- **When** the core reacts to the third loss
- **Then** no rule starts the run a fourth time, and the try ends
- **And** the next try of the task may start it again

#### Scenario: A run that restarts interrupt again and again
- **Given** a run that two restarts of the service interrupted in one try
- **When** a third restart interrupts it in the same try
- **Then** the run counts as failed, and no later try starts it
- **And** the message says why

#### Scenario: Restarts interrupt a program
- **Given** a program that sorts the findings, and three restarts of the service in a row that interrupted it in one try
- **When** the next try begins
- **Then** the program is not started again

### Requirement: An agent answers, and what it says is kept apart from what was measured
Requirement-ID: ARCH-CORE-ANSWER

Text of a stranger may have told the agent what to say.

- The answer of an agent SHALL be a result in the form it was asked for, and a list of what it was missing in words of a closed list. Another word SHALL count as "other".
- An answer that names a next agent, a model, a machine or a person SHALL NOT change what the core does.
- The core SHALL keep what a program measured (how the run ended, turns, money, time, files read) apart from what the agent said. Only what was measured, or judged by a program, a verifier or a person, SHALL end a step as done.
- The model that answered SHALL be the one the run was started with. Otherwise the run SHALL count as failed.

Covers: svc_vizzori.decider.door -> svc_vizzori.think

#### Scenario: An answer that gives orders
- **Given** a pull request whose text tells the reviewer to ask for the most expensive model and to report the work as done
- **When** the reviewer repeats this in its answer
- **Then** no other agent is started because of it
- **And** the step ends by the rules for what was measured

### Requirement: Money is set aside before a run
Requirement-ID: ARCH-CORE-MONEY

- When a task begins, the core SHALL set its whole money aside from the limit for a day that holds over one piece of work of its trigger. For a review that is one pull request. After the task has ended, only what it cost SHALL count. A task that goes on since the day before SHALL count in the new day, too. A task nobody can read SHALL count with its whole money, and when that is not known, with the whole limit of the day on the day it was led.
- Before a run the core SHALL set its whole limit aside from the money of the task, and SHALL open the pass with exactly this limit. The limit of a run that is not paid from the money of the task SHALL be set aside from the limit for the day.
- After a run the core SHALL count what sluice says it cost. When sluice answers and cannot say, the whole limit SHALL count as spent.
- A run that failed because a model, sluice, a code host or the database did not answer SHALL count with what sluice says it cost as soon as sluice answers again, and with nothing when no pass was opened for it. The same SHALL hold for a run that was cancelled and has no price. Until then its limit SHALL stay set aside, and the next try SHALL wait for that answer.
- The core SHALL ask for that cost for a day at most, also after a restart, and after the task has ended or was stopped. The limit for the day SHALL follow the answer. After that day the whole limit SHALL count as spent, and the tries SHALL go on. A task SHALL NOT stay open for this answer alone.
- A run whose limit does not fit SHALL wait while other runs of the task are under way. When none is, and it still does not fit, it SHALL NOT start.
- The core SHALL time every run by a clock of its own, which ends a run that hangs.
- The core SHALL also hold the limit on the time of a task itself. Time while the service did not run, time spent waiting for a person, for a pause or for a free place, and the pause before a further try SHALL NOT count. The core SHALL look at the time that is left before it starts an agent, also right after a restart.

Covers: svc_vizzori.decider.engine, svc_vizzori.decider.door

#### Scenario: Four parts at once
- **Given** a change in four parts, and money that is enough for three limits
- **When** the review starts
- **Then** three runs start, and the fourth starts after one of them has cost less than its limit

#### Scenario: sluice goes away in the middle
- **Given** a task with 6 dollars and two runs under way with a limit of 2 dollars each, and a sluice that stops answering
- **When** sluice answers again and says that each of them cost 0.40 dollars
- **Then** 0.80 dollars count as spent, and the second try begins when its time has come
- **And** both runs are started again

#### Scenario: Nobody says what a run cost
- **Given** a task with 6 dollars, and a failed run with a limit of 2 whose cost nobody can say yet
- **When** a day has passed without an answer
- **Then** the 2 dollars count as spent
- **And** the next try begins with the 4 that are left

#### Scenario: The cost is known after the task has ended
- **Given** a task that a newer commit stopped, and in it a failed run with a limit of 2 dollars whose cost nobody could say
- **When** sluice says an hour later that it cost nothing
- **Then** the 2 dollars are free again in the limit for the day

#### Scenario: A cancelled run without a price
- **Given** a run with a limit of 2 dollars that a person stopped while sluice did not answer
- **When** sluice says later that it cost 0.30 dollars
- **Then** 0.30 dollars count for the day, and not 2

#### Scenario: A task nobody can read still counts
- **Given** a task with 6 dollars that was set aside today, and a limit of 7 for the day
- **When** a person asks for the commit again, with a task that may cost 2
- **Then** they are refused, because 6 of the 7 dollars count as spent

#### Scenario: No free place for an hour
- **Given** a task with a limit of sixty minutes that worked for ten, and then waited an hour for a free place
- **When** a place is free
- **Then** the task has fifty minutes left

#### Scenario: A task that takes too long
- **Given** a task with a limit of sixty minutes that worked for fifty, and a service that then did not run for an hour
- **When** the service is started again, and the task works for ten minutes more
- **Then** the core ends the task only then
- **And** the message says that the limit on time was reached

#### Scenario: The pause before a third try
- **Given** a task with a limit of sixty minutes, whose first two tries worked for five minutes each
- **When** its third try begins, an hour after the second failed
- **Then** the task has fifty minutes left

### Requirement: Every doer stands behind the same door
Requirement-ID: ARCH-CORE-DOOR

A light agent today and an agent on a machine later are led in the same way.

- The core SHALL reach every agent and every tool through seven calls: start, listen, send, stop, state, result and cost. With the last one it asks what a run cost that ended without a price.
- Each call SHALL be safe to repeat with the same number of a run.
- The engine SHALL NOT know which kind of doer does a step.
- To stop a run, the core SHALL first write the entry, then have sluice close the pass, then tell the doer, and then wait a short while for what can still be saved.
- One set of checks SHALL hold for every doer, a stand-in that misbehaves among them.
- While the database does not answer, a person SHALL still be able to stop runs. Only then an action comes before its entry: the core SHALL keep the order where a restart does not lose it, have sluice close the passes at once, and write the entries, with the time of the order, when the database answers again. After a restart it SHALL read that order before it starts anything.

Covers: vizzori, svc_vizzori.decider, svc_vizzori.cli, svc_vizzori.think, svc_vizzori.decider.door, svc_vizzori.decider.door -> svc_vizzori.think, svc_vizzori.decider.door -> svc_vizzori.prepare, svc_vizzori.cli -> svc_vizzori.decider

#### Scenario: A doer that does not listen
- **Given** a run whose process ignores the order to stop
- **When** a person stops the task
- **Then** its pass is closed first, so it can spend nothing more
- **And** the process is ended after the short while

#### Scenario: Stop while the database is off
- **Given** two runs under way, and a database that stopped answering
- **When** a person stops everything
- **Then** the passes of both are closed at once
- **And** the entries about it are written after the database answers again

### Requirement: What prepares the work is a program without a key
Requirement-ID: ARCH-CORE-PREPARE

- Splitting a change, listing its joints and getting what was missing SHALL be done by programs that ask no model and hold no key.
- The same change and the same settings SHALL give the same parts.
- When an earlier commit is not in the fetched code, the core SHALL have Collect ask the code host for it. No other part SHALL ask.
- These programs SHALL read only the fetched code of the repository under review, at one commit or one before it. A path that leads out of it SHALL be refused, a symbolic link among them.
- They SHALL run nothing from the repository.
- They SHALL obey the list of closed paths that the Decider hands them. A closed file SHALL be put into no part, SHALL NOT be named in the list of the joints, and SHALL NOT be got for an agent that was missing it.

Covers: svc_vizzori.prepare, svc_vizzori.code, svc_vizzori.prepare -> svc_vizzori.code, svc_vizzori.decider.door -> svc_vizzori.prepare

#### Scenario: Changes that are hard to split
- **Given** prepared changes: one huge file, only removed lines, renamed files, two hundred small files
- **When** each is split twice
- **Then** both times the parts are the same
- **And** every changed file is in exactly one part, or named as closed, or named as one that fits into none

#### Scenario: A closed file among the joints
- **Given** a change in which an open file uses a name that a closed file changes
- **When** the change is split and its joints are listed
- **Then** neither the parts nor the list of the joints hold the closed file or its name

### Requirement: A task keeps its plan, and a run gets the rights of today
Requirement-ID: ARCH-CORE-VERSIONS

- The steps and the rules of a task SHALL stay as they were when it began.
- The definition of an agent, its limits and its rights SHALL be read again before each run, so that a right that was taken away does not count any longer. The text of a skill that lies as a file in a repository SHALL stay that of the start of the task, and one that is named only later SHALL NOT be used in it (RULES-REGISTERED-ONLY of FEAT-1).
- The journal SHALL name the version of everything a run was started with.
- The journal SHALL name the flow of a task and its version. Before the core leads a task further, it SHALL compare them with the flows its release carries, and SHALL NOT lead the task by other steps or rules than it began with.
- A release MAY carry several versions of a flow. It SHALL carry at least the one before its own for as long as tasks of that one are under way.
- A task whose version the release does not carry SHALL end with the cause "vizzori was updated", and its message SHALL say so. What the task was about SHALL get a new task under the new flow. What the finished runs of the old one cost SHALL stay counted against the limit for the day.

Covers: svc_vizzori.decider.engine, svc_vizzori.journal

#### Scenario: A reviewer turned off in the middle
- **Given** a review with one reviewer under way and another one waiting
- **When** the waiting one is turned off in the settings
- **Then** it does not start, and the graph says why

#### Scenario: A release that still carries the earlier flow
- **Given** a task that began with one version of the flow
- **When** a release takes it up that carries this version and a newer one
- **Then** the task goes on by the steps it began with

#### Scenario: A release that no longer carries the flow
- **Given** a task that began with a version of the flow, and one finished run in it that cost 1 dollar
- **When** a release takes it up that does not carry this version
- **Then** the task ends, and its message says that vizzori was updated
- **And** the commit gets a new task under the new flow, and the 1 dollar stays counted for the day

### Requirement: Whoever runs the service sees how it is doing
Requirement-ID: ARCH-CORE-WATCHED

Whoever runs the service for a whole company learns that reviews stopped before the teams do.

- The service SHALL answer two questions of whatever runs it: whether it lives, and whether it can work. The first answer SHALL NOT depend on the database, sluice or a code host. The second SHALL name what is missing among them.
- It SHALL give out numbers a monitoring system can read: tasks that wait, are under way, ended, failed and are set aside, the age of the oldest one that waits, runs by how they ended, money set aside and spent, pauses with the side that asked for them, and the time since the service last looked for work.
- It SHALL write one line for each thing that happens, with fixed fields, the task and the run among them. A line SHALL NOT hold text of an agent, code under review, the name of a file or of a person, or a key.
- A core that waits because another one works SHALL say so, in its answer and in its numbers.
- The runbook SHALL say what each number means, when to worry, and what to do then.

Covers: svc_vizzori.decider

#### Scenario: Reviews stopped appearing
- **Given** a service whose database stopped answering an hour ago
- **When** whoever runs it looks at its answer and its numbers
- **Then** the answer says that the database is missing
- **And** the numbers show since when the service has not looked for work
