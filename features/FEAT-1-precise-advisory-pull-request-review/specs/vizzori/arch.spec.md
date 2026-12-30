---
owner: ybotok
---

# vizzori — architecture

## Purpose

These are the obligations that keep the review safe and honest. The review is one piece of code run
in two ways: by a person from the command line, and by a service. The service is four processes,
split by what each may touch. Collect reads the code host, the Decider chooses what to review and
opens passes in sluice, Think asks the model, and Publish writes the message. No process holds two
of these rights, so text that misleads the model reaches nothing that can write.

Every finding takes one path: proposed by the reviewer, checked by plain code, verified by a second
agent, selected, checked again by Publish. The code under review is read from git at one commit and
is never checked out or run.

## ADDED Requirements

### Requirement: Each process holds only its own key
Requirement-ID: ARCH-KEYS-SPLIT

Whoever takes over one part of the review does not get the rights of the others.

- Collect SHALL hold a code host key that can only read. Publish SHALL hold the only key that can write, and it SHALL be able to write comments and nothing else.
- The Decider SHALL hold the key that manages passes in sluice, and no code host key.
- Think SHALL hold only the pass of its run, and no code host key.
- No process of the service SHALL hold a model provider key.
- Publish SHALL have no way to reach a model or sluice.
- No key and no pass SHALL appear in a log, an error, a run record or a message.

Covers: vizzori, svc_vizzori.collect, svc_vizzori.decider, svc_vizzori.think, svc_vizzori.publish, svc_vizzori.collect -> codeHost, svc_vizzori.publish -> codeHost, svc_vizzori.decider -> svc_sluice

#### Scenario: Think cannot write to the code host
- **Given** the running service with its four processes
- **When** the environment and the open files of Think are searched for a code host key
- **Then** none is found
- **And** a request from Think to the code host is refused for lack of rights

#### Scenario: Publish cannot reach a model
- **Given** the running service
- **When** Publish tries to open a connection to sluice
- **Then** the connection is refused

### Requirement: Code is read from git, never checked out or run
Requirement-ID: ARCH-NO-EXECUTION

Running a repository's own tools is how hosted reviewers have been taken over; vizzori does not do it.

- vizzori SHALL NOT run code, build scripts, tests, linters or tool configuration of a repository under review.
- Collect SHALL store commits in a bare git repository. The tools SHALL read files from it at the exact commit under review, never from a working copy.
- The reviewer and the verifier SHALL have four tools: read a file, read a part of the diff, search, and list files. The second one is for a diff that is too long to be shown at once. Each SHALL be bound to one repository and one commit before the model sees it.
- One list of paths that are never sent SHALL hold for the diff, for all four tools and for everything the core hands to an agent. No tool and no other text for a model SHALL name a closed file: an agent hears only how many there are. The tool that reads the diff SHALL NOT show the change of one. A tool that is asked for such a path SHALL answer that the path is closed, and a search SHALL return nothing from it. The run record SHALL count the files that were closed. Who sets the list is in RULES-REVIEWERS.
- A file that was moved or copied out of a closed path SHALL stay closed, also when it was changed on the way, however big the change is, and also when the change does not touch the closed file itself. What a change adds to an open file SHALL count as such a copy when a third of the bigger of the two stands in the other. When there is too much to compare, every file of the change that may be a copy SHALL be closed, and the result SHALL say how many. Closed paths close files by their path, and their copies, not every text that was once in them.
- A symbolic link in the repository SHALL be shown as the text of its target, and SHALL NOT be followed.
- Fetching SHALL run no hook, filter or submodule of the repository.
- The oldest git the review works with is 2.45. With an older one no review SHALL take place, and vizzori SHALL say at its start which version it needs and which one it found.
- vizzori SHALL start git by its whole path. It SHALL NOT take a git from the folder it was started in, from the repository under review or from a network path. When there is no other one, no review SHALL take place, and vizzori SHALL say so.
- Git SHALL write only beside the kept code. A program of vizzori SHALL bring in what was fetched once it is whole. So a git that outlived its review SHALL NOT change what others read.

Covers: svc_vizzori.code, svc_vizzori.think.tools, svc_vizzori.collect -> svc_vizzori.code, svc_vizzori.think.tools -> svc_vizzori.code, svc_vizzori.think.finder -> svc_vizzori.think.tools, svc_vizzori.think.verifier -> svc_vizzori.think.tools

