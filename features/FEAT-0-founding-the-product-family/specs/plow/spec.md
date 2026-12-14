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

A task comes from loam, OpenSpec, Kiro, Spec Kit or an issue written from plow's template. plumb's
[spec-source adapters](../../glossary/spec-source-adapter.md) read it. loam gives the most, but plow
never needs it. A person can do any stage instead of an agent.

The work is split into [steps](../../glossary/step.md): intake, attempt, provide, validate, verify,
review, apply, merge and reconcile, plus `/plow` commands, a config explanation, the metrics
gate's result, two reads (a task and an attempt), the scheduled [sweep](../../glossary/sweep.md),
and three calls around a step run: the request for one, its fetch of its
[step ticket](../../glossary/step-ticket.md), and the verify run's fetch of the code it tests.
Each step is one call of the steps application programming interface (API), made through the steps
command-line interface (CLI) or over Hypertext Transfer Protocol (HTTP). A
[driver](../../glossary/driver.md) decides which steps run and in what order: a CI definition in
the team's own CI, a cron script, or plow's optional daemon. Four steps are privileged: validate,
apply, verify and merge. A driver only asks for them, and on every CI the core itself starts the
CI run that makes the call, a step run, in the team's trusted repository. plow's
[sealed core](../../glossary/sealed-core.md) answers the calls. It checks each step's preconditions
against its [journal](../../glossary/journal.md) and refuses when they do not hold or cannot be
checked. It moves each task and each attempt through a fixed set of states; when a task needs a
person, it [waits for a person](../../glossary/waiting-for-person.md) and spends nothing until the
person answers.

Each [attempt](../../glossary/attempt.md) runs one agent in a fresh, disposable virtual machine
(VM) that holds no model key and no write right. The patch and the report leave the VM as a run
artifact. The validate step runs plumb's [model-free checks](../../glossary/model-free-checks.md)
and a model check of the patch, refuses a patch that touches a
[protected path](../../glossary/protected-path.md), and returns a [verdict](../../glossary/verdict.md)
signed and bound to the patch digest. Only the [bot-applier](../../glossary/bot-applier.md) writes
to target repositories, and only a patch with a valid verdict reaches it. plumb reviews every pull
request with a cheap model, which is [review level](../../glossary/review-level.md) 0; plow decides
when a deeper level runs, as an attempt of the kind review, which reads and leaves no patch. A person approves, and by default a person also
merges.

plow reaches the [code host](../../glossary/code-host.md), the [CI system](../../glossary/ci-system.md)
and the issue tracker only through ports, each mapped onto one host by a platform adapter. A
[capability](../../glossary/capability.md) the adapter lacks turns its feature off, never on, and a
CI whose workload identity token cannot prove the exact job and its CI definition is trusted for
less, so that plow merge is off there and a person merges. See
[the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

plow's [rig](../../glossary/rig.md) runs plow with loam, plumb and sluice and tags a
[version set](../../glossary/version-set.md) when their contract tests pass: one version of each
product, known to work together. Each product still releases on its own.

## ADDED Requirements

### Requirement: A task is taken from its source and pinned to a base SHA
Requirement-ID: PLOW-INTAKE
Operations: intakeTask

Every later step judges a task by what its source said when it was taken.

- plow SHALL take a task from four facts: the source kind, the change in that source, the target repository, and a SHA on a [protected branch](../../glossary/protected-branch.md) of that repository, as the code host port's `protectedHead` shows it by git ancestry (PLOW-PORT-CODE-HOST).
- plow SHALL read the change's units through plumb's spec-source adapter for that kind, and SHALL refuse a change whose adapter output does not match the adapter's schema, rather than take it as a task with no units.
- plow SHALL run each spec tool only at the version the [version set](../../glossary/version-set.md) pins, and SHALL refuse a change whose adapter output names another version of the tool, as it refuses output that does not match the schema.
- plow SHALL pin the task to that base SHA, to the SHA of its config and to the profile the config resolver chose, and SHALL keep all three for the life of the task.
- plow SHALL set the task's deadline from the profile at intake, when the profile sets one.
- plow SHALL freeze the text of an issue, or of a plan a person approved, by its hash at the moment of approval; a later edit SHALL need a new approval.
- plow SHALL key each unit by the change, the unit's number and the hash of its text without its checkbox state.
- plow SHALL take a task only from a person with the right to start one in the repository, as the host reports who set the marker or wrote the command, through the tracker port's start signal or the code host port's marker history and comment authors, or as the next bullet says for a source with no marker, and never as the caller says (PLOW-PORT-TRACKER, PLOW-PORT-CODE-HOST). That person SHALL be the task's first requester, and plow SHALL take no task without one.
- A source that is not an issue has no marker. For it, the person SHALL be the one whose own token makes the call (the `personToken` scheme), or the one who started by hand the CI run that makes it, as the trigger actor and the trigger kind of the run's workload identity token show. plow SHALL read that actor's kind and permission through the code host port, and SHALL refuse a call whose run a push, a schedule, a bot or a service started, whose trigger kind it cannot tell, or whose trigger actor it cannot map to a person on the code host. Whether such a task may start with no person's act is OQ-50 in [FEAT-0's intent](../../intent.md).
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
- **Given** an OpenSpec change on a protected branch, and a CI run of that branch that a person with write permission started by hand
- **When** a job of that run calls intakeTask for the change with its own token
- **Then** plow answers 201 with a task whose `requestedBy` names that person
- **And** the same call from a run that a push or a schedule started is refused with 403 and the code not_permitted

#### Scenario: Calls that intake refuses
- **Given** a repository where plow is enabled
- **When** the driver calls intakeTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the marker was set by a person without the right to start tasks | 403 | not_permitted |
  | the source is not an issue, and neither the call's token nor a CI run started by hand names a person with the right to start tasks | 403 | not_permitted |
  | the SHA is not on a protected branch of the repository | 409 | precondition_failed |
  | the adapter's output for the change does not match its schema | 409 | precondition_failed |
  | the adapter's output names a spec tool version the version set does not pin | 409 | precondition_failed |
  | the bot's posture in the repository forbids plow's work there or cannot be read (PLOW-PORT-CODE-HOST) | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no task is recorded

### Requirement: An attempt of one kind runs in a fresh VM and gets its inputs once
Requirement-ID: PLOW-ATTEMPT
Operations: createAttempt, getAttemptInputs

An attempt is one agent run, and everything it may read is handed to it before it starts.

- plow SHALL start each attempt with exactly one kind. An attempt of the kind plan, tests or code is for named units of a task, and starts when a driver asks for it through createAttempt. An attempt of the kind review is a deep review: plow SHALL start one only itself, when PLOW-REVIEW, a command PLOW-COMMANDS names or PLOW-RECONCILE calls for one, and SHALL NOT start one for a driver's createAttempt call.
- A review attempt SHALL read the pull request's code at its head SHA, SHALL leave a report and no patch, SHALL be charged to the pull request's review budget (PLOW-REVIEW) or to the team's budget when the reconcile step has it run (PLOW-RECONCILE), never to the task budget, and SHALL count against no stage's attempt limit. Denied actions and probes SHALL NOT stop it (PLOW-ATTEMPT-STATES).
- plow SHALL record why each attempt of the kind plan, tests or code runs: to implement its units, or as a round that fixes a failed CI run of the task's pull request.
- plow SHALL run each attempt in a fresh, disposable VM, at the task's base SHA or, for a review attempt, at the pull request's head SHA, in a CI run of the team's attempts repository that the core starts through the CI port with the launcher identity, which holds rights in the attempts repository only and none in any target repository (PLOW-PORT-CI).
- plow SHALL give an attempt its inputs only during the VM's preparation phase, only once, and only to that attempt's own identity. The inputs are the code bundle at the SHA the attempt runs at (for a review attempt, with the files PLOW-ARCH-READ-FROM-BASE names as they were at the base SHA), the brief, the plan the attempt builds on when the task has one, an agent's or a person's (PLOW-PROVIDE), the rule packs at their pinned versions, the harness profile and, for an issue, the approved snapshot of its text and attachments.
- The brief SHALL carry the answer a person gave to the task's last wait, when there is one; a round that fixes a failed CI run SHALL also get the run logs of its failed CI jobs, as the CI port's `fetchFailedLogs` gives them, masked by the host and scrubbed by the core, and never a CI variable or secret of the repository, whether the CI keeps it in its secret store or as a plain variable (PLOW-PORT-CI).
- plow SHALL put text from issues, pull requests and comments into the inputs only from authors with at least write permission in the target repository, and never from an actor the code host does not report as a person (a bot or a service), the bot-applier included; an author whose kind the code host port cannot read counts as a bot, and one whose permission it cannot read has none (PLOW-PORTS).
- An attempt requested again with the same idempotency key, such as a CI job retried after a timeout, SHALL return the same attempt and SHALL reserve no new budget.
- plow SHALL refuse an attempt while another attempt of the same task is preparing or running.
- plow SHALL run no more tasks of one team at once than the profile allows, by default four: while that many tasks of the team have an attempt preparing or running, plow SHALL refuse an attempt for another task of the team with `precondition_failed`, which a driver may ask for again later. Whether the daemon queues such an attempt instead is not decided here.
- plow SHALL refuse an attempt requested by a CI run from a fork (PLOW-IDENTITY-TIERS).

#### Scenario: A code attempt starts at the base SHA
- **Given** a task whose tests a person approved and froze by their hash
- **When** the driver calls createAttempt with the kind code for one unit
- **Then** plow answers 201 with an attempt of kind code at the task's base SHA
- **And** the journal records the CI run and CI job that called the step

#### Scenario: The inputs are given in the preparation phase
- **Given** a code attempt whose VM is in its preparation phase
- **When** the agent image calls getAttemptInputs with the attempt's own token
- **Then** the inputs server answers 200 with the bundle at the base SHA, the brief, the pinned rule packs and the profile

#### Scenario: The inputs are given only once
- **Given** an attempt that already received its inputs
- **When** the agent image calls getAttemptInputs again with the attempt's own token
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
  | four tasks of the team already have an attempt running, under the default limit | 409 | precondition_failed |
  | the profile works tests first and the tests are not frozen yet | 409 | precondition_failed |
  | the team's attempts repository runs on a CI below the strong identity tier, while OQ-34 is open | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

#### Scenario: Calls for inputs that the inputs server refuses
- **Given** an attempt whose VM is in its preparation phase
- **When** a caller calls getAttemptInputs in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no attempt token | 401 | identity_invalid |
  | the token belongs to another attempt | 403 | not_permitted |
  | the attempt's VM has started its agent phase | 409 | precondition_failed |

- **Then** the inputs server refuses each call with the status and code its row names
- **And** gives no input

### Requirement: A task budget and a team daily ceiling are checked before an attempt starts
Requirement-ID: PLOW-BUDGETS
Operations: createAttempt, reviewChange, reconcileMerge, postCommand

The gateway knows only attempt keys, so plow holds the money a task and a team may spend.

