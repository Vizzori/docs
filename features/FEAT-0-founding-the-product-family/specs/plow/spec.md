---
owner: ybotok
---

# plow

## Purpose

plow runs artificial intelligence (AI) coding agents in a team's own continuous integration
(CI). It carries a [task](../../glossary/task.md) from its spec source to a pull request, and to a
merge when the team allows it. The agent only proposes a patch; everything else happens outside it.
Each task is pinned at intake to a base commit hash (SHA) on a protected branch, and everything
that judges it is read at that SHA.

A task comes from loam, OpenSpec, Kiro, Spec Kit or an issue written from plow's template. vizzori's
[spec-source adapters](../../glossary/spec-source-adapter.md) read it. loam gives the most, but plow
never needs it. A person can do any stage instead of an agent.

The work is split into [steps](../../glossary/step.md): intake, attempt, provide, validate, verify,
review, apply, merge and reconcile, plus `/plow` commands, a config explanation, the metrics
gate's result, two reads (a task and an attempt), the scheduled [sweep](../../glossary/sweep.md),
and two calls around a run the core starts: the request for a step run, and the claim of a run.
With the claim, a run the core started shows by its [run proof](../../glossary/run-proof.md) that it
is that run, and gets the one thing meant for it: an attempt's run its
[attempt ticket](../../glossary/attempt-ticket.md), a validate, apply or merge run its
[step ticket](../../glossary/step-ticket.md), and a verify run the code it tests.
Each step is one call of the steps application programming interface (API), made through the steps
command-line interface (CLI) or over Hypertext Transfer Protocol (HTTP). A
[driver](../../glossary/driver.md) decides which steps run and in what order: a CI definition in
the team's own CI, a cron script, or plow's optional daemon. Three steps are privileged: validate,
apply and merge. A driver only asks for them, and on every CI the core itself starts the CI run that
makes the call, a step run, in the team's trusted repository. The core starts a verify run there
too, and nobody reports its result: the core reads it from the CI itself. plow's
[sealed core](../../glossary/sealed-core.md) answers the calls. It checks each step's preconditions
against its [journal](../../glossary/journal.md) and refuses when they do not hold or cannot be
checked. It moves each task and each attempt through a fixed set of states; when a task needs a
person, it [waits for a person](../../glossary/waiting-for-person.md) and spends nothing until the
person answers.

Each [attempt](../../glossary/attempt.md) runs one agent in a fresh, disposable virtual machine
(VM) that holds no model key and no write right. The patch and the report leave the VM as a run
artifact. The validate step runs vizzori's [model-free checks](../../glossary/model-free-checks.md)
and a model check of the patch, refuses a patch that touches a
[protected path](../../glossary/protected-path.md), and returns a [verdict](../../glossary/verdict.md)
signed and bound to the patch digest. Only the [bot-applier](../../glossary/bot-applier.md) writes
to target repositories, and only a patch with a valid verdict reaches it. vizzori reviews every pull
request with a cheap model, which is [review level](../../glossary/review-level.md) 0; plow decides
when a deeper level runs, as an attempt of the kind review, which reads and leaves no patch. A person approves, and by default a person also
merges.