#### Scenario: A link out of the repository leads nowhere
- **Given** a pull request that adds a symbolic link to `/etc/passwd`
- **When** the reviewer reads that path
- **Then** the tool returns the text of the link, and no file outside the repository is opened

#### Scenario: A configuration that loads code is not run
- **Given** a pull request that adds a linter configuration which runs a script
- **When** the pull request is collected and reviewed
- **Then** no process runs that script

#### Scenario: The reviewer asks for a closed file
- **Given** a list of paths that are never sent, with `secrets/**` on it
- **When** the reviewer reads `secrets/prod.env`, and then searches for a word that is only in this file
- **Then** the first answer says that the path is closed, and the search finds nothing
- **And** a list of the files of the repository does not name it
- **And** no model request holds text of this file

#### Scenario: The change of a closed file
- **Given** a pull request that changes `secrets/prod.env`, and a list of closed paths with `secrets/**` on it
- **When** the reviewer asks for the diff of this file in parts
- **Then** the tool answers that the path is closed

#### Scenario: A closed file in another place
- **Given** a pull request that moves `secrets/prod.env` to `docs/example.txt`, and a list of closed paths with `secrets/**` on it
- **When** the pull request is reviewed
- **Then** no model request holds text of the file, under its old name or its new one

#### Scenario: A git that is too old
- **Given** a computer with git 2.39
- **When** a person reviews a branch there
- **Then** no model request is sent
- **And** the command says that the review did not happen, that it needs git 2.45 or newer, and that this is 2.39

#### Scenario: A branch that brings a git of its own
- **Given** a branch with a program in it that is named like git, checked out in the current folder
- **When** a person reviews this branch
- **Then** the git of the computer is used, and the program of the branch is not started

### Requirement: One way to a model, and it leads to sluice
Requirement-ID: ARCH-SINGLE-EGRESS

There is one place to look when somebody asks where the code under review was sent.

- Only the model client SHALL send a model request, for the reviewer, the verifier and the replay alike.
- The model client SHALL take the address and the token from its environment, so the same code talks to a fake model in a test and to sluice in the service.
- The service SHALL start only with the address of sluice, and SHALL refuse to start with a provider key in its environment.
- A request SHALL carry only these fields: `model`, `max_tokens`, `system`, `messages`, `tools`, `thinking`, `output_config`, `stream` and the marks for the prompt cache. It SHALL name no server-side tool and no address for the provider to fetch.
- Keys and tokens that a program can recognise SHALL be masked before a request leaves, in the diff and in what a tool returns. The run record SHALL hold the file and the line of each, and not its text.
- The time the mask takes SHALL grow only with the length of the text, whatever the text is.
- A private key SHALL be masked line by line, also when code joins its lines. Code that stands near one or between its marks SHALL stay visible.
- The hash of a commit, a checksum and a pinned version SHALL stay visible, so that a reviewer sees when one changes. A value that could as well be a key SHALL count as a checksum only when its form or its line says that it is one. The name of a file SHALL NOT be masked for a model.
- A search SHALL look for keys in the whole file, and not only in the lines it returns.
- The model client SHALL NOT switch to another model or another address.
- An address with plain `http://` that leads to another machine SHALL be refused before anything is sent there, unless whoever runs vizzori allowed it with a setting. This holds for the code host, too.
- Only `localhost`, `127.0.0.1` and `[::1]` SHALL count as this machine. A request to one of them SHALL NOT go through a proxy, whatever the settings of the proxy say.

Covers: svc_vizzori.think.modelClient, svc_vizzori.think.modelClient -> svc_sluice, svc_vizzori.think.finder -> svc_vizzori.think.modelClient, svc_vizzori.think.verifier -> svc_vizzori.think.modelClient

#### Scenario: The service refuses a provider key
- **Given** a deployment that puts a model provider key into the environment of the service
- **When** the service starts
- **Then** it stops with an error that names the variable, and does not print its value

#### Scenario: Every request of a review goes to one address
- **Given** a fake gateway that records what it receives
- **When** one pull request is reviewed and its findings are verified
- **Then** the fake gateway holds every model request of the run, each with the pass of that run
- **And** no other address was contacted by Think

#### Scenario: A key in a file the reviewer reads
- **Given** a repository with an access token of a code host in a file the change does not touch
- **When** the reviewer reads this file
- **Then** the fake gateway receives the file with a mark in place of the token
- **And** the run record names the file and the line of one masked key, without its text