- Before an attempt of the kind plan, tests or code starts, plow SHALL check what is left of the task budget, and SHALL give the attempt key a budget equal to the smaller of the per-attempt limit and that remainder. A review attempt's key SHALL get no more than what is left of the budget PLOW-ATTEMPT charges it to; how much one deep review may spend is not decided here.
- When it records an attempt, and before it starts the attempt's CI run, plow SHALL register the attempt with the gateway: the team that pays, the attempt's key budget, and the key's lifetime, which is the CI job's timeout. The gateway SHALL reserve that budget in full. At the strong identity tier, once the CI run exists, plow SHALL bind the attempt to its run identity, as the CI port's `bindRun` gives it: the repository, the CI run and the CI job in the attempts repository, the trigger actor that started the run, which is the launcher identity, the trigger kind and the commit of the top-level CI definition the job runs (`configDigest`). The gateway SHALL issue the attempt's key only to that CI job. Below the strong tier no attempt starts while OQ-34 is open (PLOW-IDENTITY-TIERS); once it is answered, plow SHALL register the attempt there through a one-time ticket instead, which reserves the budget the same way and binds no run identity, and the gateway SHALL issue the attempt's key only for that ticket (PLOW-IDENTITY-TIERS, SLUICE-TICKETS).
- When the gateway refuses or does not answer the registration, plow SHALL record no attempt and start no CI run: no reservation, no key.
- After an attempt, plow SHALL charge the spend sluice metered for the attempt's key to the task budget or, for a review attempt, to the budget PLOW-ATTEMPT charges it to.
- plow SHALL set each team's monthly budget on the gateway as a hard limit, from the config. plow SHALL alert the team from its own accounting when the team's spend in the month reaches each threshold the config sets, by default 50, 80 and 100 percent of that budget. A raise of the monthly budget SHALL need a manager's approval of the config change.
- Before an attempt starts, plow SHALL check the team's daily ceiling against the sum of three amounts: the team's spend already charged that day; the full budgets of the attempts and checks whose spend is not yet charged; and the new attempt's budget, with its model patch check when it can leave a patch.
- plow SHALL make that check and record the attempt in one transaction, one attempt of a team after another, so that parallel attempts cannot pass the ceiling together.
- While the spend of any finished attempt of a team is unknown, plow SHALL start no new attempt for that team.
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
- **Given** a task with 3 left of its budget and a per-attempt limit of 4, in the team's budget unit, whose team's attempts repository runs on a CI of the strong identity tier
- **When** the driver calls createAttempt for the task
- **Then** plow registers the attempt with the gateway with a key budget of 3 before it starts the attempt's CI run
- **And** binds the attempt's run identity with the gateway once the CI run exists, and answers 201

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
- plow SHALL record it as an attempt whose provenance is human, never set from the artifact's content. The person who provides it SHALL be the one whose own token makes the call (the `personToken` scheme) and, when the artifact is a pull request, also that pull request's author, as the code host port's `readPullRequest` reports them (PLOW-PORT-CODE-HOST). A caller with no person's token, such as a driver, MAY only name a pull request, whose author is then the person who provides it; plow SHALL refuse content from such a caller, and a pull request whose author the code host does not report as a person, with 403 and the code not_permitted.
- A person who provides an artifact of a task SHALL count as a requester of that task from then on, wherever a requirement keeps a requester from judging the work: approving the pull request, resolving a review thread, skipping or asking for a review, dropping a finding, or recording a verification. Nobody judges code they brought themselves.
- plow SHALL freeze a provided artifact by its hash when provideArtifact records it. Bringing it is the person's approval of it, so a plan or tests a person brought wait for no other approval.
- A provided artifact SHALL pass the same schema checks, validate step and verify step as an agent's.
- When a person brings tests or code as a pull request, the bot-applier SHALL still push the frozen patch to the task's agent branch and open the task's own pull request (PLOW-APPLY), and the person's pull request SHALL stay on the task's record, so that a merge of it is reconciled as one of the task (PLOW-RECONCILE).
- When the code of a unit failed verify, whoever made it, plow SHALL take a person's corrected version as a new attempt, which passes the validate, apply and verify steps like the first. The earlier verdict and verify result SHALL NOT count for it.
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
- **Given** a unit whose code a person provided, and whose verify run recorded the outcome failed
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
  | the profile turned the stage off | 409 | precondition_failed |
  | a unit the artifact names already has a validated artifact of that stage; a code artifact whose verify failed does not count | 409 | precondition_failed |
  | the pull request it names is already merged | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

### Requirement: The validate step returns a signed verdict or a refusal with its reason
Requirement-ID: PLOW-VALIDATE
Operations: validateAttempt

Every patch is checked outside the VM before anything can be pushed.

- plow SHALL take an attempt's patch and report only from the run artifact of the attempt's own CI job, the job of the run the core started for it, by the reference `startRun` returned (at the strong tier, the job plow bound), as the CI port's `fetchArtifact` attributes it (PLOW-PORT-CI), and never from the caller. An attempt a person provided (PLOW-PROVIDE) has no run: plow SHALL take its patch only as the core recorded it at provideArtifact and froze it by its hash, the content given or the pull request named, and never from the caller of validateAttempt.
- plow SHALL take this step only from the validate step run the core itself started for this attempt, with the step ticket the core issued to that run, on every identity tier (PLOW-IDENTITY-TIERS).
- plow SHALL run plumb's model-free checks on the patch: the patch schema, `git apply --check` at the base SHA, binaries, symbolic links and size limits, protected paths, hidden Unicode characters, secrets and personal data, and test weakening.
- plow SHALL scan the patched tree before push with static application security testing (SAST), a secret search that decodes base64 and hex, and software composition analysis (SCA), and SHALL refuse the patch on a finding.
- plow SHALL run these scanners on a copy of the tree without the files that steer them, such as `.gitleaksignore`.
- plow SHALL then run the model patch check through sluice's trusted edge. A missing or invalid model verdict SHALL be a refusal, and a clean model verdict SHALL never override a refusal by a model-free check.
- When every check passes, plow SHALL return a verdict signed and bound to the patch digest and the base SHA.
- When a check fails, plow SHALL return a refusal that names the check and the reason, and SHALL sign nothing.
- A refusal SHALL make the task wait for a person, and plow SHALL start no new attempt after it: a patch that touches a protected path waits as `protected_path`, for a person who makes that change, and every other refusal waits as `patch_refused`, naming the check.
- A tests attempt SHALL be refused for a change outside test paths, and a code attempt for a change to the tests frozen before it.
- The validate step SHALL run on every patch, whatever the profile says.
- Validating the same patch again SHALL return the same verdict.

#### Scenario: A clean patch gets a signed verdict
- **Given** a finished code attempt whose patch passes every model-free check and the model patch check
- **When** the attempt's validate step run calls validateAttempt with the attempt's CI job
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
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is not the validate step run the core started for this attempt, with its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the core started the step run on, or the check cannot be done | 403 | not_permitted |
  | the attempt has not finished | 409 | precondition_failed |
  | the attempt ended without a patch: its report says blocked or cannot do | 409 | precondition_failed |
  | the attempt is a review attempt, which leaves a report and no patch | 409 | precondition_failed |
  | the artifact comes from a job other than the attempt's own | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is signed

### Requirement: The verify step records the isolated run
Requirement-ID: PLOW-VERIFY
Operations: recordVerification, getVerifyInputs

A unit is done when its tests pass where the agent could not reach them, not when the agent says so.