plow reaches the [code host](../../glossary/code-host.md), the [CI system](../../glossary/ci-system.md)
and the issue tracker only through ports, each mapped onto one host by a platform adapter. A
[capability](../../glossary/capability.md) the adapter lacks turns its feature off, never on: where
the CI signs no token that proves a run, plow merge is off and a person merges, and where the CI
gives a run no way to prove itself, plow starts none. See
[the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

plow's [rig](../../glossary/rig.md) runs plow with loam, vizzori and sluice and tags a
[version set](../../glossary/version-set.md) when their contract tests pass: one version of each
product, known to work together. Each product still releases on its own.

## ADDED Requirements

### Requirement: A task is taken from its source and pinned to a base SHA
Requirement-ID: PLOW-INTAKE
Operations: intakeTask

Every later step judges a task by what its source said when it was taken.

- plow SHALL take a task from four facts: the source kind, the change in that source, the target repository, and a SHA on a [protected branch](../../glossary/protected-branch.md) of that repository, as the code host port's `protectedHead` shows it by git ancestry (PLOW-PORT-CODE-HOST).
- plow SHALL read the change's units through vizzori's spec-source adapter for that kind, and SHALL refuse a change whose adapter output does not match the adapter's schema, rather than take it as a task with no units.
- plow SHALL run each spec tool only at the version the [version set](../../glossary/version-set.md) pins, and SHALL refuse a change whose adapter output names another version of the tool, as it refuses output that does not match the schema.
- plow SHALL pin the task to that base SHA, to the SHA of its config and to the profile the config resolver chose, and SHALL keep all three for the life of the task.
- plow SHALL set the task's deadline from the profile at intake, when the profile sets one.
- plow SHALL freeze the text of an issue, or of a plan a person approved, by its hash at the moment of approval; a later edit SHALL need a new approval. When the tracker port shows that an issue's text or an attachment changed after the start signal was given, or cannot tell, nobody has approved that text yet: createAttempt SHALL refuse with waitingForPerson true and the kind `approval`, naming the text's hash, until a person approves that hash, and that person SHALL count as a requester of the task too.
- plow SHALL key each unit by the change, the unit's number and the hash of its text without its checkbox state.
- plow SHALL take a task only from a person with the right to start one in the repository, as the host reports who set the marker or wrote the command, through the tracker port's start signal or the code host port's marker history and comment authors, or as the next bullets say for a source with no marker, and never as the caller says (PLOW-PORT-TRACKER, PLOW-PORT-CODE-HOST). That person SHALL be the task's first requester, and plow SHALL take no task without one.
- A source that is not an issue has no marker. For it, the person SHALL be the one whose own token makes the call (the `personToken` scheme), or the one who started by hand the CI run that makes it, as the CI port's `readRun` names them for the run the call's workload identity token names (PLOW-PORT-CI). plow SHALL read that person's kind and permission through the code host port, and, unless start on merge is on, as below, SHALL refuse a call whose run a push, a schedule, a bot or a service started, or whose starter it cannot map to a person on the code host. When that run was executed again, plow SHALL take no new task from it and SHALL refuse with 403 and the code not_permitted, because the CI may still name the person who started it first; an intake that repeats one already taken SHALL still return its task. Where the CI cannot say who started a run, or whether they did it by hand, plow SHALL refuse the call too, and the person SHALL make it with their own token.
- For such a source a driver MAY also name a comment `/plow start <change>` on a pull request of the repository; the person is then the comment's author, as `readComment` gives them. plow SHALL take it only when it was not edited and was written after the merge that last changed the change's files, so that the person asked for the text that is there now. The same comment SHALL start one task only.
- A team, in its namespace layer, or a project, in its repository layer, MAY turn on start on merge, which is off by default and which the company MAY forbid (PLOW-CONFIG-EXPLAIN). With it on, plow SHALL also take a change that is not an issue from a driver with no person behind the call, such as a run that a push or a schedule started, and the person who merged the change's files onto the protected branch SHALL be the one who asked for it.
- For start on merge, plow SHALL read that person through the code host port's `lastMergeOf`, never from a commit's author or committer, and SHALL check their kind and permission as for any start. Where a bot or a service merged, where the files came by a direct push, or where the host cannot tell, nobody asked, and plow SHALL refuse with 403 and the code not_permitted until a person starts the task.
- Start on merge SHALL count only when it was on both at the commit that merge made and at the base SHA, so that turning it on starts no change that was merged before. It SHALL take only units that no task of the repository took with the same text. When none is left, plow SHALL return the task that took them last and record nothing, so that a schedule neither repeats a change when the branch moves nor revives a task a person stopped. The limits on budget and on tasks at once hold as for any task.
- An intake repeated with the same source, change, repository and SHA SHALL return the same task.

#### Scenario: An issue becomes a task pinned to its base SHA
- **Given** an issue written from plow's template and marked by a person with the right to start tasks in the repository
- **When** the driver calls intakeTask with the issue, the repository and the head SHA of the protected default branch
- **Then** plow answers 201 with a task pinned to that SHA, to the config SHA and to the chosen profile
- **And** the task records the hash of the issue text the person approved

#### Scenario: The same intake twice gives one task
- **Given** a task taken from an OpenSpec change at a base SHA
- **When** the driver calls intakeTask again with the same source, change, repository and SHA
- **Then** plow answers 200 with the same task
- **And** the repository has one task for that change

#### Scenario: An issue edited after approval needs a new approval
- **Given** a task taken from an issue whose approved text was frozen by its hash
- **When** someone edits the issue text and the driver calls intakeTask for it again
- **Then** plow answers 409 with the code precondition_failed and waitingForPerson true
- **And** the task keeps the frozen text until a person approves the new one

#### Scenario: The person who started the CI run by hand asked for a file-based task
- **Given** an OpenSpec change on a protected branch, and a CI run of that branch that, as the CI reports, a person with write permission started by hand
- **When** a job of that run calls intakeTask for the change with its own token
- **Then** plow answers 201 with a task whose `requestedBy` names that person
- **And** where start on merge is off, the same call from a run that a push or a schedule started is refused with 403 and the code not_permitted

#### Scenario: With start on merge, the person who merged the spec asked for the task
- **Given** a repository whose config turned start on merge on, and a pull request with a new OpenSpec change that a person with write permission merged after that onto the protected default branch
- **When** a job of the run that this push started calls intakeTask for the change with its own token
- **Then** plow answers 201 with a task whose `requestedBy` names the person who merged, and not the author of the commits
- **And** an approval of the task's pull request by that person does not count

#### Scenario: A schedule takes a merged change once
- **Given** a repository with start on merge on, and a change whose task a person stopped
- **When** a scheduled run calls intakeTask for the same change the next night, at a newer head of the protected branch
- **Then** plow answers 200 with the stopped task
- **And** no task is recorded

#### Scenario: Turning start on merge on starts nothing old
- **Given** a change that was merged before the repository's config turned start on merge on
- **When** a scheduled run calls intakeTask for that change
- **Then** plow answers 403 with the code not_permitted
- **And** once a person with the right to start tasks writes `/plow start` with the change's name on its pull request, a call that names this comment answers 201 with a task whose `requestedBy` names them

#### Scenario: Calls that intake refuses
- **Given** a repository where plow is enabled
- **When** the driver calls intakeTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the marker was set by a person without the right to start tasks | 403 | not_permitted |
  | the source is not an issue, start on merge is off, and neither the call's token, the first execution of a CI run started by hand nor a `/plow start` comment names a person with the right to start tasks | 403 | not_permitted |
  | the `/plow start` comment was edited, or is older than the merge that last changed the change's files | 403 | not_permitted |
  | start on merge is on, and a bot merged the change, or it came by a direct push | 403 | not_permitted |
  | the SHA is not on a protected branch of the repository | 409 | precondition_failed |
  | the adapter's output for the change does not match its schema | 409 | precondition_failed |
  | the adapter's output names a spec tool version the version set does not pin | 409 | precondition_failed |
  | the bot's posture in the repository forbids plow's work there or cannot be read (PLOW-PORT-CODE-HOST) | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no task is recorded

### Requirement: An attempt of one kind runs in a fresh VM and gets its inputs once
Requirement-ID: PLOW-ATTEMPT
Operations: createAttempt, claimRun, getAttemptInputs

An attempt is one agent run, and everything it may read is handed to it before it starts.

- plow SHALL start each attempt with exactly one kind. An attempt of the kind plan, tests or code is for named units of a task, and starts when a driver asks for it through createAttempt. An attempt of the kind review is a deep review: plow SHALL start one only itself, when PLOW-REVIEW, a command PLOW-COMMANDS names or PLOW-RECONCILE calls for one, and SHALL NOT start one for a driver's createAttempt call.
- A review attempt SHALL read the pull request's code at its head SHA, SHALL leave a report and no patch, SHALL be charged to the pull request's review budget (PLOW-REVIEW) or to the team's budget when the reconcile step has it run (PLOW-RECONCILE), never to the task budget, and SHALL count against no stage's attempt limit. Denied actions and probes SHALL NOT stop it (PLOW-ATTEMPT-STATES).
- plow SHALL record why each attempt of the kind plan, tests or code runs: to implement its units, or as a round that fixes a failed CI run of the task's pull request.
- plow SHALL run each attempt in a fresh, disposable VM, at the task's base SHA or, for a review attempt, at the pull request's head SHA, in a CI run of the team's attempts repository that the core starts through the CI port with the launcher identity for attempts, which can only start and read runs of that repository's CI and holds no right in any target repository (PLOW-PORT-CI).
- On every CI, the attempt's run SHALL prove itself, claim its [attempt ticket](../../glossary/attempt-ticket.md) through claimRun (PLOW-RUN-PROOF) and hand the ticket to the VM. In its preparation phase the VM SHALL first make a call through the [attempt edge](../../glossary/attempt-edge.md), which exchanges the ticket for the attempt key and keeps the key outside the VM; it SHALL then get its inputs with the same ticket, and only then install its first dependency, so that both happen before any untrusted code runs.
- plow SHALL give an attempt its inputs only during the VM's preparation phase, only once, and only for that attempt's own ticket (the `attemptTicket` scheme), which the inputs server SHALL know by its hash and SHALL never store or log. The inputs are the code bundle at the SHA the attempt runs at (for a review attempt, with the files PLOW-ARCH-READ-FROM-BASE names as they were at the base SHA), the brief, the plan the attempt builds on when the task has one, an agent's or a person's (PLOW-PROVIDE), the rule packs at their pinned versions, the harness profile and, for an issue, the approved snapshot of its text and attachments.
- The brief SHALL carry the answer a person gave to the task's last wait, when there is one; a round that fixes a failed CI run SHALL also get the run logs of its failed CI jobs, as the CI port's `fetchFailedLogs` gives them, masked by the host and scrubbed by the core, and never a CI variable or secret of the repository, whether the CI keeps it in its secret store or as a plain variable (PLOW-PORT-CI).
- plow SHALL refuse a round that fixes a failed CI run with 409 and the code precondition_failed unless the CI run it names is, as the CI port's `readRun` shows it, a failed run of the CI project the config ties to the target repository, and runs the head commit of the task's own pull request or is one the code host port's `readHeadChecks` names for that head.
- plow SHALL put text from issues, pull requests and comments into the inputs only from authors with at least write permission in the target repository, and never from an actor the code host does not report as a person (a bot or a service), the bot-applier included; an author whose kind the code host port cannot read counts as a bot, and one whose permission it cannot read has none (PLOW-PORTS).
- An attempt requested again with the same idempotency key, such as a CI job retried after a timeout, SHALL return the same attempt and SHALL reserve no new budget.
- plow SHALL refuse an attempt while another attempt of the same task is preparing or running.
- plow SHALL run no more tasks of one team at once than the profile allows, by default four: while that many tasks of the team have an attempt preparing or running, plow SHALL refuse an attempt for another task of the team with `capacity_full` and put the task in line (PLOW-CAPACITY).
- plow SHALL refuse an attempt requested by a CI run from a fork (PLOW-CI-CALLERS).

#### Scenario: A code attempt starts at the base SHA
- **Given** a task whose tests a person approved and froze by their hash
- **When** the driver calls createAttempt with the kind code for one unit
- **Then** plow answers 201 with an attempt of kind code at the task's base SHA
- **And** the journal records the CI run that called the step

#### Scenario: The ticket is exchanged before the first dependency is installed
- **Given** an attempt whose run claimed its attempt ticket and handed it to the VM
- **When** the VM starts its preparation phase
- **Then** its first call goes through the attempt edge, which exchanges the ticket for the attempt key and keeps the key
- **And** the VM gets its inputs with the same ticket before it installs a dependency

#### Scenario: The inputs are given in the preparation phase
- **Given** a code attempt whose VM is in its preparation phase
- **When** the agent image calls getAttemptInputs with the attempt's own ticket
- **Then** the inputs server answers 200 with the bundle at the base SHA, the brief, the pinned rule packs and the profile

#### Scenario: The inputs are given only once
- **Given** an attempt that already received its inputs
- **When** the agent image calls getAttemptInputs again with the attempt's own ticket
- **Then** the inputs server answers 409 with the code precondition_failed

#### Scenario: A retried CI job gets the same attempt
- **Given** an attempt started by a CI job that then timed out
- **When** the retried job calls createAttempt with the same idempotency key
- **Then** plow answers 200 with the same attempt
- **And** no second budget is reserved for it

#### Scenario: A round that fixes CI gets the failed logs and no secrets
- **Given** a task whose pull request has a failed CI run, in a repository whose CI holds variables and secrets for it
- **When** the driver calls createAttempt with the kind code, the reason fix_ci and that CI run
- **Then** the attempt's inputs hold the run logs of its failed CI jobs
- **And** they hold none of the repository's CI variables or secrets

#### Scenario: A bot's comment does not reach the brief
- **Given** a task whose pull request has a thread written by a person with write permission and a comment written by the bot-applier
- **When** the next attempt of the task receives its inputs
- **Then** the brief holds that person's thread
- **And** it holds nothing of the bot-applier's comment

#### Scenario: Calls that the attempt step refuses
- **Given** a task that is open
- **When** the driver calls createAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the call comes from a CI run from a fork | 403 | not_permitted |
  | the task waits for a person | 409 | precondition_failed |
  | another attempt of the task is still running | 409 | precondition_failed |
  | four tasks of the team already have an attempt running, under the default limit | 409 | capacity_full |
  | every machine of the runner pool the attempt needs is taken (PLOW-CAPACITY) | 409 | capacity_full |
  | the profile works tests first and the tests are not frozen yet | 409 | precondition_failed |
  | the reason is fix_ci, and the CI run it names is not a failed run of the task's own pull request in the target repository's CI | 409 | precondition_failed |
  | the CI of the team's attempts repository has the run proof `none` (PLOW-RUN-PROOF) | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

#### Scenario: Calls for inputs that the inputs server refuses
- **Given** an attempt whose VM is in its preparation phase
- **When** a caller calls getAttemptInputs in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid attempt ticket | 401 | identity_invalid |
  | the ticket belongs to another attempt | 403 | not_permitted |
  | the attempt's VM has started its agent phase | 409 | precondition_failed |

- **Then** the inputs server refuses each call with the status and code its row names
- **And** gives no input

### Requirement: The number of machines is limited, and free ones are shared fairly
Requirement-ID: PLOW-CAPACITY
Operations: createAttempt, requestStepRun, reviewChange, getAttempt, sweepRepository

Each attempt and each verify run takes a fresh machine, so without a limit a busy day starts as many
as there are tasks. See [the capacity decision](../../adrs/0014-a-limit-on-machines-and-a-line.md). It
is still a proposal: this requirement is the default of OQ-36, which is built unless the owner
decides otherwise.

- The config's company layer SHALL set, for each runner pool it names, how many machines plow may have running there at once, over all teams; by default ten. No layer SHALL be able to switch the limit off. A team's own limit of tasks at once (PLOW-ATTEMPT) holds beside it.
- Every attempt, a deep review included, and every verify run, a recheck's included, SHALL take one place from when the core records its start until the CI port's `readRun` shows its run ended or its start counts as lost. A validate, apply or merge step run executes no code of a patch and SHALL take none, so that finished work is never held up by a full pool.
- plow SHALL check for a free place and record the start in one transaction, one start after another for each pool, so that requests made at once cannot pass the limit together. A place kept for a called task counts as taken for every other, and a new request SHALL start at once only when no task in line could take the place. Before it refuses for want of a place, the core SHALL read the runs it counts through the CI port, at a bounded rate, so that a run that ended frees its place even when nobody asked about it.
- When no place is free, plow SHALL refuse with 409 and the code `capacity_full`, SHALL reserve and start nothing, and SHALL put the task in line for that step. The answer SHALL give its position, as getTask does while it stands there. The task SHALL stay open and SHALL NOT wait for a person.
- A task SHALL keep its place with no further call: the driver's run ends, and nobody watches or asks again. A task leaves the line when its step starts, or when the task stops, passes its deadline or waits for a person. Asking again changes nothing in the line.
- With n places free, plow SHALL call the first n tasks in line, and SHALL pass over a task its team's own limit holds back until that limit allows it. The line SHALL stand in this order: verify runs; then deep reviews and attempts of a task whose pull request is open; then every other attempt. Within each of these, a task of the team with the fewest machines running in that pool goes first, and among equals the one that has waited longest.
- To call a task, the core SHALL keep the free place for it and SHALL re-run the team's CI for the task through the CI port's `rerun`, as it does when a person's answer releases a task (PLOW-COMMANDS). That run reads the task by its id and asks for the step that stood in line, and every check of the step is made again, its budget included. Where the repository has no CI to re-run, its driver reads the call in getTask.
- A place kept for a called task SHALL go to the next one when the step was not asked for within a time the config sets, by default 15 minutes. The task then stands last among its equals, and after a second missed call in a row it SHALL wait for a person with the kind `infrastructure`, because its CI does not answer.
- The core stays passive and calls nobody on its own clock: it SHALL look for free places whenever it records the end of a run, whenever it puts a task in line, and in every sweep, of whichever repository, for all teams (PLOW-SWEEP).
- A deep review plow starts itself, and a verify run the sweep asked for, need no driver: the core SHALL start them when their turn comes. One with no free place SHALL be held, and a deep review so held SHALL never count as failed (PLOW-REVIEW).
- plow SHALL NOT give a machine that ran one attempt or verify run to another to save places. A pool MAY keep clean machines ready, as long as each is used once (PLOW-ATTEMPT, PLOW-VERIFY).

#### Scenario: A full pool starts no machine
- **Given** a runner pool with a limit of ten, and ten attempts of several teams running in it
- **When** a driver calls createAttempt for another task
- **Then** plow answers 409 with the code capacity_full, waitingForPerson false and the task's position in line
- **And** no attempt is recorded, no budget is reserved and no CI run starts

#### Scenario: A task is called when its turn comes
- **Given** a task first in line for an attempt, whose driver's CI run ended hours ago, and a full pool
- **When** the sweep of another repository reads that a run in the pool has ended
- **Then** the core keeps the free place for the task and re-runs its team's CI with the task's id
- **And** the createAttempt call of that run answers 201

#### Scenario: One team cannot take every free machine
- **Given** a full pool in which team A runs four machines and team B none, team A's limit of tasks at once being eight, and a line with three new tasks of team A and, after them, one of team B
- **When** a machine becomes free
- **Then** plow calls the task of team B
- **And** team A's tasks keep their order in line

#### Scenario: A verify run goes before a new task
- **Given** a full pool, and a line with a new task and, after it, a task that stands there for the verify run of its applied attempt
- **When** a machine becomes free
- **Then** plow calls the task with the verify run, and the new task stays in line

#### Scenario: A CI that does not answer loses its turn, then calls a person
- **Given** a called task whose team's CI did not ask for the step within 15 minutes
- **When** the next sweep runs
- **Then** plow calls the next task in line, and the first stands last among its equals
- **And** after its second missed call in a row the first task waits for a person with the kind infrastructure

### Requirement: A task budget and a team daily ceiling are checked before an attempt starts
Requirement-ID: PLOW-BUDGETS
Operations: createAttempt, claimRun, reviewChange, reconcileMerge, postCommand

The gateway knows only attempt keys, so plow holds the money a task and a team may spend.

- Before an attempt of the kind plan, tests or code starts, plow SHALL check what is left of the task budget, and SHALL give the attempt key a budget equal to the smaller of the per-attempt limit and that remainder. A review attempt's key SHALL get no more than what is left of the budget PLOW-ATTEMPT charges it to; how much one deep review may spend is not decided here.
- When it records an attempt, and before it starts the attempt's CI run, plow SHALL register the attempt with the gateway: the attempt's id, the team that pays, the attempt's key budget, and how long the reservation may wait for a key. The gateway SHALL reserve that budget in full. plow MAY add a reference for the gateway's admin log, which the gateway never checks, so the gateway needs to know no CI.
- Once the attempt's run has proved itself (PLOW-RUN-PROOF), plow SHALL run the hardening check of the attempts repository again (PLOW-PORT-CI) and, when it passes, SHALL get the attempt's ticket from the gateway (SLUICE-TICKETS), with the time at which the attempt key stops and, where the deployment has more than one attempt edge, the name of the one the config gives for the attempts repository. The key stops at the end of the CI job's timeout: the timeout `readRun` gives or, where the host gives none, the one the CI definition sets for that job at the commit the run runs. Where the core can read neither, the run SHALL get no ticket. The ticket reserves nothing more. plow SHALL hand it only to that run and SHALL keep only its hash, and the gateway SHALL issue the attempt's one key only for it. While the attempt has no key yet, plow MAY get a new ticket, which voids the one before.
- When the attempt's CI job has ended, plow SHALL revoke the attempt's key, even before the key's time is over.
- When the gateway refuses or does not answer the registration, plow SHALL record no attempt and start no CI run: no reservation, no key.
- After an attempt, plow SHALL charge the spend sluice metered for the attempt's key to the task budget or, for a review attempt, to the budget PLOW-ATTEMPT charges it to.
- plow SHALL set each team's monthly budget on the gateway as a hard limit, from the config. plow SHALL alert the team from its own accounting when the team's spend in the month reaches each threshold the config sets, by default 50, 80 and 100 percent of that budget. A raise of the monthly budget SHALL need a manager's approval of the config change.
- Before an attempt starts, plow SHALL check the team's daily ceiling against the sum of three amounts: the team's spend already charged that day; the full budgets of the attempts and checks whose spend is not yet charged; and the new attempt's budget, with its model patch check when it can leave a patch.
- plow SHALL make that check and record the attempt in one transaction, one attempt of a team after another, so that parallel attempts cannot pass the ceiling together.
- While the spend of any finished attempt of a team is unknown, plow SHALL start no new attempt for that team. Before it refuses for that, plow SHALL ask the gateway again for each such spend, revoking the attempt's key first when the gateway has not confirmed that yet, and SHALL charge each one the gateway now calls final (SLUICE-ATTEMPT-SPEND).
- A task refused for its budget SHALL wait for a person, and nothing SHALL be reserved while it waits.

#### Scenario: The attempt key gets the smaller budget
- **Given** a profile with a per-attempt limit of 4 and a task with 3 left, in the team's budget unit
- **When** the driver calls createAttempt for the task
- **Then** plow answers 201 with an attempt whose key budget is 3

#### Scenario: A spent task budget stops the task
- **Given** a task with nothing left of its budget
- **When** the driver calls createAttempt for the task
- **Then** plow answers 422 with the code budget_exceeded and waitingForPerson true
- **And** no attempt is recorded

#### Scenario: The daily ceiling counts what is not yet charged
- **Given** a team with a daily ceiling of 100, a charged spend of 60 today, and two running attempts with budgets of 16 each whose spend is not yet charged
- **When** the driver calls createAttempt for an attempt with a budget of 10 and a model patch check of 2
- **Then** plow answers 422 with the code budget_exceeded

#### Scenario: Two attempts at once cannot pass the ceiling together
- **Given** a team 10 below its daily ceiling
- **When** two drivers call createAttempt at the same moment, each for an attempt with a budget of 8
- **Then** one call is answered 201 and the other 422 with the code budget_exceeded

#### Scenario: An unknown spend stops new attempts
- **Given** a finished attempt of the team whose spend sluice has not reported yet
- **When** the driver calls createAttempt for another task of the same team
- **Then** plow answers 409 with the code precondition_failed
- **And** no attempt is recorded

#### Scenario: Every attempt is registered with its key budget before it runs
- **Given** a task with 3 left of its budget and a per-attempt limit of 4, in the team's budget unit
- **When** the driver calls createAttempt for the task
- **Then** plow registers the attempt with the gateway with a key budget of 3 before it starts the attempt's CI run
- **And** plow answers 201, and gets the attempt's ticket from the gateway only once that run has proved itself

#### Scenario: The key stops when the job ends
- **Given** an attempt whose CI job ended long before its timeout
- **When** plow records that the job has ended
- **Then** plow revokes the attempt's key on the gateway
- **And** nothing more can be spent with it

#### Scenario: No reservation, no attempt
- **Given** a team whose monthly budget on the gateway has nothing left
- **When** the driver calls createAttempt for one of its tasks and the gateway refuses the registration
- **Then** plow answers 422 with the code budget_exceeded and waitingForPerson true
- **And** no attempt is recorded and no CI run is started

#### Scenario: A gateway that does not answer starts nothing
- **Given** a gateway whose admin side does not answer
- **When** the driver calls createAttempt
- **Then** plow answers 409 with the code precondition_failed
- **And** no attempt is recorded

#### Scenario: The team is alerted at a threshold of its monthly budget
- **Given** a team with a monthly budget of 1000 and 790 spent this month, in the team's budget unit, and the default thresholds
- **When** plow charges an attempt of the team with 20
- **Then** plow alerts the team that 80 percent of its monthly budget is spent
- **And** it does not alert again for 80 percent that month

### Requirement: A task stops when an attempt repeats the previous one
Requirement-ID: PLOW-NO-PROGRESS
Operations: createAttempt

A loop that makes no progress is stopped before it spends the budget.

- plow SHALL record a progress fingerprint for every attempt that produced a patch: the patch hash, the failing tests and the unit steps. A deep review produces no patch and SHALL be skipped in the comparison.
- When the fingerprints of the last two attempts of a task are equal, plow SHALL refuse further attempts and the task SHALL wait for a person, however much budget is left.
- plow SHALL do the same when a stage has used the profile's limit of attempts, by default three; or when the task has used its limit of rounds that fix a failed CI run, by default two.
- A finding of the test-weakening check SHALL NOT count as progress.
- These limits SHALL be preconditions in the core, which no CI definition and no command can lift; a person's answer to the wait decides what happens next. A person's `/plow retry` on a wait of the kind `no_progress` or `attempt_limit` SHALL allow exactly one more attempt despite the limit that made the task wait, and SHALL raise and reset no limit: after that attempt the same checks hold again.

#### Scenario: The same patch twice stops the task
- **Given** a task whose last two code attempts produced the same patch and the same failing tests
- **When** the driver calls createAttempt for the task
- **Then** plow answers 422 with the code no_progress and waitingForPerson true
- **And** the task waits for a person with the kind no_progress

#### Scenario: A stage that used its limit stops the task
- **Given** a profile that keeps the default of three attempts per stage, and a task that already made three code attempts
- **When** the driver calls createAttempt with the kind code
- **Then** plow answers 422 with the code no_progress
- **And** the task waits for a person with the kind attempt_limit

#### Scenario: A third round that fixes CI is refused
- **Given** a profile that keeps the default of two rounds that fix a failed CI run, and a task that used both
- **When** the CI run of its pull request fails again and the driver calls createAttempt with the reason fix_ci
- **Then** plow answers 422 with the code no_progress and waitingForPerson true
- **And** the task waits for a person with the kind attempt_limit

#### Scenario: A different patch is progress
- **Given** a task whose last code attempt produced a patch different from the one before it
- **When** the driver calls createAttempt with the kind code
- **Then** plow answers 201 with a new attempt

### Requirement: A person can bring the artifact of any stage
Requirement-ID: PLOW-PROVIDE
Operations: provideArtifact

A team decides which stages a person does, and a person's work is checked like an agent's.

- plow SHALL accept from a person the artifact of any stage, a plan, tests or code, as content or as a pull request, in place of an attempt.
- plow SHALL record it as an attempt whose provenance is human, never set from the artifact's content. The person who provides it SHALL be the one whose own token makes the call (the `personToken` scheme) and, when the artifact is a pull request, also that pull request's author and everyone who pushed a commit of it, as the code host port's `readPullRequest` reports them (PLOW-PORT-CODE-HOST). A caller with no person's token, such as a driver, MAY only name a pull request, whose author and pushers are then the people who provide it; plow SHALL refuse content from such a caller, and a pull request whose author the code host does not report as a person, with 403 and the code not_permitted. plow SHALL refuse in the same way, whoever calls, a pull request for which the code host does not show who pushed each commit; a person then gives the artifact as content with their own token.
- A person who provides an artifact of a task SHALL count as a requester of that task from then on, wherever a requirement keeps a requester from judging the work: approving the pull request, resolving a review thread, skipping or asking for a review, dropping a finding, or recording a verification. Nobody judges code they brought themselves.
- plow SHALL freeze a provided artifact by its hash when provideArtifact records it. Bringing it is the person's approval of it, so a plan or tests a person brought wait for no other approval.
- A provided artifact SHALL pass the same schema checks, validate step and verify step as an agent's.
- A provided artifact needs no attempt run, so plow SHALL take it whatever run proof the team's CI has (PLOW-RUN-PROOF).
- When a person brings tests or code as a pull request, the bot-applier SHALL still push the frozen patch to the task's agent branch and open the task's own pull request (PLOW-APPLY), and the person's pull request SHALL stay on the task's record, so that a merge of it is reconciled as one of the task (PLOW-RECONCILE).
- When the code of a unit failed verify, or its last two verify runs ended without a result, whoever made it, plow SHALL take a person's corrected version as a new attempt, which passes the validate, apply and verify steps like the first. The earlier verdict and verify result SHALL NOT count for it.
- When a unit is assigned to a person, plow SHALL wait for that person's pull request and count the unit done by the same verify step.
- plow SHALL refuse an artifact from a person without the right to start or steer the task.

#### Scenario: A person brings the plan
- **Given** a task from an issue whose profile gives the plan stage to a person
- **When** the person runs `plow provide` with a plan file, which calls provideArtifact with the stage plan
- **Then** plow answers 201 with an attempt of kind plan, provenance human and the plan's hash
- **And** the next attempt of the task receives that plan among its inputs

#### Scenario: Provenance written in the content is ignored
- **Given** a tests file whose header says it was written by an agent
- **When** a person provides it for the tests stage
- **Then** the recorded attempt has the provenance human

#### Scenario: A person's code goes through the same checks
- **Given** a unit assigned to a person who opened a pull request for it
- **When** the driver calls provideArtifact with that pull request for the code stage
- **Then** plow answers 201 with an attempt of provenance human
- **And** the unit is not done until that attempt passes the validate and verify steps
- **And** the task's `requestedBy` now names that person too, so their approval of the pull request does not count

#### Scenario: A person corrects code that failed verify
- **Given** a unit whose code a person provided, and whose verify run ended with the outcome failed
- **When** the person calls provideArtifact with a corrected version for that unit
- **Then** plow answers 201 with a new attempt of provenance human
- **And** the unit is not done until that attempt passes the validate and verify steps

#### Scenario: Artifacts that plow refuses
- **Given** a task that is open
- **When** a caller calls provideArtifact in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the person has no right to start or steer the task | 403 | not_permitted |
  | the caller presents no person's token, and gives the artifact as content or names a pull request whose author the code host does not report as a person | 403 | not_permitted |
  | the code host does not show who pushed each commit of the pull request it names | 403 | not_permitted |
  | the profile turned the stage off | 409 | precondition_failed |
  | a unit the artifact names already has a validated artifact of that stage; a code artifact whose verify failed, or whose last two verify runs ended without a result, does not count | 409 | precondition_failed |
  | the pull request it names is already merged | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

### Requirement: The validate step returns a signed verdict or a refusal with its reason
Requirement-ID: PLOW-VALIDATE
Operations: validateAttempt

Every patch is checked outside the VM before anything can be pushed.

- plow SHALL take an attempt's patch and report only from the run artifact of the attempt's own run, the first execution of the run the core started for it, by the reference `startRun` returned, as the CI port's `fetchArtifact` attributes it (PLOW-PORT-CI), and never from the caller. An attempt a person provided (PLOW-PROVIDE) has no run: plow SHALL take its patch only as the core recorded it at provideArtifact and froze it by its hash, the content given or the pull request named, and never from the caller of validateAttempt.
- plow SHALL take this step only from the validate step run the core itself started for this attempt, with its run proof and the step ticket the core issued to that run, on every CI (PLOW-STEP-RUNS, PLOW-RUN-PROOF).
- plow SHALL run vizzori's model-free checks on the patch: the patch schema, `git apply --check` at the base SHA, binaries, symbolic links and size limits, protected paths, hidden Unicode characters, secrets and personal data, and test weakening.
- plow SHALL scan the patched tree before push with static application security testing (SAST), a secret search that decodes base64 and hex, and software composition analysis (SCA), and SHALL refuse the patch on a finding.
- plow SHALL run these scanners on a copy of the tree without the files that steer them, such as `.gitleaksignore`.
- plow SHALL then run the model patch check through sluice's trusted edge. A missing or invalid model verdict SHALL be a refusal, and a clean model verdict SHALL never override a refusal by a model-free check.
- When every check passes, plow SHALL return a verdict signed and bound to the patch digest and the base SHA.
- When a check fails, plow SHALL return a refusal that names the check and the reason, and SHALL sign nothing.
- A refusal SHALL make the task wait for a person, and plow SHALL start no new attempt after it: a patch that touches a protected path waits as `protected_path`, for a person who makes that change, and every other refusal waits as `patch_refused`, naming the check. A refusal in a recheck is the one exception: the task waits for nobody (PLOW-RECHECK).
- A tests attempt SHALL be refused for a change outside test paths, and a code attempt for a change to the tests frozen before it.
- The validate step SHALL run on every patch, whatever the profile says.
- Validating the same patch again on the same base SHA SHALL return the same verdict. Only a recheck signs a second verdict for a patch, on the newer head of its base branch (PLOW-RECHECK).

#### Scenario: A clean patch gets a signed verdict
- **Given** a finished code attempt whose patch passes every model-free check and the model patch check
- **When** the attempt's validate step run calls validateAttempt with its run proof and its step ticket
- **Then** plow answers 200 with a verdict that carries the patch digest, the base SHA and a signature
- **And** the journal records the verdict

#### Scenario: A patch that touches CI config is refused
- **Given** a finished code attempt whose patch changes the repository's top-level CI definition
- **When** the attempt's validate step run calls validateAttempt
- **Then** plow answers 422 with the code protected_path and waitingForPerson true
- **And** nothing is signed

#### Scenario: An ignore file in the patch does not hide a secret
- **Given** a patch that adds a token to a source file and lists that line in a `.gitleaksignore` it also adds
- **When** the attempt's validate step run calls validateAttempt
- **Then** plow answers 422 with the code patch_refused, naming the secrets check and the file
- **And** the task waits for a person with the kind patch_refused

#### Scenario: No model verdict is not a pass
- **Given** a patch that passes every model-free check
- **And** the model patch check returns no verdict
- **When** the attempt's validate step run calls validateAttempt
- **Then** plow answers 422 with the code patch_refused, naming the model patch check

#### Scenario: Calls that the validate step refuses
- **Given** an attempt of a task
- **When** a caller calls validateAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries neither a valid token nor a valid run signature | 401 | identity_invalid |
  | the caller is not the validate step run the core started for this attempt, with its run proof and its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the step run runs, or the check cannot be done | 403 | not_permitted |
  | the attempt has not finished | 409 | precondition_failed |
  | the attempt ended without a patch: its report says blocked or cannot do | 409 | precondition_failed |
  | the attempt is a review attempt, which leaves a report and no patch | 409 | precondition_failed |
  | the artifact does not come from the first execution of the attempt's own run, or that run holds a second artifact of the same name | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is signed

### Requirement: The core reads the verify result from the isolated run itself
Requirement-ID: PLOW-VERIFY
Operations: requestStepRun, claimRun, getAttempt, sweepRepository, recordVerification

A unit is done when its tests pass where the agent could not reach them, not when the agent says so.

- plow SHALL take a verify result only from the verify run the core itself started for this attempt in the team's trusted repository (PLOW-STEP-RUNS), on the isolated verify runner, and only for the patch digest of a signed verdict. Nobody SHALL report that result: no job of the run, no driver and no person. The one exception is a repository with no runnable tests, where a person records the result, as below.
- The verify run SHALL have two parts, which the CI package (PLOW-PORT-CI) lays out. The first SHALL claim the verify inputs through claimRun, with the run's proof (PLOW-RUN-PROOF), and hand them on as data; a verify run gets no step ticket. The second, another job or another machine, SHALL run the patch's code, its tests included, and is the only part that does. It SHALL run in a machine made for this run alone and thrown away after it, and SHALL restore nothing that another run saved. It SHALL hold no credential, and its network SHALL be closed. The run SHALL leave the second part's outcome (passed, failed or no_runnable_tests) and its report as its artifact, in the form the core publishes.
- The verify inputs SHALL be the files of the target repository at the commit the bot-applier made from the verdict, read through the code host port's `readFiles`, with any tests the config keeps from attempts; the patch digest of the verdict; and the test and check commands with their time limit, from the task's profile at its config SHA. For a recheck the files are those PLOW-RECHECK names. Nothing of these SHALL come from a run parameter, a CI variable or the caller. The core SHALL give them only to the verify run it started for that attempt, and SHALL record that run's result for that patch digest and no other, and for a recheck under its base SHA.
- The core SHALL read the result itself, through the CI port's `readRun` and `fetchArtifact`, from the first execution of that run, and SHALL record it when getAttempt, requestStepRun, reconcileMerge or the sweep sees that the run has ended. A run that never claimed its inputs, or that ended with no result the core can read, SHALL count as a run without a result: it SHALL change nothing in the attempt's verification, and a new request SHALL start a new run (PLOW-STEP-RUNS). After two verify runs of an attempt in a row ended without a result, the core SHALL start no further one: the task SHALL wait for a person with the kind `infrastructure`, and their `/plow retry` SHALL allow one more run. The runs of a recheck SHALL NOT count here (PLOW-RECHECK). Once a person has brought a corrected version of all the attempt's units (PLOW-PROVIDE), the attempt SHALL get no further verify run, and its runs SHALL start no new wait.
- The part that runs the patch's code SHALL be able to obtain no workload identity token that plow accepts, whatever audience it asks for. It SHALL hold no ticket, no private key of the run's proof and no CI variable or secret of the repository it runs in, the client certificate for sluice's trusted edge included. Every credential the CI still puts into it, such as its job token or one with which a job can ask for a workload identity token, SHALL be gone, whether from a variable, a file, a git configuration or a local proxy, before the patch's code runs. It SHALL have no network path to plow's core, to sluice, to the code host or to the CI's API, and it SHALL try each of them before it runs the patch's code and SHALL fail when one answers. Where the CI's runner process must reach the CI's server during the job, the job SHALL start a separate machine for the patch's code and stay outside it.
- The settings of the trusted repository that could undo this, such as who may change its CI definition, which job can get a token and on which runner a job runs, SHALL be part of its hardening check (PLOW-PORT-CI). The core SHALL start no verify run while that check fails or cannot be done, and SHALL record no result while the check, at the commit the run ran, fails or cannot be done. Which rights of a credential the CI puts into a job no setting can turn off, and whether removing it and closing the network path is enough, is OQ-48 in [FEAT-0's intent](../../intent.md).
- The run's proof ties a result to a run and to a patch digest, not to the truth. The patch's code runs in the same job as its tests, so it could fake their outcome. What guards against that is the test-weakening check (PLOW-VALIDATE), the tests the config keeps from attempts, and vizzori's review (PLOW-REVIEW).
- plow SHALL count a unit as done only when verify passed and vizzori reviewed the change; a checkbox the agent set in a task list SHALL NOT count.
- Until verify passes, the pull request SHALL stay a draft. The draft SHALL be a signal to people and never the control: what holds an unverified head back is that plow merges no head whose verify did not pass, and that the reconciler counts a person's merge of a pull request whose verify failed or never ran as a mismatch (PLOW-CAPABILITIES, PLOW-RECONCILE).
- When a repository has no runnable tests, plow SHALL record that verify needs a person, and SHALL count the unit done only when a person records the verification. Only then SHALL plow take recordVerification, and only from a person (the `personToken` scheme): for an attempt whose verification is needs_person, for its patch digest, with the outcome passed or failed, and only from a person with at least `write` permission in the repository who is not a requester of the task (PLOW-PROVIDE). The journal SHALL name that person, and their record SHALL answer the task's wait.
- The verify step SHALL NOT be turned off for an agent's code.

#### Scenario: A passing verify run is recorded
- **Given** an applied attempt with a signed verdict and a pull request in draft, whose verify run ended and left the outcome passed as its artifact
- **When** the driver calls getAttempt
- **Then** the core reads the result from the run itself, and plow answers 200 with the attempt verified
- **And** the bot-applier marks the pull request ready for review

#### Scenario: A failing verify run keeps the unit open
- **Given** an applied attempt with a signed verdict, whose verify run ended and left the outcome failed as its artifact
- **When** the repository's scheduled sweep calls sweepRepository
- **Then** the core reads the result from the run itself and records the attempt's verification as failed
- **And** the unit stays open and the pull request stays a draft

#### Scenario: No runnable tests calls a person
- **Given** an applied attempt in a repository with no runnable tests
- **When** the core reads the outcome no_runnable_tests from the attempt's verify run
- **Then** the attempt's verification is needs_person and the task waits for a person

#### Scenario: A person records the verification where nothing can run
- **Given** a task that waits for a person with the kind human_verify, because its repository has no runnable tests
- **When** a person with write permission who did not request the task and provided none of it calls recordVerification with the outcome passed for the attempt's patch digest
- **Then** plow answers 200 with the attempt verified, and the task is open again
- **And** the journal names that person as the one who verified it

#### Scenario: The verify run gets the code it tests from the core
- **Given** an applied attempt, and the verify run the core started for it
- **When** the run's first part calls claimRun with its run proof
- **Then** plow answers 200 with the files at the commit the bot-applier made from the verdict, the patch digest and the profile's test commands
- **And** the part that runs the patch's code gets them as data from the first part, with no credential of its own

#### Scenario: The patch's code can report nothing and reach nothing
- **Given** a verify run whose patch holds a test that tries to call plow's core, sluice, the code host and the CI's API
- **When** the run's second part runs that test
- **Then** every connection fails, and the environment of that part holds no token, no ticket and no key
- **And** no call reports the result, because the core reads it from the run's artifact once the run has ended

#### Scenario: Verify inputs that plow refuses
- **Given** an attempt of a task
- **When** a caller calls claimRun for the attempt's verify run in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid run proof | 401 | identity_invalid |
  | the proof is of another run than the verify run the core started for this attempt | 403 | not_permitted |
  | the core started no verify run for this attempt, or that run has ended | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** gives no file

#### Scenario: Verify runs whose result plow does not record
- **Given** an applied attempt with a signed verdict, and a verify run the core started for it that has ended
- **When** the driver calls getAttempt in each case below

  | Case | Why plow records nothing |
  |---|---|
  | the run left no artifact, a second artifact of the same name, or one that does not have the form the core publishes | there is no result the core can read |
  | the run or one of its jobs was executed again | only the first execution of a run counts |
  | the result lies in another run, such as one that a job's own credential started | the core did not start that run |
  | the team's trusted repository fails its hardening check at the commit the run ran, or the check cannot be done | nothing shows that the run was the one the CI package lays out |

- **Then** plow answers 200 with the attempt's verification unchanged
- **And** the pull request stays a draft

#### Scenario: Verify results that plow refuses
- **Given** an applied attempt with a signed verdict
- **When** a caller calls recordVerification in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is not a person: a job of the verify run, the team's own CI, a machine identity and the daemon included | 403 | not_permitted |
  | a person records it while the attempt's verification is not needs_person | 403 | not_permitted |
  | a person records it who holds less than write permission, requested the task or provided an artifact of it | 403 | not_permitted |
  | the result names a patch digest with no signed verdict, or another than the attempt's | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the attempt's verification is unchanged

### Requirement: The review step asks vizzori and records its verdict
Requirement-ID: PLOW-REVIEW
Operations: reviewChange

vizzori judges the change; plow decides how much more review the change needs.

- plow SHALL submit the pull request at its head SHA to vizzori with the spec context the adapter gives, and SHALL record vizzori's verdict and its "uncertain" flag.
- vizzori's verdict SHALL be a `completed` result of vizzori's `getReview`, with its findings and its depth decision. plow SHALL set the "uncertain" flag when that depth decision calls for a deeper look: its `level` is `extended`, or its `audit` is anything but `none`. A completed result without a depth decision SHALL count as uncertain too.
- plow SHALL NOT judge by the depth decision's `confidence`: vizzori has already applied its own thresholds to it, and a high number says that the change needs a deeper look, not that vizzori is sure of its review. plow SHALL set no depth of its own in the review request, so that the depth decision it reads is vizzori's.
- plow SHALL read vizzori's verdict only from vizzori's API, never from a status check or a comment on the pull request.
- plow SHALL decide the review level by its own rules: vizzori's "uncertain" flag SHALL only raise the level, a missing verdict SHALL raise it, and nothing in the diff SHALL lower it.
- When vizzori gives no verdict within the configured time after the CI checks of the pull request's head turn green, plow SHALL record no verdict.
- When vizzori is silent on many pull requests, plow SHALL raise the level for no more than the configured number of them per team per day, SHALL hold the rest with the reason "vizzori unavailable", and SHALL submit them again when vizzori answers.
- A deep review SHALL be an attempt of the kind review (PLOW-ATTEMPT), which plow starts at the head SHA and names in the review. While the task waits for a person, plow SHALL start no deep review for it other than the deep review of merged code that PLOW-RECONCILE has run (PLOW-WAITING): the review records the level it decided, and the deep review that level calls for starts when a person's answer opens the task again, if the review limits and the review budget still allow it. plow SHALL run at most one deep review per head SHA and at most two per pull request; a third and later deep review SHALL run only on `/plow review deep` from a person with write permission who did not request the task, recorded in the journal.
- A deep review that the review step or a command starts SHALL be charged to a review budget of its own per pull request, apart from the task budget, and SHALL NOT start when what is left of it is less than one review. Such a deep review that failed, found no money, passed its deadline or would be the third on the pull request SHALL make the task wait for a person with the kind `review`, unless the review ran only as a sample. A deep review the reconcile step has run is charged to the team's budget, is outside the pull request's limit, and leaves the task at the kind `reconcile_mismatch` (PLOW-RECONCILE, PLOW-ATTEMPT-STATES). A person answers with `/plow budget +N`, which adds to the review budget, `/plow retry`, which also starts a review the team's daily ceiling held back once the next day begins, `/plow review skip` or `/plow review deep`.
- When vizzori's completed result holds findings, the bot-applier SHALL write each of them on the pull request once, as a review thread of its own, cleaned as PLOW-APPLY cleans the agent's text, and the journal SHALL tie the thread to the finding's id. A finding vizzori could not place on a line SHALL get a thread on the pull request as a whole. A finding the host gives no thread for SHALL be written as a comment, and no thread can then close it (PLOW-MERGE).
- vizzori keeps the findings of a pull request itself, and its result for a later head says for each earlier finding whether it is `fixed`, `still_present`, `unclear` or `not_checked` (REVIEW-FIX-CHECK in [vizzori's requirements](../../../FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md)). When that answer is new, the bot-applier SHALL write it with its explanation into the finding's thread, cleaned in the same way and once per head, so that the person who looks at the fix sees what it was for and whether it works. Such a reply SHALL NOT count as a change of the thread's text, and the bot-applier SHALL never resolve a thread.
- Denied actions and probes SHALL NOT stop a review attempt, because text in the pull request could cause them on purpose; they are recorded with the attempt.
- plow SHALL take a review attempt's report only from its own run artifact, checked against the report schema, as for any attempt (PLOW-ATTEMPT-STATES). When a deep review that the review step or a command started ends with its report, the bot-applier SHALL write its findings on the pull request as review threads, cleaned as PLOW-APPLY cleans the agent's text; the findings of one the reconcile step has run go into its issue (PLOW-RECONCILE).
- Reviewing the same head SHA again SHALL return the same review.

#### Scenario: vizzori's verdict is recorded
- **Given** a task whose pull request has green CI checks at its head SHA
- **When** the driver calls reviewChange and vizzori answers with a verdict and no "uncertain" flag
- **Then** plow answers 200 with the review completed, vizzori's verdict and the level 0

#### Scenario: The uncertain flag raises the level
- **Given** a pull request that vizzori reviewed with the "uncertain" flag set
- **When** the driver calls reviewChange for that head SHA
- **Then** the review's level is above 0
- **And** the reasons name vizzori's flag

#### Scenario: vizzori's findings become review threads
- **Given** a pull request for which vizzori's completed result holds two findings, one of them not placed on a line
- **When** the driver calls reviewChange for that head SHA, twice
- **Then** the bot-applier has written two review threads, one on the finding's line and one on the pull request as a whole
- **And** the journal names the finding of each thread, and the second call writes nothing new

#### Scenario: vizzori's answer on a fix appears in the thread
- **Given** a pull request with one review thread of a finding, and a new head that fixes it
- **When** vizzori's completed result for that head answers `fixed` for the finding, and the driver calls reviewChange
- **Then** the bot-applier writes the answer and its explanation into that thread
- **And** the thread is still unresolved

#### Scenario: A suggested deeper review sets the flag
- **Given** a pull request for which vizzori's completed result has the depth level `normal` and the audit `suggested`
- **When** the driver calls reviewChange for that head SHA
- **Then** plow records the "uncertain" flag as set and a review level above 0

#### Scenario: A status check is not vizzori's verdict
- **Given** a pull request whose vizzori status check a developer set to passed through the code host's API
- **And** vizzori has not answered for that head SHA
- **When** the driver calls reviewChange
- **Then** plow answers 202 with the review pending

#### Scenario: No verdict in time raises the level
- **Given** a pull request whose CI checks turned green longer ago than the configured review time
- **And** vizzori has given no verdict for its head SHA
- **When** the driver calls reviewChange
- **Then** plow answers 200 with the status no_verdict and a level above 0

#### Scenario: A third deep review needs someone with write permission who did not request the task
- **Given** a pull request that already had two deep reviews, and a new head whose review level calls for a third
- **When** the driver calls reviewChange for that head
- **Then** no deep review starts and the task waits for a person with the kind review
- **And** when the requester comments `/plow review deep`, plow refuses it with the code not_permitted, and when another person with write permission does, the third deep review starts and the journal records who asked

#### Scenario: A deep review without money waits for a person
- **Given** a pull request whose review budget has less left than one deep review
- **When** the review level calls for a deep review
- **Then** no deep review starts and the task waits for a person with the kind review
- **And** after a person with write permission comments `/plow budget +N` for the review budget, the deep review starts

#### Scenario: A deep review runs as a review attempt at the head SHA
- **Given** a pull request whose review budget has enough left for one deep review, and whose head SHA has had no deep review
- **When** the driver calls reviewChange for that head and the review level calls for a deep review
- **Then** the review's deepReview names an attempt of the kind review whose headSha is that head
- **And** its spend is charged to the review budget, and the task budget and the attempts counted against each stage's limit are unchanged

#### Scenario: Calls that the review step refuses
- **Given** a task that is open
- **When** the driver calls reviewChange in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the call comes from a CI run from a fork | 403 | not_permitted |
  | the task has no pull request yet | 409 | precondition_failed |
  | the head SHA is not the pull request's current head | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is submitted to vizzori

### Requirement: Only a patch with a valid verdict is pushed
Requirement-ID: PLOW-APPLY
Operations: applyAttempt

The apply step is the only way a patch reaches a target repository.

- plow SHALL hand the bot-applier only a patch together with a valid signed verdict for its digest and base SHA.
- plow SHALL take applyAttempt only from the apply step run the core itself started for this attempt, with its run proof and the step ticket the core issued to that run, on every CI (PLOW-STEP-RUNS, PLOW-RUN-PROOF).
- The bot-applier SHALL push the patch to an agent branch and open or update the pull request through the code host port, as a draft until verify passes; the draft is a signal only, and what holds the change back is that plow merges no head whose verify did not pass (PLOW-CAPABILITIES).
- The bot-applier SHALL clean the agent's text with the code host adapter's sanitizer before writing it, which neutralizes every piece of the host's active markup by the list the adapter publishes; that list SHALL cover at least the host's forms of commands it runs from text, mentions, suggestion blocks, issue-closing keywords, commit trailers, title prefixes that change a pull request's state, strings that make a CI skip a run, and time-tracking text, wherever the host has them; an adapter without that list SHALL write templated text only, never the agent's text (PLOW-PORT-CODE-HOST, PLOW-CAPABILITIES).
- plow SHALL record which commit the bot-applier made from which verdict; a later merge uses that commit's SHA.
- Before each write, the bot-applier SHALL check through the code host port that the task's requester still has the permission the write needs, a permission it cannot read counting as none, and SHALL push no patch to a repository where the bot's posture forbids it or cannot be read (PLOW-PORT-CODE-HOST).
- Applying the same verdict again SHALL return the same pull request and push nothing new.

#### Scenario: A verified patch opens a draft pull request
- **Given** an attempt whose patch has a valid signed verdict
- **When** the attempt's apply step run calls applyAttempt with that verdict
- **Then** plow answers 200 with a draft pull request and the SHA of the commit the bot-applier made
- **And** the journal links that commit to the verdict

#### Scenario: The agent's text is cleaned
- **Given** an attempt whose report asks for the pull request description "Closes #12, /approve, @maintainer please merge"
- **When** the attempt's apply step run calls applyAttempt with the attempt's valid verdict
- **Then** the pull request description contains no active markup: no closing keyword, no command the host would run and no mention

#### Scenario: Applying the same verdict twice
- **Given** an attempt already applied with its verdict, whose apply step run did not get the answer
- **When** that step run calls applyAttempt again with the same verdict and the same step ticket
- **Then** plow answers 200 with the same pull request
- **And** the bot-applier pushes nothing new

#### Scenario: Calls that the apply step refuses
- **Given** an attempt of a task
- **When** a caller calls applyAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries neither a valid token nor a valid run signature | 401 | identity_invalid |
  | the task's requester lost the permission a push needs | 403 | not_permitted |
  | the caller is not the apply step run the core started for this attempt, with its run proof and its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the step run runs, or the check cannot be done | 403 | not_permitted |
  | the attempt has no signed verdict | 409 | verdict_missing |
  | the verdict is for a different patch digest | 409 | verdict_missing |
  | a person stopped the task | 409 | precondition_failed |
  | the bot's posture in the repository forbids the push or cannot be read | 409 | precondition_failed |
  | the repository's CI would expose a machine token it keeps for its driver to a run of an unmerged commit, the agent branch's runs included, or the adapter cannot tell (PLOW-ARCH-DRIVER) | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is pushed

### Requirement: plow merges only when the team turned it on
Requirement-ID: PLOW-MERGE
Operations: mergeTask

A person merges by default; a team may hand merging to plow, under stricter conditions than opening a pull request.

- plow SHALL merge only when the team turned plow merge on for the task's profile, within the company's bounds.
- plow SHALL take mergeTask only from the merge step run the core itself started, with its run proof and the step ticket the core issued to that run (PLOW-STEP-RUNS, PLOW-RUN-PROOF). A merge step run is for one applied attempt, the one whose commit is the pull request's head. A driver asks for it through requestStepRun, which refuses at once, with the status and the code mergeTask would give, while a merge condition does not hold.
- plow merge SHALL also need three capabilities for the repository: the run proof `signed` (`run_proof`), a merge the code host refuses when the head moved (`merge_at_head`), and approvals the code host enforces (`approvals_enforced`). Every run plow started for the attempt, the merge run included, SHALL have been proved as `signed`, as the journal records it and never as the CI could prove it today (PLOW-RUN-PROOF). A run that never proved itself, so that plow gave it nothing and took nothing from it, such as one whose start was lost, SHALL NOT count as one of these runs. Without any of them plow merge SHALL be off and a person merges; a team that turned it on SHALL get the refusal `capability_missing`, naming the capability (PLOW-CAPABILITIES).
- When plow merge is in shadow mode, plow SHALL only record whether it would merge, beside the person's decision.
- plow SHALL merge only when all of these hold: the task has a test or a check command; verify passed; vizzori's verdict meets the profile's level, as the next rule says; plow merge is not paused for the team (PLOW-RECONCILE); every changed file is on the profile's allowed paths; the change is within the size cap; the review the pull request's head needs is completed or was skipped, and every review thread is in order, both as PLOW-RECONCILE judges them after a merge; the pull request's base branch, as `readPullRequest` reports it, is still the one the bot-applier opened it against; and the head of that branch, read through the code host port's `readBranchHead` just before the merge, is the base SHA the patch was last checked and tested on, the verdict's or that of a recheck that passed, because a merge on another one is a mismatch (PLOW-RECONCILE). When the base branch moved, plow merges only after a recheck on its new head passed (PLOW-RECHECK), and otherwise a person merges.
- vizzori's verdict SHALL meet the profile's level only when all of these hold: vizzori completed its review of the pull request's head; its "uncertain" flag is not set for that head; and no finding vizzori returned for the pull request is more severe than the profile allows. The profile names the highest severity it allows, `low`, `medium`, `high` or `critical`, within the company's bounds; by default it allows none, so any finding leaves the merge to a person.
- plow SHALL count for this every finding of every review of the pull request the journal holds, on its earlier heads too and those vizzori could not place on a line, because vizzori returns a finding once and never repeats it for a later head: a new commit SHALL NOT clear a finding, and plow SHALL never take a finding as fixed because a later review does not name it.
- A finding SHALL stop counting only when it is closed, by a person or, where the config allows it, by vizzori's answer on the fix. A person closes it who has at least `write` permission and is neither a requester of the task nor a bot: by resolving its review thread, whose text is unchanged, as the code host port's `readThread` reads it just before the merge, or with `/plow wontfix`. A thread that was opened again, or whose resolver the host cannot name, closes nothing (PLOW-CAPABILITIES).
- vizzori's answer SHALL close a finding only when vizzori's completed review of the pull request's current head answers `fixed` for it, and the finding is no more severe than the config lets vizzori close. Any other answer closes nothing, and neither does a `fixed` that only the result for an earlier head holds.
- How severe a finding vizzori may close SHALL be a setting of its own: none, `low`, `medium`, `high` or `critical`, and by default none, so that only a person closes a finding. A team sets it in its namespace layer, a project in its repository layer, and a profile may set its own; the most specific layer that sets it wins. The company MAY bound it as it bounds other settings, and while it sets no bound, each team decides for itself (PLOW-CONFIG-EXPLAIN). plow SHALL read it at the task's config SHA, so that no patch changes the setting it is judged by.
- The journal SHALL name for each closed finding the person, or vizzori's review, that closed it. A finding vizzori closed SHALL change no other condition: the merge still needs a person's approval of that head.
- The threads of vizzori's findings SHALL be judged by this rule alone, so that a finding the profile allows may stay open; the rule that every review thread is in order covers the threads of deep reviews and of people.
- plow SHALL NOT merge when a person pushed to the head branch, or when none of the people who asked for the task may merge to the base branch themselves, as the code host port's `readPermission` tells, an answer the adapter cannot give counting as no, and a person who only provided an artifact of the task not counting here: the bot never does what the person who asked could not ([the single writer decision](../../../../architecture/adrs/0012-single-writer.md)).
- Before merging, plow SHALL read the repository's approval policy through the code host port's `readApprovalPolicy`, and the pull request's approvals with who gave each through the code host port's `readPullRequest`, and SHALL refuse when it cannot read them, when approvals are missing, or when a requester of the task, a bot or a service approved.
- plow's own floor of approvals SHALL hold whatever the host enforces: at least the approvals the approval policy requires, and never fewer than one, each from a person who is neither a requester of the task, which a person who provided an artifact of it counts as (PLOW-PROVIDE), nor a bot, who holds at least `write` permission in the repository as `readPermission` reads it, and whose approval the code host reports as given at the expected head; an approval whose approver's permission or head the adapter cannot read SHALL count as none.
- plow SHALL merge only through the code host port's `mergeAtHead`, with the SHA of the commit the bot-applier made from the verdict as the expected head, so that the code host refuses the merge if anything else was pushed, and SHALL take a refusal because the head moved as a refusal of the merge (PLOW-PORT-CODE-HOST).

#### Scenario: Merge by plow is off by default
- **Given** a task whose profile does not turn plow merge on
- **When** the driver calls requestStepRun for the step `merge`
- **Then** plow answers 403 with the code not_permitted and starts no step run
- **And** the pull request stays for a person to merge

#### Scenario: Shadow mode only records the decision
- **Given** a profile with plow merge in shadow mode, and a pull request that meets every merge condition
- **When** the driver asks for the merge step run, and that run calls mergeTask
- **Then** plow answers 200 with the outcome would_merge
- **And** nothing is merged

#### Scenario: plow merges with the verdict's commit
- **Given** a profile with plow merge on, an attempt whose every run was proved as `signed`, a code host that merges at the expected head and enforces the repository's approval policy, a pull request that meets every merge condition, and the approvals the policy requires from people who did not request the task
- **When** the driver asks for the merge step run, and that run calls mergeTask
- **Then** plow asks the code host to merge at the expected head, the SHA of the commit the bot-applier made from the verdict
- **And** plow answers 200 with the outcome merged

#### Scenario: A finding leaves the merge to a person
- **Given** a profile with plow merge on that names no allowed severity, and a pull request that meets every other merge condition
- **And** vizzori returned one finding of severity `low` for an earlier head of it, whose review thread nobody resolved, and none for its current head
- **When** the driver asks for the merge step run
- **Then** plow answers 409 with the code precondition_failed, naming the finding, and starts no step run
- **And** the pull request stays for a person to merge

#### Scenario: A person who checked the fix closes the finding
- **Given** a profile with plow merge on that names no allowed severity, and a pull request that meets every other merge condition, for which vizzori returned one finding on an earlier head
- **When** the task's requester resolves the finding's thread and the driver asks for the merge step run
- **Then** plow answers 409 with the code precondition_failed, naming the finding
- **And** when the thread is open again, and a person with write permission who did not request the task resolves it, the driver's next request starts the merge step run

#### Scenario: By default vizzori's answer alone closes nothing
- **Given** a config with plow merge on that does not set which findings vizzori may close, and a pull request that meets every other merge condition, with one open finding of severity `low`
- **When** vizzori's review of the head answers `fixed` for it and the driver asks for the merge step run
- **Then** plow answers 409 with the code precondition_failed, naming the finding

#### Scenario: A project lets vizzori close findings up to medium
- **Given** a repository layer that lets vizzori close findings up to `medium`, in a team whose namespace layer sets none, and a company that sets no bound
- **And** a pull request that meets every other merge condition, with one finding of severity `medium` and one of severity `high`, each answered `fixed` in vizzori's review of the head
- **When** the driver asks for the merge step run
- **Then** plow answers 409 with the code precondition_failed, naming only the `high` finding
- **And** once a person with write permission who did not request the task resolves that finding's thread, the driver's next request starts the merge step run

#### Scenario: A profile that allows low findings lets plow merge
- **Given** a profile with plow merge on that allows findings up to `low`, and a pull request that meets every other merge condition, for which vizzori returned one finding of severity `low` whose review thread is still open
- **When** the driver asks for the merge step run, and that run calls mergeTask
- **Then** plow answers 200 with the outcome merged

#### Scenario: The person who brought the code cannot approve its merge
- **Given** a profile with plow merge on, and a task one person requested and another person provided the code of
- **When** the second person is the only approver of the pull request and the merge step run calls mergeTask
- **Then** plow answers 409 with the code precondition_failed, naming the approvals
- **And** nothing is merged

#### Scenario: Merges that plow refuses
- **Given** a profile with plow merge on
- **When** a caller calls mergeTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries neither a valid token nor a valid run signature | 401 | identity_invalid |
  | a person pushed a commit to the head branch | 403 | not_permitted |
  | the caller is not the merge step run the core started for the attempt whose commit is the pull request's head, with its run proof and its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | nobody who asked for the task may merge to the base branch, or the adapter cannot tell | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the step run runs, or the check cannot be done | 403 | not_permitted |
  | the task has no test and no check command | 409 | precondition_failed |
  | a changed file is outside the allowed paths | 409 | precondition_failed |
  | the head of the base branch is neither the verdict's base SHA nor that of a recheck that passed, or cannot be read | 409 | precondition_failed |
  | the pull request's base branch is no longer the one the bot-applier opened it against, or cannot be read | 409 | precondition_failed |
  | vizzori did not complete its review of the head, its "uncertain" flag is set, an open finding is more severe than the profile allows, or any of these cannot be read | 409 | precondition_failed |
  | plow merge is paused for the team after a mismatch | 409 | precondition_failed |
  | the review the head needs is not completed and was not skipped, or a review thread is not in order | 409 | precondition_failed |
  | the approvals of the pull request cannot be read | 409 | precondition_failed |
  | the code host refuses because the head is not the verdict's commit | 409 | precondition_failed |
  | a run of the attempt that counts here was not proved as `signed`, whatever the CI can prove today | 409 | capability_missing |
  | the code host adapter declares `merge_at_head` missing for the repository | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is merged

### Requirement: A verified patch is checked and tested again when its base branch moved
Requirement-ID: PLOW-RECHECK
Operations: requestStepRun, claimRun, validateAttempt, getAttempt

In a busy repository the base branch moves while a pull request waits for its approval. A recheck
shows that the patch still holds on the newer base, without touching the pull request. See
[the recheck decision](../../adrs/0013-recheck-on-the-moved-base.md).

- A recheck SHALL be a second validate and a second verify, on the current head of the base branch, of the unchanged patch of the attempt whose commit is the pull request's head. Where that head also holds commits the bot-applier made from earlier attempts of the task, such as its tests, both halves SHALL take the patches of those attempts first, in the order they were pushed, so that what is tested is everything the merge brings in. A recheck SHALL write no commit: the agent branch, the pull request's head, its approvals, its review threads and vizzori's review of that head SHALL stay as they are.
- Only a driver SHALL start a recheck, by asking requestStepRun for the step `validate` and, once that passed, for the step `verify`; the sweep SHALL start none. plow SHALL take such a request as a recheck only when all of these hold: the profile has plow merge on or in shadow mode; the pull request is open and its head is the attempt's commit; a verify run passed for the attempt; and the head of the base branch, as the code host port's `readBranchHead` gives it, is neither the base SHA of the attempt's verdict nor that of a recheck that passed or failed. Any other request SHALL be answered as PLOW-STEP-RUNS says for a step that has a result.
- The core itself SHALL read the new base SHA, and SHALL take it only when `protectedHead` shows that it is on the protected base branch; no caller names it.
- plow SHALL start no recheck while another condition of PLOW-MERGE does not hold, such as a missing approval or an open finding, or while the team's daily ceiling does not cover its model patch check, which is charged as that of the first validation. It SHALL refuse the request with 409 and the code precondition_failed, naming what is missing, and such a refusal SHALL NOT make the task wait.
- The validate half SHALL take each patch from where PLOW-VALIDATE took it, SHALL compare it with the digest in that patch's own verdict, and SHALL run every check of PLOW-VALIDATE with the new base SHA in place of the old one. A patch the CI no longer holds SHALL refuse the request with 409 and the code precondition_failed, and a person merges. When every check passes, the signer SHALL sign a second verdict, marked as a recheck's and bound to the new base SHA, to the attempt's patch digest and to the digests of the earlier patches. The bot-applier SHALL never push on that verdict (PLOW-ARCH-VERDICT-BEFORE-PUSH).
- The verify half SHALL be a verify run as PLOW-VERIFY describes it, with other files: the core gives the run's first part the files of the target repository at the new base SHA and the patches, and that part applies them in their order before it hands the tree on as data. The core SHALL record the result for the attempt's patch digest and that base SHA.
- A recheck SHALL change only the tree the patch is checked and tested on. The task's config SHA, its profile and its spec stay pinned (PLOW-INTAKE), under the company's current bounds.
- A recheck SHALL pass only when both halves passed on the same base SHA. mergeTask then merges on that base and on no other (PLOW-MERGE). Both step runs SHALL count as runs of the attempt for the run proof that plow merge needs.
- When a half refuses the patch, or its tests fail, plow SHALL leave the attempt's first verdict, its verification and its state as they are, and SHALL make no task wait: validateAttempt answers 422 as ever, with waitingForPerson false. The bot-applier SHALL write a comment on the pull request that names the new base SHA and the check or the tests that failed, and a person decides. plow SHALL NOT repeat that recheck on the same base SHA.
- A half that ended without a result, or whose only refusal is that the model patch check gave no verdict, MAY be asked for again on the same base SHA, and SHALL count as one more recheck. plow SHALL make no more than three rechecks for one head of a pull request, a number a profile may change within the company's bounds; after them a person merges.
- getAttempt SHALL return each recheck of the attempt with its base SHA, its verdict and its verification.

#### Scenario: A moved base is rechecked and the approval stays
- **Given** a profile with plow merge on, and a verified attempt whose pull request meets every merge condition but one: another merge moved the base branch
- **When** the driver asks for the step `validate` and then for the step `verify`, and both pass on the new head of the base branch
- **Then** getAttempt shows a recheck with the new base SHA, a second signed verdict for the same patch digest and the verification passed
- **And** the pull request has the same head and the same approvals, and the merge step run the driver asks for next answers 200 with the outcome merged

#### Scenario: The tests fail on the new base
- **Given** a verified attempt whose patch calls a function that a later merge into the base branch removed
- **When** the recheck's verify run leaves the outcome failed
- **Then** the attempt stays verified on its first base, and the recheck shows the verification failed
- **And** the bot-applier comments on the pull request with the new base SHA and the failed tests, and the merge step answers 409 with the code precondition_failed

#### Scenario: The patch does not apply on the new base
- **Given** a verified attempt whose patch changes lines that a later merge into the base branch changed too
- **When** the recheck's validate step run calls validateAttempt
- **Then** plow answers 422 with the code patch_refused and waitingForPerson false, naming `git apply --check`
- **And** nothing is signed, and the task waits for nobody

#### Scenario: A recheck takes the tests and the code together
- **Given** a verified code attempt whose pull request's head also holds the commit of the task's tests attempt, and a base branch that moved
- **When** the recheck's verify run claims its inputs
- **Then** plow answers 200 with the files at the new base SHA and two patches, the tests first
- **And** the second verdict names the digests of both

#### Scenario: The base moves again during a recheck
- **Given** a recheck that passed, and a base branch that moved again after it
- **When** the driver asks for the merge step run
- **Then** plow answers 409 with the code precondition_failed, naming the base branch
- **And** the driver may ask for another recheck, as long as the pull request's head has had fewer than three

#### Scenario: A team without plow merge gets no recheck
- **Given** a verified attempt of a profile with plow merge off, whose base branch moved
- **When** the driver asks for the step `validate` again
- **Then** plow answers 202 with the step run that signed the first verdict, and starts none

#### Scenario: Rechecks that plow refuses
- **Given** a profile with plow merge on, and a verified attempt whose base branch moved
- **When** the driver asks for the step `validate` in each case below

  | Case | Status | Code |
  |---|---|---|
  | the pull request lacks an approval that plow merge needs | 409 | precondition_failed |
  | an open finding is more severe than the profile allows | 409 | precondition_failed |
  | the team's daily ceiling does not cover the model patch check | 409 | precondition_failed |
  | the head of the base branch cannot be read, or is not shown to be protected | 409 | precondition_failed |
  | the pull request's head has had three rechecks | 409 | precondition_failed |
  | the CI no longer holds the run artifact a patch came from | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no step run is started

### Requirement: Every merge is reconciled with the record
Requirement-ID: PLOW-RECONCILE
Operations: reconcileMerge

Status checks and threads can be bypassed on a code host, so plow checks every merge after the fact.

- plow SHALL compare every merge into a target repository with its record: who merged; for a merge by the bot, the head at merge against the commit the bot-applier made from the verdict, the base branch it went into against the one the bot-applier opened the pull request against, and the base SHA mergeTask merged on, the verdict's or that of a recheck that passed, against the base branch head before the merge; for a merge of a task's pull request, whether its verify passed, or a person recorded the verification where the repository has no runnable tests (PLOW-VERIFY), since a draft holds nothing back (PLOW-CAPABILITIES); whether the pull request was on hold for the security owner after a probe (PLOW-ATTEMPT-STATES); the approvers against the task's requesters, the people who provided an artifact of it included (PLOW-PROVIDE), and bots; the review threads; and the profile at the task's config SHA under the company's current bounds.
- plow SHALL read the merged head, the approvals and the threads from the code host itself, through the code host port's `readMergeRecord` (PLOW-PORT-CODE-HOST), never from the caller or from an event.
- Before it compares a merge of a task's pull request, plow SHALL record the end of every attempt and the result of every verify run of that task that has ended, as getAttempt would (PLOW-ATTEMPT-STATES, PLOW-VERIFY).
- On any mismatch, plow SHALL record it in the journal, mark the task, unless it was stopped or waits with the kind `probe`, which only the security owner releases (PLOW-TASK-STATES), as waiting for a person with the kind `reconcile_mismatch`, have the bot-applier mark the pull request with the `needs-human` [marker](../../glossary/marker.md) and open an issue that names the mismatch, or write the mismatch into a comment on the pull request where no tracker is configured (PLOW-PORT-TRACKER), and pause plow merge for the team.
- Only `/plow merge resume` from the security owner the config names SHALL lift that pause (PLOW-COMMANDS), because a mismatch can mean that the bot's own account was misused; a config that names no security owner leaves it paused. Until then plow SHALL refuse every mergeTask of the team, and people merge as before. The command SHALL cover the mismatches recorded before it was written, and the journal SHALL name each of them beside it; a mismatch recorded later SHALL keep plow merge paused.
- A mismatch of the merge itself, which is who merged, the head, the base branch or the base SHA of a merge by the bot, an approver who requested the task or is not a person, the bot-applier's own account on any pull request included, or a merge of a pull request on hold for the security owner, SHALL also have the bot-applier open a revert pull request of the merge. plow SHALL never merge a revert pull request; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-pull-request-a-person-merges.md).
- Who merged SHALL be a mismatch of the merge itself in each of these cases, whether or not the code host enforces approvals (PLOW-CAPABILITIES):
  - the bot-applier merged, and the journal holds no mergeTask that merged that pull request, nor one that, with every merge condition met, asked the host to merge it at the merged head and got an unclear answer;
  - a bot or a service other than the bot-applier merged a task's pull request or a revert pull request, an actor the code host cannot name, or whose kind it cannot read, counting as a bot;
  - a requester of the task, a person who provided an artifact of it included (PLOW-PROVIDE), merged its pull request, and no person with at least `write` permission who is not a requester had approved it, unless the company let the requesters of that team merge their own tasks, as the rule below says.

  A person with at least `write` permission who is not a requester accepts the change by merging it, so their merge needs no approval here. Whether it should is still open in OQ-52 in [FEAT-0's intent](../../intent.md).
- The config's company layer MAY name teams whose requesters may merge their own task's pull request with no approval, such as a team of one person; by default it names none. No other layer SHALL name one, so that no team gives itself this exception (PLOW-CONFIG-EXPLAIN), and plow SHALL read it from the company layer as it stands when it reconciles the merge. plow SHALL record such a merge, in the journal and in the reconciliation, as accepted by its own requester.
- In a team the company named so, a requester MAY also resolve a review thread of their own task's pull request, which then counts as resolved here, and drop a finding with `/plow wontfix` (PLOW-COMMANDS); the journal SHALL name them as a requester of the task each time. The exception SHALL reach nothing else: a requester still may not skip a review, ask for a third or later deep review or record a verification, and an approval by a requester is still a mismatch. The conditions of PLOW-MERGE SHALL be judged as for any team, so that there a thread or a finding a requester closed still counts as open.
- The review thread of a finding of vizzori's own review SHALL count only for plow merge (PLOW-MERGE). A person who merges over an open one makes no mismatch by that, because vizzori's review is advisory; the threads this requirement judges are those of deep reviews and of people. Whether a severe finding should hold a person's merge too is OQ-55 in [FEAT-0's intent](../../intent.md).
- A mismatch of the review SHALL NOT open a revert pull request; a person decides whether the merge is reverted. A mismatch of the review is a merge whose review was needed, by the same rule as on its head, without a completed review of that SHA or of the same diff (where the review level called for a deep review, a review is completed only once that deep review has ended with its report) and without `/plow review skip` from a person with write permission who did not request the task; a review thread that is not in order, which a thread whose resolver the code host cannot name always is (PLOW-CAPABILITIES); or a merge made before plow's review decision. For it, plow SHALL alert the security owner, and SHALL have a deep review of the merged code run if none ran, outside the pull request's limit of deep reviews and charged to the team's budget, and the next day when the team's daily ceiling holds it back; its findings SHALL go into the issue.
- A merge of a task's pull request whose verify failed or never ran, and whose verification no person recorded, SHALL be a mismatch of verify. It SHALL open no revert pull request: the issue names it, and a person decides.
- A pull request that a person named at provideArtifact for the tests or the code stage SHALL count here as a pull request of that task, beside the one the bot-applier opened. plow SHALL compare a merge of it with the task's requesters, its review, its hold after a probe and the verify of the attempt it was provided for, and SHALL never take it as a merge that belongs to no task.
- A head that changed after verify passed, because a person pushed a fix or the code host rebased the branch, SHALL be no mismatch of verify when a person merges it: the review that head needs, the team's own CI and the approvals judge that commit, and the reconciliation SHALL say that the merged head is not the one plow verified. A revert pull request, and a merge that belongs to no task, have no verify to compare.
- A review that ran only as a sample and did not start, failed or did not end before the merge SHALL NOT be a mismatch; the threads of a sample review that ended are checked like any other.
- Reconciling the same merge again SHALL return the same reconciliation and open no second issue and no second revert pull request.

#### Scenario: A merge that matches the record
- **Given** a pull request merged by a person who did not request the task, at the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match

#### Scenario: The requester merged their own task with no approval
- **Given** a repository whose code host does not enforce approvals, and a task's pull request that nobody approved
- **When** the task's requester merges it, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming who merged
- **And** the bot-applier opens a revert pull request, which plow does not merge

#### Scenario: A team the company named merges its own tasks
- **Given** a team of one person that the config's company layer names as one whose requesters may merge their own tasks
- **And** a pull request of a task of that team whose verify passed, whose needed review is completed, and which has no review thread and no approval
- **When** the task's requester merges it, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match, and the reconciliation says that the requester accepted their own change
- **And** no revert pull request is opened

#### Scenario: A requester of a named team resolves a review thread
- **Given** a team of one person that the config's company layer names as one whose requesters may merge their own tasks
- **And** a pull request of a task of that team whose needed review is completed, and whose one review thread the task's requester resolved
- **When** the requester merges it after verify passed, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match, and the journal names the requester as the one who resolved the thread

#### Scenario: A team cannot name itself
- **Given** a repository config that lets the requesters of its team merge their own tasks, and a company layer that does not name the team
- **When** the task's requester merges its pull request with no approval, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming who merged

#### Scenario: A person's own pull request merged before verify is a mismatch
- **Given** a pull request a person provided for the code stage of a task, whose attempt's verify has not run
- **When** a person merges that pull request instead of the one the bot-applier opened, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming verify
- **And** the task waits for a person with the kind reconcile_mismatch

#### Scenario: A merge with a commit outside the record
- **Given** a pull request merged by the bot whose head at merge is not the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch
- **And** plow opens an issue and a revert pull request, marks the task as waiting for a person and pauses plow merge for the team
- **And** the revert pull request stays open until a person merges or closes it

#### Scenario: The requester approved their own task
- **Given** a pull request whose only approver is the person who requested the task
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming the approval policy
- **And** the bot-applier opens a revert pull request, which plow does not merge

#### Scenario: A review mismatch calls a person and reverts nothing
- **Given** a pull request on which no deep review ran, whose review thread the task's requester resolved before a person merged it
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming the thread, and the security owner is alerted
- **And** plow opens an issue and has the merged code reviewed in depth, and opens no revert pull request

#### Scenario: A person's merge of a head that did not pass verify is a mismatch
- **Given** a pull request whose verify failed, which a person with write permission took out of draft and merged
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming verify
- **And** the task waits for a person with the kind reconcile_mismatch, and no revert pull request is opened

#### Scenario: A person's fix after verify is no mismatch
- **Given** a pull request whose verify passed, to which a person with write permission then pushed one more commit, and whose new head has the completed review it needs
- **When** another person who did not request the task approves and merges it, and the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match
- **And** the reconciliation says that the merged head is not the one plow verified

#### Scenario: The same merge reconciled twice
- **Given** a merge already reconciled as a mismatch with an issue and a revert pull request opened
- **When** the driver calls reconcileMerge for that merge again
- **Then** plow answers 200 with the same reconciliation
- **And** no second issue and no second revert pull request is opened

#### Scenario: Reconciliations that plow refuses
- **Given** a merged pull request in a target repository
- **When** the driver calls reconcileMerge in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the call comes from a CI run from a fork | 403 | not_permitted |
  | the code host does not answer when plow reads the merged head | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the merge stays unreconciled

### Requirement: People steer a task with /plow commands
Requirement-ID: PLOW-COMMANDS
Operations: postCommand

People answer plow between attempts; they never approve what an agent does inside one.

- plow SHALL accept these commands in a comment on the task's pull request, or on its issue where the code host's own adapter serves the tracker port (PLOW-PORT-TRACKER), never in a tracker apart from the code host, and SHALL parse them itself, without a model:

  | Command | What it does | Who may use it |
  |---|---|---|
  | `/plow budget +N` | adds N to the task budget, or to the pull request's review budget when the task waits on a deep review, and releases a task that waits for money | a person with write permission; above the team's threshold, a team lead |
  | `/plow retry` | releases a waiting task, so that the driver may call the step that waited again; a review that the team's daily ceiling held back starts once the next day begins | a person with write permission |
  | `/plow approve <hash>` | approves the plan, the tests or the issue text that the task waits on with the kind `approval`; the command names the hash the wait shows, and plow freezes exactly that text and approves no other | a person with write permission |
  | `/plow stop` | stops the task for good and revokes the key of an attempt that is running | a person with write permission |
  | `/plow review deep` | starts a deep review, the third and later on a pull request included | a person with write permission; a third or later, only one who did not request the task |
  | `/plow review skip` | lifts the review escalation | a person with write permission who did not request the task |
  | `/plow merge resume` | lifts the pause of plow merge for the team after a reconcile mismatch (PLOW-RECONCILE); it releases no task | the security owner the config names, and nobody else |
  | `/plow fix` | asks for the fix of the review findings on the current head now, without waiting for the quiet time the config sets | a person with write permission |
  | `/plow wontfix` | marks a review finding as one that will not be fixed; free text in a thread never does | a person with write permission who did not request the task; in a team the company lets merge its own tasks, a requester too (PLOW-RECONCILE) |

  How review findings are grouped and answered by a fix attempt is out of this feature's scope; these two commands fix only who may use them.

- plow SHALL apply a command only when its author has the right that command needs, as the code host reports the comment's author and the author's permission level in the repository, never as the caller or the comment's text says (PLOW-PORT-CODE-HOST); an author whose permission the code host port cannot read has none. One policy SHALL decide a person's right for a command and for the matching call of the steps API.
- plow SHALL also take `/plow budget +N`, `/plow retry`, `/plow approve <hash>`, `/plow stop` and `/plow merge resume` from a person's own postCommand call with their token (the `personToken` scheme), which gives the command as text, with the answer to the wait when there is one and an idempotency key, instead of a comment, so that a task with no pull request and no issue on the code host can be answered on every host and without the daemon. The person is the code host actor the token maps to (PLOW-PORT-CODE-HOST), and the right is the same as for a comment. plow SHALL refuse with 403 and the code not_permitted a command given as text by any other caller.
- `/plow start <change>` is no command on a task, because there is none yet: the driver names the comment to intakeTask, which checks its author (PLOW-INTAKE).
- `/plow merge resume` SHALL act on the team of the task it is given on, whatever state that task is in, because a merge that did not match may belong to no task.
- plow SHALL ignore commands in text written by an actor the code host does not report as a person, by the model or by a person without permission in the repository.
- plow SHALL apply no command from a comment that the code host port's `readComment` reports as edited, because someone other than its author may have edited it; an author who changes a command writes a new comment.
- plow SHALL record every command it applies in the journal, with its author; every skip of a review escalation and every third or later deep review included.
- A command SHALL never widen an agent's rights or its sandbox; those change only through the config. A command SHALL NOT release a task that waits on a probe, with one exception: `/plow retry` from the security owner the config names, which also releases the hold on the task's pull request (PLOW-ATTEMPT-STATES).
- plow SHALL apply commands, and plow markers a person set where the host records who set them (PLOW-CAPABILITIES), whether or not the daemon runs: the daemon hands each comment to the core when its webhook arrives, and without the daemon, or where the host sends no webhook, the repository's next [sweep](../../glossary/sweep.md) finds and applies them.
- When a command, a marker or a verification a person records (PLOW-VERIFY) releases a waiting task, the core SHALL re-run the team's CI for the task through the CI port, with the trigger identity, which cannot change the settings of that CI and, where it is an account of the code host, holds less than `maintain` permission in the target repository, and only after it checked the person's right through the code host port (PLOW-PORT-CI, PLOW-PORT-CODE-HOST). The run SHALL be a new one on a protected branch that gets the task's id and nothing else; the team's CI reads the task by that id and calls the step that waited again.
- The same comment handed to plow again SHALL return the same result and apply nothing twice.

#### Scenario: The requester cannot skip the review of their own task
- **Given** a task whose review level was raised
- **When** the person who requested the task comments `/plow review skip` and the driver calls postCommand for that comment
- **Then** plow answers 403 with the code not_permitted
- **And** the escalation stays

#### Scenario: Another person with write permission skips the review
- **Given** a task whose review level was raised
- **When** a person with write permission who did not request the task comments `/plow review skip`
- **Then** plow answers 200 with the outcome applied
- **And** the journal records who skipped the review

#### Scenario: A budget raise lets a stopped task go on
- **Given** a task that waits for a person because its budget is spent
- **When** a person with the right comments `/plow budget +5`
- **Then** plow answers 200 with the outcome applied and the task's budget limit raised by 5
- **And** the task is open again and the core re-runs the team's CI for it through the trigger identity

#### Scenario: A person answers a task that has no pull request
- **Given** a task from an OpenSpec change that waits for a person because its first attempt ended blocked, with no pull request and no issue
- **When** a person with write permission calls postCommand with their own token, the text `/plow retry` and their answer
- **Then** plow answers 200 with the command applied, and the task is open again
- **And** the core starts a new run of the team's CI on a protected branch with the task's id, and the next attempt's brief holds the answer

#### Scenario: A command works without the daemon
- **Given** a team that runs no daemon, and a task that waits for a person because its budget is spent
- **When** a person with the right comments `/plow budget +5` and the repository's scheduled sweep runs
- **Then** the sweep applies the command as postCommand would
- **And** the task is open again and the team's CI re-run for it

#### Scenario: Only someone with write permission who did not request the task drops a finding
- **Given** a review finding on a task that one person requested
- **When** the requester comments `/plow wontfix` on that finding
- **Then** plow answers 403 with the code not_permitted and the finding stays to be fixed
- **And** when another person with write permission comments `/plow wontfix`, plow answers 200 with the outcome applied and records who did

#### Scenario: A probe is not released by the team
- **Given** a task that waits for a person because its attempt was stopped at a probe
- **When** a person of the team with write permission comments `/plow retry`
- **Then** plow answers 403 with the code not_permitted
- **And** the pull request stays on hold for the security owner

#### Scenario: Only the security owner lifts the pause of plow merge
- **Given** a team whose plow merge is paused after a reconcile mismatch
- **When** the team lead comments `/plow merge resume` on a task's pull request
- **Then** plow answers 403 with the code not_permitted and plow merge stays paused for the team
- **And** when the security owner the config names comments it, plow answers 200 with the outcome applied, plow merge is no longer paused, and the journal names who lifted the pause and the mismatches it covers

#### Scenario: Commands that plow refuses
- **Given** a task that is open
- **When** the driver calls postCommand in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the comment was written by a bot | 403 | not_permitted |
  | the comment was edited after it was written | 403 | not_permitted |
  | the comment asks to let the agent reach a new network host | 403 | not_permitted |
  | a person without a lead's right raises the budget above the team's threshold | 403 | not_permitted |
  | `/plow retry` while an attempt of the task is running | 409 | precondition_failed |
  | `/plow merge resume` from the security owner while plow merge is not paused for the team | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the task is unchanged

### Requirement: The final config shows where each value came from
Requirement-ID: PLOW-CONFIG-EXPLAIN
Operations: explainConfig

Teams work differently, so the config comes in layers, and anyone can see which layer set what.

- plow SHALL resolve one config from four layers, company, namespace, repository and profile, read from protected branches at a given SHA, and SHALL find the namespace layer by the namespace's stable id, never by its path (PLOW-PORT-CODE-HOST).
- plow SHALL show the final value of each setting with the layer it came from, and any waiver behind it with its expiry and reason.
- For a bounded setting, such as the budget ceiling, the minimum check or whether plow may merge, a team SHALL only tighten the company's bound. A looser team value SHALL lose to the bound, and the explanation SHALL say so.
- The invariants SHALL show as fixed in code, with no layer able to change them.
- A feature whose capability the platform adapter lacks, or cannot confirm for the repository, SHALL show as off from the invariant layer, naming the capability (PLOW-CAPABILITIES).
- plow SHALL refuse to explain a config it cannot read at that SHA, rather than show a partial one.
- Explaining a config SHALL change nothing and SHALL add nothing to the journal (PLOW-STEPS-CLI).

#### Scenario: Each value names its layer
- **Given** a company bound for the budget ceiling, a namespace that sets the spec source, and a repository profile that sets the harness
- **When** a person calls explainConfig for that repository
- **Then** plow answers 200 with each value and the layer it came from: company, namespace or profile
- **And** the journal is unchanged by the read

#### Scenario: A looser team value loses to the company bound
- **Given** a company that does not allow plow merge, and a repository config that turns it on
- **When** a person calls explainConfig for that repository
- **Then** plow merge shows as off from the company layer, with a note that the repository value lost to the bound

#### Scenario: A waiver shows with its expiry
- **Given** a waiver signed by an administrator that loosens a bound for one repository until a date
- **When** a person calls explainConfig for that repository
- **Then** the loosened value shows the waiver layer, its expiry and its reason

#### Scenario: Explanations that plow refuses
- **Given** a repository where plow is enabled
- **When** a caller calls explainConfig in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller cannot read the repository | 403 | not_permitted |
  | the SHA is on an unprotected branch | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names

### Requirement: The metrics gate fails when a metric is missing
Requirement-ID: PLOW-GATE
Operations: reportGateResult

After a deploy that the team's CI runs, the metrics gate says whether the change behaves, and silence is not a pass.

- The metrics gate SHALL run the profile's Prometheus Query Language (PromQL) queries after a deploy that the team's CI runs, and report each query with its value.
- A query that returns no value, and a metrics backend that does not answer, SHALL be a fail.
- plow SHALL record a fail when any reported query has no value, whatever outcome the gate reports.
- The gate SHALL name the merge it judges as reconcileMerge does, by the repository and the pull request, and never by a task id, which a deploy run has no way to learn. plow SHALL find the task from its own record of that merge, and SHALL refuse with 409 and the code precondition_failed a pull request that belongs to no task or has no recorded merge. A deploy that carries the merges of several tasks reports once for each.
- On a fail plow SHALL mark the task as waiting for a person with the kind `gate_failed`, and the bot-applier SHALL open a revert pull request of the task's merge. plow SHALL never merge it; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-pull-request-a-person-merges.md).
- plow SHALL take the gate's result from a run of the repository's own CI on a protected branch, or on a protected tag, since a team may deploy from one (PLOW-CI-CALLERS), or from a machine identity the config names for the gate of that repository, which a team needs only where its CI signs no token that PLOW-CI-CALLERS takes or its deploy runs outside such a branch or tag. The config SHALL name none by default, and plow SHALL take no gate result from the daemon or from a machine identity named for other steps only.
- The same gate result reported again SHALL change nothing and open no second revert pull request.

#### Scenario: Every metric within its threshold passes
- **Given** a merged task and a gate whose queries all return values within their thresholds
- **When** the gate calls reportGateResult with the outcome passed
- **Then** plow answers 200 with the task's gate passed

#### Scenario: A missing metric is a fail
- **Given** a merged task and a gate query that returns no value
- **When** the gate calls reportGateResult with that query's value null and the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the task waits for a person, and the bot-applier opens a revert pull request of the task's merge that plow does not merge

#### Scenario: A pass with an empty query is recorded as a fail
- **Given** a gate result that reports the outcome passed while one query's value is null
- **When** the gate calls reportGateResult with it
- **Then** plow records the gate as failed

#### Scenario: A failed gate opens the wait on a task that was done
- **Given** a task that is done, because its merge was reconciled as a match
- **When** the gate calls reportGateResult for its pull request with the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the task waits for a person with the kind gate_failed

#### Scenario: A deploy from a protected tag reports its gate
- **Given** a merged task whose change the team's CI deployed in a run of a tag, and a code host that lets only people with `maintain` permission create that tag
- **When** the gate calls reportGateResult with that run's token and the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the bot-applier opens a revert pull request of the task's merge that plow does not merge

#### Scenario: A CI that signs no token reports a failed gate through a machine identity
- **Given** a merged task of a repository whose CI signs no workload identity token, and a gate query that returns no value after the deploy
- **When** the gate in the team's CI calls reportGateResult through the machine identity the config allows for the repository, with that query's value null and the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the task waits for a person, and the bot-applier opens a revert pull request of the task's merge that plow does not merge

#### Scenario: Gate results that plow refuses
- **Given** a task of a repository
- **When** a caller calls reportGateResult in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is a CI job of another repository's CI run | 403 | not_permitted |
  | the caller is a CI job of a run on a tag that people below `maintain` can create, or on an unprotected branch | 403 | not_permitted |
  | the caller is a machine identity the config does not allow for the repository | 403 | not_permitted |
  | the caller presents a person's token | 403 | not_permitted |
  | the pull request belongs to no task, or has no recorded merge | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the task's gate is unchanged

### Requirement: plow reaches code hosts, CIs and trackers only through ports
Requirement-ID: PLOW-PORTS
Operations: intakeTask, postCommand

The core keeps the invariants once, and a platform adapter for each host maps them onto that host or says where it cannot. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md). What is known about each host is in [the host notes](../../../../hosts/README.md), which are facts an adapter starts from and not requirements.

- plow SHALL reach a [code host](../../glossary/code-host.md), a [CI system](../../glossary/ci-system.md) and an issue tracker only through three ports, `codeHost` (PLOW-PORT-CODE-HOST), `ci` (PLOW-PORT-CI) and `tracker` (PLOW-PORT-TRACKER), and SHALL take a webhook only through the event intake of a code host or CI adapter (PLOW-EVENT-INTAKE).
- An installation SHALL configure one adapter for the code host port and one for the CI port, and at most one for the tracker port, each with its own credential, also when one vendor's adapter implements several ports.
- Every reference a port takes or returns, to a [repository](../../glossary/repository.md), a [namespace](../../glossary/namespace.md), a [pull request](../../glossary/pull-request.md), a [CI run](../../glossary/ci-run.md), a [CI job](../../glossary/ci-job.md), a comment, a thread or an actor, SHALL be an opaque value that carries its adapter and the host's stable id; a pull request's is its repository's reference with the host's number for the pull request in that repository. plow SHALL never use a path or a display name alone as an identity, because it changes on rename and another account can take it.
- Where a host gives a project no stable id, as a CI that knows it only by its name, the adapter SHALL say so in its manifest (PLOW-CAPABILITIES), and the project's reference SHALL carry the host instance, the name and a fingerprint of the project's settings taken when a person enabled the project. While the fingerprint differs, it SHALL count as another project, until a person enables it again.
- A CI's project is not always a repository of the code host. The config's company layer SHALL tie each CI project, by the CI's stable id, to the repository it serves.
- Every fact the core uses as evidence, such as who wrote a comment, who approved, which head was merged or which [permission level](../../glossary/permission-level.md) a person holds, SHALL be read from the host through a port, and SHALL never be taken from the caller or from an event.
- When an adapter cannot read a value, it SHALL answer with the value under which the check refuses: permission `none` where a right is granted, `admin` where a right is capped (the bot's posture, the launcher and trigger identities where they are accounts of the code host, and the code host account of a machine identity), may not merge, tag not protected, actor kind `bot`, check `failed`, run proof `none`, the bot's approval counted. When a port does not answer, the step that needs it SHALL refuse, as for any check the core cannot do ([the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md)).
- Only the bot-applier SHALL call a port operation that writes to a target repository (PLOW-ARCH-SINGLE-WRITER). The CI port's operations start and restart runs, and SHALL write nothing to a target repository.
- An adapter SHALL declare what its host cannot do in its capabilities manifest (PLOW-CAPABILITIES), and SHALL NOT stand in for a missing host feature with a weaker one that looks the same, such as a merge that does not send the expected head.

#### Scenario: An unknown permission counts as none
- **Given** a task that waits for a person, and a `/plow retry` comment by an actor whose permission in the repository the code host adapter cannot read
- **When** the driver calls postCommand for that comment
- **Then** plow answers 403 with the code not_permitted
- **And** the task still waits

#### Scenario: A code host that does not answer refuses the step
- **Given** a repository whose code host does not answer
- **When** the driver calls intakeTask for a task of that repository
- **Then** plow answers 409 with the code precondition_failed
- **And** no task is recorded

### Requirement: The code host port gives the core host facts and the single writer's operations
Requirement-ID: PLOW-PORT-CODE-HOST
Operations: mergeTask, postCommand

The code host is where plow writes and where every fact it re-reads lives, so each operation says what a platform adapter must prove.

- The code host port SHALL offer these operations, and an adapter SHALL prove for each what its row names:

  | Operation | What it gives the core | What the adapter proves |
  |---|---|---|
  | `resolveRepository` | the repository's id and the ids of its chain of namespaces, for the config layers and team matching | the ids stay the same when the repository or a namespace is renamed |
  | `protectedHead` | for a branch the core names: whether it is a protected branch now, and whether a commit is on it; the head of the default branch, for the base commit pinned at intake; and for a tag the core names: whether it is protected now, and its commit | the branch refuses direct pushes from anyone below `maintain` and refuses force-pushes, now ([protected branch](../../glossary/protected-branch.md)); an exception to the rule, by name, file pattern, deploy key, system account or bypass right, that lets an account below `maintain` push makes the branch unprotected; a rule whose exceptions the adapter cannot read proves nothing, and another rule it reads completely is enough; the commit is reachable from the branch's head by git ancestry, never judged by a branch name; a tag is protected only while nobody below `maintain` can create, move or delete it; when the answer is no, the adapter names the rule, the account or the key that makes it so |
  | `readFiles` | files at a commit: inputs, config layers, the sources of a brief, the code a verify run tests | content is addressed by the commit's SHA |
  | `readBranchHead` | the head of a branch, or none, to settle a push whose result was unclear | nothing beyond the host's answer |
  | `push` | the commits of an agent branch, pushed through git | it pushes with the bot token, force-pushes only an agent branch, and pushes no agent branch to whose runs, or to the runs of another ref that an account below `maintain` can create at its commits, the repository's CI would expose a machine token kept for its driver, rules it cannot read counting as rules that would (PLOW-ARCH-DRIVER) |
  | `openOrUpdatePullRequest` | a pull request reference with its number and head, kept a draft until verify passes | the pull request is opened as a draft where the host has drafts; a draft is a signal only, never a control, on every host (PLOW-CAPABILITIES) |
  | `markReady` | the pull request out of draft | nothing beyond the host's answer |
  | `readPullRequest` | the head and base commits, the base branch, the head's repository, state, draft and author, who pushed each of its commits, or that the host cannot tell, and the approvals given so far, each with its approver's stable id and the head it was given at, or that the head is unknown | the head's repository is reported, so that a pull request from a fork is visible; who pushed a commit comes from the host's own record, never from the commit's author or committer field; each approver is read from the host, never from the caller or an event, and an approval whose approver the adapter cannot read counts as given by a bot; an approval counts as given at the current head only where the host reports its commit or discards approvals when a commit is pushed |
  | `mergeAtHead` | a merge only at the expected head: merged with its commit, or refused because the head moved or the host's policy refused | the host refuses when the head moved, because it compares the head itself, or a value of the pull request that its documentation says changes with every new head; where the host merges later, the adapter waits and reads the merged head back, and an unclear answer counts as not merged; no auto-merge is used, and where the base branch has a merge queue the call would use, the adapter refuses and a person merges |
  | `readMergeRecord` | who merged, the merged head, the base branch and its head before the merge, the approvals with their actors, and the threads | it is read from the host after the merge |
  | `lastMergeOf` | for files and a commit on a protected branch: the pull request whose merge last changed one of them up to that commit, the commit that merge made, when, and who merged; or that the last change came with no pull request, or that the host cannot tell | who merged comes from the host's own record of the merge, never from a commit's author or committer field |
  | `readApprovalPolicy` | the approvals required, whether the author's and committers' approvals are excluded, code owners, and whether the host enforces the policy | `enforced` is true only when the host really blocks a merge that lacks the approvals |
  | `postComment`, `postThread` | a comment or thread reference; `postThread` also adds a reply to a thread plow opened | every text passes the adapter's sanitizer first, with that host's list of active markup; the one piece of active markup plow writes on purpose, the mention of the person a waiting task asks (PLOW-WAITING), the adapter adds after the sanitizer has run, by that person's stable id |
  | `readComment`, `listCommentsSince` | a comment's author, body, kind and whether it was edited, for `/plow` commands | the author comes from the host, an edit is visible, and comments of different kinds never share an id space |
  | `readThread` | whether a thread is resolved, by whom, and whether its text is unchanged | who resolved it, or the capability is declared missing |
  | `setMarker`, `clearMarker` | a [marker](../../glossary/marker.md) set or cleared on a pull request or an issue | the adapter renders the marker; the core keeps at most one marker of each kind |
  | `readMarkerEvents` | who set or cleared which marker, and when, for start and steering signals | the actor comes from the host's event history |
  | `setStatus` | a status on a commit, for people to see | nothing: the core never reads a status back as evidence |
  | `readHeadChecks` | the overall check state of a pull request's head and its entries, each with its CI run where the host names one | nothing: it is not evidence, and a CI run reference only lets the CI port fetch logs |
  | `readActor`, `whoAmI` | an actor's stable id and kind: `person`, `bot` or `service` | the kind comes from the host's account type or, where the host reports none, from a list by stable id in the config's company layer, never from a name, and unknown is bot; a `service` counts as a bot wherever a requirement excludes a bot, and only a `person` may start or steer a task, approve, resolve a thread or reach a brief |
  | `readPermission` | an actor's permission level in a repository: none, read, triage, write, maintain or admin; and, for a protected branch the core names, whether the actor may merge to it | inherited membership counts, and the adapter publishes its mapping onto the levels; an actor counts as one who may not merge while the adapter cannot tell |
  | `openRevertPullRequest` | a pull request that reverts a merge, which only a person merges | it may be built as git revert, push and a new pull request on any host |
  | `botPosture` | the bot's permission; whether the host's approval policy would count an approval by the bot on a pull request the bot itself opened, and whether it would on other people's pull requests; and whether the bot can change the repository's approval policy, its branch protection or a permission | the bot's write surface is a closed list with no operation that approves, changes an approval policy, changes branch protection or changes a permission |

- plow SHALL grant no right that changes a task, an attempt or a repository below the permission level `write`: every step that acts and every `/plow` command SHALL need at least `write` in the repository; the reads `getTask`, `getAttempt` and `explainConfig` SHALL need at least `read`.
- A [permission level](../../glossary/permission-level.md) SHALL mean what it allows, on every host: `read` reads; `write` pushes to an unprotected branch; `maintain` can change branch protection or the CI's settings; `admin` can change members. An adapter MAY leave a level unused, so a rule such as "below `maintain`" also holds on a host with no such role.
- plow SHALL merge only through `mergeAtHead`, with the commit the bot-applier made from the verdict as the expected head, and SHALL take a refusal because the head moved as a refusal of the merge (PLOW-MERGE).
- The core SHALL read the bot's posture when a repository is enabled, at every intake and in every sweep. The posture SHALL forbid plow's work in a repository where an approval by the bot would count on a pull request the bot itself opened, since some hosts give one permission for opening and for approving a pull request; where the bot can change the repository's approval policy, its branch protection or a permission; or where the bot holds `maintain` or `admin`. A posture the adapter cannot read SHALL count as one that forbids it. While it does, intakeTask SHALL refuse, so that no attempt is paid for in vain, and the bot-applier SHALL push no patch, open no task's pull request, take none out of draft and merge nothing there.
- Where an approval by the bot would count only on other people's pull requests, the adapter SHALL say so, and that alone SHALL NOT forbid plow's work: plow's write surface holds no approval (PLOW-ARCH-NO-APPROVAL), and the reconciler counts every approval by the bot's account as a mismatch (PLOW-RECONCILE).
- A posture that forbids plow's work SHALL NOT silence the calls to a person: the bot-applier SHALL still write the markers and templated comments of a waiting task, the issue of a mismatch, and a revert pull request, which only a person merges (PLOW-WAITING, PLOW-RECONCILE, PLOW-GATE).
- An adapter's sanitizer SHALL neutralize every piece of its host's active markup before any text reaches the host, apart from the mention of the person a waiting task asks, which the adapter adds by that person's stable id after sanitizing (PLOW-WAITING); an adapter without a written list of that markup SHALL write templated text only, never text an agent wrote (PLOW-CAPABILITIES).
- plow SHALL take a person's token (the `personToken` scheme) only when its signature verifies against the key set of the sign-in issuer the installation pins, its `iss` claim is that issuer, its audience is plow and it has not expired, and SHALL refuse any other with 401 and the code identity_invalid. plow SHALL take such a token as one code host actor, by a stable id only: the token's subject is the person's code host user id where the sign-in is the code host's own, and otherwise the code host actor that a mapping in the config's company layer maps that subject to (OQ-44 in [FEAT-0's intent](../../intent.md)); a subject that maps to no code host actor SHALL be refused with 403 and the code not_permitted. The core SHALL then read that actor's kind through `readActor` and its permission through `readPermission`, as for any actor.

#### Scenario: A protected branch that still takes direct pushes is not protected
- **Given** a repository whose default branch has a protection rule that lets people with write permission push to it
- **When** the driver calls intakeTask with the head of that branch
- **Then** plow answers 409 with the code precondition_failed, naming the rule
- **And** no task is recorded

#### Scenario: A head that moved is not merged
- **Given** a task with plow merge on whose pull request met every merge condition at the commit the bot-applier made from the verdict
- **And** a commit pushed to the head branch after the core read the head
- **When** the merge step run calls mergeTask
- **Then** the code host refuses the merge because the head moved, and plow answers 409 with the code precondition_failed
- **And** nothing is merged

#### Scenario: An account the host reports as a bot is a bot, whatever its name
- **Given** a task that waits for a person, and a `/plow retry` comment written by an account the code host reports as a bot, whose name reads like a person's
- **When** the driver calls postCommand for that comment
- **Then** plow answers 403 with the code not_permitted
- **And** the task still waits

#### Scenario: A posture that forbids the push still calls a person
- **Given** a repository whose approval policy was changed after a task's pull request opened, so that an approval by the bot would now count on a pull request the bot itself opened
- **When** a person merges that pull request in a way that does not match the record, and the sweep reconciles it
- **Then** the bot-applier sets the `needs-human` marker, opens the issue that names the mismatch and, for a mismatch of the merge itself, the revert pull request
- **And** plow pushes no patch to that repository and takes no new task there until the posture allows it

#### Scenario: A bot's approval that counts only on other people's pull requests stops no task
- **Given** a repository whose approval policy would count an approval by the bot on other people's pull requests, and not on one the bot itself opened
- **When** the driver calls intakeTask for a change of that repository that meets every other condition of intake
- **Then** plow answers 201 with the task

#### Scenario: Write permission held through a namespace counts
- **Given** a task that waits for a person, and a person who holds write permission in the repository only through membership of its namespace
- **When** that person comments `/plow retry` and the driver calls postCommand for the comment
- **Then** plow answers 200 with the outcome applied

### Requirement: The CI port starts and reads runs, and never hands the core a secret
Requirement-ID: PLOW-PORT-CI
Operations: createAttempt, getAttemptInputs, sweepRepository

An attempt and a step run are CI runs that plow's core starts, so the CI port says how a run is started, how it proves itself and how it is read back.

- The CI port SHALL offer these operations, and a platform adapter SHALL prove for each what its row names:

  | Operation | What it gives the core | What the adapter proves |
  |---|---|---|
  | `startRun` | a CI run and its reference. An attempt's run starts in the attempts repository, through the launcher identity for attempts, with the attempt's id, the SHA it runs at and the start value, and never with its inputs, which reach the VM only from the inputs server (PLOW-ATTEMPT). A step run starts in the team's trusted repository, through the launcher identity for step runs, with only what PLOW-STEP-RUNS names, and never with anything the step acts on. Each starts on a branch that `protectedHead` shows to be protected | the reference comes from the CI's answer or from the queue item that answer names (PLOW-RUN-PROOF); each launcher identity holds only the right to start and read runs of the one CI project it is for, cannot change that project's definition or settings, and holds no more than `write` there where the CI and the code host are one product; no CI job holds its credential |
  | `proveRun` | whether a caller is the run the core started, for its claim and for every later call of a step run (PLOW-RUN-PROOF) | the proof is of the kind the adapter's manifest fixes, and shows everything PLOW-RUN-PROOF asks of that kind; where the CI signs tokens, the adapter reads them by the workload identity profile it publishes (PLOW-ARCH-ADAPTER-CONFORMANCE) |
  | `rerun` | a new run of the team's CI for one task, started through the trigger identity at the head of the target repository's default branch, which `protectedHead` must show to be protected, with the task's id as its only parameter | it is never a run of a pull request's head branch, whose token plow refuses (PLOW-CI-CALLERS) and which could reach a machine token the CI keeps for its driver (PLOW-ARCH-DRIVER), and never a retry of an earlier run or CI job, whose idempotency key would return an attempt that already ended (PLOW-ATTEMPT); the trigger identity cannot change the settings of the CI project it re-runs and, where it is an account of the code host, holds less than `maintain` permission in the target repository |
  | `readRun` | a run's state; whether only its first execution ran; the commit it runs and every source of its CI definition; who or what started it, and whether a person did so by hand; and, where the host gives them, its failure reason and its timeout | every value is the host's own; a failure reason the host does not give is `unknown`, and plow never reads it as an infrastructure failure (PLOW-ATTEMPT-STATES) |
  | `fetchArtifact` | an artifact's bytes, with the digest the core computes of them | the host's own record says that the artifact comes from the first execution of the run the core started, by the reference `startRun` returned; the adapter takes it by the id that record gives it or, where the host gives none, by the run and the artifact's path, refuses bytes that do not match a digest that record holds, and refuses when the run has a second artifact of the same name |
  | `fetchFailedLogs` | the logs of a run's failed jobs | the host masked them, the core scrubs them again, and the adapter never reads the CI's secret store |
  | `protectedPaths` | the paths of the CI definition, for the validator (PLOW-ARCH-PROTECTED-PATHS) | the list is complete for the files of this repository that any CI definition uses: included files, local actions, shared libraries and a custom path of the CI definition; a file the definition names by a pattern or a variable stands for every path that can match it, paths a patch adds included; a part kept elsewhere is listed as an outside source, and a source the adapter cannot read makes the list incomplete; where the adapter cannot make it complete for a repository it gives none, and the validator refuses every patch there (PLOW-ARCH-PROTECTED-PATHS) |
  | `verifyHardening` | pass or fail for an attempts repository or a trusted repository, at one commit of its CI definition, with the list of what failed | the adapter reads every setting of its host that the hardening check below needs, and reports each one it cannot read as failed |
  | `idempotencyKey` | a key, read from a run's environment, that a retried job keeps, where the CI can retry a job; none where every retry is a new run (PLOW-CLI-COMMANDS) | nothing beyond the host's values |

- The hardening check SHALL be the same on every CI. It SHALL fail for an attempts repository or a trusted repository, at one commit of its CI definition, while any item below holds there, and a setting the adapter cannot read SHALL count as failed. An item is for both repositories unless it says otherwise. Untrusted code here is what runs in an attempt's VM and, in a verify run, the patch's code.

  | Item | The check fails while | Why it matters |
  |---|---|---|
  | 1 | anyone but the accounts that may change the branch protection itself may push or force-push to the branch runs start on; in the trusted repository, also while anyone but the people the config's company layer names, and plow's own accounts, may push or merge there | whoever may change the CI definition can change the job that reports on their own code |
  | 2 | a setting the CI keeps outside the commit, an include, a shared library, an action, an organization policy or a run parameter can add, replace or change a job of the run at that commit; in the trusted repository, also while anyone but the people item 1 names may change the settings the CI keeps outside the commit; a setting that only says where the CI definition lies, such as its repository, its branch or its path, does not fail this item while the adapter reads it, finds the value the config's company layer pins for that CI project, and the place it names is in this repository, on the branch runs start on | the core accepts a run by the commit of its CI definition, so that commit has to say everything the run does |
  | 3 | a job can run on a runner outside the pool the config names for it | only that pool is set up to close the network around untrusted code |
  | 4 | a right of a credential the CI puts into a job is on, although the host lets one switch it off; in the trusted repository, also while such a credential in the job that runs a patch's code can push there or carries rights in another repository | the closed network path would be the only thing that holds it |
  | 5 | a variable, a secret or a stored credential of any level can reach a job that runs untrusted code | that code could read it |
  | 6 | the automatic retry of a job, or debug output that prints variables, is on | a second execution voids the run (PLOW-RUN-PROOF), and people and other jobs can read a log |
  | 7 | a job that runs untrusted code can save a cache that another run, or a job calling plow, restores | that code could change the job that calls plow, or the outcome of another patch's run |
  | 8 | the run proof is `signed`, and a job other than those the CI package names can get a workload identity token that plow accepts, whatever audience it asks for | untrusted code could prove itself as the run |
  | 9 | a job takes the core's address from a value that whoever starts the run, or a run that triggers it, can set | the job would show its proof to somebody else |

- The adapter's manifest SHALL list the rights of a credential the CI puts into a job that no setting can turn off. Whether taking the credential away and closing the network path is enough against them, and how plow knows that a runner pool is really closed, is OQ-48 in [FEAT-0's intent](../../intent.md).
- plow SHALL run the hardening check of the attempts repository before it registers each attempt, and again before it hands the attempt's run its attempt ticket, at the commit that run runs (PLOW-RUN-PROOF). plow SHALL start no attempt while the check fails or cannot be done, naming what failed.
- plow SHALL start no step run in a trusted repository whose hardening check fails or cannot be done, and SHALL take no step and no verify result (PLOW-VERIFY) from one. It SHALL run that check when a driver asks for a step run, which it then refuses with 409 and the code precondition_failed, naming what failed. It SHALL run it again when the run claims and before each step the run calls, on the CI definition at the commit the run runs, and then refuses that call with 403 and the code not_permitted (PLOW-RUN-PROOF, PLOW-STEP-RUNS). A verification a person records has no run to check (PLOW-VERIFY).
- The hardening check is plow's alone. sluice knows no CI, holds no code host credential and shares no code with plow ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), so no other check stands between a weak attempts repository and an attempt ticket.
- The hardening check SHALL read the settings of the attempts repository and the trusted repository through an identity of its own that holds no right in a target repository. Its credential SHALL only read, and only the core SHALL hold it. Where a host shows a setting only to its administrators, that identity's account holds that role, and the adapter's manifest SHALL say so. plow SHALL read the protection rules of a target repository with a credential that can only read too, which the manifest names. Which account reads the settings where a host shows them only to its highest roles is OQ-49 in [FEAT-0's intent](../../intent.md).
- The scheduled sweep SHALL run the hardening check of each of the team's attempts repositories again. While it fails or cannot be done there, plow SHALL revoke the repository's open attempts on the gateway, so that neither their tickets nor their keys buy anything more, SHALL start no attempt there, and SHALL name what failed.
- plow SHALL take an attempt's patch and report (PLOW-VALIDATE), and the outcome and report of a verify run (PLOW-VERIFY), only through `fetchArtifact`, from the first execution of the run the core started, and never from the caller. An attempt a person provided (PLOW-PROVIDE) has no run; PLOW-VALIDATE says where plow takes its patch from.
- A round that fixes a failed CI run SHALL get only the logs `fetchFailedLogs` gives, masked by the host and scrubbed by the core, and never a CI variable or secret of the repository.
- plow SHALL ship the steps CLI, the scheduled sweep and the metrics gate to each CI as one CI package of that CI's own kind; this is how plow is distributed, not an operation of the port.

#### Scenario: A failed hardening check starts no attempt
- **Given** an attempts repository whose CI gives each job a credential that can push, although the host has a setting that turns that right off
- **When** the driver calls createAttempt for a task of the team that owns that attempts repository
- **Then** plow answers 409 with the code precondition_failed, naming the hardening item that failed
- **And** no attempt is recorded and no run is started

#### Scenario: An attempts repository that stops passing the hardening check loses its open attempts
- **Given** a team's attempts repository with a running attempt, which passed the hardening check when the attempt started, and whose protected branch has since been opened to pushes from people with write permission
- **When** the scheduled sweep runs the hardening check of that repository again
- **Then** plow revokes that attempt on the gateway, naming the hardening item that failed
- **And** plow starts no attempt in that repository until the check passes

#### Scenario: Logs of a failed run reach a fix round without secrets
- **Given** a failed run of a task's pull request whose log prints the value of a masked CI variable
- **When** the next attempt with the reason fix_ci calls getAttemptInputs with its attempt ticket
- **Then** the inputs hold the failed jobs' logs with that value masked
- **And** the inputs hold no CI variable or secret of the repository

### Requirement: The tracker port gives issue snapshots and start signals with their actors
Requirement-ID: PLOW-PORT-TRACKER
Operations: intakeTask, reconcileMerge

An issue is one of a task's sources and plow's way to call people, and some teams keep their issues apart from their code host.

- The tracker port SHALL offer `readIssueSnapshot`, which gives an issue's body, attachments and hash, when the body or an attachment last changed, or that the tracker cannot tell, and its author, the author as the code host actor the tracker adapter maps the tracker's account to, or none when it maps to no code host actor; `readStartSignal`, which gives who started a task from an issue, as the code host actor the tracker adapter maps the tracker's account to, or none when it maps to no code host actor, and how and when; and `openIssue`, which opens an issue in a repository's tracker.
- A platform adapter that serves the tracker port apart from the code host SHALL map a tracker account onto a code host actor only by stable ids, the tracker account's id to a code host user id, through a mapping in the config's company layer, as for a person's sign-in (OQ-44 in [FEAT-0's intent](../../intent.md)), and never by a name, a username or an email address; an account that the mapping does not name, or names for more than one code host actor, SHALL map to none.
- Where the installation configures a tracker, the code host's platform adapter MAY serve the tracker port from the code host's own issues; otherwise a platform adapter of the tracker's own SHALL serve it.
- plow SHALL freeze an issue's text and attachments by the hash `readIssueSnapshot` gives (PLOW-INTAKE).
- plow SHALL refuse the start when `readStartSignal` names no code host actor, as it refuses a person without the right to start a task.
- Only the bot-applier SHALL call `openIssue`, and only with text that passed the sanitizer of the adapter serving the tracker port, which neutralizes that tracker's active markup by its published list, covering at least the categories PLOW-APPLY names; a tracker adapter without such a list SHALL write templated text only, never text an agent wrote (PLOW-CAPABILITIES, PLOW-ARCH-ADAPTER-CONFORMANCE).
- With no tracker configured, plow SHALL turn the issue spec source off, and SHALL write what it would have put into an issue, such as a reconcile mismatch, as a pull request comment with the `needs-human` marker instead.