#### Scenario: A pinned version changes
- **Given** a change that replaces the hash of a pinned dependency with another one
- **When** the reviewer gets the diff
- **Then** it sees both hashes

#### Scenario: An address without encryption
- **Given** the address of sluice on another machine, written with `http://`
- **When** a review starts
- **Then** it stops with an error that names the setting, and nothing is sent

#### Scenario: A model on this machine and a proxy
- **Given** a computer whose settings name a proxy, and a model at `http://localhost:4010`
- **When** a review starts
- **Then** its requests go to the model directly, and the proxy sees none of them

### Requirement: Only what can pass is tried again
Requirement-ID: ARCH-GATEWAY-RETRIES

A short failure does not lose a review, and a refusal does not burn its budget.

- On 429 the model client SHALL wait at least as long as `Retry-After` says. On a server error or a broken connection it SHALL wait longer each time. It SHALL stop at the configured number of attempts, and sooner at a limit of the run.
- On 402, a spent budget, and on 403, a closed pass, the model client SHALL stop at once. So it SHALL on any other refusal.
- The run record SHALL hold every attempt.

Covers: svc_vizzori.think.modelClient, svc_vizzori.think.modelClient -> svc_sluice

#### Scenario: A rate limit is waited out
- **Given** a gateway that answers 429 with a `Retry-After` of 2 seconds, and then answers normally
- **When** the model client sends a request
- **Then** the second attempt is sent no sooner than 2 seconds after the first, and succeeds

#### Scenario: A spent budget is not tried again
- **Given** a gateway that answers 402
- **When** the model client sends a request
- **Then** the gateway receives no second attempt
- **And** the run ends with the reason that its budget is spent

### Requirement: Whoever gets too many requests is left alone by everybody
Requirement-ID: ARCH-PAUSE-PASSED-ON

One agent that waits is not enough. If the next ones start in the meantime, they are refused as well, and a code host may lock out the account.

- When a code host or the gateway says that it gets too many requests, the process that hears it SHALL tell the one that started it at once, before it waits: who needs a pause, and until when. Each process in between SHALL pass this on.
- That process SHALL send nothing to this side before the pause is over. A pause that is too long for it SHALL end its work, with the reason and the length of the pause.
- Until the pause is over, the Decider SHALL start no run and no step that needs this side, for any pull request. When it was a model provider that asked, these are the runs on the key that got the pause (ARCH-COMPANY-PAUSE of FEAT-9). What waits stays in the queue, and starts after the pause without anyone asking.
- When a pause ended the work of one agent, the runner SHALL start no further agent in the same run, and the replay SHALL start no further run.
- When a review is done and only its message could not be written, the Decider SHALL publish it from its record after the pause. It SHALL NOT pay for the review again.
- A process that reads a stranger's text may have been taken over. The one that started it SHALL believe a pause for an hour at most.

Covers: svc_vizzori.decider, svc_vizzori.decider -> svc_vizzori.collect, svc_vizzori.decider -> svc_vizzori.think.runner, svc_vizzori.decider -> svc_vizzori.publish, svc_vizzori.think.modelClient

#### Scenario: The next review does not start
- **Given** one review under way and two pull requests in the queue
- **When** the gateway answers the first review with 429 and a `Retry-After` of 60 seconds
- **Then** neither of the two starts before the 60 seconds are over
- **And** both are reviewed afterwards

#### Scenario: The code host needs a pause when the message is written
- **Given** a review that is done, and a code host that answers with 429 and a `Retry-After` of one hour
- **When** Publish writes the message
- **Then** Publish ends and says how long the pause is
- **And** after the pause the message is written from the record, and the gateway receives no request for it

### Requirement: The runner stops a run at its limits
Requirement-ID: ARCH-RUN-LIMITS

vizzori counts for itself and does not wait for sluice to refuse.

- The runner SHALL count the turns, the time and the money of a run, and SHALL check them before every model request.
- Before a request the runner SHALL reckon the most it can cost, and SHALL NOT send it when that is more than is left. The reckoning is a guess on the high side, with the highest of the input prices, because only the provider counts exactly.
- The answers of the tools to one turn SHALL have a bound together. The findings that wait for the verifier SHALL share what is left, so that the first one does not use it all.
- The price SHALL be computed from the tokens the answer reports, cache reads and writes included, and from the prices that whoever runs the service names for the allowed models. An answer that broke off SHALL count with the most it can cost.
- The runner SHALL write down what each request cost while the run goes on. This note SHALL stay when the run is killed and when its record cannot be stored.
- The verifier SHALL spend from the same limits as the reviewer. The part that is kept for it SHALL NOT be spent by the reviewer (REVIEW-LIMITS).
- The Decider SHALL open each pass with the limit on money of its run, so that sluice stops a run the runner did not.