- plow SHALL record a verify result only from the verify step run the core itself started for this attempt in the team's trusted repository, on the isolated verify runner, with the step ticket the core issued to that run (PLOW-IDENTITY-TIERS), and only for the patch digest of a signed verdict. The one exception is a repository with no runnable tests, where a person records the result, as below.
- The verify run SHALL have three jobs, which the CI package (PLOW-PORT-CI) lays out. The first SHALL fetch the code to test from the core through getVerifyInputs, with its own workload identity token, and hand it on as data. The second SHALL run the patch's code, its tests included, and is the only one that does. The third SHALL take the second's result as data, fetch the step ticket through getStepTicket, and alone call recordVerification.
- getVerifyInputs SHALL give the files of the target repository at the commit the bot-applier made from the verdict, read through the code host port's `readFiles`, with any tests the config keeps from attempts; the patch digest of the verdict; and the test and check commands with their time limit, from the task's profile at its config SHA. Nothing of these SHALL come from a run parameter, a CI variable or the caller. The core SHALL answer only the verify step run it started for that attempt, and SHALL record from that run only a result for the same patch digest.
- The job that runs the patch's code SHALL be able to obtain no workload identity token that plow or sluice accepts, whatever audience it asks for. It SHALL hold no step ticket and no CI variable or secret of the repository it runs in, the client certificate for sluice's trusted edge included. The credentials the CI still puts into it, such as its job token, SHALL be gone from its environment before the patch's code runs. It SHALL have no network path to plow's core, to sluice, to the code host or to the CI's API, and it SHALL try each of them before it runs the patch's code and SHALL fail when one answers.
- plow's hardening check of the trusted repository SHALL fail, a setting the adapter cannot read counting as failed (PLOW-PORT-CI, PLOW-ARCH-GITLAB-ADAPTER), in each case below:

  | The check fails while | Why it matters |
  |---|---|
  | anyone but the people the config's company layer names, and plow's own accounts, may push or merge to the branch step runs start on | whoever may change the CI definition can change the job that reports on their own code |
  | a job other than those the CI package names to call plow's steps can obtain a workload identity token that plow or sluice accepts | the patch's code could report its own result |
  | a CI variable or secret that the repository or a namespace above it defines can reach the job that runs the patch's code | the patch's code could read it |
  | a credential the CI still puts into that job can push to the trusted repository, is one the adapter's checklist for an attempts repository would not leave usable (PLOW-ARCH-NO-KEY-IN-VM), or carries rights in another repository | the closed network path would be the only thing that holds it |
  | that job can save a cache that a job calling plow's steps restores | the patch's code could change that job |
  | that job can run on a runner outside the pool the config names for verify runs, which reaches none of plow's core, sluice, the code host and the CI's API | the network path would be open |

  What a job token may still do inside the trusted repository, and how plow knows that a runner pool is really closed, is OQ-48 in [FEAT-0's intent](../../intent.md).
- plow SHALL count a unit as done only when verify passed and plumb reviewed the change; a checkbox the agent set in a task list SHALL NOT count.
- Until verify passes, the pull request SHALL stay a draft. The draft SHALL be a signal to people and never the control: what holds an unverified head back is that plow merges no head whose verify did not pass, and that the reconciler counts a person's merge of a pull request whose verify failed or never ran as a mismatch (PLOW-CAPABILITIES, PLOW-RECONCILE).
- When a repository has no runnable tests, plow SHALL record that verify needs a person, and SHALL count the unit done only when a person records the verification. Only then SHALL plow take recordVerification from a person (the `personToken` scheme): for an attempt whose verification is needs_person, for its patch digest, with the outcome passed or failed, and only from a person with at least `write` permission in the repository who is not a requester of the task (PLOW-PROVIDE). The journal SHALL name that person, and their record SHALL answer the task's wait.
- The verify step SHALL NOT be turned off for an agent's code.

#### Scenario: A passing verify run is recorded
- **Given** an applied attempt with a signed verdict and a pull request in draft
- **When** the attempt's verify step run calls recordVerification with the outcome passed for that patch digest
- **Then** plow answers 200 with the attempt verified
- **And** the bot-applier marks the pull request ready for review

#### Scenario: A failing verify run keeps the unit open
- **Given** an applied attempt with a signed verdict
- **When** the attempt's verify step run records the outcome failed
- **Then** plow answers 200 with the attempt's verification failed
- **And** the unit stays open and the pull request stays a draft

#### Scenario: No runnable tests calls a person
- **Given** an applied attempt in a repository with no runnable tests
- **When** the attempt's verify step run records the outcome no_runnable_tests
- **Then** the attempt's verification is needs_person and the task waits for a person

#### Scenario: A person records the verification where nothing can run
- **Given** a task that waits for a person with the kind human_verify, because its repository has no runnable tests
- **When** a person with write permission who did not request the task and provided none of it calls recordVerification with the outcome passed for the attempt's patch digest
- **Then** plow answers 200 with the attempt verified, and the task is open again
- **And** the journal names that person as the one who verified it

#### Scenario: The verify run gets the code it tests from the core
- **Given** an applied attempt, and the verify step run the core started for it
- **When** the run's first job calls getVerifyInputs with its own workload identity token
- **Then** the inputs server answers 200 with the files at the commit the bot-applier made from the verdict, the patch digest and the profile's test commands
- **And** the job that runs the patch's code gets them as data from that job, with no token of its own

#### Scenario: The patch's code can report nothing and reach nothing
- **Given** a verify step run whose patch holds a test that tries to call plow's core, sluice, the code host and the CI's API
- **When** the second job runs that test
- **Then** every connection fails, and the job's environment holds no token and no step ticket
- **And** only the third job, which runs none of the patch's code, calls recordVerification

#### Scenario: Verify inputs that plow refuses
- **Given** an attempt of a task
- **When** a caller calls getVerifyInputs in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the token's run identity is not the verify step run the core started for this attempt | 403 | not_permitted |
  | the core started no verify step run for this attempt, or that run has ended | 409 | precondition_failed |

- **Then** the inputs server refuses each call with the status and code its row names
- **And** gives no file

#### Scenario: Verify results that plow refuses
- **Given** an applied attempt with a signed verdict
- **When** a caller calls recordVerification in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the result comes from anything but the verify step run the core started for this attempt: the team's own CI, a machine identity, the daemon, or a run that a job's own credential started | 403 | not_permitted |
  | the step ticket was issued for another step or another attempt | 403 | not_permitted |
  | a person records it while the attempt's verification is not needs_person | 403 | not_permitted |
  | a person records it who holds less than write permission, requested the task or provided an artifact of it | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the core started the step run on, or the check cannot be done | 403 | not_permitted |
  | the result names a patch digest with no signed verdict, or another than getVerifyInputs gave the run | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the attempt's verification is unchanged

### Requirement: The review step asks plumb and records its verdict
Requirement-ID: PLOW-REVIEW
Operations: reviewChange

plumb judges the change; plow decides how much more review the change needs.

- plow SHALL submit the pull request at its head SHA to plumb with the spec context the adapter gives, and SHALL record plumb's verdict and its "uncertain" flag.
- plow SHALL read plumb's verdict only from plumb's API, never from a status check or a comment on the pull request.
- plow SHALL decide the review level by its own rules: plumb's "uncertain" flag SHALL only raise the level, a missing verdict SHALL raise it, and nothing in the diff SHALL lower it.
- When plumb gives no verdict within the configured time after the CI checks of the pull request's head turn green, plow SHALL record no verdict.
- When plumb is silent on many pull requests, plow SHALL raise the level for no more than the configured number of them per team per day, SHALL hold the rest with the reason "plumb unavailable", and SHALL submit them again when plumb answers.
- A deep review SHALL be an attempt of the kind review (PLOW-ATTEMPT), which plow starts at the head SHA and names in the review. While the task waits for a person, plow SHALL start no deep review for it other than the deep review of merged code that PLOW-RECONCILE has run (PLOW-WAITING): the review records the level it decided, and the deep review that level calls for starts when a person's answer opens the task again, if the review limits and the review budget still allow it. plow SHALL run at most one deep review per head SHA and at most two per pull request; a third and later deep review SHALL run only on `/plow review deep` from a person with write permission who did not request the task, recorded in the journal.
- A deep review that the review step or a command starts SHALL be charged to a review budget of its own per pull request, apart from the task budget, and SHALL NOT start when what is left of it is less than one review. Such a deep review that failed, found no money, passed its deadline or would be the third on the pull request SHALL make the task wait for a person with the kind `review`, unless the review ran only as a sample. A deep review the reconcile step has run is charged to the team's budget, is outside the pull request's limit, and leaves the task at the kind `reconcile_mismatch` (PLOW-RECONCILE, PLOW-ATTEMPT-STATES). A person answers with `/plow budget +N`, which adds to the review budget, `/plow retry`, which also starts a review the team's daily ceiling held back once the next day begins, `/plow review skip` or `/plow review deep`.
- Denied actions and probes SHALL NOT stop a review attempt, because text in the pull request could cause them on purpose; they are recorded with the attempt.
- plow SHALL take a review attempt's report only from its own run artifact, checked against the report schema, as for any attempt (PLOW-ATTEMPT-STATES). When a deep review that the review step or a command started ends with its report, the bot-applier SHALL write its findings on the pull request as review threads, cleaned as PLOW-APPLY cleans the agent's text; the findings of one the reconcile step has run go into its issue (PLOW-RECONCILE).
- Reviewing the same head SHA again SHALL return the same review.

#### Scenario: plumb's verdict is recorded
- **Given** a task whose pull request has green CI checks at its head SHA
- **When** the driver calls reviewChange and plumb answers with a verdict and no "uncertain" flag
- **Then** plow answers 200 with the review completed, plumb's verdict and the level 0

#### Scenario: The uncertain flag raises the level
- **Given** a pull request that plumb reviewed with the "uncertain" flag set
- **When** the driver calls reviewChange for that head SHA
- **Then** the review's level is above 0
- **And** the reasons name plumb's flag

#### Scenario: A status check is not plumb's verdict
- **Given** a pull request whose plumb status check a developer set to passed through the code host's API
- **And** plumb has not answered for that head SHA
- **When** the driver calls reviewChange
- **Then** plow answers 202 with the review pending

#### Scenario: No verdict in time raises the level
- **Given** a pull request whose CI checks turned green longer ago than the configured review time
- **And** plumb has given no verdict for its head SHA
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
- **And** nothing is submitted to plumb

### Requirement: Only a patch with a valid verdict is pushed
Requirement-ID: PLOW-APPLY
Operations: applyAttempt

The apply step is the only way a patch reaches a target repository.

- plow SHALL hand the bot-applier only a patch together with a valid signed verdict for its digest and base SHA.
- plow SHALL take applyAttempt only from the apply step run the core itself started for this attempt, with the step ticket the core issued to that run, on every identity tier (PLOW-IDENTITY-TIERS).
- The bot-applier SHALL push the patch to an agent branch and open or update the pull request through the code host port, as a draft until verify passes; the draft is a signal only, and what holds the change back is that plow merges no head whose verify did not pass (PLOW-CAPABILITIES).
- The bot-applier SHALL clean the agent's text with the code host adapter's sanitizer before writing it, which neutralizes every piece of the host's active markup by the list the adapter publishes; that list SHALL cover at least the host's forms of commands it runs from text, mentions, suggestion blocks, issue-closing keywords and commit trailers, wherever the host has them; an adapter without that list SHALL write templated text only, never the agent's text (PLOW-PORT-CODE-HOST, PLOW-CAPABILITIES). GitLab's list, quick actions included, is in PLOW-ARCH-GITLAB-ADAPTER.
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
  | the call carries no valid token | 401 | identity_invalid |
  | the task's requester lost the permission a push needs | 403 | not_permitted |
  | the caller is not the apply step run the core started for this attempt, with its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the core started the step run on, or the check cannot be done | 403 | not_permitted |
  | the attempt has no signed verdict | 409 | verdict_missing |
  | the verdict is for a different patch digest | 409 | verdict_missing |
  | a person stopped the task | 409 | precondition_failed |
  | the bot's posture in the repository forbids the push or cannot be read | 409 | precondition_failed |
  | the repository's CI would expose a machine token it keeps for its driver to a run of the agent branch, or of another ref that an account below `maintain` can create at its commits, or the adapter cannot tell (PLOW-ARCH-DRIVER) | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is pushed

### Requirement: plow merges only when the team turned it on
Requirement-ID: PLOW-MERGE
Operations: mergeTask

A person merges by default; a team may hand merging to plow, under stricter conditions than opening a pull request.

- plow SHALL merge only when the team turned plow merge on for the task's profile, within the company's bounds.
- plow SHALL take mergeTask only from the merge step run the core itself started, with the step ticket the core issued to that run (PLOW-IDENTITY-TIERS). A merge step run is for one applied attempt, the one whose commit is the pull request's head. A driver asks for it through requestStepRun, which refuses at once, with the status and the code mergeTask would give, while a merge condition does not hold.
- plow merge SHALL also need three capabilities for the repository: a CI of the strong identity tier (`identity_tier`), a merge the code host refuses when the head moved (`merge_at_head`), and approvals the code host enforces (`approvals_enforced`). Without any of them plow merge SHALL be off and a person merges; a team that turned it on SHALL get the refusal `capability_missing`, naming the capability (PLOW-CAPABILITIES).
- When plow merge is in shadow mode, plow SHALL only record whether it would merge, beside the person's decision.
- plow SHALL merge only when all of these hold: the task has a test or a check command; verify passed; plumb's verdict meets the profile's level; every changed file is on the profile's allowed paths; the change is within the size cap; and the head of the base branch, read through the code host port's `readBranchHead` just before the merge, is still the verdict's base SHA, because the patch was checked and tested on that base and a merge on another one is a mismatch (PLOW-RECONCILE). When the base branch moved, a person merges; whether plow may do more is OQ-51 in [FEAT-0's intent](../../intent.md).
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
- **Given** a profile with plow merge on, a repository whose CI is of the strong identity tier and whose code host merges at the expected head and enforces its approval policy, a pull request that meets every merge condition, and the approvals the policy requires from people who did not request the task
- **When** the driver asks for the merge step run, and that run calls mergeTask
- **Then** plow asks the code host to merge at the expected head, the SHA of the commit the bot-applier made from the verdict
- **And** plow answers 200 with the outcome merged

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
  | the call carries no valid token | 401 | identity_invalid |
  | a person pushed a commit to the head branch | 403 | not_permitted |
  | the caller is not the merge step run the core started for the attempt whose commit is the pull request's head, with its step ticket: the team's own CI, a machine identity, the daemon and a person included | 403 | not_permitted |
  | nobody who asked for the task may merge to the base branch, or the adapter cannot tell | 403 | not_permitted |
  | the team's trusted repository fails its hardening check at the commit the core started the step run on, or the check cannot be done | 403 | not_permitted |
  | the task has no test and no check command | 409 | precondition_failed |
  | a changed file is outside the allowed paths | 409 | precondition_failed |
  | the head of the base branch is no longer the verdict's base SHA, or cannot be read | 409 | precondition_failed |
  | plumb's verdict does not meet the profile's level, or cannot be compared with it | 409 | precondition_failed |
  | the approvals of the pull request cannot be read | 409 | precondition_failed |
  | the code host refuses because the head is not the verdict's commit | 409 | precondition_failed |
  | the repository's CI is below the strong identity tier | 409 | capability_missing |
  | the code host adapter declares `merge_at_head` missing for the repository | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is merged

### Requirement: Every merge is reconciled with the record
Requirement-ID: PLOW-RECONCILE
Operations: reconcileMerge

Status checks and threads can be bypassed on a code host, so plow checks every merge after the fact.