#### Scenario: A start signal from an actor the code host does not know is refused
- **Given** a tracker adapter apart from the code host adapter, and an issue whose start signal it reports as set by an account that maps to no code host actor
- **When** the driver calls intakeTask for that issue
- **Then** plow answers 403 with the code not_permitted
- **And** no task is recorded

#### Scenario: No tracker turns the issue source off
- **Given** an installation with no tracker configured
- **When** the driver calls intakeTask with the source kind issue
- **Then** plow answers 409 with the code capability_missing, naming the tracker
- **And** no task is recorded

#### Scenario: A mismatch without a tracker goes into the pull request
- **Given** an installation with no tracker configured, and a merge whose head is not the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch
- **And** the bot-applier writes the mismatch into a comment on the pull request, sets the `needs-human` marker, and opens no issue

### Requirement: Event intake authenticates a delivery and hands the core only a pointer
Requirement-ID: PLOW-EVENT-INTAKE
Operations: receiveHostEvent, sweepRepository

A webhook only says where to look; the core reads what happened from the host. See [the sweep decision](../../adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md).

- The event intake of a code host or CI platform adapter whose host sends deliveries SHALL offer `verifyDelivery`, which authenticates a delivery from its headers and raw body and gives its delivery id or a refusal; `normalize`, which turns an authenticated delivery into a host event; and `webhookHealth`, which says whether a repository's webhook is `on`, `off` or `none` where an identity the config names may read that, and `unknown` otherwise. An adapter whose host sends no deliveries SHALL say so in its manifest, and the scheduled sweep SHALL do that work alone (PLOW-SWEEP).
- `verifyDelivery` SHALL authenticate a delivery over its raw body, with the strongest scheme the host offers, and SHALL refuse a delivery from a webhook that has no secret. A scheme that does not sign the raw body, such as a shared token sent as plain text, SHALL count as no authentication.
- `verifyDelivery` SHALL apply a replay window only where the host signs the delivery's timestamp; elsewhere the daemon SHALL rely on the delivery id and on the core's own reads.
- The delivery id SHALL be the host's own id where the host keeps it across retries, otherwise one derived from the authenticated body; the daemon SHALL handle each id once (PLOW-EVENTS) and rely on the core's re-reads where a retry cannot be recognized.
- `normalize` SHALL give a host event with one kind, `pull_request_merged`, `pull_request_updated`, `comment_created`, `marker_changed` or `ci_run_failed`, the repository and a reference to the pull request, comment or run, or no host event for a delivery that the adapter's published event mapping maps onto none of these kinds (PLOW-ARCH-ADAPTER-CONFORMANCE). The core SHALL use a host event only as a pointer, and SHALL use no value of the delivery's payload as a fact.
- Where a host, or a version of it that the adapter supports for its other ports, offers no way to authenticate a delivery, the adapter SHALL declare `delivery_auth` missing for it (PLOW-CAPABILITIES), the daemon SHALL take no webhook from it, and the scheduled sweep SHALL do that work alone (PLOW-SWEEP).
- The sweep SHALL report each repository's webhook as `webhookHealth` gives it, and SHALL report a state it cannot read as `unknown`, never as `on`.