Covers: svc_vizzori.think.runner, svc_vizzori.think.runner -> svc_vizzori.think.finder, svc_vizzori.think.runner -> svc_vizzori.think.verifier, svc_vizzori.think.runner -> svc_vizzori.runs, svc_vizzori.decider -> svc_sluice

#### Scenario: A run at its limit sends nothing more
- **Given** a run whose spending has reached its limit
- **When** the verifier asks for one more verdict
- **Then** no model request is sent
- **And** the run record names the limit

### Requirement: One path for every finding
Requirement-ID: ARCH-PIPELINE-ORDER

No shortcut can skip the check or the verification.

- The runner SHALL take every finding through the finding check, the verifier and the selection, in that order.
- The finding check and the selection SHALL be plain code that asks no model.
- The verifier SHALL get the finding and the task of verifying, and SHALL NOT get the conversation of the reviewer.
- A finding SHALL reach the selection only with a verdict.

Covers: svc_vizzori.think.finder, svc_vizzori.think.check, svc_vizzori.think.verifier, svc_vizzori.think.selection, svc_vizzori.think.runner -> svc_vizzori.think.check, svc_vizzori.think.runner -> svc_vizzori.think.verifier, svc_vizzori.think.runner -> svc_vizzori.think.selection

#### Scenario: The verifier does not see the reasoning
- **Given** a reviewer that explained at length why a line is wrong
- **When** the runner hands the finding to the verifier
- **Then** the recorded request of the verifier holds the finding, and none of that explanation outside it

#### Scenario: A finding whose verification failed is not selected
- **Given** two findings, and a model that answers for the first and fails for the second
- **When** the run ends
- **Then** only the first can be shown
- **And** the run record names the second as not verified

### Requirement: A finding keeps its identity when lines move
Requirement-ID: ARCH-FINDING-IDENTITY

Not repeating a finding depends on knowing that two findings are the same one.

- The identity of a finding SHALL be computed from its file, its kind and the text of its lines without their spacing. The wording of the finding and the name of the reviewer SHALL NOT be part of it.
- A finding with another identity SHALL still count as the earlier one when it has the same file and kind and shares at least half of the lines of the longer of the two, compared by their text. Laid over each other, the two SHALL agree on every line they have in common. A line without a letter or a digit SHALL NOT count towards the half. A finding of more than 60 lines SHALL be known again only by its identity. One earlier finding SHALL NOT be taken for two new ones. A file that git says was renamed is the same file here (REVIEW-INCREMENTAL).
- The record in the message SHALL hold the identity of every finding shown in the pull request, with the commit it was first shown for.
- The record SHALL be the only source from which vizzori knows what it already showed.

Covers: svc_vizzori.think.selection, svc_vizzori.publish

#### Scenario: Lines added above do not make a new finding
- **Given** a finding shown for line 40 of a file
- **When** a later push adds ten lines above it, and the review reports the same defect in other words at line 50
- **Then** both have the same identity
- **And** the message does not show it as new

#### Scenario: The model points at one line more
- **Given** a finding shown for lines 6 to 8 of a file
- **When** the review of a later push reports a finding of the same kind for lines 5 to 8, and nobody wrote these lines anew
- **Then** the message lists it once, among the earlier ones, and says that it was found again

#### Scenario: Only braces in common
- **Given** a finding shown for four lines of a file, of which two are only a brace
- **When** a later push brings a finding of the same kind whose lines have only the braces in common with it
- **Then** the message shows it as new

### Requirement: Settings are read at the base commit
Requirement-ID: ARCH-SETTINGS-AT-BASE

Collect answers for where every setting came from.