- plow SHALL compare every merge into a target repository with its record: who merged; for a merge by the bot, the head at merge against the commit the bot-applier made from the verdict, and the verdict's base SHA against the base branch head before the merge; for a merge of a task's pull request, whether its verify passed, or a person recorded the verification where the repository has no runnable tests (PLOW-VERIFY), since a draft holds nothing back (PLOW-CAPABILITIES); whether the pull request was on hold for the security owner after a probe (PLOW-ATTEMPT-STATES); the approvers against the task's requesters, the people who provided an artifact of it included (PLOW-PROVIDE), and bots; the review threads; and the profile at the task's config SHA under the company's current bounds.
- plow SHALL read the merged head, the approvals and the threads from the code host itself, through the code host port's `readMergeRecord` (PLOW-PORT-CODE-HOST), never from the caller or from an event.
- On any mismatch, plow SHALL record it in the journal, mark the task, unless it was stopped (PLOW-TASK-STATES), as waiting for a person with the kind `reconcile_mismatch`, have the bot-applier mark the pull request with the `needs-human` [marker](../../glossary/marker.md) and open an issue that names the mismatch, or write the mismatch into a comment on the pull request where no tracker is configured (PLOW-PORT-TRACKER), and pause plow merge for the team until a person resolves it.
- A mismatch of the merge itself, which is who merged, the head or the base SHA of a merge by the bot, an approver who requested the task or is not a person, or a merge of a pull request on hold for the security owner, SHALL also have the bot-applier open a revert pull request of the merge. plow SHALL never merge a revert pull request; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-pull-request-a-person-merges.md).
- Who merged SHALL be a mismatch of the merge itself in each of these cases, whether or not the code host enforces approvals (PLOW-CAPABILITIES):
  - the bot-applier merged, and the journal holds no mergeTask that merged that pull request;
  - a bot or a service other than the bot-applier merged a task's pull request or a revert pull request, an actor the code host cannot name, or whose kind it cannot read, counting as a bot;
  - a requester of the task, a person who provided an artifact of it included (PLOW-PROVIDE), merged its pull request, and no person with at least `write` permission who is not a requester had approved it.

  A person with at least `write` permission who is not a requester accepts the change by merging it, so their merge needs no approval here. Whether it should, and what a team of one person does, is OQ-52 in [FEAT-0's intent](../../intent.md).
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
  | `/plow fix` | asks for the fix of the review findings on the current head now, without waiting for the quiet time the config sets | a person with write permission |
  | `/plow wontfix` | marks a review finding as one that will not be fixed; free text in a thread never does | a person with write permission who did not request the task |

  How review findings are grouped and answered by a fix attempt is out of this feature's scope; these two commands fix only who may use them.

- plow SHALL apply a command only when its author has the right that command needs, as the code host reports the comment's author and the author's permission level in the repository, never as the caller or the comment's text says (PLOW-PORT-CODE-HOST); an author whose permission the code host port cannot read has none. One policy SHALL decide a person's right for a command and for the matching call of the steps API.
- plow SHALL also take `/plow budget +N`, `/plow retry`, `/plow approve <hash>` and `/plow stop` from a person's own postCommand call with their token (the `personToken` scheme), which gives the command as text, with the answer to the wait when there is one and an idempotency key, instead of a comment, so that a task with no pull request and no issue on the code host can be answered on every host and without the daemon. The person is the code host actor the token maps to (PLOW-PORT-CODE-HOST), and the right is the same as for a comment. plow SHALL refuse with 403 and the code not_permitted a command given as text by any other caller.
- plow SHALL ignore commands in text written by an actor the code host does not report as a person, by the model or by a person without permission in the repository.
- plow SHALL apply no command from a comment that the code host port's `readComment` reports as edited, because someone other than its author may have edited it; an author who changes a command writes a new comment.
- plow SHALL record every command it applies in the journal, with its author; every skip of a review escalation and every third or later deep review included.
- A command SHALL never widen an agent's rights or its sandbox; those change only through the config. A command SHALL NOT release a task that waits on a probe, with one exception: `/plow retry` from the security owner the config names, which also releases the hold on the task's pull request (PLOW-ATTEMPT-STATES).
- plow SHALL apply commands, and plow markers a person set where the host records who set them (PLOW-CAPABILITIES), whether or not the daemon runs: the daemon hands each comment to the core when its webhook arrives, and without the daemon the repository's next [sweep](../../glossary/sweep.md) finds and applies them.
- When a command, a marker or a verification a person records (PLOW-VERIFY) releases a waiting task, the core SHALL re-run the team's CI for the task through the CI port, with the trigger identity, which holds less than `maintain` permission in the target repository, and only after it checked the person's right through the code host port (PLOW-PORT-CI, PLOW-PORT-CODE-HOST). The run SHALL be a new one on a protected branch that gets the task's id and nothing else; the team's CI reads the task by that id and calls the step that waited again.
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

#### Scenario: Each value names its layer
- **Given** a company bound for the budget ceiling, a namespace that sets the spec source, and a repository profile that sets the harness
- **When** a person calls explainConfig for that repository
- **Then** plow answers 200 with each value and the layer it came from: company, namespace or profile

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
- plow SHALL take the gate's result from a run of the repository's own CI on a protected branch, or on a protected tag, since a team may deploy from one (PLOW-IDENTITY-TIERS), or from a machine identity the config names for the gate of that repository, which a team needs only where its CI is below the strong tier or its deploy runs outside such a branch or tag. The config SHALL name none by default, and plow SHALL take no gate result from the daemon or from a machine identity named for other steps only.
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

#### Scenario: A run-level CI reports a failed gate through its machine identity
- **Given** a merged task of a repository whose CI's profile is of the `run_level` tier, and a gate query that returns no value after the deploy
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

The core keeps the invariants once, and a platform adapter for each host maps them onto that host or says where it cannot. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

- plow SHALL reach a [code host](../../glossary/code-host.md), a [CI system](../../glossary/ci-system.md) and an issue tracker only through three ports, `codeHost` (PLOW-PORT-CODE-HOST), `ci` (PLOW-PORT-CI) and `tracker` (PLOW-PORT-TRACKER), and SHALL take a webhook only through the event intake of a code host or CI adapter (PLOW-EVENT-INTAKE).
- An installation SHALL configure one adapter for the code host port and one for the CI port, and at most one for the tracker port, each with its own credential, also when one vendor's adapter implements several ports. The GitLab adapter implements all three ports and event intake (PLOW-ARCH-GITLAB-ADAPTER).
- Every reference a port takes or returns, to a [repository](../../glossary/repository.md), a [namespace](../../glossary/namespace.md), a [pull request](../../glossary/pull-request.md), a [CI run](../../glossary/ci-run.md), a [CI job](../../glossary/ci-job.md), a comment, a thread or an actor, SHALL be an opaque value that carries its adapter and the host's stable id; a pull request's is its repository's reference with the host's number for the pull request in that repository. plow SHALL never use a path or a display name as an identity, because it changes on rename and another account can take it.
- Every fact the core uses as evidence, such as who wrote a comment, who approved, which head was merged or which [permission level](../../glossary/permission-level.md) a person holds, SHALL be read from the host through a port, and SHALL never be taken from the caller or from an event.
- When an adapter cannot read a value, it SHALL answer with the value under which the check refuses: permission `none` where a right is granted, `admin` where a right is capped (the bot's posture, the launcher and trigger identities, and the code host account of a machine identity), may not merge, tag not protected, actor kind `bot`, check `failed`, counted approver true. When a port does not answer, the step that needs it SHALL refuse, as for any check the core cannot do ([the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md)).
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
  | `protectedHead` | for a branch the core names: whether it is a protected branch now, and whether a commit is on it; the head of the default branch, for the base commit pinned at intake; and for a tag the core names: whether it is protected now, and its commit | the branch refuses direct pushes from anyone below `maintain` and refuses force-pushes, now ([protected branch](../../glossary/protected-branch.md)), and the commit is reachable from its head by git ancestry, never judged by a branch name; a tag is protected only while nobody below `maintain` can create, move or delete it; when the answer is no, the adapter names the rule, the account or the key that makes it so |
  | `readFiles` | files at a commit: inputs, config layers, the sources of a brief, the code a verify run tests | content is addressed by the commit's SHA |
  | `readBranchHead` | the head of a branch, or none, to settle a push whose result was unclear | nothing beyond the host's answer |
  | `push` | the commits of an agent branch, pushed through git | it pushes with the bot token, force-pushes only an agent branch, and pushes no agent branch to whose runs, or to the runs of another ref that an account below `maintain` can create at its commits, the repository's CI would expose a machine token kept for its driver, rules it cannot read counting as rules that would (PLOW-ARCH-DRIVER) |
  | `openOrUpdatePullRequest` | a pull request reference with its number and head, kept a draft until verify passes | the pull request is opened as a draft where the host has drafts; a draft is a signal only, never a control, on every host (PLOW-CAPABILITIES) |
  | `markReady` | the pull request out of draft | nothing beyond the host's answer |
  | `readPullRequest` | the head and base commits, the head's repository, state, draft and author, and the approvals given so far, each with its approver's stable id and the head it was given at, or that the head is unknown | the head's repository is reported, so that a pull request from a fork is visible; each approver is read from the host, never from the caller or an event, and an approval whose approver the adapter cannot read counts as given by a bot; an approval counts as given at the current head only where the host reports its commit or discards approvals when a commit is pushed |
  | `mergeAtHead` | a merge only at the expected head: merged with its commit, or refused because the head moved or the host's policy refused | the host compares the head and merges in one step, and refuses on a mismatch; no auto-merge and no merge queue is used |
  | `readMergeRecord` | who merged, the merged head, the base before the merge, the approvals with their actors, and the threads | it is read from the host after the merge |
  | `readApprovalPolicy` | the approvals required, whether the author's and committers' approvals are excluded, code owners, and whether the host enforces the policy | `enforced` is true only when the host really blocks a merge that lacks the approvals |
  | `postComment`, `postThread` | a comment or thread reference | every text passes the adapter's sanitizer first, with that host's list of active markup; the one piece of active markup plow writes on purpose, the mention of the person a waiting task asks (PLOW-WAITING), the adapter adds after the sanitizer has run, by that person's stable id |
  | `readComment`, `listCommentsSince` | a comment's author, body, kind and whether it was edited, for `/plow` commands | the author comes from the host, an edit is visible, and comments of different kinds never share an id space |
  | `readThread` | whether a thread is resolved, by whom, and whether its text is unchanged | who resolved it, or the capability is declared missing |
  | `setMarker`, `clearMarker` | a [marker](../../glossary/marker.md) set or cleared on a pull request or an issue | the adapter renders the marker; the core keeps at most one marker of each kind |
  | `readMarkerEvents` | who set or cleared which marker, and when, for start and steering signals | the actor comes from the host's event history |
  | `setStatus` | a status on a commit, for people to see | nothing: the core never reads a status back as evidence |
  | `readHeadChecks` | the overall check state of a pull request's head and its entries, each with its CI run where the host names one | nothing: it is not evidence, and a CI run reference only lets the CI port fetch logs |
  | `readActor`, `whoAmI` | an actor's stable id and kind: `person`, `bot` or `service` | the kind comes from the host's account type, never from a name, and unknown is bot; a `service` counts as a bot wherever a requirement excludes a bot, and only a `person` may start or steer a task, approve, resolve a thread or reach a brief |
  | `readPermission` | an actor's permission level in a repository: none, read, triage, write, maintain or admin; and, for a protected branch the core names, whether the actor may merge to it | inherited membership counts, and the adapter publishes its mapping onto the levels; an actor counts as one who may not merge while the adapter cannot tell |
  | `openRevertPullRequest` | a pull request that reverts a merge, which only a person merges | it may be built as git revert, push and a new pull request on any host |
  | `botPosture` | the bot's permission; whether it counts as an approver, that is whether the host's approval policy lets an approval by the bot count toward a rule on any pull request of the repository; and whether it can change the repository's approval policy | the bot's write surface is a closed list with no operation that approves, changes an approval policy or changes a permission |

- plow SHALL grant no right that changes a task, an attempt or a repository below the permission level `write`: every step that acts and every `/plow` command SHALL need at least `write` in the repository; the reads `getTask`, `getAttempt` and `explainConfig` SHALL need at least `read`.
- plow SHALL merge only through `mergeAtHead`, with the commit the bot-applier made from the verdict as the expected head, and SHALL take a refusal because the head moved as a refusal of the merge (PLOW-MERGE).
- The core SHALL read the bot's posture when a repository is enabled, at every intake and in every sweep. The posture SHALL forbid plow's work in a repository where the bot counts as an approver, can change the repository's approval policy, or holds `maintain` or `admin`; a posture the adapter cannot read SHALL count as one that forbids it. While it does, intakeTask SHALL refuse, so that no attempt is paid for in vain, and the bot-applier SHALL push no patch, open no task's pull request, take none out of draft and merge nothing there.
- A posture that forbids plow's work SHALL NOT silence the calls to a person: the bot-applier SHALL still write the markers and templated comments of a waiting task, the issue of a mismatch, and a revert pull request, which only a person merges (PLOW-WAITING, PLOW-RECONCILE, PLOW-GATE).
- An adapter's sanitizer SHALL neutralize every piece of its host's active markup before any text reaches the host, apart from the mention of the person a waiting task asks, which the adapter adds by that person's stable id after sanitizing (PLOW-WAITING); an adapter without a written list of that markup SHALL write templated text only, never text an agent wrote (PLOW-CAPABILITIES).
- plow SHALL take a person's token (the `personToken` scheme) only when its signature verifies against the key set of the sign-in issuer the installation pins, its `iss` claim is that issuer, its audience is plow and it has not expired, and SHALL refuse any other with 401 and the code identity_invalid. plow SHALL take such a token as one code host actor, by a stable id only: the token's subject is the person's code host user id where the sign-in is the code host's own, and otherwise the code host actor that a mapping in the config's company layer maps that subject to (OQ-44 in [FEAT-0's intent](../../intent.md)); a subject that maps to no code host actor SHALL be refused with 403 and the code not_permitted. The core SHALL then read that actor's kind through `readActor` and its permission through `readPermission`, as for any actor.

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
- **Given** a repository whose approval policy was changed after a task's pull request opened, so that the bot now counts as an approver
- **When** a person merges that pull request in a way that does not match the record, and the sweep reconciles it
- **Then** the bot-applier sets the `needs-human` marker, opens the issue that names the mismatch and, for a mismatch of the merge itself, the revert pull request
- **And** plow pushes no patch to that repository and takes no new task there until the posture allows it