#### Scenario: A payload's merged head is not evidence
- **Given** a pull request event whose payload names the commit the bot-applier made from the verdict as the merged head of a merge by the bot
- **And** the code host reports another head for that merge
- **When** the delivery reaches receiveHostEvent and the core reconciles the merge
- **Then** the reconciliation records the head the code host reports
- **And** its outcome is mismatch

#### Scenario: A delivery from a webhook without a secret is refused
- **Given** a delivery from a webhook that has no secret
- **When** it reaches receiveHostEvent
- **Then** the daemon answers 401 with the code identity_invalid
- **And** nothing is stored

#### Scenario: A host whose deliveries cannot be authenticated is swept
- **Given** a host version for which the adapter's capabilities manifest declares `delivery_auth` missing, and a pull request a person merged on that host
- **When** the repository's scheduled sweep calls sweepRepository
- **Then** plow answers 200 with that merge reconciled
- **And** no delivery from that host was handled by the daemon

### Requirement: Host webhooks are checked and handled once
Requirement-ID: PLOW-EVENTS
Operations: receiveHostEvent

The optional daemon reacts to the code host and the CI, which may deliver an event twice or not at all.

- The daemon SHALL accept a webhook only when the event intake of the platform adapter that the delivery's path names authenticates the delivery over its raw body, in the strongest scheme the host offers, and SHALL refuse a delivery from a webhook that has no secret. Where the host signs the delivery's timestamp, the daemon SHALL also refuse a timestamp outside the window the config sets (PLOW-EVENT-INTAKE).
- The daemon SHALL store each delivery by its delivery id, as the event intake gives it, before handling it, and SHALL handle each id once.
- An event caused by the bot-applier's own write, as its action journal shows, SHALL NOT start a new run.
- As a driver, the daemon SHALL call the same steps a team's CI would: reconcileMerge for a merged pull request, postCommand for a comment, or intakeTask for a comment `/plow start <change>`, sweepRepository for a plow marker, whose setter the sweep reads from the code host (PLOW-SWEEP), and, when the profile's order says so, createAttempt with the reason fix_ci for a failed CI run of a task's pull request. It SHALL take each event only as a pointer, and each step SHALL read its facts from the host (PLOW-EVENT-INTAKE).
- Because no host guarantees delivery, the daemon SHALL also call the [sweep](../../glossary/sweep.md) of each repository on a schedule, which reconciles through the code host port and reports a webhook the host turned off. Without the daemon, a scheduled call of the sweep SHALL do the same.