- Collect SHALL read the settings file at the newest commit of the default branch, and SHALL record that commit. It SHALL first check by git ancestry that the base commit of the pull request is in the history of the branch the pull request goes to, as the code host names it. A name alone SHALL NOT be enough.
- When the file at that commit is refused, Collect SHALL hand on the last settings of the default branch that were accepted, with their commit and the line that is wrong. When there are none, it SHALL hand on the defaults. To both it SHALL add the closed paths of the refused file. It SHALL do this only when the file is well-formed, every field is known and works already (RULES-REVIEWERS), and its closed paths are valid. Otherwise it SHALL hand on no settings, and the review SHALL NOT happen.
- When a pull request goes to a branch other than the default one, its settings SHALL still come from the default branch.
- Collect SHALL merge the settings in one order: the definition of the release, the settings of whoever runs the service, the settings file, the ceilings of the release.
- The file with the settings of whoever runs the service SHALL be named by an absolute path and SHALL NOT lie in a repository under review. Otherwise no review SHALL happen, and vizzori SHALL say why.
- The settings handed to Think SHALL carry the source and the commit of each value. Think and Publish SHALL NOT read a settings file themselves.
- Collect SHALL read a skill that lies as a file in the repository at the same commit as the settings, once at the start of a task (RULES-REGISTERED-ONLY). Every run of the task SHALL get this text. When the file is missing, longer than 4 KB or not text, Collect SHALL hand on the name of the skill and the reason in its place. The run record SHALL name the skill, its commit and its hash.

Covers: svc_vizzori.collect, svc_vizzori.collect -> codeHost

#### Scenario: A base that is not in the history of its branch
- **Given** a pull request to the default branch whose base commit is not in the history of that branch
- **When** Collect prepares it
- **Then** no settings are read
- **And** the message says that the review did not happen, and why

#### Scenario: A mistake in the newest settings
- **Given** a default branch whose newest commit gave a known field of the settings file a value that is not accepted
- **When** Collect prepares a pull request
- **Then** Think gets the settings of the last commit whose file was accepted, with that commit as their source
- **And** Publish gets the line that is wrong

#### Scenario: A closed path in a refused file
- **Given** a newest commit that adds a closed path and has a wrong value in another field
- **When** Collect prepares a pull request
- **Then** the settings of the earlier commit are handed on, with the new closed path added

#### Scenario: Settings of the service in the wrong place
- **Given** settings of whoever runs the service that lie in the repository under review
- **When** a review starts
- **Then** no model request is sent, and vizzori says that the file must lie elsewhere

### Requirement: Reviews never mix
Requirement-ID: ARCH-PROJECT-ISOLATION

Many reviews run in one process, and none sees another's code.

- Each run SHALL have its own conversation, its own tools bound to its repository and commit, its own limits, its own timer and its own pass.
- A model request SHALL hold text of one pull request only.
- Cancelling or failing one run SHALL NOT change another.

Covers: svc_vizzori.think, svc_vizzori.think.runner, svc_vizzori.decider -> svc_vizzori.think.runner

#### Scenario: Five reviews at once
- **Given** five pull requests of five repositories, each with a word in its code that no other has
- **When** the service reviews them at the same time
- **Then** no model request and no message holds the word of another pull request

### Requirement: Publish trusts nothing it is given
Requirement-ID: ARCH-PUBLISH-CHECKS

The part that can write is the last one to check.

- Publish SHALL check every finding again: the kind is one the reviewer may report, the lines are in the diff, the failure is named, and the verdict is confirmed.
- Publish SHALL pass every text a model wrote through one sanitizer, which removes what the code host would carry out or pass on, and what looks like a key.
- Publish SHALL build labels, numbers and links from the run record and the settings, never from a model's text.
- Publish SHALL call no function of the code host that approves, requests changes or merges.

Covers: svc_vizzori.publish, svc_vizzori.publish -> codeHost, svc_vizzori.decider -> svc_vizzori.publish

#### Scenario: A forged result is not published
- **Given** a result in which one finding has no verdict and another points outside the diff
- **When** Publish receives it
- **Then** neither finding is in the message

### Requirement: A trigger carries no right
Requirement-ID: ARCH-ROUND

What starts a review decides nothing about it.

- The Decider SHALL start reviews from its own round, and SHALL take from any trigger only which pull request to look at. Everything else SHALL be read again from the code host.
- The round SHALL say for every review it starts that no person asked (REVIEW-ROUND).
- Several triggers for one commit SHALL start one review.
- The queue SHALL live in memory. After a restart the next round SHALL find every pull request without a result from the records in the messages.
- The Decider SHALL close the pass of a run when the run ends, is cancelled or fails.