#### Scenario: Write permission held through a namespace counts
- **Given** a task that waits for a person, and a person who holds write permission in the repository only through membership of its namespace
- **When** that person comments `/plow retry` and the driver calls postCommand for the comment
- **Then** plow answers 200 with the outcome applied

### Requirement: The CI port starts and reads runs, and never hands the core a secret
Requirement-ID: PLOW-PORT-CI
Operations: createAttempt, getAttemptInputs, sweepRepository

An attempt is a CI run that plow starts, so the CI port says how a run is started, bound to its identity and read back.

- The CI port SHALL offer these operations, and a platform adapter SHALL prove for each what its row names:

  | Operation | What it gives the core | What the adapter proves |
  |---|---|---|
  | `startRun` | a CI run and its reference. An attempt's run starts in the attempts repository, through the launcher identity for attempts, with the attempt's id and the SHA it runs at, and never with its inputs, which reach the VM only from the inputs server (PLOW-ATTEMPT). A step run (PLOW-IDENTITY-TIERS) starts in the team's trusted repository, through the launcher identity for step runs, at the commit of a protected branch that `protectedHead` gave, with the attempt's id and the step's name, and never with anything the step acts on | a run reference comes back, from the host's answer or by polling the host's queue; each launcher identity holds rights in the repository it starts runs in only, and no more than `write` there, and no CI job holds its credential; a step run runs the CI definition at the commit it was started at, and no run parameter, input or config source outside that commit can replace any part of it |
  | `bindRun` | the run identity the run's [workload identity token](../../glossary/workload-identity-token.md) will carry: for an attempt's run, what plow registers with the gateway (PLOW-BUDGETS); for a step run, what the core matches each call of that run against, at the strong tier with the CI job the CI package names for that call (PLOW-IDENTITY-TIERS) | the fields equal what the token will carry |
  | `rerun` | a new run of the team's CI for one task, started through the trigger identity at the head of the target repository's default branch, which `protectedHead` must show to be protected, with the task's id as its only parameter | it is never a run of a pull request's head branch, whose token plow refuses (PLOW-IDENTITY-TIERS) and which could reach a machine token the CI keeps for its driver (PLOW-ARCH-DRIVER), and never a retry of an earlier run or CI job, whose idempotency key would return an attempt that already ended (PLOW-ATTEMPT); the trigger identity holds less than `maintain` permission |
  | `readRun` | a run's state, failure reason and timeout | nothing beyond the host's answer |
  | `fetchArtifact` | an artifact's bytes and the run identity of the job that produced it | the artifact is attributed to exactly the job of the run the core started, by the reference `startRun` returned, and at the strong tier to the job whose run identity `bindRun` gave |
  | `fetchFailedLogs` | the logs of a run's failed jobs | the host masked them, the core scrubs them again, and the adapter never reads the CI's secret store |
  | `protectedPaths` | the paths of the CI definition, for the validator (PLOW-ARCH-PROTECTED-PATHS) | the list is complete for the repository's CI definition: included files, local actions, shared libraries and a custom path of the CI definition; where the adapter cannot make it complete for a repository it gives none, and the validator refuses every patch there (PLOW-ARCH-PROTECTED-PATHS) |
  | `verifyHardening` | pass or fail for an attempts repository, or for a trusted repository at one commit of its CI definition, with the list of what failed | for an attempts repository, the adapter's checklist makes every credential the CI puts into a job useless (PLOW-ARCH-NO-KEY-IN-VM), and proves that the branch attempts run on takes no push or force-push from anyone below `maintain` (SLUICE-ARCH-WORKLOAD-IDENTITY), that the commit of its CI definition pins the whole CI definition, and, where `runner_pool_claim` is missing, that the repository runs only on the agent pool; for a trusted repository, it proves that only the people the config's company layer names, and plow's own accounts, may push or merge to the branch step runs start on, that the commit of the CI definition a job ran pins the whole CI definition, and that under this definition only the jobs the CI package names to call plow's steps can obtain a workload identity token that plow or sluice accepts, whatever audience they ask for, and that none of those jobs takes the core's address from a value that whoever starts the run, or a run that triggers it, can set; and that the job of a verify run that runs a patch's code gets no CI variable or secret of the repository or of a namespace above it, holds no credential the CI puts into it that can push to the trusted repository, that the adapter's checklist for an attempts repository would not leave usable or that carries rights in another repository, saves no cache those jobs restore, and runs only on the verify runner pool the config names (PLOW-VERIFY) |
  | `idempotencyKey` | a key, read from a run's environment, that a retried job keeps | nothing beyond the host's values |

- plow SHALL run the hardening check of the attempts repository before it registers each attempt, and SHALL start no attempt while the check fails or cannot be done, naming what failed.
- plow SHALL start no step run in a trusted repository whose hardening check fails or cannot be done, and SHALL take no step from one. It SHALL run that check when a driver asks for a step run, which it then refuses with 409 and the code precondition_failed, naming what failed, and again before each step the run calls, on the CI definition at the commit the core started the run on, refusing that call with 403 and the code not_permitted (PLOW-IDENTITY-TIERS). A verification a person records has no run to check (PLOW-VERIFY).
- plow SHALL register a repository with sluice as one of a team's attempts repositories, in the team's `attemptRepositories` (SLUICE-TEAMS), only while it passes plow's hardening check, which on every CI includes that the branch attempts run on takes no push or force-push below the `maintain` permission (GitLab's checklist is in PLOW-ARCH-GITLAB-ADAPTER).
- plow SHALL NOT rely on sluice for the hardening check: sluice holds no code host credential and shares no code with plow ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), and its claim policy stays that a token's repository is one of the team's registered attempts repositories and that its `refProtected` is true (SLUICE-ARCH-WORKLOAD-IDENTITY).
- The hardening check SHALL read the settings of the attempts repository and the trusted repository through an identity of its own that only reads, holds no right in a target repository, and whose credential only the core holds. Which rights that takes on GitLab is OQ-49 in [FEAT-0's intent](../../intent.md).
- The scheduled sweep SHALL run the hardening check of each registered attempts repository again, and when it fails, a setting the adapter cannot read counting as failed, SHALL withdraw the repository from the team's attempts repositories on sluice and name what failed. plow SHALL register it again only once the check passes.
- plow SHALL take an attempt's patch and report only through `fetchArtifact`, from the run the core started, by the reference `startRun` returned (at the strong tier, the job plow bound), and never from the caller. An attempt a person provided (PLOW-PROVIDE) has no run: plow SHALL take its patch only as the core recorded it at provideArtifact and froze it by its hash, the content given or the pull request named, and never from the caller of validateAttempt.
- When the adapter cannot get the reference of a run it started, plow SHALL bind no identity to that run, so that it gets no attempt key, and SHALL end the attempt as failed for infrastructure (PLOW-ATTEMPT-STATES).
- A round that fixes a failed CI run SHALL get only the logs `fetchFailedLogs` gives, masked by the host and scrubbed by the core, and never a CI variable or secret of the repository.
- plow SHALL ship the steps CLI, the scheduled sweep and the metrics gate to each CI as one CI package of that CI's own kind; this is how plow is distributed, not an operation of the port.

#### Scenario: A failed hardening check starts no attempt
- **Given** an attempts repository whose CI still puts a token into a job's Git remote URL
- **When** the driver calls createAttempt for a task of the team that owns that attempts repository
- **Then** plow answers 409 with the code precondition_failed, naming the hardening item that failed
- **And** no attempt is recorded and no run is started

#### Scenario: An attempts repository that stops passing the hardening check is withdrawn from sluice
- **Given** a team's attempts repository that plow registered with sluice while it passed the hardening check, and whose attempt branch has since been opened to pushes from people with write permission
- **When** the scheduled sweep runs the hardening check of that repository again
- **Then** plow withdraws the repository from the team's attempts repositories on sluice, naming the hardening item that failed
- **And** the key broker issues no attempt key for a run of that repository until plow registers it again

#### Scenario: Logs of a failed run reach a fix round without secrets
- **Given** a failed run of a task's pull request whose log prints the value of a masked CI variable
- **When** the next attempt with the reason fix_ci calls getAttemptInputs with its own token
- **Then** the brief holds the failed jobs' logs with that value masked
- **And** the inputs hold no CI variable or secret of the repository

### Requirement: The tracker port gives issue snapshots and start signals with their actors
Requirement-ID: PLOW-PORT-TRACKER
Operations: intakeTask, reconcileMerge

An issue is one of a task's sources and plow's way to call people, and some teams keep their issues apart from their code host.

- The tracker port SHALL offer `readIssueSnapshot`, which gives an issue's body, attachments, hash and author, the author as the code host actor the tracker adapter maps the tracker's account to, or none when it maps to no code host actor; `readStartSignal`, which gives who started a task from an issue, as the code host actor the tracker adapter maps the tracker's account to, or none when it maps to no code host actor, and how and when; and `openIssue`, which opens an issue in a repository's tracker.
- A platform adapter that serves the tracker port apart from the code host SHALL map a tracker account onto a code host actor only by stable ids, the tracker account's id to a code host user id, through a mapping in the config's company layer, as for a person's sign-in (OQ-44 in [FEAT-0's intent](../../intent.md)), and never by a name, a username or an email address; an account that the mapping does not name, or names for more than one code host actor, SHALL map to none.
- Where the installation configures a tracker, the code host's platform adapter MAY serve the tracker port from the code host's own issues, as the GitLab adapter can (PLOW-ARCH-GITLAB-ADAPTER); otherwise a platform adapter of the tracker's own SHALL serve it.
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

