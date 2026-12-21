---
owner: ybotok
---

# plow — the console

## Purpose

People meet plow in the [console](../../glossary/console.md), a web application that is one of
plow's parts. It is built for management by exception: everything that can run on its own runs on
its own, and a person is asked only where plow waits for a person. So the console opens on the
[inbox](../../glossary/inbox.md), the tasks that wait for somebody the signed-in person can be,
with the commands that answer each one. Around it the console shows the agents' work on a feature,
its tasks and attempts with what they did and spent, the budget pools with their forecasts and alerts, the cost of the work, the
monthly statements, the effective config of each repository with the layer each value came from,
and the health of the installation.

The console holds no right of its own
([the decision](../../../../architecture/adrs/0019-the-console-holds-no-right.md)). A person signs
in with the company's identity provider, and the console calls plow's core with that person's own
token. Every action it offers is a step the person could call without it, and the core checks it
by the same policy as a `/plow` command in a comment. It reaches sluice only through the core. It
writes nothing itself: it has the core dry-run a change of the config, a
[config proposal](../../glossary/config-proposal.md), and shows the person what it would do.

## ADDED Requirements

### Requirement: One policy decides what a person sees and may do
Requirement-ID: PLOW-CONSOLE-ACCESS
Operations: getMyAccess

A person sees what their permission in a repository and their roles in the company allow, and the
same rule holds in the console, in the steps API and in the command-line interface (CLI).

- The core SHALL take the person from the caller's `personToken`, mapped to one code host actor as PLOW-PORT-CODE-HOST maps it, and SHALL take a role only from the config's company layer at the head of its protected branch, which gives each role to the stable id of a group of the identity provider or of a person, never to a name or an email address.
- The roles SHALL be `member`, `team_lead`, `pool_owner`, `finance`, `security_owner` and `platform_admin`, each with its scope: the company, a team or a budget pool. A role SHALL add what a person may see, which budget pools they may hold and what they may change in the company's config, and SHALL add no right in a repository; the right to a command SHALL still come from the person's permission in the repository, as PLOW-COMMANDS reads it.
- The core SHALL decide what a caller sees by this table, the same for every operation:

  | What | Who sees it |
  |---|---|
  | a task, its wait, its attempts with their work, and its journal entries | a person with at least `read` in its repository, as the code host port reads it |
  | the work of an attempt that ended at a probe | `security_owner` only |
  | a budget pool and its alerts | the pool's owners and the owners of every pool above it, `finance`, and for a team's pool and its two lanes also the team's members |
  | a person's own allowance and spend | that person, and the owners of their team's pool |
  | a closed statement of a pool | `finance`, and the owners of the pool or of a pool above it |
  | the health of the installation | `platform_admin` |

- getMyAccess SHALL answer the caller's actor, roles with their scopes, teams and the SHA of the company layer it read them at.
- A caller whose token maps to no code host actor, or to more than one, SHALL see nothing of a repository and SHALL hold no role.

#### Scenario: A role adds sight, not a right
- **Given** a person whom the company layer makes `finance`, with `read` and no more in a repository
- **When** that person answers a task of that repository with `/plow retry` through postCommand
- **Then** plow answers 403 with the code not_permitted
- **And** getMyAccess lists the role `finance` with the scope `company`

#### Scenario: A pool outside a person's sight is left out
- **Given** a company with two divisions, and a person who owns the pool of a team in the first
- **When** the person reads the budget view without naming a pool
- **Then** the answer holds the team's pool and its two lanes, and no pool of the second division, nor the first division's pool

#### Scenario: Access the core cannot read
- **Given** <state>
- **When** the caller calls getMyAccess
- **Then** plow answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a call with no token | 401 | identity_invalid |
| a company layer that cannot be read at its protected head | 409 | precondition_failed |

### Requirement: The inbox shows every wait the person can answer, and how
Requirement-ID: PLOW-CONSOLE-INBOX
Operations: listWaiting