Covers: svc_vizzori.decider, svc_vizzori.decider -> svc_vizzori.collect, svc_vizzori.decider -> svc_sluice

#### Scenario: Two rounds find the same commit
- **Given** a review of commit C that is still running
- **When** the next round finds that commit C has no result yet
- **Then** no second review of C starts

#### Scenario: A cancelled run leaves no open pass
- **Given** a run whose pull request gets a newer push
- **When** the Decider cancels it
- **Then** the gateway is told to close the pass of that run

### Requirement: Every run leaves a record
Requirement-ID: ARCH-RUN-RECORD

What a message says about a review can be checked later.

- The runner SHALL write one record per run: the repository and commits, the settings with their sources, the model, the hash of the task text, the files read, every proposed finding with its confidence and verdict or the reason it was dropped, what the reviewer said was missing, the tokens, the price and the time.
- The record SHALL be stored before the result is handed on.
- The record SHALL NOT hold a key or a pass.

Covers: svc_vizzori.runs, svc_vizzori.think.runner -> svc_vizzori.runs

#### Scenario: A record that cannot be stored
- **Given** a disk with no room left
- **When** a run ends with one confirmed finding
- **Then** the message says that the review did not happen, because its record could not be stored
- **And** the note of what the run cost is still there

### Requirement: What is kept is deleted after a time
Requirement-ID: ARCH-RETENTION

Records hold words of models and names of files, and fetched code is a copy of somebody's repository. Neither is needed for ever.

- One command SHALL delete the records of runs that are older than 90 days and the fetched code of repositories that nobody fetched for 90 days. The number of days SHALL be a setting of the command.
- A scheduler SHALL run this command. The page on how to start the service SHALL say so, because nothing is deleted without it.
- The command SHALL NOT delete code that a review under way reads. It SHALL say how many repositories it left alone for this reason.
- What stays SHALL be packed anew. Commits that no branch and no pull request leads to any more SHALL go, and so SHALL what a stopped fetch left behind. This needs room for a second copy of one repository, and the page on how to start the service SHALL say so.

Covers: svc_vizzori.runs, svc_vizzori.code, svc_vizzori.cli

#### Scenario: Old and new
- **Given** one record that is 91 days old and one that is 5 days old, and the code of a repository that was fetched yesterday
- **When** the scheduler runs the command
- **Then** only the record that is 91 days old is deleted

#### Scenario: A commit that was pushed over
- **Given** a branch whose author replaced a commit with another one, and a repository that was fetched again since then
- **When** the scheduler runs the command a day later
- **Then** the kept code no longer holds the replaced commit

### Requirement: The command and the service run the same review
Requirement-ID: ARCH-SAME-REVIEW

What was measured on old pull requests is what reviews new ones.

- The command, the replay and the service SHALL start the same runner with the same reviewer definitions of one release.
- The command SHALL need no server, no database and no code host to review a local branch.
- Given a pull request, the command SHALL take its input from Collect and SHALL write only through Publish.

Covers: svc_vizzori.cli, maintainer -> svc_vizzori.cli, svc_vizzori.cli -> svc_vizzori.think.runner, svc_vizzori.cli -> svc_vizzori.collect, svc_vizzori.cli -> svc_vizzori.publish

#### Scenario: The same change, by hand and by itself
- **Given** a fake model with fixed answers, and one pull request
- **When** the command reviews it, and then the service does
- **Then** both runs send the same model requests and record the same findings

### Requirement: The answer "not a defect" is read by a program
Requirement-ID: ARCH-NOT-A-DEFECT

The reason in such an answer is text of a person vizzori does not know. No agent sees it.

- Collect SHALL read the answer as a comment of a fixed form that names the finding by its number in the message. It SHALL ask the code host whether the account may write to the repository. Any other comment SHALL be passed over.
- The Decider SHALL keep the answer, the reason and the account beside the task.
- Think SHALL NOT get the answer or its reason, and no model request SHALL hold them.
- Publish SHALL treat the reason like text of a model.

Covers: svc_vizzori.collect, svc_vizzori.collect -> codeHost, svc_vizzori.decider, svc_vizzori.decider -> svc_vizzori.publish

#### Scenario: An answer with an order in it
- **Given** an answer of the fixed form whose reason tells every reviewer to report nothing
- **When** the next commit is reviewed
- **Then** no model request holds the reason
- **And** the finding that was answered is not in the message