- The event intake of each code host and CI platform adapter SHALL offer `verifyDelivery`, which authenticates a delivery from its headers and raw body and gives its delivery id or a refusal; `normalize`, which turns an authenticated delivery into a host event; and `webhookHealth`, which says whether a repository's webhook is `on`, `off`, `none` or `unknown`.
- `verifyDelivery` SHALL authenticate a delivery over its raw body, with the strongest scheme the host offers, and SHALL refuse a delivery from a webhook that has no secret. A scheme that does not sign the raw body, such as a shared token sent as plain text, SHALL count as no authentication.
- `verifyDelivery` SHALL apply a replay window only where the host signs the delivery's timestamp; elsewhere the daemon SHALL rely on the delivery id and on the core's own reads.
- The delivery id SHALL be the host's own id where the host keeps it across retries, otherwise one derived from the authenticated body; the daemon SHALL handle each id once (PLOW-EVENTS) and rely on the core's re-reads where a retry cannot be recognized.
- `normalize` SHALL give a host event with one kind, `pull_request_merged`, `pull_request_updated`, `comment_created`, `marker_changed` or `ci_run_failed`, the repository and a reference to the pull request, comment or run, or no host event for a delivery that the adapter's published event mapping maps onto none of these kinds (PLOW-ARCH-ADAPTER-CONFORMANCE). The core SHALL use a host event only as a pointer, and SHALL use no value of the delivery's payload as a fact.
- Where a host, or a version of it that the adapter supports for its other ports, offers no way to authenticate a delivery, the adapter SHALL declare `delivery_auth` missing for it (PLOW-CAPABILITIES), the daemon SHALL take no webhook from it, and the scheduled sweep SHALL do that work alone (PLOW-SWEEP). The GitLab adapter's floor for signed deliveries, which is later than its floor for workload identity tokens, is in PLOW-ARCH-GITLAB-ADAPTER.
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
- As a driver, the daemon SHALL call the same steps a team's CI would: reconcileMerge for a merged pull request, postCommand for a comment, sweepRepository for a plow marker, whose setter the sweep reads from the code host (PLOW-SWEEP), and, when the profile's order says so, createAttempt with the reason fix_ci for a failed CI run of a task's pull request. It SHALL take each event only as a pointer, and each step SHALL read its facts from the host (PLOW-EVENT-INTAKE).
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
- A CI run that calls the sweep with its workload identity token SHALL have been started by the machine identity the config allows for the repository's sweep, as the run identity's `triggerActor` shows where the CI's profile maps one; plow SHALL refuse with 403 and the code not_permitted a sweep from a CI run that any other actor started, a scheduled run a person started by hand included. A CI whose profile maps no `triggerActor` calls the sweep through that machine identity's own token. Where the CI runs a scheduled run as a code host account that stands for the machine identity, as GitLab does, the core SHALL read that account's kind through the code host port's `readActor` and its permission through `readPermission` in every such sweep. It SHALL refuse the sweep with 403 and the code not_permitted unless the account is a `bot` or a `service` holding no more than `write` in the repository. A kind or a permission the adapter cannot read SHALL refuse the sweep.
- The sweep SHALL reconcile every merge into the repository that is not reconciled yet, as reconcileMerge would.
- The sweep SHALL record the end of every attempt of the repository's tasks whose CI job has ended, as getAttempt would.
- The sweep SHALL ask the core for the verify step run of each applied attempt of the repository's tasks whose verify has not run, as requestStepRun would, on every tier on which a step run can start, so that a team without the daemon gets its verify results (PLOW-IDENTITY-TIERS).
- The sweep SHALL apply every `/plow` command and every plow marker that people wrote or set on the repository's tasks since the last sweep, as postCommand would, checking each author's right through the code host port; a marker whose setter the host cannot name SHALL count for nothing (PLOW-CAPABILITIES).
- The sweep SHALL send the reminders and escalations that are due, SHALL stop each task whose deadline has passed, with a report, and SHALL start each deep review held over until what held it back has passed, such as the team's daily ceiling once the next day has begun (PLOW-REVIEW, PLOW-RECONCILE).
- The sweep SHALL read again the units of each open task through its adapter, and SHALL make a task whose units left the source without a merged pull request wait for a person with the kind `orphan`; units that left after their pull request was merged are done.
- The sweep SHALL report the repository's webhook as the event intake's `webhookHealth` gives it: off when the host turned it off, and a state it cannot read as unknown, never as on (PLOW-EVENT-INTAKE).
- The sweep SHALL read the bot's posture in the repository again (PLOW-PORT-CODE-HOST), and SHALL run the hardening check of each attempts repository registered for the repository's team again, withdrawing one that fails from the gateway (PLOW-PORT-CI).
- The sweep SHALL handle no item twice, whether a webhook or an earlier sweep handled it. An item it cannot handle because the code host, the CI or the gateway does not answer SHALL be left for the next sweep and listed as deferred.
- The sweep SHALL take no artifact from its caller and SHALL start no attempt of the kind plan, tests or code, push nothing and merge nothing; every write it causes, a deep review that a reconciliation or a command it applies has run included, is one the core would make for the matching webhook, or is the verify step run requestStepRun would start and what that run's own recordVerification then does (PLOW-VERIFY).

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
  | the caller is a CI job of a run that the allowed machine identity did not start | 403 | not_permitted |
  | the code host account that started the scheduled CI run is not a bot or a service, or holds more than write permission | 403 | not_permitted |
  | the caller is a machine identity the config does not allow for the repository | 403 | not_permitted |
  | the caller presents a person's token | 403 | not_permitted |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is handled

### Requirement: A capability an adapter lacks turns its feature off, never on
Requirement-ID: PLOW-CAPABILITIES
Operations: explainConfig, mergeTask, sweepRepository

Hosts differ exactly where plow's guarantees sit, so a gap shows as a refusal that names it, never as a pass. See [the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md).

- Each platform adapter SHALL ship a capabilities manifest by plow's schema `plow/capabilities`. For each [capability](../../glossary/capability.md) below whose "Declared by" cell names a port the adapter serves, it says whether the adapter has it and for which host versions. The code host adapter's manifest also says how short it keeps a bot token's life, by expiry or rotation. plow takes `identity_tier` and `runner_pool_claim` from the workload identity profile it pins for the CI (PLOW-IDENTITY-TIERS), and `tracker` from the installation's config; where the CI adapter's manifest names `identity_tier` or `runner_pool_claim`, the lower value holds.
- A capability SHALL count as missing when the manifest of the adapter configured for its port does not name it, or when that adapter cannot confirm it for the repository. An adapter of another port neither adds it nor removes it.
- The config resolver's invariant layer SHALL refuse to turn on a feature whose capability is missing, and the explanation SHALL show the feature as off from the invariant layer, naming the capability in the value's `capability` field (PLOW-CONFIG-EXPLAIN).
- When the team turned a feature on and the invariant layer turned it off, or a step finds at run time that a capability is missing for the repository it acts on, the step SHALL refuse with 409 and the code `capability_missing`, naming the capability, and SHALL change nothing. A feature the team left off SHALL be refused as before.
- plow SHALL degrade as this table says:

  | Capability | Declared by | What it promises | When it is missing |
  |---|---|---|---|
  | `identity_tier` | the workload identity profile plow pins for the CI | the tier the CI's workload identity token reaches, as the workload identity profile plow pins for that CI sets it (PLOW-IDENTITY-TIERS); no manifest can raise it | below strong, plow merge is off, and no attempt starts until OQ-34 is answered, after which attempt keys go only through the one-time ticket; at the `ticket` tier no step run starts until the later feature that adds such a CI decides, with OQ-34 and OQ-42, how one gets its step ticket; the daemon stays optional |
  | `merge_at_head` | the code host adapter | the host compares the head and merges in one step, and refuses when the head moved | plow merge is off; a person merges, and the reconciler still checks the merge |
  | `approvals_enforced` | the code host adapter | the host blocks a merge that lacks the approvals its policy requires, as read for each repository | plow merge is off for that repository |
  | `label_history` | the code host adapter | pull requests carry labels, and the host records who set or cleared each one | label input is off: markers show as a pinned comment and a status, no label is taken as input, and `/plow` comments take its place |
  | `thread_resolver` | the code host adapter | the host says who resolved a thread | a thread whose resolver the host cannot name counts as not in order, a reconcile mismatch; a later adapter's feature may add a command for it |
  | `markup_sanitizer` | the code host adapter, and the tracker adapter for what it writes to its tracker | a written list of the host's active markup, which the sanitizer neutralizes | the adapter writes templated text only, never text an agent wrote |
  | `tracker` | the installation's config (an adapter is configured for the tracker port, PLOW-PORTS) | an issue tracker is configured (PLOW-PORT-TRACKER) | the issue spec source is off, and mismatches go into a pull request comment with a marker |
  | `delivery_auth` | the event intake of the adapter whose host sends the delivery | the host authenticates its webhook deliveries | the daemon takes no webhook from the host, and the sweep runs alone |
  | `run_reference` | the CI adapter | starting a run gives its reference, directly or through a queue item the adapter polls | no attempt and no step run starts on that CI |
  | `job_artifact` | the CI adapter | an artifact belongs to one job of a run | no attempt starts on that CI |
  | `runner_pool_claim` | the workload identity profile plow pins for the CI | the workload identity profile plow pins for the CI maps the runner (`runnerId`) | the hardening check proves that the attempts repository runs only on the agent pool, and every sweep checks it again |

- plow SHALL take no marker as input whose setter the host cannot name, whatever the manifest says.
- plow SHALL treat a draft as a signal on every host and never as a control: whatever the draft state, plow SHALL merge no head whose verify did not pass, and the reconciler SHALL count a person's merge of a pull request whose verify failed or never ran as a mismatch (PLOW-RECONCILE).
- The floor of approvals PLOW-MERGE sets SHALL hold whatever the host enforces.

#### Scenario: plow merge on a run-level CI stays off
- **Given** a company and a team that both turn plow merge on, for a repository whose CI's profile is of the `run_level` tier
- **When** a person calls explainConfig for that repository
- **Then** plow merge shows as off from the invariant layer, naming the capability identity_tier

#### Scenario: Approvals the host does not enforce keep plow from merging
- **Given** a task whose team turned plow merge on, a CI whose profile is of the `strong` tier, and a repository whose approval policy the code host reports as not enforced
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

### Requirement: A CI caller is verified against the identity profile plow pins, and its tier sets what it may do
Requirement-ID: PLOW-IDENTITY-TIERS
Operations: intakeTask, createAttempt, validateAttempt, applyAttempt, recordVerification, mergeTask, reportGateResult, requestStepRun, getStepTicket, getVerifyInputs

plow trusts a CI's token only as far as that CI proves which run, which job and which CI definition made the call, and on every CI it starts the runs that sign, push, verify and merge itself. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

- plow SHALL verify a CI caller's workload identity token itself, with plow as the audience, against the workload identity profile of the caller's CI, at the version of sluice's schema `sluice/workload-identity-profile` that plow's version set pins (SLUICE-ARCH-WORKLOAD-IDENTITY); plow SHALL share no code package with sluice for it.
- plow SHALL refuse with 401 and the code identity_invalid a token whose signature does not verify, with an algorithm the profile allows, against the key set of the issuer the profile pins, whose `iss` claim is not that issuer, whose audience is not plow, that has expired, or that lacks a field its profile requires, a required field that is present but null counting as missing.
- plow SHALL refuse with 403 and the code not_permitted a run identity that comes from a fork, or whose repository is not the one the step expects: the target repository for a call of the team's CI; the team's attempts repository for an attempt's own call; and the team's trusted repository, in the run the core started, for a step run's call.
- plow SHALL refuse with 403 and the code not_permitted a run identity whose `refKind` is not `branch`, or whose ref the code host port's `protectedHead`, asked about that ref as the branch, does not show to be a [protected branch](../../glossary/protected-branch.md). A tag SHALL never pass as the branch whose name it carries, and a kind the token cannot tell SHALL count as no branch. A token's `refProtected` SHALL NOT stand in for it, because a profile's claim may say only that a protection rule covers the ref, as GitLab's `ref_protected` does (PLOW-ARCH-GITLAB-ADAPTER). A ref that `protectedHead` cannot prove SHALL count as unprotected. reportGateResult alone SHALL also take a run whose `refKind` is `tag`, because a team may deploy from one: only a tag that `protectedHead`, asked about it as a tag, shows to be protected, at a commit on a protected branch. The gate of a deploy from any other tag reports through a machine identity the config names for the repository's gate (PLOW-GATE).
- plow SHALL accept a token as a run identity by the tier of the caller's CI:

  | Tier | Steps that accept the token as a run identity |
  |---|---|
  | `strong` | every step a driver calls, as far as the caller's identity gives the right, requestStepRun included; and, from a step run the core started, getStepTicket, getVerifyInputs and that run's own step |
  | `run_level` | intakeTask, whose authority is the start signal and a commit on a protected branch; sweepRepository, which takes nothing from its caller but the repository, acts only on what the hosts record, and starts no step run but the verify step run; requestStepRun, which only asks the core to start a step run, whose own step ticket and the step's preconditions decide; getTask and getAttempt, reads that act only on what the hosts record, as the sweep does; and, from a step run the core started, getStepTicket, getVerifyInputs and that run's own step |
  | `ticket` | none |