A person should not have to look for work plow is holding: what waits for them comes to them,
oldest first, with the way to answer it.

- listWaiting SHALL list every task that waits for a person (PLOW-WAITING) in a repository the caller can read, for which the caller is the person asked, or holds the right to at least one command that answers that kind of wait, by the same policy that decides the command (PLOW-COMMANDS), oldest wait first.
- Each item SHALL carry the task, its repository, its pull request when it has one, the wait as getTask shows it (its kind, reason, person asked and since when), what the wait holds up, and how the caller can answer it: by a command, by a change of the config, by a change of the code, by a request to the package mirror's owners, by a verification a person records (PLOW-VERIFY), or only by the security owner.
- For a command, each item SHALL name only the commands the caller may use for that wait, and for each whether the core takes it from the caller's own postCommand call (`text`) or only as a comment on the pull request (`comment`).
- A wait of the kind `probe` SHALL show to a member of the team as answered only by the security owner, with no command, and to the security owner with `/plow retry`.
- listWaiting SHALL change nothing, and SHALL refuse with 409 `precondition_failed` when the code host does not answer, rather than list waits without the caller's rights.

#### Scenario: A wait for money shows the command that answers it
- **Given** a task that waits for a person because its budget is spent, and a person with write permission below the team's threshold
- **When** the person calls listWaiting
- **Then** the answer holds the task, with the kind `budget` and the commands `budget`, `retry` and `stop`, each by `text`

#### Scenario: A wait nobody of the team can answer by a command
- **Given** a task that waits because the agent needs a network host its profile does not allow
- **When** a person with write permission calls listWaiting
- **Then** the item says it is answered by a change of the config, and lists no command

#### Scenario: A wait for a verification says that a person records it
- **Given** a task that waits with the kind `human_verify`, because its repository has no runnable tests
- **When** a person with write permission who did not request the task and provided none of it calls listWaiting
- **Then** the item says it is answered by a verification a person records

#### Scenario: A probe shows only the security owner's way out
- **Given** a task that waits with the kind `probe`
- **When** a member of the team with write permission calls listWaiting
- **Then** the item says only the security owner answers it, and lists no command
- **And** when the security owner calls listWaiting, the item lists `retry` by `text`

#### Scenario: A repository the person cannot read stays out of the inbox
- **Given** two tasks that wait for a person, in two repositories, and a person with `read` in only the first
- **When** the person calls listWaiting
- **Then** the answer holds the first task only

### Requirement: An answer from the console is the person's own command
Requirement-ID: PLOW-CONSOLE-ANSWER
Operations: postCommand

The console answers a wait with the same call a person would make by hand, so it can never answer
more than the person may.

- The console SHALL send an answer only as postCommand with the person's own token, the command as `text`, the person's answer to the wait for the next attempt's brief, and an idempotency key that the console makes once for each answer the person submits.
- The console SHALL offer as `text` only the commands the core takes as text (PLOW-COMMANDS): `/plow budget +N`, `/plow retry`, `/plow approve <hash>`, `/plow stop` and, for the security owner only, `/plow merge resume`, which releases no task. For any other command it SHALL show the command and the pull request where the person writes it as a comment, and SHALL write the comment for nobody.
- For `/plow approve`, the console SHALL send the hash the wait shows, and SHALL show the person the exact text that hash names before they approve.
- The console SHALL show the core's answer as it came: applied, ignored with its reason, or refused with its code; it SHALL show nothing as answered that the core did not apply.
- A person who submits the same answer twice, such as after a lost reply, SHALL get the same result, and nothing SHALL be applied twice.

#### Scenario: A budget wait answered from the console
- **Given** a task that waits because its budget is spent, and a person with the right who reads it in the inbox
- **When** the person raises the budget by 5 in the console with an answer for the next attempt
- **Then** the console calls postCommand with the person's token, the text `/plow budget +5`, the answer and an idempotency key
- **And** plow answers 200 with the outcome applied, the task is open again, and the core re-runs the team's CI for it through the trigger identity