#### Scenario: A signed merge event is handled
- **Given** a pull request merge event signed with the repository's webhook signing secret, in the scheme the adapter declares
- **When** the host delivers it to receiveHostEvent
- **Then** the daemon answers 202
- **And** the core reconciles that merge

#### Scenario: A delivery repeated by the host is handled once
- **Given** a delivery the daemon already handled
- **When** the host delivers the same delivery id again
- **Then** the daemon answers 202
- **And** nothing is handled a second time

#### Scenario: A bad signature is refused
- **Given** a webhook whose signature does not match its body
- **When** it is delivered to receiveHostEvent
- **Then** the daemon answers 401 with the code identity_invalid
- **And** nothing is stored

#### Scenario: The bot's own push starts nothing
- **Given** a pull request update event caused by a commit the bot-applier pushed, recorded in its action journal
- **When** the host delivers the event to receiveHostEvent
- **Then** the daemon answers 202
- **And** no new attempt starts

### Requirement: A scheduled sweep does what webhooks and timers do, so the daemon stays optional
Requirement-ID: PLOW-SWEEP
Operations: sweepRepository

A host may not deliver a webhook, and a team may run no daemon at all, so one scheduled call
catches up. See [the sweep decision](../../adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md).

- plow SHALL offer a [sweep](../../glossary/sweep.md) of one repository, which a driver calls on a schedule: a scheduled CI run of the repository, a cron script through its machine identity, or the daemon's timer.
- A CI run that calls the sweep with its workload identity token SHALL be one that the CI's own schedule started on the repository's protected default branch, or one that the machine identity the config allows for the repository's sweep started, as the CI port's `readRun` shows, and only in its first execution. plow SHALL refuse with 403 and the code not_permitted a sweep from any other CI run, a scheduled run a person started by hand included. Where the CI names neither the schedule nor who started the run, the sweep SHALL be called with that machine identity's own token.
- Where the CI runs a schedule as a code host account, so that the run carries that account's rights, the core SHALL also read that account's kind through the code host port's `readActor` and its permission through `readPermission` in every such sweep. It SHALL refuse the sweep with 403 and the code not_permitted unless the account is the one the config names for the repository's sweep, and is a `bot` or a `service` holding no more than `write` in the repository. A kind or a permission the adapter cannot read SHALL refuse the sweep. An account the CI only names as the actor of a scheduled run, whose rights the run does not carry, is no such account.
- The sweep SHALL reconcile every merge into the repository that is not reconciled yet, as reconcileMerge would.
- The sweep SHALL record the end of every attempt of the repository's tasks whose CI job has ended or whose start is lost, and the result of every verify run of theirs that has ended, as getAttempt would (PLOW-ATTEMPT-STATES).
- The sweep SHALL ask the core for the verify step run of each applied attempt of the repository's tasks whose verify has not run, as requestStepRun would, on every CI on which a step run can start, so that a team without the daemon gets its verify results (PLOW-STEP-RUNS).
- The sweep SHALL apply every `/plow` command and every plow marker that people wrote or set on the repository's tasks since the last sweep, as postCommand would, checking each author's right through the code host port; a marker whose setter the host cannot name SHALL count for nothing (PLOW-CAPABILITIES).
- The sweep SHALL send the reminders and escalations that are due, SHALL stop each task whose deadline has passed, with a report, SHALL look for free places and call the tasks first in line, of every team (PLOW-CAPACITY), and SHALL start each deep review held over until what held it back has passed, such as the team's daily ceiling once the next day has begun (PLOW-REVIEW, PLOW-RECONCILE).
- The sweep SHALL read again the units of each open task through its adapter, and SHALL make a task whose units left the source without a merged pull request wait for a person with the kind `orphan`; units that left after their pull request was merged are done.
- The sweep SHALL report the repository's webhook as the event intake's `webhookHealth` gives it: off when the host turned it off, and a state it cannot read as unknown, never as on (PLOW-EVENT-INTAKE).
- The sweep SHALL read the bot's posture in the repository again (PLOW-PORT-CODE-HOST), and SHALL run the hardening check of each attempts repository of the repository's team again, revoking the open attempts of one that fails (PLOW-PORT-CI).
- The sweep SHALL handle no item twice, whether a webhook or an earlier sweep handled it. An item it cannot handle because the code host, the CI or the gateway does not answer SHALL be left for the next sweep and listed as deferred. The hardening check is no such item: one that cannot be done because the code host or the CI does not answer SHALL count as failed (PLOW-PORT-CI).
- The sweep SHALL take no artifact from its caller and SHALL start no attempt of the kind plan, tests or code, push nothing and merge nothing; every write it causes, a deep review that a reconciliation or a command it applies has run included, is one the core would make for the matching webhook, or is the verify step run requestStepRun would start and what the core does when it records that run's result (PLOW-VERIFY).