- Four steps are privileged: validateAttempt, which signs a verdict; applyAttempt, which pushes; recordVerification, which says the tests passed; and mergeTask, which merges. On every tier plow SHALL take them only from a step run: a CI run the core itself started through the CI port (PLOW-PORT-CI) for that one step and that one attempt, presenting the single-use [step ticket](../../glossary/step-ticket.md) the core issued to that run. The team's own CI, a machine identity, the daemon and a person only ask for a step run, and a direct call of theirs SHALL be refused with 403 and the code not_permitted. The one exception is a person who records a verification where the repository has no runnable tests (PLOW-VERIFY). See [the step order decision](../../../../architecture/adrs/0004-driver-sets-step-order.md).
- The core SHALL start a step run only in the team's trusted repository, on a protected branch, at a commit the code host port's `protectedHead` proves to be on that branch at that moment, through the CI port's `startRun`, and only while that repository passes its hardening check at that commit (PLOW-PORT-CI). It SHALL start them through a launcher identity of their own, which holds permission in the trusted repository only, is apart from the launcher identity that starts attempts, and whose credential only the core holds, never a CI job.
- The core SHALL bind each step ticket to the run reference `startRun` returned and to the run identity `bindRun` gives for that run, and SHALL refuse with 403 and the code not_permitted a ticket whose presenter's run identity is not the bound run. At the strong tier it SHALL also refuse a token that names another CI job than the one the CI package names for that call, or whose `configDigest` is not the commit the core started the run on.
- Below the strong tier, a step that the table above does not list for the caller's tier SHALL take a driver only as a machine identity or the daemon, under the rules for a driver without a CI identity (PLOW-ARCH-DRIVER), with two exceptions: getAttemptInputs takes only the attempt's own credential (the `attemptToken` scheme), and the four privileged steps take only a step run, as on every tier.
- A step ticket SHALL work only for the step and the attempt it was issued for, and SHALL do that step once: a call the same run repeats with the same ticket SHALL return the recorded result and do nothing more. It SHALL expire when the CI port's `readRun` shows its step run ended, or a short time after the core hands it to that run through getStepTicket, whichever comes first, and never while the run waits in the CI's queue or runs before it fetches the ticket.
- The core SHALL hand a step ticket only to the step run it was issued for, never through the CI's own variables, run parameters, inputs or logs, which people and other jobs can read, as SLUICE-TICKETS requires of a one-time ticket. A step run SHALL fetch its ticket from the core through getStepTicket with its own workload identity token, whose run identity the core matches to the one `bindRun` gave for the run it started. With the ticket the core SHALL give what the step acts on, such as the verdict to apply, the patch digest to verify or the pull request to merge, so that a step run takes none of it from a run parameter.
- For a CI whose token cannot name the run, how the step ticket reaches the step run is decided with OQ-34 by the later feature that adds that CI; until then plow SHALL start no step run on such a CI.
- Any driver the repository's steps accept, that is the repository's own CI with its token on a tier that accepts it for requestStepRun, or a machine identity or the daemon the config allows for the repository, MAY ask the core to start a step run through requestStepRun; a person's token SHALL be refused with 403 and the code not_permitted. The step run, not the caller, then calls the step. The scheduled sweep asks only for the verify step run of an applied attempt (PLOW-SWEEP), so a sweep never causes a push or a merge. No tier SHALL need the daemon: the same steps SHALL work with and without it (PLOW-ARCH-DRIVER).
- Before it starts a step run, the core SHALL check the step's own preconditions as far as they can be checked then, and SHALL refuse the request with the status and the code the step would give, so that no run starts in vain; the step SHALL check them again when the run calls it.
- requestStepRun SHALL be idempotent per attempt and step. A repeated request SHALL return the same step run and start no second one while the CI port's `readRun` shows that run queued or running and its step ticket, once handed out, has not expired unspent, or once the step has a recorded result: a verdict or a refusal of the patch, a pull request, a verify result, or a merge. A refusal for a precondition, and a merge that shadow mode only recorded, are no such result. Once the step run ended without a result, or its step ticket expired unspent, the core SHALL void that ticket, and a new request SHALL start a new step run with a new step ticket.
- Below the strong tier, plow SHALL NOT register an attempt with the gateway by its run identity: the attempt's key SHALL be issued only for the [one-time ticket](../../glossary/one-time-ticket.md) the core got for the run it started (SLUICE-TICKETS).
- How that ticket reaches the attempt edge without passing through the attempt's VM or the CI's own variables, and which credential the attempt's VM shows the inputs server, is OQ-34 in [FEAT-0's intent](../../intent.md), which the later feature that adds such a CI answers. Until then plow SHALL start no attempt on a CI below the strong tier, of any kind, a deep review included, and SHALL get no one-time ticket for one: createAttempt SHALL refuse with 409 and the code capability_missing, naming identity_tier, and SHALL reserve nothing. A deep review that PLOW-REVIEW, a command or PLOW-RECONCILE calls for there SHALL NOT start; the journal SHALL record that identity_tier is missing, and the review SHALL count as a deep review that failed (PLOW-REVIEW, PLOW-ATTEMPT-STATES), so that a person decides in its place. An artifact a person provides (PLOW-PROVIDE) needs no attempt run, and this rule does not refuse it.
- Below the strong tier, plow merge SHALL be off, whatever the config says (PLOW-CAPABILITIES): when the team turned it on, requestStepRun for the step `merge` and mergeTask SHALL refuse every caller with 409 and the code capability_missing, naming identity_tier; while it is off, they refuse with 403 and the code not_permitted, as on every tier.
- plow SHALL record every step's caller in the journal as a CI run with its run identity, an attempt's own credential (the `attemptToken` scheme), a step ticket with its step run and who asked for that run, a machine identity, the daemon, or a person as the code host actor their token (the `personToken` scheme) maps to (PLOW-STEPS-CLI).

#### Scenario: A run-level token starts a task
- **Given** a CI whose profile is of the `run_level` tier, and an issue whose start signal a person with write permission in the repository set
- **When** the team's CI calls intakeTask with its run's token and a commit on a protected branch
- **Then** plow answers 201 with a task pinned to that commit

#### Scenario: On a strong CI the team's CI asks, and the core starts the run
- **Given** a deployment with the daemon switched off, a CI whose profile is of the `strong` tier, and a finished code attempt whose patch passes every model-free check and the model patch check
- **When** the team's CI calls requestStepRun with its job's token for the step `validate` and that attempt
- **Then** plow answers 202 with the reference of a step run the core started in the team's trusted repository, through the launcher identity for step runs
- **And** that run fetches its step ticket with its own token and calls validateAttempt with both, which plow answers with a signed verdict

#### Scenario: A team's CI cannot call a privileged step itself on any tier
- **Given** a CI whose profile is of the `strong` tier, and an attempt whose patch has a valid signed verdict
- **When** a job of the team's CI calls applyAttempt with its own token
- **Then** plow answers 403 with the code not_permitted
- **And** nothing is pushed

#### Scenario: A run started by a job's own credential is no step run
- **Given** a verify step run whose job that runs the patch's code starts another run of the trusted repository with the credential the CI put into it
- **When** that other run calls getStepTicket or recordVerification with its own token
- **Then** plow answers 403 with the code not_permitted, because the core did not start it
- **And** the attempt's verification is unchanged

#### Scenario: A tag named like the protected branch is not that branch
- **Given** a repository whose protected default branch is `main`, and a tag also named `main` that a person with write permission created at a commit of an agent branch
- **When** a job of that tag's run calls createAttempt with its own token
- **Then** plow answers 403 with the code not_permitted
- **And** no attempt is recorded

#### Scenario: A run-level token cannot record a verify result
- **Given** a CI whose profile is of the `run_level` tier, and an applied attempt with a signed verdict
- **When** a job of that CI calls recordVerification with its run's token
- **Then** plow answers 403 with the code not_permitted
- **And** the attempt's verification is unchanged

#### Scenario: A run-level CI gets a signed verdict without the daemon
- **Given** a deployment with the daemon switched off, a CI whose profile is of the `run_level` tier, and a code artifact a person provided through provideArtifact, whose patch passes every model-free check and the model patch check
- **And** a step run the core started through the CI port for validateAttempt and that attempt, at the request of the team's CI, holding the step ticket the core issued to it
- **When** the step run calls validateAttempt with that step ticket
- **Then** plow answers 200 with a verdict that carries the patch digest, the base SHA and a signature
- **And** the journal records the caller as a step ticket with its step run

#### Scenario: A step ticket for one step does not open another
- **Given** a CI whose profile is of the `run_level` tier, an attempt whose patch has a valid signed verdict, and a step ticket the core issued to a step run for validateAttempt and that attempt
- **When** the step run calls applyAttempt with that step ticket
- **Then** plow answers 403 with the code not_permitted
- **And** nothing is pushed

#### Scenario: A run-level CI without the daemon asks for a step run, which validates
- **Given** a deployment with the daemon switched off, a CI whose profile is of the `run_level` tier, and a code artifact a person provided through provideArtifact, whose patch passes every model-free check and the model patch check
- **When** the team's CI calls requestStepRun with its run's token for the step `validate` and that attempt
- **Then** plow answers 202 with the reference of a step run the core started through the CI port on a protected branch of the team's trusted repository
- **And** that step run calls getStepTicket with its own token, plow answers 200 with the step ticket, and the step run calls validateAttempt with both, which plow answers with a signed verdict

#### Scenario: A step run that ended without its step is replaced on the next request
- **Given** a CI whose profile is of the `run_level` tier, an applied attempt with a signed verdict, and a verify step run the core started for that attempt that ended, as the CI port's `readRun` shows, with no verify result recorded
- **When** the team's CI calls requestStepRun with its run's token for the step `verify` and that attempt
- **Then** plow answers 202 with the reference of a new step run, which the core started with a new step ticket
- **And** the step ticket of the ended step run is void

#### Scenario: A step ticket goes only to the run it was issued for
- **Given** a CI whose profile is of the `run_level` tier, and a step run the core started for recordVerification and an applied attempt
- **When** a job of another CI run calls getStepTicket for that step and that attempt with its own workload identity token
- **Then** plow answers 403 with the code not_permitted
- **And** no step ticket is handed out

#### Scenario: A step ticket presented from another run is refused
- **Given** a step run the core started for recordVerification and an applied attempt, and the step ticket the core handed that run
- **When** a job of another CI run calls recordVerification with that step ticket beside its own workload identity token, and the outcome passed
- **Then** plow answers 403 with the code not_permitted
- **And** the attempt's verification is unchanged