#### Scenario: The console cannot answer more than the person may
- **Given** a person who requested a task, which waits on a deep review
- **When** the person asks the console to skip the review
- **Then** the console shows `/plow review skip` and the pull request to write it on, and sends nothing
- **And** when the person writes that comment, plow answers 403 with the code not_permitted, as for any comment of the requester

#### Scenario: A lost reply does not apply an answer twice
- **Given** an answer `/plow budget +5` the core applied, whose reply never reached the console
- **When** the console sends it again with the same idempotency key
- **Then** plow answers with the same result, and the task's budget rose by 5 once

### Requirement: Tasks are listed with what they spent
Requirement-ID: PLOW-CONSOLE-TASKS
Operations: listTasks, getTask

A person sees the work of their repositories in one place, and what it has cost so far.

- listTasks SHALL list the tasks of the repositories the caller can read, newest first, filtered by repository, team, state, or the change they came from (PLOW-CONSOLE-FEATURE), each with its change, its state, its wait, its profile, its pull request, how many of its attempts are in each state, and what its attempts have spent, failed ones included, as plow charged it (getTaskCost).
- A task whose spend is not final yet SHALL show no spend rather than a partial one presented as final.
- A task of a repository the caller cannot read SHALL be left out whole, never shown in part.
- The console SHALL open a task through getTask, as FEAT-0 defines it, and SHALL show nothing of a task that getTask refuses.

#### Scenario: Only readable repositories
- **Given** a team with two repositories, and a person with `read` in one of them
- **When** the person calls listTasks for the team
- **Then** the answer holds only the tasks of that repository

#### Scenario: A failed attempt counts in a task's spend
- **Given** a task whose first code attempt failed after spending 2 and whose second spent 3, both final
- **When** a person calls listTasks
- **Then** the task shows a spend of 5

### Requirement: A developer follows the agents' work on a feature in one place
Requirement-ID: PLOW-CONSOLE-FEATURE
Operations: listTasks, getTask, getAttempt

A developer opens their feature and sees which parts are done, what an agent works on now and where
it is stuck, without a search through repositories and runs of the continuous integration (CI).

- The console SHALL have a page for one change of a spec source, such as a loam feature, an OpenSpec change or an issue, with every task plow took from that change in every repository the caller can read.
- listTasks SHALL filter by the source and the change, and by `mine`, which gives the tasks the caller is a requester of (PLOW-INTAKE). `mine` is a filter, never a right: whoever can read the repository can open the page.
- For each task the page SHALL show its units with their states, its attempts in the order they ran with the kind and state of each, its pull request, what it spent, and what it waits for with the way to answer it (PLOW-CONSOLE-INBOX, PLOW-CONSOLE-ANSWER).
- When a change also has tasks in repositories the caller cannot read, listTasks SHALL say that some are left out, without their number or repository, and only to a caller who can read at least one task of the change.
- The page SHALL say that it shows the units plow took, and SHALL never call a change done because its tasks are: plow does not know a unit that no task took.
- The page SHALL name no person beside a spend, and SHALL order nothing by spend.

#### Scenario: One feature, two repositories
- **Given** a loam feature with a task in each of two repositories, and a developer with `read` in both
- **When** the developer opens the feature in the console
- **Then** the page shows both tasks with their units, attempts and pull requests

#### Scenario: A part the developer cannot read is not hidden in silence
- **Given** the same feature, and a developer with `read` in one of the two repositories
- **When** the developer opens the feature
- **Then** the page shows one task and says that some tasks are left out
- **And** it does not name the other repository

#### Scenario: A stuck agent is answered from the same page
- **Given** a task of the feature that waits because its attempt ended blocked, and a developer with write permission
- **When** the developer opens the feature and answers with `/plow retry`
- **Then** the answer is the developer's own postCommand call, and the page shows the task open again