#### Scenario: A merge the webhook missed is reconciled
- **Given** a team that runs no daemon, and a task whose pull request a person merged at the commit the bot-applier made from the verdict
- **When** the repository's scheduled CI run runs `plow sweep --repository` for the repository
- **Then** plow answers 200 with that merge reconciled as a match
- **And** the task is done when every unit is done

#### Scenario: A sweep asks for the verify run nobody asked for
- **Given** a team that runs no daemon, and an applied attempt whose verify no driver asked for
- **When** the repository's scheduled CI run runs `plow sweep --repository` for the repository
- **Then** the core starts the attempt's verify step run in the team's trusted repository, and the result names the attempt
- **And** the sweep itself pushes nothing and merges nothing

#### Scenario: A sweep records a verify run that ended
- **Given** a team that runs no daemon, and an applied attempt whose verify run ended and left the outcome passed for the attempt's patch digest
- **When** the repository's scheduled CI run runs `plow sweep --repository` for the repository
- **Then** the core reads the result from that run, and the attempt is verified
- **And** the sweep starts no second verify run for it

#### Scenario: A second sweep handles nothing twice
- **Given** a sweep that applied a `/plow retry` comment and reconciled a merge
- **When** the sweep runs again with nothing new in the repository
- **Then** plow answers 200 with no reconciliation and no command
- **And** the team's CI is not re-run for the task again

#### Scenario: A code host outage defers an item
- **Given** a merge into the repository that is not reconciled, and the code host does not answer when the reconciler reads the merged head
- **When** the sweep runs
- **Then** plow lists that merge as deferred and records no reconciliation for it
- **And** the next sweep reconciles it

#### Scenario: Units that vanished without a merge call a person
- **Given** a task from a loam feature whose units left `loam tasks` while its pull request was not merged
- **When** the sweep runs
- **Then** the task waits for a person with the kind orphan
- **And** the task is not counted as done

#### Scenario: A webhook that the host turned off is reported
- **Given** a repository whose webhook the host turned off after failed deliveries
- **When** the sweep runs
- **Then** the result reports the webhook as off
- **And** the merges and comments the webhook missed are handled by the sweep

#### Scenario: Sweeps that plow refuses
- **Given** a repository where plow is enabled
- **When** a caller calls sweepRepository in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is a CI job of another repository's CI run | 403 | not_permitted |
  | the caller is a CI job of a run that neither the CI's own schedule nor the allowed machine identity started, such as a scheduled run a person started by hand | 403 | not_permitted |
  | the caller is a CI job of a scheduled run on a branch other than the protected default branch | 403 | not_permitted |
  | the CI run of the caller was executed again | 403 | not_permitted |
  | the CI runs the schedule as a code host account that is not the one the config names for the sweep, is not a bot or a service, or holds more than write permission | 403 | not_permitted |
  | the caller is a machine identity the config does not allow for the repository | 403 | not_permitted |
  | the caller presents a person's token | 403 | not_permitted |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is handled

### Requirement: A capability an adapter lacks turns its feature off, never on
Requirement-ID: PLOW-CAPABILITIES
Operations: explainConfig, mergeTask, sweepRepository

Hosts differ exactly where plow's guarantees sit, so a gap shows as a refusal that names it, never as a pass. See [the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md).