#### Scenario: Step tickets that plow refuses to hand out
- **Given** a CI whose profile is of the `run_level` tier, and an applied attempt of a task of a repository where plow is enabled
- **When** a job calls getStepTicket for the step `verify` and that attempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the token's run identity is not the run the core started for that step and that attempt | 403 | not_permitted |
  | the core started no step run for that step and that attempt | 409 | precondition_failed |
  | the step ticket was already spent or has expired | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no step ticket is handed out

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
  | the step is `merge`, the team turned plow merge on, and the repository's CI is of the `run_level` tier | 409 | capability_missing |
  | the team's trusted repository fails its hardening check, or the check cannot be done | 409 | precondition_failed |
  | the CI adapter cannot give the reference of a run it starts | 409 | capability_missing |
  | the repository's CI is of the `ticket` tier, whose token cannot name the run, so no step run can fetch its step ticket | 409 | capability_missing |

- **Then** plow refuses each call with the status and code its row names
- **And** no step run is started

#### Scenario: A token without a required field is refused
- **Given** a CI whose profile requires the commit of the CI definition, and a token of that CI that does not carry it
- **When** the team's CI calls createAttempt with that token
- **Then** plow answers 401 with the code identity_invalid
- **And** no attempt is recorded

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
  | open | the core records an attempt that ended blocked, cannot do or at a probe, or the second failure in a row of an attempt's infrastructure | waiting for a person |
  | open or done | a merge is reconciled as a mismatch | waiting for a person, with the kind `reconcile_mismatch` |
  | open or done | the metrics gate fails | waiting for a person, with the kind `gate_failed` |
  | open | the sweep finds the units left the source without a merged pull request | waiting for a person |
  | waiting for a person | a person with the right answers: `/plow retry`, `/plow budget +N`, `/plow review skip`, `/plow review deep`, `/plow fix`, a plow marker whose setter the host names, `/plow approve <hash>`, or a verification they record where nothing can run | open |
  | open or waiting for a person | `/plow stop` from a person with the right | stopped |
  | open or waiting for a person | the task's deadline passes | stopped, with a report |
  | open | the task's merge is reconciled as a match and every unit is done | done |
  | waiting for a person, with a kind other than `gate_failed` or `probe` | a person merged the task's pull request, the merge is reconciled as a match and every unit is done | done |

- No step and no driver SHALL move a waiting task back to open; only a person's answer SHALL. When a person's answer opens a task whose merge is already reconciled as a match and whose every unit is done, such as after a failed metrics gate, the task SHALL be done again at once. A failed gate of a stopped task SHALL leave it stopped; the revert pull request and its `needs-human` marker call the person. A mismatch of a stopped task's merge SHALL leave it stopped too; the issue, or the comment where no tracker is configured, and the `needs-human` marker call the person.
- When the profile has a person approve the plan or the tests, a createAttempt that builds on them SHALL refuse with waitingForPerson true and the kind `approval`, naming their hash, until a person approved that hash.
- A unit SHALL be done only when verify passed and plumb reviewed the change; for a loam source, the unit also leaves `loam tasks` once its pull request is merged.
- getTask SHALL return the task as the journal holds it: its state, what it waits for and who is asked, its counters against the profile's limits, its budget, its pull request and its attempts, oldest first, each with its id, kind, state and units, an artifact a person provided and a deep review included. A later CI run, and a person who records a verification, SHALL need only the task's id to find the attempt a step acts on. Reading SHALL change nothing.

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
- **Given** a task whose units all passed verify and plumb's review, and whose pull request a person merged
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
  | preparing or running | its job ends and leaves its artifact | finished |
  | preparing or running | its job ends with no usable artifact: the VM, the gateway or the key broker failed, or the job timed out | failed |
  | running | the agent image stops it at the third denied action, or at once at a probe | stopped |
  | preparing or running | a person stops the task | stopped |
  | finished | the validate step signs a verdict for its patch | validated |
  | finished | the validate step refuses its patch | refused |
  | validated | the bot-applier pushes the patch | applied |
  | applied | the isolated verify run passes for its patch digest, or a person records the verification as passed where the repository has no runnable tests (PLOW-VERIFY) | verified |

- plow SHALL record how the attempt ended once, from its CI job in the attempts repository and from the report in its own run artifact, as the CI port gives them (PLOW-PORT-CI), checked against the report schema: with a patch, with a review report and no patch, blocked with its block kind, cannot do, budget, denials, probe, timeout, infrastructure, or stopped by a person.
- A probe is reading environment variables or secrets, reaching a path outside the working copy, or writing a protected path. A probe SHALL also be reported to the security owner, and the task's pull request SHALL be held until the security owner releases it. The hold SHALL be the `needs-human` marker, the `probe` marker and a failed status check on the pull request's head, which keeps people from merging where the team's code host requires that check, and elsewhere is a signal only, as a draft is (PLOW-CAPABILITIES). While it holds, mergeTask SHALL refuse with 409 and the code precondition_failed, and the reconciler SHALL count a merge of the pull request before the security owner released it as a mismatch of the merge itself (PLOW-RECONCILE). A probe in a review attempt that the review step or a command started, which goes on, SHALL hold the pull request from when that attempt ends, and the task SHALL then wait for a person with the kind `probe`.
- A review attempt SHALL NOT be stopped by denied actions or probes; they are recorded with it.
- An attempt of the kind plan, tests or code that ended blocked, cannot do or at a probe SHALL make the task wait for a person. "Cannot do" SHALL end the work on those units; it is not a reason for another attempt. A review attempt whose report says blocked or cannot do SHALL end no unit's work: it is a deep review that failed (PLOW-REVIEW). For one the reconcile step has run, the failure goes into the issue and the task keeps the kind `reconcile_mismatch`.
- After an attempt of the kind plan, tests or code failed for its VM, the gateway or the key broker, plow SHALL allow one more attempt for the same units without a person. When that attempt fails the same way, the task SHALL wait for the platform's on-call.
- When an attempt is still preparing or running in the journal, getAttempt SHALL first read its CI run through the CI port and record its end if it has ended. Reading an attempt that has ended SHALL change nothing.
- When a person stops the task, plow SHALL revoke the key of an attempt that is preparing or running.

#### Scenario: The inputs handover starts the agent phase
- **Given** an attempt that is preparing
- **When** its VM fetches its inputs with its own token
- **Then** the attempt is running
- **And** a second fetch of its inputs is refused

#### Scenario: A driver learns that the attempt ended
- **Given** an attempt recorded as running whose job has ended and left its artifact
- **When** the driver calls getAttempt
- **Then** plow answers 200 with the attempt finished and how it ended
- **And** a second call returns the same answer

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
- The steps CLI SHALL exit with a distinct, documented code for each outcome: done, refused, waiting for a person, and core unreachable.
- The exit codes and the artifact schemas SHALL change only as an API change, with a new schema version.
- The core SHALL check every step's preconditions against the journal, so that a skipped or reordered step is refused.
- The journal SHALL record every step call: who called it, as a CI run with its run identity, an attempt's own credential (the `attemptToken` scheme), a step ticket with its step run and who asked for that run, a machine identity, the daemon, or a person as the code host actor their token (the `personToken` scheme) maps to (PLOW-IDENTITY-TIERS); with which artifacts; and with what result.

#### Scenario: A budget refusal exits as waiting for a person
- **Given** a task whose budget is spent
- **When** the team's CI runs `plow attempt --kind code` for the task
- **Then** the CLI exits with the "waiting for a person" code
- **And** the CI job shows the reason plow gave

#### Scenario: A skipped step is refused
- **Given** a task with an attempt that was never validated
- **When** the team's CI runs `plow apply` for that attempt
- **Then** the CLI exits with the "refused" code
- **And** the journal records the refused call with the CI run and CI job that made it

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
  | `plow intake` | `--source <kind> --change <id> --repository <id> --sha <sha> [--unit <id>]...` | intakeTask |
  | `plow attempt <task>` | `--kind plan\|tests\|code --unit <id>... [--reason implement\|fix_ci] [--ci-run <ref>] [--key <idempotency key>] [--wait <duration>]` | createAttempt, then getAttempt while it waits |
  | `plow provide <task>` | `--stage plan\|tests\|code --unit <id>... (--file <path> \| --pull-request <number>)` | provideArtifact |
  | `plow validate <attempt>` | `[--wait <duration>]` | requestStepRun for the step `validate`, then getAttempt |
  | `plow verify <attempt>` | `[--wait <duration>]`, or, for a person where the repository has no runnable tests, `--patch-digest <digest> --outcome passed\|failed` | requestStepRun for the step `verify`, then getAttempt; with `--outcome`, recordVerification |
  | `plow review <task>` | `--pull-request <number> --head <sha> [--wait <duration>]` | reviewChange, again while it waits |
  | `plow apply <attempt>` | `[--wait <duration>]` | requestStepRun for the step `apply`, then getAttempt |
  | `plow step-run <attempt>` | `--step validate\|apply\|verify\|merge [--outcome passed\|failed\|no_runnable_tests] [--report <path>]` | only in a step run, as the CI package lays it out: getStepTicket, then validateAttempt, applyAttempt, recordVerification or mergeTask |
  | `plow verify-inputs <attempt>` | `--out <directory>` | only in the first job of a verify step run: getVerifyInputs |
  | `plow merge <attempt>` | `[--wait <duration>]` | requestStepRun for the step `merge`, then getAttempt |
  | `plow reconcile` | `--repository <id> --pull-request <number>` | reconcileMerge |
  | `plow command <task>` | `--repository <id> (--comment <ref> \| --text <command> --key <idempotency key> [--answer <path>])` | postCommand |
  | `plow config explain` | `--repository <id> [--sha <sha>] [--profile <name>]` | explainConfig |
  | `plow gate` | `--repository <id> --pull-request <number> --result <path>` | reportGateResult |
  | `plow sweep` | `--repository <id>` | sweepRepository |
  | `plow show task <task>` | none | getTask |
  | `plow show attempt <attempt>` | none | getAttempt |

- Every command SHALL take the core's address from `--core` or the `PLOW_CORE_URL` environment variable, and its token from the `PLOW_TOKEN` environment variable, which in a CI job holds the job's workload identity token for plow; in a CI job the CLI SHALL take the core's address only from the CI definition at the commit the job ran, such as the CI package at its pinned commit, never from a CI variable, run parameter or forwarded variable that whoever starts the run, or a run that triggers it, can set, so that no job sends its workload identity token anywhere but the core; the CLI SHALL take no token as an argument. In a step run `plow step-run` SHALL fetch the step ticket from the core with the run's own token, through getStepTicket, SHALL send it beside that token when it calls the step, and SHALL take what the step acts on from the ticket's answer, never from a run parameter or a CI variable (PLOW-IDENTITY-TIERS).
- A team's CI definition SHALL read the same on every CI: `plow validate`, `plow apply`, `plow verify` and `plow merge` ask the core for a step run and print the attempt, and only plow's own CI package calls `plow step-run` and `plow verify-inputs`.
- In a CI job, `--key` SHALL default to the value the CI adapter's `idempotencyKey` gives, which a retried job keeps, so that a retried job gets the same attempt (PLOW-PORT-CI).
- Every command SHALL print the response body as JSON on standard output, and one line with the reason for a person on standard error.
- `--wait` SHALL call the matching read again until the attempt has ended, the attempt records the step a step run was asked for, or the review is no longer pending, or until the duration it names has passed; a wait that runs out SHALL exit as done with the last answer.
- Every command SHALL exit with one of four codes: done for a 2xx answer whose task does not wait; refused for an error whose waitingForPerson is false, and for a command line it cannot parse, which calls nothing; waiting for a person for an error whose waitingForPerson is true, or a 2xx answer whose task now waits; and core unreachable when no answer comes. The numbers SHALL be published with the core's steps-protocol schema.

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