### Requirement: A developer sees what an agent did in an attempt
Requirement-ID: PLOW-CONSOLE-ATTEMPT-WORK
Operations: getAttemptWork

To trust a patch, or to help an agent that is stuck, a person has to see what it tried.

- While an attempt is preparing or running, getAttemptWork SHALL answer when it started, its deadline, and, as sluice gives them (SLUICE-ATTEMPT-SPEND), what it has spent, what its open requests hold and how many requests it made.
- The work itself SHALL be shown once the attempt has ended, because nothing else leaves the virtual machine (VM) before that (PLOW-ARCH-NO-KEY-IN-VM), and the console SHALL say so.
- For an attempt that ended, getAttemptWork SHALL answer its patch, the agent's summary of each unit and its [work log](../../glossary/work-log.md), the check that refused the patch, and the tests that failed in its verify run.
- The agent image SHALL write the work log into the attempt's report: each command with its exit code, each file changed, each action it denied and each note of the agent, in order and with its time. The log SHALL follow the report schema and a size limit; a log over the limit SHALL keep its end and say that it was cut. It is no transcript: the agent's exchange with the model SHALL NOT be in it.
- The core SHALL read the patch and the report through the CI port's `fetchArtifact`, as the validate step does (PLOW-VALIDATE), and SHALL scrub the report as it scrubs the logs of a failed CI run. When the CI no longer holds the artifact, the answer SHALL say that it is gone, and SHALL never show the work as empty.
- The console SHALL show the work as what the attempt reported, as plain text with no active link. No step of plow SHALL decide anything on the strength of a work log.
- For an attempt that ended at a probe, only the security owner SHALL get the work; any other caller SHALL get the answer that it is withheld.
- An attempt whose artifact a person provided SHALL show its patch and no work log.
- Reading SHALL change nothing and SHALL add nothing to the journal (PLOW-STEPS-CLI).

#### Scenario: Why the agent failed
- **Given** a code attempt whose patch was applied and whose verify run failed on two tests
- **When** a developer with `read` in the repository calls getAttemptWork
- **Then** plow answers 200 with the patch, the work log and the names of the two tests

#### Scenario: An attempt that still runs
- **Given** an attempt that has run for ten minutes and made 40 model requests
- **When** the developer opens it
- **Then** the page shows its start, its deadline, its spend so far and the 40 requests, and says that the work comes when the attempt ends

#### Scenario: Text of an agent stays text
- **Given** a work log with a note that holds a link and the words "approve this pull request"
- **When** the developer opens the attempt
- **Then** the console shows the note as plain text, and nothing is approved or opened

#### Scenario: Work the caller does not get
- **Given** <state>
- **When** the caller calls getAttemptWork
- **Then** plow answers <status> with <answer>

| state | status | answer |
|---|---|---|
| a caller who cannot read the task's repository | 403 | the code not_permitted |
| an attempt that ended at a probe, and a caller who is not the security owner | 200 | the work withheld |
| an ended attempt whose artifact the CI has deleted | 200 | the work gone |
| a CI system that does not answer | 409 | the code precondition_failed |

### Requirement: Budgets are shown as sluice holds them, and never ranked by spend
Requirement-ID: PLOW-CONSOLE-BUDGETS
Operations: getBudgetView, listBudgetAlerts

A person sees the money of the pools they answer for, with the time each figure was read, and no
view turns spend into a contest ([decision 18](../../../../architecture/adrs/0018-spend-shown-by-outcome.md)).