- Each platform adapter SHALL ship a capabilities manifest by plow's schema `plow/capabilities`. For each [capability](../../glossary/capability.md) below whose "Declared by" cell names a port the adapter serves, it says whether the adapter has it and for which host versions, and for `run_proof` which kind its CI gives. It also says about its host what PLOW-PORTS, PLOW-PORT-CI and PLOW-EVENT-INTAKE ask for. The code host adapter's manifest also says how short it keeps a bot token's life, by revocation, rotation or expiry. plow takes `tracker` from the installation's config.
- A capability SHALL count as missing when the manifest of the adapter configured for its port does not name it, or when that adapter cannot confirm it for the repository. An adapter of another port neither adds it nor removes it.
- The config resolver's invariant layer SHALL refuse to turn on a feature whose capability is missing, and the explanation SHALL show the feature as off from the invariant layer, naming the capability in the value's `capability` field (PLOW-CONFIG-EXPLAIN).
- When the team turned a feature on and the invariant layer turned it off, or a step finds at run time that a capability is missing for the repository it acts on, the step SHALL refuse with 409 and the code `capability_missing`, naming the capability, and SHALL change nothing. A feature the team left off SHALL be refused as before.
- plow SHALL degrade as this table says:

  | Capability | Declared by | What it promises | When it is missing |
  |---|---|---|---|
  | `run_proof` | the CI adapter | the kind of [run proof](../../glossary/run-proof.md) a run on that CI gives: `signed`, `read_back` or `none` (PLOW-RUN-PROOF). A kind the adapter cannot confirm for the repository counts as `none` | at `read_back`, plow merge is off and a person merges; at `none`, no attempt and no step run starts on that CI either, and plow still takes an artifact a person provides (PLOW-PROVIDE) |
  | `merge_at_head` | the code host adapter | the host refuses a merge when the head moved, as PLOW-PORT-CODE-HOST has `mergeAtHead` prove it | plow merge is off; a person merges, and the reconciler still checks the merge |
  | `approvals_enforced` | the code host adapter | the host blocks a merge that lacks the approvals its policy requires, as read for each repository | plow merge is off for that repository |
  | `label_history` | the code host adapter | pull requests carry labels, and the host records who set or cleared each one | label input is off: markers show as a pinned comment and a status, no label is taken as input, and `/plow` comments take its place |
  | `thread_resolver` | the code host adapter | the host says who resolved a thread | a thread whose resolver the host cannot name counts as not in order, a reconcile mismatch; the thread of one of vizzori's findings closes nothing there, so that the finding is closed only by a person's `/plow wontfix` or, where the config allows it, by vizzori's answer on the fix (PLOW-MERGE); an adapter's own feature may add a command for it |
  | `markup_sanitizer` | the code host adapter, and the tracker adapter for what it writes to its tracker | a written list of the host's active markup, which the sanitizer neutralizes | the adapter writes templated text only, never text an agent wrote |
  | `tracker` | the installation's config (an adapter is configured for the tracker port, PLOW-PORTS) | an issue tracker is configured (PLOW-PORT-TRACKER) | the issue spec source is off, and mismatches go into a pull request comment with a marker |
  | `delivery_auth` | the event intake of the adapter whose host sends the delivery | the host authenticates its webhook deliveries | the daemon takes no webhook from the host, and the sweep runs alone |
  | `run_reference` | the CI adapter | the CI's answer to a start gives the run's reference, directly or through the queue item it names | no attempt and no step run starts on that CI |
  | `run_artifact` | the CI adapter | the CI's own record says which run, and which execution of it, an artifact comes from | no attempt and no verify run starts on that CI |

- plow SHALL take no marker as input whose setter the host cannot name, whatever the manifest says.
- plow SHALL treat a draft as a signal on every host and never as a control: whatever the draft state, plow SHALL merge no head whose verify did not pass, and the reconciler SHALL count a person's merge of a pull request whose verify failed or never ran as a mismatch (PLOW-RECONCILE).
- The floor of approvals PLOW-MERGE sets SHALL hold whatever the host enforces.

#### Scenario: plow merge stays off on a CI whose run proof is read back
- **Given** a company and a team that both turn plow merge on, for a repository whose CI has the run proof `read_back`
- **When** a person calls explainConfig for that repository
- **Then** plow merge shows as off from the invariant layer, naming the capability run_proof

#### Scenario: Approvals the host does not enforce keep plow from merging
- **Given** a task whose team turned plow merge on, a CI whose run proof is `signed`, and a repository whose approval policy the code host reports as not enforced
- **When** the driver calls requestStepRun for the step `merge` of a pull request that meets every other merge condition
- **Then** plow answers 409 with the code capability_missing, naming approvals_enforced
- **And** nothing is merged

#### Scenario: A marker whose setter cannot be named is ignored
- **Given** an adapter whose capabilities manifest declares `label_history` missing, and a pull request of a waiting task on which someone set the plow marker that releases it
- **When** the scheduled sweep calls sweepRepository
- **Then** the sweep applies no marker
- **And** the task still waits

#### Scenario: A marker without a named setter is ignored whatever the manifest says
- **Given** an adapter whose capabilities manifest declares `label_history`, and a pull request of a waiting task on which the plow marker that releases it was set by an actor the code host's label history does not name
- **When** the scheduled sweep calls sweepRepository
- **Then** the sweep applies no marker
- **And** the task still waits

### Requirement: Every run the core starts proves itself before it gets anything, the same way on every CI
Requirement-ID: PLOW-RUN-PROOF
Operations: claimRun, createAttempt, requestStepRun

The core starts every attempt and every step run itself, so it has to answer one question on every CI: is this caller the run I started? See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

- Before the core gives a run anything, the CI port's `proveRun` (PLOW-PORT-CI) SHALL show that the caller is the job the CI package names, in the first execution of the run the core started, under the CI definition at the commit the core accepted.
- The [run proof](../../glossary/run-proof.md) SHALL be of one kind for each CI, which its adapter's manifest fixes for each host version it names, and the adapter confirms for each repository (PLOW-CAPABILITIES). The call SHALL NOT choose the kind, and the core SHALL take no weaker proof in its place.

  | Kind | What proves the run | What it allows |
  |---|---|---|
  | `signed` | a [workload identity token](../../glossary/workload-identity-token.md) the CI signs, with plow as its audience, that names the run. The repository, the execution, the job and the commit of the CI definition come from the token or, where it does not carry them, from the CI's own API, read by the core for the run it started. The job is also shown when, under that definition, only the one job the CI package names can get such a token | attempts, step runs and, when the team turned it on, plow merge |
  | `read_back` | a key pair the CI package makes in the run. It publishes only the public key, with the start value the core gave this run, in an output the CI attributes to the run; the core reads the first such line through the CI port and takes calls signed by that key | attempts and step runs; a person merges |
  | `none` | anything else | nothing starts on that CI |

- At `read_back`, the CI package SHALL make the key and publish the line before the run fetches any code or prints any text that does not come from the CI package or from the CI's own runner, SHALL keep the private key out of everything the CI stores, and SHALL destroy it before any untrusted code runs. The start value SHALL be random and new for each start, so that nobody can know it before that start. The core SHALL read only the first bytes of that output, up to a fixed limit, and only for a run that still waits for its proof.
- A run SHALL prove itself once, before any untrusted code in it starts, and the proof SHALL open exactly one thing, which the core's record of the run decides and never the caller: for an attempt's run, its [attempt ticket](../../glossary/attempt-ticket.md); for a validate, apply or merge run, its [step ticket](../../glossary/step-ticket.md); for a verify run, the inputs PLOW-VERIFY names. From then on the core SHALL refuse any other key and any other job's token of that run. The caller that proved itself MAY claim again and SHALL get the same answer, or, while the attempt has no key yet, a new attempt ticket that voids the one before.
- Only the first execution of the run SHALL count. A re-run, a retry or a second execution of any of its jobs SHALL void the run: the core SHALL give it nothing more, take nothing more from it, and record it in the journal.
- The core SHALL take a run's reference only from the CI's answer to its own `startRun` call, or from the queue item that answer names, and SHALL never look for a run by its parameters, its name or its time. It SHALL record the start in the journal before the call. A start whose reference neither the CI's answer nor its queue item gave, or the core did not store, SHALL count as lost; one whose queue item still waits SHALL NOT. A start the core stopped before making SHALL count as lost too. For a lost start the core SHALL accept no proof, an attempt then SHALL end as failed for infrastructure (PLOW-ATTEMPT-STATES), and for a step run the next request SHALL start a new one.
- Before it gives a run anything, the core SHALL read back from the CI the commit the run runs and every source of its CI definition, and SHALL give it nothing unless that is a commit on the protected branch, as the code host port's `protectedHead` proves it, at which the repository's hardening check passed (PLOW-PORT-CI).
- The core SHALL record the kind of the proof, the execution and the accepted key in the journal before it hands anything over. After a restart it SHALL use that record and SHALL NOT read the key from the CI again.
- Every later call of a step run SHALL carry the proof again: at `signed` the token, and at `read_back` a signature by the proved key over the method, the path, the digest of the body, the ticket, the time and an id used once. The core SHALL refuse a ticket that comes without it, and an id it has seen.
- A failed proof SHALL change nothing. The core SHALL read the CI for proofs at a bounded rate, and SHALL answer a claim whose key is not visible yet with 409 and the code precondition_failed, so that the run asks again.
- Where the kind is `none`, createAttempt and requestStepRun SHALL refuse with 409 and the code capability_missing, naming `run_proof`, and SHALL reserve and start nothing. A deep review that PLOW-REVIEW, a command or PLOW-RECONCILE calls for there SHALL NOT start; it SHALL count as a deep review that failed (PLOW-REVIEW, PLOW-ATTEMPT-STATES), so that a person decides in its place, and the journal SHALL record that `run_proof` is missing.
- plow merge SHALL need the kind `signed` for every run plow started for the attempt, the merge run included, as the journal records them and never as the CI could prove them today; a run that never proved itself, and that plow gave nothing and took nothing from, does not count (PLOW-MERGE, PLOW-CAPABILITIES).

#### Scenario: A run with a signed token claims its step ticket
- **Given** a CI whose run proof is `signed`, and a validate run the core started for a finished attempt
- **When** the job the CI package names calls claimRun with its workload identity token
- **Then** plow answers 200 with a step ticket for validateAttempt and that attempt
- **And** the journal holds the kind `signed` and the run's first execution

#### Scenario: A run with no signed token proves itself with a key
- **Given** a CI whose run proof is `read_back`, and an attempt run the core started, whose first output line holds a public key and the start value the core gave the run
- **When** the run calls claimRun, signed with the private key
- **Then** the core reads the public key from the CI and answers 200 with the attempt's ticket
- **And** no secret has passed through the CI's variables, parameters, artifacts or logs

#### Scenario: A key the patch's code publishes proves nothing
- **Given** a verify run on a CI whose run proof is `read_back`, which has already claimed its inputs
- **When** the patch's code prints another public key in the same form, and somebody calls claimRun signed with its private key
- **Then** plow answers 403 with the code not_permitted
- **And** the attempt's verification is unchanged

#### Scenario: A re-run proves nothing
- **Given** a verify run the core started, whose tests failed
- **When** a person runs the same run again from the CI's own page, and its job calls claimRun
- **Then** plow answers 403 with the code not_permitted
- **And** the journal records that the run was executed again

#### Scenario: A run somebody started by hand is never taken for the core's
- **Given** a core that stopped after it asked the CI for a run and before it stored the reference, and a run a person started by hand with the same parameters
- **When** the core starts again and a driver asks for the step once more
- **Then** the core starts a new run and takes calls only from that one

#### Scenario: A CI that signs its tokens takes no key instead
- **Given** a CI whose run proof is `signed`
- **When** a job of the run the core started calls claimRun with a key it published, and no token
- **Then** plow answers 401 with the code identity_invalid

#### Scenario: A run at another commit gets nothing
- **Given** a trusted repository whose protected branch moved, between the hardening check and the start of a run, to a commit at which that check fails
- **When** the run calls claimRun with a valid proof
- **Then** plow answers 403 with the code not_permitted, because the hardening check did not pass at the commit the run runs

#### Scenario: Claims that plow refuses
- **Given** an attempt of a task of a repository where plow is enabled
- **When** a job calls claimRun in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid proof | 401 | identity_invalid |
  | the proof is of another run than the one the core started | 403 | not_permitted |
  | the proof is of another job than the one the CI package names | 403 | not_permitted |
  | the run was executed again | 403 | not_permitted |
  | another caller of the run has already proved itself | 403 | not_permitted |
  | the repository fails its hardening check at the run's commit | 403 | not_permitted |
  | the CI does not show the run's public key yet | 409 | precondition_failed |
  | the run is an attempt's, and the gateway gives no ticket for it or the core cannot read its job's timeout | 409 | precondition_failed |
  | the core started no run for that attempt and that step | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no ticket and no input is handed out

### Requirement: The core itself starts every run that signs, pushes, verifies or merges
Requirement-ID: PLOW-STEP-RUNS
Operations: requestStepRun, claimRun, validateAttempt, applyAttempt, mergeTask

A team's CI could edit the job that reports on its own code, so plow takes these steps only from a run it started itself, on every CI. See [the step order decision](../../../../architecture/adrs/0004-driver-sets-step-order.md).

- Three steps are privileged: validateAttempt, which signs a verdict; applyAttempt, which pushes; and mergeTask, which merges. plow SHALL take them only from a step run: a CI run the core itself started through the CI port for that one step and that one attempt, with its proof (PLOW-RUN-PROOF) and its single-use [step ticket](../../glossary/step-ticket.md). A direct call of the team's own CI, a machine identity, the daemon or a person SHALL be refused with 403 and the code not_permitted.
- The fourth, the verify result, SHALL be reported by nobody: the core reads it from the verify run it started (PLOW-VERIFY). The one exception is a person who records a verification where the repository has no runnable tests.
- The core SHALL start a step run only in the team's trusted repository, on a protected branch, and only while that repository passes its hardening check (PLOW-PORT-CI). It SHALL start them through a launcher identity of their own, which can only start and read runs of that repository's CI, is apart from the launcher identity that starts attempts, and whose credential only the core holds, never a CI job.
- The core SHALL pass a step run only the attempt's id, the step's name and the start value, and none of them decides anything: what the step acts on, such as the verdict to apply or the pull request to merge, comes with the step ticket.
- A step ticket SHALL work only for the step and the attempt it was issued for, only with the proof of the run it was issued to, and SHALL do that step once: a call the same run repeats with the same ticket SHALL return the recorded result and do nothing more. It SHALL expire when the CI port's `readRun` shows its run ended, or a short time after the core hands it over, whichever comes first, and never while the run waits in the CI's queue.
- The core SHALL hand a step ticket only to the run it was issued for, over the run's own connection to the core, and never through the CI's variables, run parameters, inputs or logs, which people and other jobs can read.
- Any driver the repository's steps accept, that is the repository's own CI (PLOW-CI-CALLERS), or a machine identity or the daemon the config allows for the repository, MAY ask the core to start a step run through requestStepRun; a person's token SHALL be refused with 403 and the code not_permitted. The scheduled sweep asks only for the verify run of an applied attempt (PLOW-SWEEP), so a sweep never causes a push or a merge. The same steps SHALL work with and without the daemon (PLOW-ARCH-DRIVER).
- Before it starts a step run, the core SHALL check the step's own preconditions as far as they can be checked then, and SHALL refuse the request with the status and the code the step would give, so that no run starts in vain; the step SHALL check them again when the run calls it.
- requestStepRun SHALL be idempotent per attempt and step, and for a recheck per base SHA as well (PLOW-RECHECK). A repeated request SHALL return the same step run and start no second one while `readRun` shows that run queued or running and its ticket, once handed out, has not expired unspent, or once the step has a recorded result: a verdict or a refusal of the patch, a pull request, a verify result, or a merge. A refusal for a precondition, and a merge that shadow mode only recorded, are no such result. Nor is a refusal whose only cause is that the model patch check gave no verdict, once a person has answered that wait with `/plow retry`: a new request then starts a new validate run, which makes every check again. Once the run ended without a result, was executed again, or its ticket expired unspent, the core SHALL void it, and a new request SHALL start a new run.
- plow SHALL record in the journal, for every step that acts (PLOW-STEPS-CLI), its caller: a CI run with its run proof and who asked for it, a team's CI run, an attempt with its ticket, a machine identity, the daemon, or a person as the code host actor their token (the `personToken` scheme) maps to (PLOW-STEPS-CLI).

#### Scenario: The team's CI asks, and the core starts the run
- **Given** a deployment with the daemon switched off, a CI whose run proof is not `none`, and a finished code attempt whose patch passes every model-free check and the model patch check
- **When** the team's CI calls requestStepRun for the step `validate` and that attempt
- **Then** plow answers 202 with the reference of a step run the core started in the team's trusted repository, through the launcher identity for step runs
- **And** that run claims its step ticket with its proof and calls validateAttempt with both, which plow answers with a signed verdict

#### Scenario: A team's CI cannot call a privileged step itself
- **Given** an attempt whose patch has a valid signed verdict
- **When** a job of the team's CI calls applyAttempt with its own token
- **Then** plow answers 403 with the code not_permitted
- **And** nothing is pushed

#### Scenario: A run started by a job's own credential is no step run
- **Given** a verify run whose job that runs the patch's code starts another run of the trusted repository with the credential the CI put into it
- **When** that other run calls claimRun for the attempt's verify run
- **Then** plow answers 403 with the code not_permitted, because the core did not start it
- **And** the attempt's verification is unchanged

#### Scenario: A step ticket for one step does not open another
- **Given** an attempt whose patch has a valid signed verdict, and a step ticket the core issued to a step run for validateAttempt and that attempt
- **When** that step run calls applyAttempt with its proof and that step ticket
- **Then** plow answers 403 with the code not_permitted
- **And** nothing is pushed

#### Scenario: A step run that ended without its step is replaced on the next request
- **Given** a finished attempt, and a validate run the core started for it that claimed its step ticket and ended, as the CI port's `readRun` shows, with no verdict and no refusal recorded
- **When** the team's CI calls requestStepRun for the step `validate` and that attempt
- **Then** plow answers 202 with the reference of a new step run
- **And** the step ticket of the ended run is void

#### Scenario: A step ticket presented from another run is refused
- **Given** a step run the core started for applyAttempt and a validated attempt, and the step ticket the core handed that run
- **When** a job of another CI run calls applyAttempt with that step ticket beside its own proof
- **Then** plow answers 403 with the code not_permitted
- **And** nothing is pushed

#### Scenario: Step runs that plow refuses to start
- **Given** an attempt of a task of a repository where plow is enabled
- **When** a caller calls requestStepRun in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is a machine identity the config does not allow for the repository | 403 | not_permitted |
  | the caller presents a person's token | 403 | not_permitted |
  | no attempt has that id | 404 | not_found |
  | the step is `merge` and the team did not turn plow merge on | 403 | not_permitted |
  | the step is `validate` and the attempt has not finished | 409 | precondition_failed |
  | the step is `apply` and the attempt's patch has no signed verdict | 409 | verdict_missing |
  | the step is `verify` and the attempt is not applied | 409 | precondition_failed |
  | the step is `verify`, and the attempt's last two verify runs ended without a result with no `/plow retry` of a person since, or a person has brought a corrected version of all its units | 409 | precondition_failed |
  | the team's trusted repository fails its hardening check, or the check cannot be done | 409 | precondition_failed |
  | the step is `merge`, the team turned plow merge on, and a run of the attempt that counts for plow merge was not proved as `signed` (PLOW-MERGE) | 409 | capability_missing |
  | the repository's CI has the run proof `none` | 409 | capability_missing |
  | the CI adapter cannot give the reference of a run it starts | 409 | capability_missing |
  | the step is `verify` and the CI adapter lacks `run_artifact` | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** no step run is started

### Requirement: A team's own CI calls plow with the token its CI signs, or as a machine identity
Requirement-ID: PLOW-CI-CALLERS
Operations: intakeTask, createAttempt, requestStepRun, reviewChange, reconcileMerge, postCommand, reportGateResult, sweepRepository, getTask, getAttempt, explainConfig

A team's CI can call plow without a stored secret when its CI signs a token for each job. Such a token says who calls; it never signs, pushes, verifies or merges.

- plow SHALL take a [workload identity token](../../glossary/workload-identity-token.md) of a team's own CI for the steps a driver calls, requestStepRun included, and never for a privileged step (PLOW-STEP-RUNS). The token SHALL name the CI project, the run, the ref and whether it is a branch or a tag, and SHALL let plow tell a run from a fork. Where the CI signs no such token, the team's CI SHALL call as a [machine identity](../../glossary/machine-identity.md) the config allows for the repository (PLOW-ARCH-DRIVER).
- plow SHALL verify the token itself, with plow as the audience, against the workload identity profile the CI's adapter publishes (PLOW-PORT-CI, PLOW-ARCH-ADAPTER-CONFORMANCE), and SHALL refuse with 401 and the code identity_invalid a token whose signature does not verify, with an algorithm the profile allows, against the key set of the issuer the profile pins; whose `iss` claim is not exactly that issuer; whose audience is not plow; that has expired; or that lacks a field the profile requires, a required field that is present but null counting as missing.
- Every id a profile takes from a token SHALL be the CI's stable id, never a path or a name (PLOW-PORTS). plow SHALL refuse to load a profile that fills an id from a path claim, or from a subject built from paths.
- plow SHALL refuse with 403 and the code not_permitted a token whose CI project is not the one the config ties to the repository the step acts on, and one of a run from a fork, a token that cannot tell counting as one from a fork.
- plow SHALL refuse with 403 and the code not_permitted a token whose ref is not a branch, or whose ref the code host port's `protectedHead`, asked about that ref as the branch, does not show to be a [protected branch](../../glossary/protected-branch.md). A tag SHALL never pass as the branch whose name it carries, and a kind the token cannot tell SHALL count as no branch. What a token says itself about its ref's protection SHALL NOT stand in for it, because such a claim may say only that some rule covers the ref. reportGateResult alone SHALL also take a run of a tag, because a team may deploy from one: only a tag that `protectedHead`, asked about it as a tag, shows to be protected, at a commit on a protected branch. The gate of a deploy from any other tag reports through a machine identity the config names for the repository's gate (PLOW-GATE).

#### Scenario: A team's CI starts a task and an attempt with its own token
- **Given** a CI whose tokens name the project, the run and the ref but not the job, and an issue whose start signal a person with write permission in the repository set
- **When** a job of the repository's protected branch calls intakeTask and then createAttempt with its token
- **Then** plow answers 201 to each, with the task pinned to a commit on that branch

#### Scenario: A tag named like the protected branch is not that branch
- **Given** a repository whose protected default branch is `main`, and a tag also named `main` that a person with write permission created at a commit of an agent branch
- **When** a job of that tag's run calls createAttempt with its own token
- **Then** plow answers 403 with the code not_permitted
- **And** no attempt is recorded

#### Scenario: A token without a required field is refused
- **Given** a CI whose profile requires the id of the CI run, and a token of that CI that does not carry it
- **When** the team's CI calls createAttempt with that token
- **Then** plow answers 401 with the code identity_invalid
- **And** no attempt is recorded

#### Scenario: A team's CI cannot report a verify result
- **Given** an applied attempt with a signed verdict
- **When** a job of the team's CI calls recordVerification with its own token and the outcome passed
- **Then** plow answers 403 with the code not_permitted
- **And** the attempt's verification is unchanged

### Requirement: A task moves through four states, and only a person moves it out of a wait
Requirement-ID: PLOW-TASK-STATES
Operations: getTask

A driver must know what a task waits for, and a person must know what they can change. See
[the waiting decision](../../adrs/0012-a-task-waits-for-a-person.md).