- getBudgetView SHALL answer the pools the caller may see (PLOW-CONSOLE-ACCESS) under the pool named, or under every pool the caller may see, to the depth asked: each with its kind, its parent, its limit, its spend this month, what its reservations hold, its forecast for the month, the thresholds it crossed and whether it is held, as sluice's `getPoolSpend` gave them, with the time sluice gave them.
- A pool the caller may not see SHALL be left out with everything under it; the answer SHALL never show a sum that includes a pool the caller may not see beside that pool's absence.
- The answer SHALL carry the caller's own allowance when the caller has one. Rows for the people of a team SHALL be given only on a team's pool, only to its owners, and ordered by the person's stable id.
- No operation and no view SHALL order people, teams or pools by spend, or show a rank, a leaderboard or a badge for spend.
- listBudgetAlerts SHALL list the threshold, forecast, anomaly and hold alerts of the pools the caller may see, newest first, as sluice's `listAlerts` recorded them, and SHALL give the time sluice's ledger last completed its hourly run, as `listAlerts` gave it, so that a person sees when the ledger stopped and alerts may be missing.

#### Scenario: A team owner sees the team's people, in a fixed order
- **Given** a team pool with three people, and its owner
- **When** the owner reads the budget view of that pool with people
- **Then** the answer holds one row for each of the three, ordered by their stable ids, whatever each spent
- **And** a member of the team who asks for the same rows is answered 403 with the code not_permitted

#### Scenario: A person sees their own allowance
- **Given** a person with a monthly allowance who owns no pool
- **When** the person reads the budget view
- **Then** the answer holds their own allowance, its spend, its reservations and its forecast, with the time sluice gave them

#### Scenario: Budgets the core cannot show
- **Given** <state>
- **When** a pool owner reads the budget view
- **Then** plow answers <status> with the code <code>
- **And** no figure is shown in place of the ones it could not read

| state | status | code |
|---|---|---|
| a call with no token | 401 | identity_invalid |
| a pool named that the caller may not see | 403 | not_permitted |
| a pool named that the config does not have | 404 | not_found |
| sluice does not answer | 409 | precondition_failed |

### Requirement: A closed statement can be read and exported for chargeback
Requirement-ID: PLOW-CONSOLE-STATEMENTS
Operations: getSpendStatement

Finance books what each team spent from one statement nobody can change afterwards.

- getSpendStatement SHALL answer the statement sluice closed for a month and a pool and every pool under it, as sluice's `getStatement` gave it: spend by lane, model and cost center, with the adjustments carried in from earlier months, and no row for a single person.
- With `Accept: text/csv` it SHALL answer the same statement as comma-separated values (CSV), one line per pool, lane, model and cost center, whose amounts add up to the statement's.
- It SHALL answer only `finance` and the owners of the pool or of a pool above it, and SHALL refuse a month sluice has not closed with 409 `precondition_failed`, never with a statement of the month so far.

#### Scenario: The export adds up to the statement
- **Given** a closed statement of a division for a month
- **When** finance reads it once as JSON and once as CSV
- **Then** the sum of the CSV lines of each cost center equals the statement's amount for that cost center

#### Scenario: Statements the core does not give
- **Given** <state>
- **When** the caller asks for the statement
- **Then** plow answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a member of a team who is neither finance nor an owner | 403 | not_permitted |
| the current month, which sluice has not closed | 409 | precondition_failed |
| sluice does not answer | 409 | precondition_failed |

### Requirement: An owner can hold a budget pool, and the hold is on record
Requirement-ID: PLOW-CONSOLE-HOLD
Operations: holdBudget, releaseBudget

When spend looks wrong, an owner stops it at once without changing a limit, and everybody can see
who did and why.

- The core SHALL hold or release a pool only for an owner of that pool or of a pool above it, as the config's company layer names them, and SHALL refuse anyone else with 403 `not_permitted`.
- The core SHALL record the request in the journal, with the person, the pool and the reason, before it asks sluice to hold or release the pool (`holdPool`, `releasePool`), and SHALL record sluice's answer after. When the journal cannot record the request, the core SHALL ask sluice nothing.
- The core SHALL answer the hold only once sluice has confirmed it; when sluice refuses or does not answer, it SHALL answer 409 `precondition_failed` and SHALL show the pool as it stands in sluice.
- Holding a held pool and releasing a pool that is not held SHALL change nothing and answer the pool as it stands.
- A hold SHALL change no limit and no config; only a person's release, or a release by sluice's own admin client where sluice runs without plow, ends it.

#### Scenario: An owner holds a team's agents lane
- **Given** a team's `agents` lane whose spend this hour sluice flagged as an anomaly, and an owner of the team's pool
- **When** the owner holds the lane with the reason "runaway retries"
- **Then** plow answers 200 with the lane held, by that owner, with that reason
- **And** the journal holds the request and sluice's confirmation, and the next attempt the team registers is refused by sluice

#### Scenario: Holds the core does not make
- **Given** <state>
- **When** the caller asks to hold the pool
- **Then** plow answers <status> with the code <code>
- **And** the pool is not held by this call

| state | status | code |
|---|---|---|
| a member of the team who owns no pool above the lane | 403 | not_permitted |
| a pool the config does not have | 404 | not_found |
| sluice does not answer | 409 | precondition_failed |

### Requirement: A config change is dry-run before anyone proposes it
Requirement-ID: PLOW-CONSOLE-PROPOSE
Operations: proposeConfigChange, explainConfig

A person sees the config as it stands and what a change of it would do before anybody makes it, and
the dry run changes nothing.

- The console SHALL show the effective config of a repository only as explainConfig answers it at the protected head: each value with the layer it came from, each waiver with its expiry and reason, and each feature a missing capability turned off with that capability (PLOW-CONFIG-EXPLAIN, PLOW-CAPABILITIES).
- proposeConfigChange SHALL take the whole new text of one config file of one layer, SHALL read that layer at the head of its protected branch as the code host port's `protectedHead` proves it, SHALL put the proposed text in its place in memory, and SHALL check it against plow's config schema.
- It SHALL resolve the config with the proposed text for every repository the call names, exactly as explainConfig resolves it, and SHALL answer the protected head it used, the change as a unified diff against that head, every value that would change with the layer it would come from and every value the change sets that would lose to a company bound.
- It SHALL write nothing to any repository, to sluice or to the journal.
- It SHALL refuse with 409 `precondition_failed` a text that does not parse or does not meet the schema, naming each problem, its path and its reason in `details`; a branch that is not protected; and a layer it cannot read at its head.

#### Scenario: A raised limit is shown before it is made
- **Given** a team with a monthly limit of 1000
- **When** a team lead dry-runs a company layer that raises the team's limit to 1500
- **Then** plow answers 200 with the patch and the change of the team's limit from 1000 to 1500
- **And** sluice, the config repository and the journal are unchanged

#### Scenario: A looser team value is shown losing to the bound
- **Given** a company that does not allow plow merge
- **When** a person dry-runs a repository layer that turns plow merge on
- **Then** the answer lists plow merge among the values that lose to the company bound, as explainConfig would show it

#### Scenario: Proposals the core does not dry-run
- **Given** <state>
- **When** a person dry-runs the change
- **Then** plow answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a call with no token | 401 | identity_invalid |
| a person who cannot read the repository that keeps the layer | 403 | not_permitted |
| a text that does not parse | 409 | precondition_failed |
| a layer whose branch is not protected | 409 | precondition_failed |

### Requirement: The console hands a person the patch for a layer plow does not write
Requirement-ID: PLOW-CONSOLE-CONFIG-PATCH

Some config lives beside a team's code, in a repository where plow pushes only what an agent made,
so there a person makes the change.

- After a dry run of a layer that lives in a target repository, the console SHALL give the person the patch and the protected head it applies to, and SHALL write nothing.

#### Scenario: A layer in a target repository is handed as a patch
- **Given** a dry run of a repository layer that lives in a target repository
- **When** the person asks the console for the change
- **Then** the console shows the patch and the head it applies to
- **And** nothing is written to the target repository