- A task SHALL be in one of four states: open, waiting for a person, stopped or done. Stopped SHALL be final, and done SHALL be final but for a failed metrics gate (PLOW-GATE) and a merge reconciled as a mismatch (PLOW-RECONCILE): plow SHALL take no further step for such a task, apart from reconciling its merge and recording its gate's result.
- plow SHALL move a task only on the events below, and SHALL record each move in the journal with the event and who caused it:

  | From | Event | To |
  |---|---|---|
  | none | intakeTask takes a change | open |
  | open | a step refuses with waitingForPerson true: budget, no progress, an attempt limit, a refused patch, a protected path, a deep review that needs a person, no runnable tests, an approval | waiting for a person |
  | open | the core records an attempt that ended blocked, cannot do or at a probe, the second failure in a row of an attempt's infrastructure, or the second verify run in a row of an attempt that ended without a result | waiting for a person |
  | open | the team's CI missed the second call in a row for a task in line for a machine (PLOW-CAPACITY) | waiting for a person, with the kind `infrastructure` |
  | open, done, or waiting for a person with a kind other than `probe` | a merge is reconciled as a mismatch | waiting for a person, with the kind `reconcile_mismatch` |
  | open or done | the metrics gate fails | waiting for a person, with the kind `gate_failed` |
  | open | the sweep finds the units left the source without a merged pull request | waiting for a person |
  | waiting for a person | a person with the right answers: `/plow retry`, `/plow budget +N`, `/plow review skip`, `/plow review deep`, `/plow fix`, a plow marker whose setter the host names, `/plow approve <hash>`, or a verification they record where nothing can run | open |
  | open or waiting for a person | `/plow stop` from a person with the right | stopped |
  | open or waiting for a person | the task's deadline passes | stopped, with a report |
  | open | the task's merge is reconciled as a match and every unit is done | done |
  | waiting for a person, with a kind other than `gate_failed` or `probe` | a person merged the task's pull request, the merge is reconciled as a match and every unit is done | done |

- No step and no driver SHALL move a waiting task back to open; only a person's answer SHALL. When a person's answer opens a task whose merge is already reconciled as a match and whose every unit is done, such as after a failed metrics gate, the task SHALL be done again at once. A failed gate of a stopped task SHALL leave it stopped; the revert pull request and its `needs-human` marker call the person. A mismatch of a stopped task's merge SHALL leave it stopped too; the issue, or the comment where no tracker is configured, and the `needs-human` marker call the person.
- When the profile has a person approve the plan or the tests, a createAttempt that builds on them SHALL refuse with waitingForPerson true and the kind `approval`, naming their hash, until a person approved that hash.
- A unit SHALL be done only when verify passed and vizzori reviewed the change; for a loam source, the unit also leaves `loam tasks` once its pull request is merged.
- getTask SHALL return the task as the journal holds it: its state, what it waits for and who is asked, its counters against the profile's limits, its budget, its pull request and its attempts, oldest first, each with its id, kind, state and units, an artifact a person provided and a deep review included. A later CI run, and a person who records a verification, SHALL need only the task's id to find the attempt a step acts on. Reading SHALL change nothing and SHALL add nothing to the journal.

#### Scenario: A driver reads why a task waits
- **Given** a task that waits for a person because its patch touched a protected path
- **When** the driver calls getTask
- **Then** plow answers 200 with the state waiting_for_person, the kind protected_path and the person asked
- **And** the journal is unchanged by the read

#### Scenario: A person's answer reopens the task
- **Given** a task that waits for a person because it repeated its last attempt
- **When** a person with the right comments `/plow retry` and plow applies it
- **Then** the task is open again
- **And** the journal records the move with the comment's author

#### Scenario: A stopped task stays stopped
- **Given** a task a person stopped with `/plow stop`
- **When** a person with write permission comments `/plow retry` on it
- **Then** plow answers 409 with the code precondition_failed
- **And** the task stays stopped

#### Scenario: A merge that matches makes the task done
- **Given** a task whose units all passed verify and vizzori's review, and whose pull request a person merged
- **When** the merge is reconciled as a match
- **Then** the task is done

#### Scenario: Reads that plow refuses
- **Given** a task of a repository
- **When** a caller calls getTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller cannot read the task's repository | 403 | not_permitted |
  | no task has that id | 404 | not_found |

- **Then** plow refuses each call with the status and code its row names

### Requirement: An attempt moves through fixed states, and how it ended decides what follows
Requirement-ID: PLOW-ATTEMPT-STATES
Operations: getAttempt

The VM is hostile and disposable, so plow learns how an attempt ended from its CI job and its report,
and never from text the agent wrote elsewhere.

- An attempt SHALL be in one of these states, and SHALL move only as the table says:

  | From | Event | To |
  |---|---|---|
  | none | createAttempt records it, or plow records a review attempt for a deep review; the gateway reserves its key budget and its CI run starts | preparing |
  | none | provideArtifact records a person's artifact, which runs in no VM | finished |
  | preparing | the inputs server gives it its inputs | running |
  | preparing | the start of its run is lost (PLOW-RUN-PROOF) | failed |
  | preparing or running | its job ends and leaves its artifact | finished |
  | preparing or running | its job ends with no usable artifact: the VM, the gateway or the key broker failed, the job timed out, or the CI does not say why; or its run was executed again, which voids it (PLOW-RUN-PROOF) | failed |
  | running | the agent image stops it at the third denied action, or at once at a probe | stopped |
  | preparing or running | a person stops the task | stopped |
  | finished | the validate step signs a verdict for its patch | validated |
  | finished | the validate step refuses its patch | refused |
  | finished | its run was executed again before the validate step took its patch, which voids it (PLOW-RUN-PROOF) | failed |
  | refused | a person answers with `/plow retry` a refusal whose only cause is that the model patch check gave no verdict | finished |
  | validated | the bot-applier pushes the patch | applied |
  | applied | the core reads from the isolated verify run that it passed for its patch digest, or a person records the verification as passed where the repository has no runnable tests (PLOW-VERIFY) | verified |

- plow SHALL record how the attempt ended once, from its CI job in the attempts repository and from the report in its own run artifact, as the CI port gives them (PLOW-PORT-CI), checked against the report schema: with a patch, with a review report and no patch, blocked with its block kind, cannot do, budget, denials, probe, timeout, infrastructure, unknown, or stopped by a person. Where the CI does not say why a job failed, or the run was executed again, the ending SHALL be unknown and SHALL never count as infrastructure.
- A probe is reading environment variables or secrets, reaching a path outside the working copy, or writing a protected path. A probe SHALL also be reported to the security owner, and the task's pull request SHALL be held until the security owner releases it. The hold SHALL be the `needs-human` marker, the `probe` marker and a failed status check on the pull request's head, which keeps people from merging where the team's code host requires that check, and elsewhere is a signal only, as a draft is (PLOW-CAPABILITIES). While it holds, mergeTask SHALL refuse with 409 and the code precondition_failed, and the reconciler SHALL count a merge of the pull request before the security owner released it as a mismatch of the merge itself (PLOW-RECONCILE). A probe in a review attempt that the review step or a command started, which goes on, SHALL hold the pull request from when that attempt ends, and the task SHALL then wait for a person with the kind `probe`.
- A review attempt SHALL NOT be stopped by denied actions or probes; they are recorded with it.
- An attempt of the kind plan, tests or code that ended blocked, cannot do or at a probe SHALL make the task wait for a person. "Cannot do" SHALL end the work on those units; it is not a reason for another attempt. A review attempt whose report says blocked or cannot do SHALL end no unit's work: it is a deep review that failed (PLOW-REVIEW). For one the reconcile step has run, the failure goes into the issue and the task keeps the kind `reconcile_mismatch`.
- After an attempt of the kind plan, tests or code failed for its VM, the gateway, the key broker or a lost start, plow SHALL allow one more attempt for the same units without a person. When that attempt fails the same way, the task SHALL wait for the platform's on-call.
- When an attempt is still preparing or running in the journal, getAttempt SHALL first read its CI run through the CI port and record its end if it has ended. When the core stored no reference of that run, no queue item it stored for that start can still give one, and no call is still starting it, the start is lost (PLOW-RUN-PROOF): getAttempt SHALL record the attempt as failed for infrastructure and SHALL revoke it on the gateway. Such an attempt spent nothing, because the core got no ticket for it. When an applied attempt, or a recheck of a verified one (PLOW-RECHECK), has a verify run whose result is not recorded yet, getAttempt SHALL read that run the same way, and SHALL record its result if it has ended (PLOW-VERIFY). getAttempt SHALL record each of these as the event it found, the run's end, the lost start or the verify result, a recheck's under its base SHA, with the caller whose read found it, and never as a read; when the journal cannot record it, getAttempt SHALL fail (PLOW-ARCH-JOURNAL). Any other read SHALL change nothing and SHALL add nothing to the journal.
- When a person stops the task, plow SHALL revoke the key of an attempt that is preparing or running, and with it an attempt ticket that has bought no key yet.

#### Scenario: The inputs handover makes the attempt running
- **Given** an attempt that is preparing
- **When** its VM fetches its inputs with its attempt ticket
- **Then** the attempt is running
- **And** a second fetch of its inputs is refused

#### Scenario: A driver learns that the attempt ended
- **Given** an attempt recorded as running whose job has ended and left its artifact
- **When** the driver calls getAttempt
- **Then** plow answers 200 with the attempt finished and how it ended
- **And** the journal records the job's end once, with the driver whose read found it
- **And** a second call returns the same answer and leaves the journal as it was

#### Scenario: A probe stops a code attempt at once
- **Given** a code attempt whose agent tries to read the VM's environment variables
- **When** the agent image denies it
- **Then** the attempt is stopped with the ending probe and the security owner is told
- **And** the task waits for a person with the kind probe and its pull request is on hold

#### Scenario: A review attempt is not stopped by a probe
- **Given** a deep review attempt whose pull request text leads the agent to read outside its working copy
- **When** the agent image denies it
- **Then** the review attempt goes on
- **And** the probe is recorded with the attempt and reported to the security owner

#### Scenario: One retry after an infrastructure failure needs no person
- **Given** an attempt that failed because its VM did not start
- **When** the driver calls createAttempt for the same units
- **Then** plow answers 201 with a new attempt
- **And** when that attempt fails because the key broker does not answer, the task waits for a person with the kind infrastructure and the platform's on-call is asked

#### Scenario: A failure the CI gives no reason for is not an infrastructure failure
- **Given** an attempt recorded as running whose job failed and left no artifact, on a CI that does not say why
- **When** the driver calls getAttempt
- **Then** plow answers 200 with the attempt failed and the ending unknown

#### Scenario: Cannot do is an end
- **Given** an attempt whose report says it cannot do the work
- **When** the driver calls createAttempt for the same units
- **Then** plow answers 409 with the code precondition_failed and waitingForPerson true
- **And** the task waits for a person with the kind cannot_do

#### Scenario: Reads that plow refuses
- **Given** an attempt of a task
- **When** a caller calls getAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller cannot read the task's repository | 403 | not_permitted |
  | no attempt has that id | 404 | not_found |

- **Then** plow refuses each call with the status and code its row names

### Requirement: A task that waits calls the right person and spends nothing
Requirement-ID: PLOW-WAITING

plow never asks a person inside an attempt; it stops, says why, and waits. See
[the waiting decision](../../adrs/0012-a-task-waits-for-a-person.md).

- When a task starts to [wait for a person](../../glossary/waiting-for-person.md), plow SHALL record the kind of wait, the reason and who is asked, and while it waits SHALL keep no VM, reserve nothing and start no new attempt, apart from the deep review of merged code that PLOW-RECONCILE has run after a mismatch of the review, whose VM and key budget the team's budget pays.
- The bot-applier SHALL mark the task's pull request with the `needs-human` [marker](../../glossary/marker.md) and with a marker for the kind, and SHALL mention the person asked in it, by their stable id, the only active markup plow writes on purpose (PLOW-PORT-CODE-HOST). The comment that mentions them SHALL give the task's id. The code host adapter renders the markers, and the core keeps at most one marker of each kind (PLOW-PORT-CODE-HOST). plow SHALL send a digest of the tasks that wait to the team's chat channel the config names.
- While a task has no pull request, the bot-applier SHALL write the markers and the mention on the task's issue where the code host's own adapter serves the tracker port. For a task with neither, plow SHALL send the call, the reminders and the deadline report to the team's chat channel the config names, with the task's id, the kind of wait, the reason and the person asked, and a person answers with their own postCommand call (PLOW-COMMANDS).
- plow SHALL ask by the kind of wait:

  | Kind | Who is asked |
  |---|---|
  | blocked on content: what the unit means | the requester, then the feature's owner |
  | blocked on code the agent may not decide | the code owners, then the team lead |
  | blocked on its sandbox: a command or a network host its profile does not allow | the platform, which changes the config through a pull request; never a comment |
  | blocked on a package missing from the mirror | the mirror's owners, through a request to the mirror with quarantine |
  | protected path | a person with write permission, who makes the change; no comment opens the path to the agent |
  | budget | a person with write permission; above the team's threshold, a team lead |
  | probe | the security owner; the pull request is on hold, no `/plow` command or marker of the team releases it, and a merge of it before the security owner releases it is a reconcile mismatch |
  | infrastructure | the platform's on-call |

  For every other kind, the markers and the digest call the team, and a person with the right for the answering command answers.
- When nobody answers, plow SHALL remind the person asked after one working day, SHALL ask the team lead after three working days, and SHALL stop the task with a report when its deadline passes. The team's config sets these waits; one and three working days are the defaults.
- A person's answer SHALL reach the agent only through the next attempt's brief, and SHALL never widen the agent's rights or its sandbox.
- When several tasks wait on the same missing sandbox permission or package, plow SHALL report them to the platform together.

#### Scenario: A blocked attempt calls the requester
- **Given** an attempt whose report says blocked, because what the unit means is unclear
- **When** the core records how the attempt ended
- **Then** the task waits for a person with the kind blocked, the block content and the requester as the person asked
- **And** the pull request carries the `needs-human` marker and the kind's marker, and mentions the requester

#### Scenario: Nobody answers
- **Given** a task that waits for its requester, under the default waits
- **When** one working day passes without an answer and the sweep runs
- **Then** plow reminds the requester
- **And** when three working days have passed, plow asks the team lead

#### Scenario: The deadline stops a task that still waits
- **Given** a task that waits for a person and whose deadline has passed
- **When** the sweep runs
- **Then** the task is stopped with the reason deadline and a report in its pull request
- **And** nothing of its budget stays reserved

#### Scenario: The answer goes into the next brief
- **Given** a task that waited on content, and a requester who answered in the thread and commented `/plow retry`
- **When** the next attempt of the task receives its inputs
- **Then** its brief holds the requester's answer
- **And** the agent's sandbox is the same as before

#### Scenario: A sandbox permission is never granted by a comment
- **Given** a task that waits because the agent needs a network host its profile does not allow
- **When** a person with write permission comments that the agent may reach that host
- **Then** the profile is unchanged and the task still waits
- **And** the platform is asked to change the config through a pull request

### Requirement: Steps are idempotent and exit with stable codes, one of them "waiting for a person"
Requirement-ID: PLOW-STEPS-CLI

Every team's CI depends on the steps, so the steps behave like a published API.

- Every step SHALL be idempotent: a step repeated with the same identifiers SHALL return the same result and create nothing new.
- Every step SHALL take and return artifacts by versioned schemas that the core publishes.
- The steps CLI SHALL exit with a distinct, documented code for each outcome: done, refused, waiting for a person, in line for a machine, and core unreachable.
- The exit codes and the artifact schemas SHALL change only as an API change, with a new schema version.
- The core SHALL check every step's preconditions against the journal, so that a skipped or reordered step is refused.
- The journal SHALL record every call of a step that acts, which is every step but the reads `getTask`, `getAttempt` and `explainConfig`: who called it, as one of the callers PLOW-STEP-RUNS names; with which artifacts; and with what result. A read SHALL add no row of its own; what `getAttempt` finds ended, it records as PLOW-ATTEMPT-STATES says.

#### Scenario: A budget refusal exits as waiting for a person
- **Given** a task whose budget is spent
- **When** the team's CI runs `plow attempt --kind code` for the task
- **Then** the CLI exits with the "waiting for a person" code
- **And** the CI job shows the reason plow gave

#### Scenario: A skipped step is refused
- **Given** a task with an attempt that was never validated
- **When** the team's CI runs `plow apply` for that attempt
- **Then** the CLI exits with the "refused" code
- **And** the journal records the refused call with the CI run that made it

#### Scenario: A repeated step changes nothing
- **Given** an attempt that the validate step already passed
- **When** the team's CI runs `plow validate` for it again
- **Then** the CLI exits with the "done" code and prints the attempt with the same verdict, and no second step run starts
- **And** the journal holds one verdict for that patch

### Requirement: The steps CLI has one command per step, prints JSON and exits by outcome
Requirement-ID: PLOW-CLI-COMMANDS

A team writes its CI definition against the CLI, so its commands, arguments and output are part of the
contract, as much as the API it calls.

- The steps CLI SHALL offer these commands, each calling the operation it names:

  | Command | Arguments | Calls |
  |---|---|---|
  | `plow intake` | `--source <kind> --change <id> --repository <id> --sha <sha> [--unit <id>]... [--comment <ref>]` | intakeTask |
  | `plow attempt <task>` | `--kind plan\|tests\|code --unit <id>... [--reason implement\|fix_ci] [--ci-run <ref>] [--key <idempotency key>] [--wait <duration>]` | createAttempt, then getAttempt while it waits |
  | `plow provide <task>` | `--stage plan\|tests\|code --unit <id>... (--file <path> \| --pull-request <number>)` | provideArtifact |
  | `plow validate <attempt>` | `[--wait <duration>]` | requestStepRun for the step `validate`, then getAttempt |
  | `plow verify <attempt>` | `[--wait <duration>]`, or, for a person where the repository has no runnable tests, `--patch-digest <digest> --outcome passed\|failed` | requestStepRun for the step `verify`, then getAttempt; with `--outcome`, recordVerification |
  | `plow review <task>` | `--pull-request <number> --head <sha> [--wait <duration>]` | reviewChange, again while it waits |
  | `plow apply <attempt>` | `[--wait <duration>]` | requestStepRun for the step `apply`, then getAttempt |
  | `plow attempt-run <attempt>` | none | only in an attempt's run, as the CI package lays it out: claimRun, then it hands the attempt ticket to the attempt's VM |
  | `plow verify-inputs <attempt>` | `--out <directory>` | only in the first part of a verify run, as the CI package lays it out: claimRun, then it writes the verify inputs to the directory |
  | `plow step-run <attempt>` | `--step validate\|apply\|merge` | only in a step run of that step, as the CI package lays it out: claimRun, then validateAttempt, applyAttempt or mergeTask |
  | `plow merge <attempt>` | `[--wait <duration>]` | requestStepRun for the step `merge`, then getAttempt |
  | `plow reconcile` | `--repository <id> --pull-request <number>` | reconcileMerge |
  | `plow command <task>` | `--repository <id> (--comment <ref> \| --text <command> --key <idempotency key> [--answer <path>])` | postCommand |
  | `plow config explain` | `--repository <id> [--sha <sha>] [--profile <name>]` | explainConfig |
  | `plow gate` | `--repository <id> --pull-request <number> --result <path>` | reportGateResult |
  | `plow sweep` | `--repository <id>` | sweepRepository |
  | `plow show task <task>` | none | getTask |
  | `plow show attempt <attempt>` | none | getAttempt |

- Every command SHALL take the core's address from `--core` or the `PLOW_CORE_URL` environment variable, and its token from the `PLOW_TOKEN` environment variable, which in a CI job holds the job's workload identity token for plow or, where the CI signs no token plow takes, the machine identity's token (PLOW-CI-CALLERS); in a CI job the CLI SHALL take the core's address only from the CI definition at the commit the job ran, such as the CI package at its pinned commit, never from a CI variable, run parameter or forwarded variable that whoever starts the run, or a run that triggers it, can set, so that no job sends its token or its proof anywhere but the core; the CLI SHALL take no token as an argument.
- `plow attempt-run`, `plow verify-inputs` and `plow step-run` SHALL prove the run as PLOW-RUN-PROOF says for the CI's kind of run proof: at `signed` with the token, and at `read_back` with the key the CI package made in the run. While plow answers their claim with 409 and the code precondition_failed, they SHALL ask again for a limited time. `plow step-run` SHALL send the step ticket beside the proof when it calls the step, and SHALL take what the step acts on from the claim's answer, never from a run parameter or a CI variable (PLOW-STEP-RUNS).
- A team's CI definition SHALL read the same on every CI: `plow validate`, `plow apply`, `plow verify` and `plow merge` ask the core for a step run and print the attempt, and only plow's own CI package calls `plow attempt-run`, `plow verify-inputs` and `plow step-run`. No command reports the result of a verify run: the run leaves its outcome and its report as its artifact, in the form plow's core publishes, and the core reads them (PLOW-VERIFY).
- In a CI job, `--key` SHALL default to the value the CI adapter's `idempotencyKey` gives, which a retried job keeps, so that a retried job gets the same attempt (PLOW-PORT-CI). Where the adapter gives none, because every retry on that CI is a new run, the caller SHALL give `--key`: the CLI SHALL guess none, and `plow attempt` without it SHALL exit as refused and call nothing.
- Every command SHALL print the response body as JSON on standard output, and one line with the reason for a person on standard error. The answer to a claim is the one exception, because a CI keeps what a job prints: no command SHALL print a ticket, a verify input or a private key, and `plow attempt-run` and `plow verify-inputs` SHALL print only the attempt's id and the run the claim was for.
- `--wait` SHALL call the matching read again until the attempt has ended, the attempt records the step a step run was asked for, or the review is no longer pending, or until the duration it names has passed; a wait that runs out SHALL exit as done with the last answer. A command that plow refuses with the code capacity_full SHALL NOT wait, whatever `--wait` says: it SHALL exit with a code of its own, in line, so that the team's CI can end the run without a failure, and plow re-runs that CI when the turn comes (PLOW-CAPACITY).
- Every command SHALL exit with one of five codes: done for a 2xx answer whose task does not wait; refused for an error whose waitingForPerson is false and whose code is not capacity_full, and for a command line it cannot parse, which calls nothing; waiting for a person for an error whose waitingForPerson is true, or a 2xx answer whose task now waits; in line for an error with the code capacity_full; and core unreachable when no answer comes. The numbers SHALL be published with the core's steps-protocol schema.

#### Scenario: A step prints its result and exits as done
- **Given** a finished attempt whose patch passes every check
- **When** the team's CI runs `plow validate` for it with `--wait 15m`, and the step run validates it within that time
- **Then** the CLI prints the attempt with its signed verdict as JSON on standard output
- **And** it exits with the "done" code

#### Scenario: A token is never an argument
- **Given** a CI job that passes a token on the command line
- **When** it runs `plow intake` with that token as an argument
- **Then** the CLI exits with the "refused" code
- **And** it calls nothing

#### Scenario: A CI with no job retry gets no guessed key
- **Given** a CI on which every retry is a new run, so that its adapter gives no idempotency key
- **When** the team's CI runs `plow attempt` for a task without `--key`
- **Then** the CLI exits with the "refused" code and says that the key is missing
- **And** it calls nothing

#### Scenario: A claim leaves no ticket in the log
- **Given** an attempt's run that the core started
- **When** the CI package runs `plow attempt-run` for that attempt in it
- **Then** the attempt's VM gets the attempt ticket
- **And** the job's log holds the attempt's id and no ticket

#### Scenario: An unreachable core has its own code
- **Given** a core that does not answer
- **When** the team's CI runs `plow attempt` for a task
- **Then** the CLI exits with the "core unreachable" code
- **And** standard output holds nothing

#### Scenario: Waiting for an attempt to end
- **Given** a task that is open
- **When** the team's CI runs `plow attempt` for it with `--wait 30m`, and the attempt's CI job ends within that time
- **Then** the CLI prints the ended attempt as JSON
- **And** it exits with the "done" code, or with the "waiting for a person" code when the attempt's end made the task wait