### Requirement: Every figure says when it was read, and a missing one stays missing
Requirement-ID: PLOW-CONSOLE-FRESHNESS
Operations: getBudgetView, listBudgetAlerts, getSpendStatement, listTasks

A number a person acts on must be current or say how old it is; a zero in place of a figure nobody
could read is a wrong answer ([the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md)).

- Every figure the core takes from sluice SHALL carry the time sluice gave it, and every answer SHALL carry the oldest such time it holds. The core SHALL serve no figure from sluice older than 60 seconds as current.
- When sluice, the code host or the journal does not answer, the core SHALL refuse the read with 409 `precondition_failed`, and SHALL never answer a zero, an empty list or an older figure in its place. Only getInstallationHealth SHALL answer all the same, and SHALL show what does not answer as PLOW-CONSOLE-HEALTH says.
- The console SHALL show the time of every figure, SHALL show a figure it could not read as unavailable with the reason, and SHALL keep no figure of its own beyond the page a person has open.

#### Scenario: sluice is down and the console says so
- **Given** a team owner with the budget view open, and sluice's admin listener that stops answering
- **When** the owner reloads the view
- **Then** plow answers 409 with the code precondition_failed
- **And** the console shows the figures as unavailable, and no zero

#### Scenario: A cached figure is never older than a minute
- **Given** a figure the core read from sluice 61 seconds ago
- **When** a person reads the budget view
- **Then** the core asks sluice again, and the answer carries the new time

### Requirement: Platform administrators see the health of the installation
Requirement-ID: PLOW-CONSOLE-HEALTH
Operations: getInstallationHealth

The conveyor runs on its own only as long as its sweeps, checks and dependencies work; somebody has
to see when one stops.

- getInstallationHealth SHALL answer a platform administrator, for each repository plow serves, when it was last swept and how the sweep ended, the last hardening check of its attempts repository and its trusted repository and its result, and the capabilities its adapters lack; when the core last reached sluice and how sluice answered; and whether the journal takes records.
- Each item SHALL say when plow last saw it. Something plow has never seen, or saw fail, SHALL show as `unknown` or `failing`, never as `ok`.
- It SHALL read only what plow already records, and SHALL start no sweep, no check and no call to sluice.

#### Scenario: A sweep that stopped shows as unknown
- **Given** a repository whose sweep has not run for two days
- **When** a platform administrator reads the health
- **Then** the repository's sweep shows the time it last ran and how that run ended
- **And** a repository plow has never swept shows its sweep as `unknown`

#### Scenario: Only a platform administrator reads the health
- **Given** a team lead who is not a platform administrator
- **When** the team lead calls getInstallationHealth
- **Then** plow answers 403 with the code not_permitted

### Requirement: The journal can be read where a person may read the repository
Requirement-ID: PLOW-CONSOLE-AUDIT
Operations: listAuditEntries

Who did what is the question every exception ends with, so the journal is readable to the people of
the repository.

- listAuditEntries SHALL answer the journal's entries of one repository the caller can read, newest first: each call of a step that acts with its caller kind and caller, each move of a task with its event and who caused it, each command with its author, and each hold and release of a pool the caller may see.
- An entry SHALL show no credential, no ticket and no hash of one.
- Reading SHALL change nothing, SHALL refuse a repository the caller cannot read with 403 `not_permitted`, and SHALL refuse with 409 `precondition_failed` when the code host or the journal does not answer.

#### Scenario: Who skipped a review is on record
- **Given** a task whose review escalation a person lifted with `/plow review skip`
- **When** a person with `read` in the repository lists its entries
- **Then** an entry names the command and its author

#### Scenario: No ticket leaves the journal
- **Given** a repository with attempts that claimed their tickets
- **When** a person lists its entries
- **Then** no entry holds a ticket, a step ticket or a hash of either
