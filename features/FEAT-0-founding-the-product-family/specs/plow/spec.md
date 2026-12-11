---
owner: ybotok
---

# plow

## Purpose

plow runs artificial intelligence (AI) coding agents in a team's own GitLab continuous integration
(CI). It carries a [task](../../glossary/task.md) from its spec source to a merge request, and to a
merge when the team allows it. The agent only proposes a patch; everything else happens outside it.
Each task is pinned at intake to a base commit hash (SHA) on a protected branch, and everything
that judges it is read at that SHA.

A task comes from loam, OpenSpec, Kiro, Spec Kit or an issue written from plow's template. plumb's
[spec-source adapters](../../glossary/spec-source-adapter.md) read it. loam gives the most, but plow
never needs it. A person can do any stage instead of an agent.

The work is split into [steps](../../glossary/step.md): intake, attempt, provide, validate, verify,
review, apply, merge and reconcile, plus `/plow` commands, a config explanation, the metrics
gate's result, two reads (a task and an attempt) and the scheduled [sweep](../../glossary/sweep.md).
Each step is one call of the steps application programming interface (API), made through the steps
command-line interface (CLI) or over Hypertext Transfer Protocol (HTTP). A
[driver](../../glossary/driver.md) decides which steps run and in what order: the team's CI
pipeline, a Jenkinsfile, a cron script, or plow's optional daemon. plow's
[sealed core](../../glossary/sealed-core.md) answers the calls. It checks each step's preconditions
against its [journal](../../glossary/journal.md) and refuses when they do not hold or cannot be
checked. It moves each task and each attempt through a fixed set of states; when a task needs a
person, it [waits for a person](../../glossary/waiting-for-person.md) and spends nothing until the
person answers.

Each [attempt](../../glossary/attempt.md) runs one agent in a fresh, disposable virtual machine
(VM) that holds no model key and no write right. The patch and the report leave the VM as a job
artifact. The validate step runs plumb's [model-free checks](../../glossary/model-free-checks.md)
and a model check of the patch, refuses a patch that touches a
[protected path](../../glossary/protected-path.md), and returns a [verdict](../../glossary/verdict.md)
signed and bound to the patch digest. Only the [bot-applier](../../glossary/bot-applier.md) writes
to target projects, and only a patch with a valid verdict reaches it. plumb reviews every merge
request with a cheap model, which is [review level](../../glossary/review-level.md) 0; plow decides
when a deeper level runs, as an attempt of the kind review, which reads and leaves no patch. A person approves, and by default a person also
merges.

plow's [rig](../../glossary/rig.md) runs plow with loam, plumb and sluice and tags a
[version set](../../glossary/version-set.md) when their contract tests pass: one version of each
product, known to work together. Each product still releases on its own.

## ADDED Requirements

### Requirement: A task is taken from its source and pinned to a base SHA
Requirement-ID: PLOW-INTAKE
Operations: intakeTask

Every later step judges a task by what its source said when it was taken.

- plow SHALL take a task from four facts: the source kind, the change in that source, the target project, and a SHA on a protected branch of that project.
- plow SHALL read the change's units through plumb's spec-source adapter for that kind, and SHALL refuse a change whose adapter output does not match the adapter's schema, rather than take it as a task with no units.
- plow SHALL run each spec tool only at the version the [version set](../../glossary/version-set.md) pins, and SHALL refuse a change whose adapter output names another version of the tool, as it refuses output that does not match the schema.
- plow SHALL pin the task to that base SHA, to the SHA of its config and to the profile the config resolver chose, and SHALL keep all three for the life of the task.
- plow SHALL set the task's deadline from the profile at intake, when the profile sets one.
- plow SHALL freeze the text of an issue, or of a plan a person approved, by its hash at the moment of approval; a later edit SHALL need a new approval.
- plow SHALL key each unit by the change, the unit's number and the hash of its text without its checkbox state.
- plow SHALL take a task only from a person with the right to start one in the project, as GitLab reports who set the label or wrote the command.
- An intake repeated with the same source, change, project and SHA SHALL return the same task.

#### Scenario: An issue becomes a task pinned to its base SHA
- **Given** an issue written from plow's template and labelled by a person with the right to start tasks in the project
- **When** the driver calls intakeTask with the issue, the project and the head SHA of the protected default branch
- **Then** plow answers 201 with a task pinned to that SHA, to the config SHA and to the chosen profile
- **And** the task records the hash of the issue text the person approved

#### Scenario: The same intake twice gives one task
- **Given** a task taken from an OpenSpec change at a base SHA
- **When** the driver calls intakeTask again with the same source, change, project and SHA
- **Then** plow answers 200 with the same task
- **And** the project has one task for that change

#### Scenario: An issue edited after approval needs a new approval
- **Given** a task taken from an issue whose approved text was frozen by its hash
- **When** someone edits the issue text and the driver calls intakeTask for it again
- **Then** plow answers 409 with the code precondition_failed and waitingForPerson true
- **And** the task keeps the frozen text until a person approves the new one

#### Scenario: Calls that intake refuses
- **Given** a project where plow is enabled
- **When** the driver calls intakeTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the label was set by a person without the right to start tasks | 403 | not_permitted |
  | the SHA is not on a protected branch of the project | 409 | precondition_failed |
  | the adapter's output for the change does not match its schema | 409 | precondition_failed |
  | the adapter's output names a spec tool version the version set does not pin | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no task is recorded

### Requirement: An attempt of one kind runs in a fresh VM and gets its inputs once
Requirement-ID: PLOW-ATTEMPT
Operations: createAttempt, getAttemptInputs

An attempt is one agent run, and everything it may read is handed to it before it starts.

- plow SHALL start each attempt with exactly one kind. An attempt of the kind plan, tests or code is for named units of a task, and starts when a driver asks for it through createAttempt. An attempt of the kind review is a deep review: plow SHALL start one only itself, when PLOW-REVIEW, a command PLOW-COMMANDS names or PLOW-RECONCILE calls for one, and SHALL NOT start one for a driver's createAttempt call.
- A review attempt SHALL read the merge request's code at its head SHA, SHALL leave a report and no patch, SHALL be charged to the merge request's review budget (PLOW-REVIEW) or to the team's budget when the reconcile step has it run (PLOW-RECONCILE), never to the task budget, and SHALL count against no stage's attempt limit. Denied actions and probes SHALL NOT stop it (PLOW-ATTEMPT-STATES).
- plow SHALL record why each attempt of the kind plan, tests or code runs: to implement its units, or as a round that fixes a failed CI pipeline of the task's merge request.
- plow SHALL run each attempt in a fresh, disposable VM, at the task's base SHA or, for a review attempt, at the merge request's head SHA, in a pipeline of the team's attempts project that the core starts through a launcher account, which holds a role in the attempts project only and none in target projects.
- plow SHALL give an attempt its inputs only during the VM's preparation phase, only once, and only to that attempt's own identity. The inputs are the code bundle at the SHA the attempt runs at (for a review attempt, with the files PLOW-ARCH-READ-FROM-BASE names as they were at the base SHA), the brief, the rule packs at their pinned versions, the harness profile and, for an issue, the approved snapshot of its text and attachments.
- The brief SHALL carry the answer a person gave to the task's last wait, when there is one; a round that fixes a failed CI pipeline SHALL also get the logs of the failed jobs, and never the project's CI variables or secrets.
- plow SHALL put text from issues, merge requests and comments into the inputs only from authors with at least the Developer role in the target project, and never from a bot, the bot-applier included.
- An attempt requested again with the same idempotency key, such as a CI job retried after a timeout, SHALL return the same attempt and SHALL reserve no new budget.
- plow SHALL refuse an attempt while another attempt of the same task is preparing or running.
- plow SHALL run no more tasks of one team at once than the profile allows, by default four: while that many tasks of the team have an attempt preparing or running, plow SHALL refuse an attempt for another task of the team with `precondition_failed`, which a driver may ask for again later. Whether the daemon queues such an attempt instead is not decided here.
- plow SHALL refuse an attempt requested by a pipeline of a fork.

#### Scenario: A code attempt starts at the base SHA
- **Given** a task whose tests a person approved and froze by their hash
- **When** the driver calls createAttempt with the kind code for one unit
- **Then** plow answers 201 with an attempt of kind code at the task's base SHA
- **And** the journal records the pipeline and job that called the step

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
- **Given** a task whose merge request has a failed pipeline, in a project with CI variables
- **When** the driver calls createAttempt with the kind code, the reason fix_ci and that pipeline
- **Then** the attempt's inputs hold the logs of the failed jobs
- **And** they hold none of the project's CI variables

#### Scenario: A bot's comment does not reach the brief
- **Given** a task whose merge request has a thread written by a member with the Developer role and a comment written by the bot-applier
- **When** the next attempt of the task receives its inputs
- **Then** the brief holds the member's thread
- **And** it holds nothing of the bot-applier's comment

#### Scenario: Calls that the attempt step refuses
- **Given** a task that is open
- **When** the driver calls createAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the call comes from a pipeline of a fork | 403 | not_permitted |
  | the task waits for a person | 409 | precondition_failed |
  | another attempt of the task is still running | 409 | precondition_failed |
  | four tasks of the team already have an attempt running, under the default limit | 409 | precondition_failed |
  | the profile works tests first and the tests are not frozen yet | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

#### Scenario: Calls for inputs that the inputs server refuses
- **Given** an attempt whose VM is in its preparation phase
- **When** a caller calls getAttemptInputs in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no attempt token and no one-time ticket | 401 | identity_invalid |
  | the token belongs to another attempt | 403 | not_permitted |
  | the attempt's VM has started its agent phase | 409 | precondition_failed |

- **Then** the inputs server refuses each call with the status and code its row names
- **And** gives no input

### Requirement: A task budget and a team daily ceiling are checked before an attempt starts
Requirement-ID: PLOW-BUDGETS
Operations: createAttempt, reviewChange, reconcileMerge, postCommand

The gateway knows only attempt keys, so plow holds the money a task and a team may spend.

- Before an attempt of the kind plan, tests or code starts, plow SHALL check what is left of the task budget, and SHALL give the attempt key a budget equal to the smaller of the per-attempt limit and that remainder. A review attempt's key SHALL get no more than what is left of the budget PLOW-ATTEMPT charges it to; how much one deep review may spend is not decided here.
- When it records an attempt, and before it starts the attempt's pipeline, plow SHALL register the attempt with the gateway: the team that pays, the attempt's key budget, and the key's lifetime, which is the job's timeout. The gateway SHALL reserve that budget in full. Once the pipeline exists, plow SHALL bind the attempt to its job: the project, pipeline and job in the attempts project, the account that launched it, its pipeline source and the SHA of the CI configuration it runs. The gateway SHALL issue the attempt's key only to that job.
- When the gateway refuses or does not answer the registration, plow SHALL record no attempt and start no pipeline: no reservation, no key.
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
- **Given** a task with 3 left of its budget and a per-attempt limit of 4, in the team's budget unit
- **When** the driver calls createAttempt for the task
- **Then** plow registers the attempt with the gateway with a key budget of 3 before it starts the attempt's pipeline
- **And** binds the attempt's job with the gateway once the pipeline exists, and answers 201

#### Scenario: No reservation, no attempt
- **Given** a team whose monthly budget on the gateway has nothing left
- **When** the driver calls createAttempt for one of its tasks and the gateway refuses the registration
- **Then** plow answers 422 with the code budget_exceeded and waitingForPerson true
- **And** no attempt is recorded and no pipeline is started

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
- plow SHALL do the same when a stage has used the profile's limit of attempts, by default three; or when the task has used its limit of rounds that fix a failed CI pipeline, by default two.
- A finding of the test-weakening check SHALL NOT count as progress.
- These limits SHALL be preconditions in the core, which no pipeline and no command can lift; a person's answer to the wait decides what happens next.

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
- **Given** a profile that keeps the default of two rounds that fix a failed CI pipeline, and a task that used both
- **When** the pipeline of its merge request fails again and the driver calls createAttempt with the reason fix_ci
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

- plow SHALL accept from a person the artifact of any stage, a plan, tests or code, as content or as a merge request, in place of an attempt.
- plow SHALL record it as an attempt whose provenance is human, set from the identity GitLab reports, never from the artifact's content.
- plow SHALL freeze a provided artifact by its hash when the person approves it.
- A provided artifact SHALL pass the same schema checks, validate step and verify step as an agent's.
- When a unit is assigned to a person, plow SHALL wait for that person's merge request and count the unit done by the same verify step.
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
- **Given** a unit assigned to a person who opened a merge request for it
- **When** the driver calls provideArtifact with that merge request for the code stage
- **Then** plow answers 201 with an attempt of provenance human
- **And** the unit is not done until that attempt passes the validate and verify steps

#### Scenario: Artifacts that plow refuses
- **Given** a task that is open
- **When** a person calls provideArtifact in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the person has no right to start or steer the task | 403 | not_permitted |
  | the profile turned the stage off | 409 | precondition_failed |
  | the stage already has a validated artifact | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** no attempt is recorded

### Requirement: The validate step returns a signed verdict or a refusal with its reason
Requirement-ID: PLOW-VALIDATE
Operations: validateAttempt

Every patch is checked outside the VM before anything can be pushed.

- plow SHALL take an attempt's patch and report only from the attempt's own CI job artifact, proven by that job's identity token, checked against GitLab's JSON Web Key Set (JWKS).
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
- **When** the driver calls validateAttempt with the attempt's CI job
- **Then** plow answers 200 with a verdict that carries the patch digest, the base SHA and a signature
- **And** the journal records the verdict

#### Scenario: A patch that touches CI config is refused
- **Given** a finished code attempt whose patch changes the project's CI config file
- **When** the driver calls validateAttempt
- **Then** plow answers 422 with the code protected_path and waitingForPerson true
- **And** nothing is signed

#### Scenario: An ignore file in the patch does not hide a secret
- **Given** a patch that adds a token to a source file and lists that line in a `.gitleaksignore` it also adds
- **When** the driver calls validateAttempt
- **Then** plow answers 422 with the code patch_refused, naming the secrets check and the file
- **And** the task waits for a person with the kind patch_refused

#### Scenario: No model verdict is not a pass
- **Given** a patch that passes every model-free check
- **And** the model patch check returns no verdict
- **When** the driver calls validateAttempt
- **Then** plow answers 422 with the code patch_refused, naming the model patch check

#### Scenario: Calls that the validate step refuses
- **Given** an attempt of a task
- **When** the driver calls validateAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the attempt has not finished | 409 | precondition_failed |
  | the attempt ended without a patch: its report says blocked or cannot do | 409 | precondition_failed |
  | the attempt is a review attempt, which leaves a report and no patch | 409 | precondition_failed |
  | the artifact comes from a job other than the attempt's own | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is signed

### Requirement: The verify step records the isolated run
Requirement-ID: PLOW-VERIFY
Operations: recordVerification

A unit is done when its tests pass where the agent could not reach them, not when the agent says so.

- plow SHALL record a verify result only from the isolated verify runner's job identity, and only for the patch digest of a signed verdict.
- plow SHALL count a unit as done only when verify passed and plumb reviewed the change; a checkbox the agent set in a task list SHALL NOT count.
- Until verify passes, the merge request SHALL stay a draft.
- When a repository has no runnable tests, plow SHALL record that verify needs a person, and SHALL count the unit done only when a person records the verification.
- The verify step SHALL NOT be turned off for an agent's code.

#### Scenario: A passing verify run is recorded
- **Given** an applied attempt with a signed verdict and a merge request in draft
- **When** the isolated verify runner calls recordVerification with the outcome passed for that patch digest
- **Then** plow answers 200 with the attempt verified
- **And** the bot-applier marks the merge request ready for review

#### Scenario: A failing verify run keeps the unit open
- **Given** an applied attempt with a signed verdict
- **When** the isolated verify runner records the outcome failed
- **Then** plow answers 200 with the attempt's verification failed
- **And** the unit stays open and the merge request stays a draft

#### Scenario: No runnable tests calls a person
- **Given** an applied attempt in a repository with no runnable tests
- **When** the verify runner records the outcome no_runnable_tests
- **Then** the attempt's verification is needs_person and the task waits for a person

#### Scenario: Verify results that plow refuses
- **Given** an applied attempt with a signed verdict
- **When** a caller calls recordVerification in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the result comes from a job that is not the isolated verify runner | 403 | not_permitted |
  | the result names a patch digest with no signed verdict | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the attempt's verification is unchanged

### Requirement: The review step asks plumb and records its verdict
Requirement-ID: PLOW-REVIEW
Operations: reviewChange

plumb judges the change; plow decides how much more review the change needs.

- plow SHALL submit the merge request at its head SHA to plumb with the spec context the adapter gives, and SHALL record plumb's verdict and its "uncertain" flag.
- plow SHALL read plumb's verdict only from plumb's API, never from a status check or a comment on the merge request.
- plow SHALL decide the review level by its own rules: plumb's "uncertain" flag SHALL only raise the level, a missing verdict SHALL raise it, and nothing in the diff SHALL lower it.
- When plumb gives no verdict within the configured time after the pipeline turns green, plow SHALL record no verdict.
- When plumb is silent on many merge requests, plow SHALL raise the level for no more than the configured number of them per team per day, SHALL hold the rest with the reason "plumb unavailable", and SHALL submit them again when plumb answers.
- A deep review SHALL be an attempt of the kind review (PLOW-ATTEMPT), which plow starts at the head SHA and names in the review. While the task waits for a person, plow SHALL start no deep review for it other than the deep review of merged code that PLOW-RECONCILE has run (PLOW-WAITING): the review records the level it decided, and the deep review that level calls for starts when a person's answer opens the task again, if the review limits and the review budget still allow it. plow SHALL run at most one deep review per head SHA and at most two per merge request; a third and later deep review SHALL run only on `/plow review deep` from a member who did not request the task, recorded in the journal.
- A deep review that the review step or a command starts SHALL be charged to a review budget of its own per merge request, apart from the task budget, and SHALL NOT start when what is left of it is less than one review. Such a deep review that failed, found no money, passed its deadline or would be the third on the merge request SHALL make the task wait for a person with the kind `review`, unless the review ran only as a sample. A deep review the reconcile step has run is charged to the team's budget, is outside the merge request's limit, and leaves the task at the kind `reconcile_mismatch` (PLOW-RECONCILE, PLOW-ATTEMPT-STATES). A person answers with `/plow budget +N`, which adds to the review budget, `/plow retry`, which also starts a review the team's daily ceiling held back once the next day begins, `/plow review skip` or `/plow review deep`.
- Denied actions and probes SHALL NOT stop a review attempt, because text in the merge request could cause them on purpose; they are recorded with the attempt.
- plow SHALL take a review attempt's report only from its own job artifact, checked against the report schema, as for any attempt (PLOW-ATTEMPT-STATES). When a deep review that the review step or a command started ends with its report, the bot-applier SHALL write its findings on the merge request as review threads, cleaned as PLOW-APPLY cleans the agent's text; the findings of one the reconcile step has run go into its issue (PLOW-RECONCILE).
- Reviewing the same head SHA again SHALL return the same review.

#### Scenario: plumb's verdict is recorded
- **Given** a task whose merge request has a green pipeline at its head SHA
- **When** the driver calls reviewChange and plumb answers with a verdict and no "uncertain" flag
- **Then** plow answers 200 with the review completed, plumb's verdict and the level 0

#### Scenario: The uncertain flag raises the level
- **Given** a merge request that plumb reviewed with the "uncertain" flag set
- **When** the driver calls reviewChange for that head SHA
- **Then** the review's level is above 0
- **And** the reasons name plumb's flag

#### Scenario: A status check is not plumb's verdict
- **Given** a merge request whose plumb status check a developer set to passed through the GitLab API
- **And** plumb has not answered for that head SHA
- **When** the driver calls reviewChange
- **Then** plow answers 202 with the review pending

#### Scenario: No verdict in time raises the level
- **Given** a merge request whose pipeline turned green longer ago than the configured review time
- **And** plumb has given no verdict for its head SHA
- **When** the driver calls reviewChange
- **Then** plow answers 200 with the status no_verdict and a level above 0

#### Scenario: A third deep review needs a member who did not request the task
- **Given** a merge request that already had two deep reviews, and a new head whose review level calls for a third
- **When** the driver calls reviewChange for that head
- **Then** no deep review starts and the task waits for a person with the kind review
- **And** when the requester comments `/plow review deep`, plow refuses it with the code not_permitted, and when another member does, the third deep review starts and the journal records who asked

#### Scenario: A deep review without money waits for a person
- **Given** a merge request whose review budget has less left than one deep review
- **When** the review level calls for a deep review
- **Then** no deep review starts and the task waits for a person with the kind review
- **And** after a member comments `/plow budget +N` for the review budget, the deep review starts

#### Scenario: A deep review runs as a review attempt at the head SHA
- **Given** a merge request whose review budget has enough left for one deep review, and whose head SHA has had no deep review
- **When** the driver calls reviewChange for that head and the review level calls for a deep review
- **Then** the review's deepReview names an attempt of the kind review whose headSha is that head
- **And** its spend is charged to the review budget, and the task budget and the attempts counted against each stage's limit are unchanged

#### Scenario: Calls that the review step refuses
- **Given** a task that is open
- **When** the driver calls reviewChange in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the task has no merge request yet | 409 | precondition_failed |
  | the head SHA is not the merge request's current head | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is submitted to plumb

### Requirement: Only a patch with a valid verdict is pushed
Requirement-ID: PLOW-APPLY
Operations: applyAttempt

The apply step is the only way a patch reaches a target project.

- plow SHALL hand the bot-applier only a patch together with a valid signed verdict for its digest and base SHA.
- The bot-applier SHALL push the patch to an agent branch and open or update the merge request, as a draft until verify passes.
- The bot-applier SHALL clean the agent's text of GitLab quick actions, mentions, suggestion blocks, issue-closing keywords and commit trailers before writing it.
- plow SHALL record which commit the bot-applier made from which verdict; a later merge uses that commit's SHA.
- Before each write, the bot-applier SHALL check that the task's requester still has the role the write needs.
- Applying the same verdict again SHALL return the same merge request and push nothing new.

#### Scenario: A verified patch opens a draft merge request
- **Given** an attempt whose patch has a valid signed verdict
- **When** the driver calls applyAttempt with that verdict
- **Then** plow answers 200 with a draft merge request and the SHA of the commit the bot-applier made
- **And** the journal links that commit to the verdict

#### Scenario: The agent's text is cleaned
- **Given** an attempt whose report asks for the merge request description "Closes #12, /approve, @maintainer please merge"
- **When** the driver calls applyAttempt with the attempt's valid verdict
- **Then** the merge request description contains no closing keyword, no quick action and no mention

#### Scenario: Applying the same verdict twice
- **Given** an attempt already applied with its verdict
- **When** the driver calls applyAttempt again with the same verdict
- **Then** plow answers 200 with the same merge request
- **And** the bot-applier pushes nothing new

#### Scenario: Calls that the apply step refuses
- **Given** an attempt of a task
- **When** the driver calls applyAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the task's requester lost the role a push needs | 403 | not_permitted |
  | the attempt has no signed verdict | 409 | verdict_missing |
  | the verdict is for a different patch digest | 409 | verdict_missing |
  | a person stopped the task | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is pushed

### Requirement: plow merges only when the team turned it on
Requirement-ID: PLOW-MERGE
Operations: mergeTask

A person merges by default; a team may hand merging to plow, under stricter conditions than opening a merge request.

- plow SHALL merge only when the team turned plow merge on for the task's profile, within the company's bounds.
- When plow merge is in shadow mode, plow SHALL only record whether it would merge, beside the person's decision.
- plow SHALL merge only when all of these hold: the task has a test or a check command; verify passed; plumb's verdict meets the profile's level; every changed file is on the profile's allowed paths; and the change is within the size cap.
- plow SHALL NOT merge when a person pushed to the source branch.
- Before merging, plow SHALL read the project's approval settings and the merge request's approvals, and SHALL refuse when it cannot read them, when approvals are missing, or when a requester of the task or a bot approved.
- plow SHALL merge through the GitLab merge API with the SHA of the commit the bot-applier made from the verdict, so that GitLab refuses the merge if anything else was pushed.

#### Scenario: Merge by plow is off by default
- **Given** a task whose profile does not turn plow merge on
- **When** the driver calls mergeTask
- **Then** plow answers 403 with the code not_permitted
- **And** the merge request stays for a person to merge

#### Scenario: Shadow mode only records the decision
- **Given** a profile with plow merge in shadow mode, and a merge request that meets every merge condition
- **When** the driver calls mergeTask
- **Then** plow answers 200 with the outcome would_merge
- **And** nothing is merged

#### Scenario: plow merges with the verdict's commit
- **Given** a profile with plow merge on, a merge request that meets every merge condition, and the approvals GitLab requires from people who did not request the task
- **When** the driver calls mergeTask
- **Then** plow asks GitLab to merge with the SHA of the commit the bot-applier made from the verdict
- **And** plow answers 200 with the outcome merged

#### Scenario: Merges that plow refuses
- **Given** a profile with plow merge on
- **When** the driver calls mergeTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | a person pushed a commit to the source branch | 403 | not_permitted |
  | the task has no test and no check command | 409 | precondition_failed |
  | a changed file is outside the allowed paths | 409 | precondition_failed |
  | plumb's verdict does not meet the profile's level, or cannot be compared with it | 409 | precondition_failed |
  | the approvals of the merge request cannot be read | 409 | precondition_failed |
  | GitLab refuses because the source head is not the verdict's commit | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is merged

### Requirement: Every merge is reconciled with the record
Requirement-ID: PLOW-RECONCILE
Operations: reconcileMerge

Status checks and threads can be bypassed in GitLab, so plow checks every merge after the fact.

- plow SHALL compare every merge into a target project with its record: who merged; for a merge by the bot, the source head at merge against the commit the bot-applier made from the verdict, and the verdict's base SHA against the target branch head before the merge; the approvers against the task's requesters and bots; the review threads; and the profile at the task's config SHA under the company's current bounds.
- plow SHALL read the merged head, the approvals and the threads from GitLab itself, never from the caller.
- On any mismatch, plow SHALL record it in the journal, mark the task as waiting for a person with the kind `reconcile_mismatch`, have the bot-applier label the merge request `plow::needs-human` and open an issue that names the mismatch, and pause plow merge for the team until a person resolves it.
- A mismatch of the merge itself, which is who merged, the source head or the base SHA of a merge by the bot, or an approver who requested the task or is a bot, SHALL also have the bot-applier open a revert merge request of the merge. plow SHALL never merge a revert merge request; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-merge-request-a-person-merges.md).
- A mismatch of the review SHALL NOT open a revert merge request; a person decides whether the merge is reverted. A mismatch of the review is a merge whose review was needed, by the same rule as on its head, without a completed review of that SHA or of the same diff (where the review level called for a deep review, a review is completed only once that deep review has ended with its report) and without `/plow review skip` from a member who did not request the task; a review thread that is not in order; or a merge made before plow's review decision. For it, plow SHALL alert the security owner, and SHALL have a deep review of the merged code run if none ran, outside the merge request's limit of deep reviews and charged to the team's budget, and the next day when the team's daily ceiling holds it back; its findings SHALL go into the issue.
- A review that ran only as a sample and did not start, failed or did not end before the merge SHALL NOT be a mismatch; the threads of a sample review that ended are checked like any other.
- Reconciling the same merge again SHALL return the same reconciliation and open no second issue and no second revert merge request.

#### Scenario: A merge that matches the record
- **Given** a merge request merged by a person who did not request the task, at the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match

#### Scenario: A merge with a commit outside the record
- **Given** a merge request merged by the bot whose source head at merge is not the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch
- **And** plow opens an issue and a revert merge request, marks the task as waiting for a person and pauses plow merge for the team
- **And** the revert merge request stays open until a person merges or closes it

#### Scenario: The requester approved their own task
- **Given** a merge request whose only approver is the person who requested the task
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming the approval rule
- **And** the bot-applier opens a revert merge request, which plow does not merge

#### Scenario: A review mismatch calls a person and reverts nothing
- **Given** a merge request on which no deep review ran, whose review thread the task's requester resolved before a person merged it
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming the thread, and the security owner is alerted
- **And** plow opens an issue and has the merged code reviewed in depth, and opens no revert merge request

#### Scenario: The same merge reconciled twice
- **Given** a merge already reconciled as a mismatch with an issue and a revert merge request opened
- **When** the driver calls reconcileMerge for that merge again
- **Then** plow answers 200 with the same reconciliation
- **And** no second issue and no second revert merge request is opened

#### Scenario: Reconciliations that plow refuses
- **Given** a merged merge request in a target project
- **When** the driver calls reconcileMerge in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | GitLab does not answer when plow reads the merged head | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the merge stays unreconciled

### Requirement: People steer a task with /plow commands
Requirement-ID: PLOW-COMMANDS
Operations: postCommand

People answer plow between attempts; they never approve what an agent does inside one.

- plow SHALL accept these commands in a comment on the task's merge request or issue, and SHALL parse them itself, without a model:

  | Command | What it does | Who may use it |
  |---|---|---|
  | `/plow budget +N` | adds N to the task budget, or to the merge request's review budget when the task waits on a deep review, and releases a task that waits for money | a member with the Developer role or above; above the team's threshold, a team lead |
  | `/plow retry` | releases a waiting task, so that the driver may call the step that waited again; a review that the team's daily ceiling held back starts once the next day begins | a member with the Developer role or above |
  | `/plow stop` | stops the task for good and revokes the key of an attempt that is running | a member with the Developer role or above |
  | `/plow review deep` | starts a deep review, the third and later on a merge request included | a member with the Developer role or above; a third or later, only a member who did not request the task |
  | `/plow review skip` | lifts the review escalation | a member who did not request the task |
  | `/plow fix` | asks for the fix of the review findings on the current head now, without waiting for the quiet time the config sets | a member with the Developer role or above |
  | `/plow wontfix` | marks a review finding as one that will not be fixed; free text in a thread never does | a member who did not request the task |

  How review findings are grouped and answered by a fix attempt is out of this feature's scope; these two commands fix only who may use them.

- plow SHALL apply a command only when its author has the right that command needs, as GitLab reports the comment's author and role. One policy SHALL decide a person's right for a command and for the matching call of the steps API.
- plow SHALL ignore commands in text written by a bot, by the model or by a person outside the project.
- plow SHALL record every command it applies in the journal, with its author; every skip of a review escalation and every third or later deep review included.
- A command SHALL never widen an agent's rights or its sandbox; those change only through the config. A command SHALL NOT release a task that waits on a probe; only the security owner does.
- plow SHALL apply commands and plow labels whether or not the daemon runs: the daemon hands each comment to the core when its webhook arrives, and without the daemon the project's next [sweep](../../glossary/sweep.md) finds and applies them.
- When a command or a label releases a waiting task, the core SHALL restart the task's pipeline through its pipeline account, which holds no Maintainer role in the target project, and only after it checked the person's right through the GitLab API.
- The same comment handed to plow again SHALL return the same result and apply nothing twice.

#### Scenario: The requester cannot skip the review of their own task
- **Given** a task whose review level was raised
- **When** the person who requested the task comments `/plow review skip` and the driver calls postCommand for that comment
- **Then** plow answers 403 with the code not_permitted
- **And** the escalation stays

#### Scenario: Another member skips the review
- **Given** a task whose review level was raised
- **When** a project member who did not request the task comments `/plow review skip`
- **Then** plow answers 200 with the outcome applied
- **And** the journal records who skipped the review

#### Scenario: A budget raise lets a stopped task go on
- **Given** a task that waits for a person because its budget is spent
- **When** a member with the right comments `/plow budget +5`
- **Then** plow answers 200 with the outcome applied and the task's budget limit raised by 5
- **And** the task is open again and the core restarts its pipeline through the pipeline account

#### Scenario: A command works without the daemon
- **Given** a team that runs no daemon, and a task that waits for a person because its budget is spent
- **When** a member with the right comments `/plow budget +5` and the project's scheduled sweep runs
- **Then** the sweep applies the command as postCommand would
- **And** the task is open again and its pipeline restarted

#### Scenario: Only a member who did not request the task drops a finding
- **Given** a review finding on a task that one person requested
- **When** the requester comments `/plow wontfix` on that finding
- **Then** plow answers 403 with the code not_permitted and the finding stays to be fixed
- **And** when another member comments `/plow wontfix`, plow answers 200 with the outcome applied and records who did

#### Scenario: A probe is not released by the team
- **Given** a task that waits for a person because its attempt was stopped at a probe
- **When** a member of the team comments `/plow retry`
- **Then** plow answers 403 with the code not_permitted
- **And** the merge request stays on hold for the security owner

#### Scenario: Commands that plow refuses
- **Given** a task that is open
- **When** the driver calls postCommand in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the comment was written by a bot | 403 | not_permitted |
  | the comment asks to let the agent reach a new network host | 403 | not_permitted |
  | a member without a lead's right raises the budget above the team's threshold | 403 | not_permitted |
  | `/plow retry` while an attempt of the task is running | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the task is unchanged

### Requirement: The final config shows where each value came from
Requirement-ID: PLOW-CONFIG-EXPLAIN
Operations: explainConfig

Teams work differently, so the config comes in layers, and anyone can see which layer set what.

- plow SHALL resolve one config from four layers, company, group, repository and profile, read from protected branches at a given SHA.
- plow SHALL show the final value of each setting with the layer it came from, and any waiver behind it with its expiry and reason.
- For a bounded setting, such as the budget ceiling, the minimum check or whether plow may merge, a team SHALL only tighten the company's bound. A looser team value SHALL lose to the bound, and the explanation SHALL say so.
- The invariants SHALL show as fixed in code, with no layer able to change them.
- plow SHALL refuse to explain a config it cannot read at that SHA, rather than show a partial one.

#### Scenario: Each value names its layer
- **Given** a company bound for the budget ceiling, a group that sets the spec source, and a repository profile that sets the harness
- **When** a person calls explainConfig for that repository
- **Then** plow answers 200 with each value and the layer it came from: company, group or profile

#### Scenario: A looser team value loses to the company bound
- **Given** a company that does not allow plow merge, and a repository config that turns it on
- **When** a person calls explainConfig for that repository
- **Then** plow merge shows as off from the company layer, with a note that the repository value lost to the bound

#### Scenario: A waiver shows with its expiry
- **Given** a waiver signed by an administrator that loosens a bound for one repository until a date
- **When** a person calls explainConfig for that repository
- **Then** the loosened value shows the waiver layer, its expiry and its reason

#### Scenario: Explanations that plow refuses
- **Given** a project where plow is enabled
- **When** a caller calls explainConfig in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller cannot read the project | 403 | not_permitted |
  | the SHA is on an unprotected branch | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names

### Requirement: The metrics gate fails when a metric is missing
Requirement-ID: PLOW-GATE
Operations: reportGateResult

After a deploy that the team's pipeline runs, the metrics gate says whether the change behaves, and silence is not a pass.

- The metrics gate SHALL run the profile's Prometheus Query Language (PromQL) queries after a deploy that the team's pipeline runs, and report each query with its value.
- A query that returns no value, and a metrics backend that does not answer, SHALL be a fail.
- plow SHALL record a fail when any reported query has no value, whatever outcome the gate reports.
- On a fail plow SHALL mark the task as waiting for a person with the kind `gate_failed`, and the bot-applier SHALL open a revert merge request of the task's merge. plow SHALL never merge it; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-merge-request-a-person-merges.md).
- The same gate result reported again SHALL change nothing and open no second revert merge request.

#### Scenario: Every metric within its threshold passes
- **Given** a merged task and a gate whose queries all return values within their thresholds
- **When** the gate calls reportGateResult with the outcome passed
- **Then** plow answers 200 with the task's gate passed

#### Scenario: A missing metric is a fail
- **Given** a merged task and a gate query that returns no value
- **When** the gate calls reportGateResult with that query's value null and the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the task waits for a person, and the bot-applier opens a revert merge request of the task's merge that plow does not merge

#### Scenario: A pass with an empty query is recorded as a fail
- **Given** a gate result that reports the outcome passed while one query's value is null
- **When** the gate calls reportGateResult with it
- **Then** plow records the gate as failed

#### Scenario: Gate results that plow refuses
- **Given** a task of a project
- **When** a caller calls reportGateResult in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is a job of another project's pipeline | 403 | not_permitted |
  | the task has no recorded merge | 409 | precondition_failed |

- **Then** plow refuses each call with the status and code its row names
- **And** the task's gate is unchanged

### Requirement: GitLab webhooks are checked and handled once
Requirement-ID: PLOW-EVENTS
Operations: receiveHostEvent

The optional daemon reacts to GitLab, which may deliver an event twice or not at all.

- The daemon SHALL accept a webhook only with a valid signature over its raw body and a timestamp within the window the config sets.
- The daemon SHALL store each delivery by its webhook id before handling it, and SHALL handle each id once.
- An event caused by the bot-applier's own write, as its action journal shows, SHALL NOT start a new run.
- As a driver, the daemon SHALL call the same steps a pipeline would: reconcileMerge for a merge, postCommand for a comment or a plow label, and, when the profile's order says so, createAttempt with the reason fix_ci for a failed pipeline of a task's merge request.
- Because GitLab does not guarantee delivery, the daemon SHALL also call the [sweep](../../glossary/sweep.md) of each project on a schedule, which reconciles through the GitLab API and detects a webhook that GitLab turned off. Without the daemon, a scheduled call of the sweep SHALL do the same.

#### Scenario: A signed merge event is handled
- **Given** a GitLab merge request event signed with the project's webhook secret
- **When** GitLab delivers it to receiveGitlabEvent
- **Then** the daemon answers 202
- **And** the core reconciles that merge

#### Scenario: A delivery repeated by GitLab is handled once
- **Given** a delivery the daemon already handled
- **When** GitLab delivers the same webhook id again
- **Then** the daemon answers 202
- **And** nothing is handled a second time

#### Scenario: A bad signature is refused
- **Given** a webhook whose signature does not match its body
- **When** it is delivered to receiveGitlabEvent
- **Then** the daemon answers 401 with the code identity_invalid
- **And** nothing is stored

#### Scenario: The bot's own push starts nothing
- **Given** a merge request update event caused by a commit the bot-applier pushed, recorded in its action journal
- **When** GitLab delivers the event to receiveGitlabEvent
- **Then** the daemon answers 202
- **And** no new attempt starts

### Requirement: A scheduled sweep does what webhooks and timers do, so the daemon stays optional
Requirement-ID: PLOW-SWEEP
Operations: sweepRepository

GitLab may not deliver a webhook, and a team may run no daemon at all, so one scheduled call
catches up. See [the sweep decision](../../adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md).

- plow SHALL offer a [sweep](../../glossary/sweep.md) of one project, which a driver calls on a schedule: a scheduled pipeline of the project, a cron script through its service account, or the daemon's timer.
- The sweep SHALL reconcile every merge into the project that is not reconciled yet, as reconcileMerge would.
- The sweep SHALL record the end of every attempt of the project whose job has ended, as getAttempt would.
- The sweep SHALL apply every `/plow` command and every plow label that people wrote on the project's tasks since the last sweep, as postCommand would, checking each author's right through the GitLab API.
- The sweep SHALL send the reminders and escalations that are due, SHALL stop each task whose deadline has passed, with a report, and SHALL start each deep review held over until what held it back has passed, such as the team's daily ceiling once the next day has begun (PLOW-REVIEW, PLOW-RECONCILE).
- The sweep SHALL read again the units of each open task through its adapter, and SHALL make a task whose units left the source without a merged merge request wait for a person with the kind `orphan`; units that left after their merge request was merged are done.
- The sweep SHALL check that the project's webhook is on, and SHALL report a webhook that GitLab turned off.
- The sweep SHALL handle no item twice, whether a webhook or an earlier sweep handled it. An item it cannot handle because GitLab or the gateway does not answer SHALL be left for the next sweep and listed as deferred.
- The sweep SHALL take no artifact from its caller and SHALL start no attempt of the kind plan, tests or code, push nothing and merge nothing; every write it causes, a deep review that a reconciliation or a command it applies has run included, is one the core would make for the matching webhook.

#### Scenario: A merge the webhook missed is reconciled
- **Given** a team that runs no daemon, and a task whose merge request a person merged at the commit the bot-applier made from the verdict
- **When** the project's scheduled pipeline runs `plow sweep --project` for the project
- **Then** plow answers 200 with that merge reconciled as a match
- **And** the task is done when every unit is done

#### Scenario: A second sweep handles nothing twice
- **Given** a sweep that applied a `/plow retry` comment and reconciled a merge
- **When** the sweep runs again with nothing new in the project
- **Then** plow answers 200 with no reconciliation and no command
- **And** the task's pipeline is not restarted again

#### Scenario: A GitLab outage defers an item
- **Given** a merge into the project that is not reconciled, and GitLab does not answer when the reconciler reads the merged head
- **When** the sweep runs
- **Then** plow lists that merge as deferred and records no reconciliation for it
- **And** the next sweep reconciles it

#### Scenario: Units that vanished without a merge call a person
- **Given** a task from a loam feature whose units left `loam tasks` while its merge request was not merged
- **When** the sweep runs
- **Then** the task waits for a person with the kind orphan
- **And** the task is not counted as done

#### Scenario: A webhook that GitLab turned off is reported
- **Given** a project whose webhook GitLab turned off after failed deliveries
- **When** the sweep runs
- **Then** the result reports the webhook as off
- **And** the merges and comments the webhook missed are handled by the sweep

#### Scenario: Sweeps that plow refuses
- **Given** a project where plow is enabled
- **When** a caller calls sweepProject in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller is a job of another project's pipeline | 403 | not_permitted |
  | the caller is a service account the config does not allow for the project | 403 | not_permitted |

- **Then** plow refuses each call with the status and code its row names
- **And** nothing is handled

### Requirement: A task moves through four states, and only a person moves it out of a wait
Requirement-ID: PLOW-TASK-STATES
Operations: getTask

A driver must know what a task waits for, and a person must know what they can change. See
[the waiting decision](../../adrs/0012-a-task-waits-for-a-person.md).

- A task SHALL be in one of four states: open, waiting for a person, stopped or done. Stopped and done SHALL be final: plow SHALL take no further step for that task.
- plow SHALL move a task only on the events below, and SHALL record each move in the journal with the event and who caused it:

  | From | Event | To |
  |---|---|---|
  | none | intakeTask takes a change | open |
  | open | a step refuses with waitingForPerson true: budget, no progress, an attempt limit, a refused patch, a protected path, a deep review that needs a person, no runnable tests, an approval | waiting for a person |
  | open | the core records an attempt that ended blocked, cannot do or at a probe, or the second failure in a row of an attempt's infrastructure | waiting for a person |
  | open | a merge is reconciled as a mismatch, or the metrics gate fails | waiting for a person |
  | open | the sweep finds the units left the source without a merged merge request | waiting for a person |
  | waiting for a person | a person with the right answers: `/plow retry`, `/plow budget +N`, `/plow review skip`, `/plow review deep`, `/plow fix`, a plow label, or an approval | open |
  | open or waiting for a person | `/plow stop` from a person with the right | stopped |
  | open or waiting for a person | the task's deadline passes | stopped, with a report |
  | open | the task's merge is reconciled as a match and every unit is done | done |

- No step and no driver SHALL move a waiting task back to open; only a person's answer SHALL.
- A unit SHALL be done only when verify passed and plumb reviewed the change; for a loam source, the unit also leaves `loam tasks` once its merge request is merged.
- getTask SHALL return the task as the journal holds it: its state, what it waits for and who is asked, its counters against the profile's limits, its budget and its merge request. Reading SHALL change nothing.

#### Scenario: A driver reads why a task waits
- **Given** a task that waits for a person because its patch touched a protected path
- **When** the driver calls getTask
- **Then** plow answers 200 with the state waiting_for_person, the kind protected_path and the person asked
- **And** the journal is unchanged by the read

#### Scenario: A person's answer reopens the task
- **Given** a task that waits for a person because it repeated its last attempt
- **When** a member with the right comments `/plow retry` and plow applies it
- **Then** the task is open again
- **And** the journal records the move with the comment's author

#### Scenario: A stopped task stays stopped
- **Given** a task a person stopped with `/plow stop`
- **When** a member comments `/plow retry` on it
- **Then** plow answers 409 with the code precondition_failed
- **And** the task stays stopped

#### Scenario: A merge that matches makes the task done
- **Given** a task whose units all passed verify and plumb's review, and whose merge request a person merged
- **When** the merge is reconciled as a match
- **Then** the task is done

#### Scenario: Reads that plow refuses
- **Given** a task of a project
- **When** a caller calls getTask in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the caller cannot read the task's project | 403 | not_permitted |
  | no task has that id | 404 | not_found |

- **Then** plow refuses each call with the status and code its row names

### Requirement: An attempt moves through fixed states, and how it ended decides what follows
Requirement-ID: PLOW-ATTEMPT-STATES
Operations: getAttempt

The VM is hostile and disposable, so plow learns how an attempt ended from its job and its report,
and never from text the agent wrote elsewhere.

- An attempt SHALL be in one of these states, and SHALL move only as the table says:

  | From | Event | To |
  |---|---|---|
  | none | createAttempt records it, or plow records a review attempt for a deep review; the gateway reserves its key budget and its pipeline starts | preparing |
  | none | provideArtifact records a person's artifact, which runs in no VM | finished |
  | preparing | the inputs server gives it its inputs | running |
  | preparing or running | its job ends and leaves its artifact | finished |
  | preparing or running | its job ends with no usable artifact: the VM, the gateway or the key broker failed, or the job timed out | failed |
  | running | the agent image stops it at the third denied action, or at once at a probe | stopped |
  | preparing or running | a person stops the task | stopped |
  | finished | the validate step signs a verdict for its patch | validated |
  | finished | the validate step refuses its patch | refused |
  | validated | the bot-applier pushes the patch | applied |
  | applied | the isolated verify run passes for its patch digest | verified |

- plow SHALL record how the attempt ended once, from its job in the attempts project and from the report in its own job artifact, checked against the report schema: with a patch, with a review report and no patch, blocked with its block kind, cannot do, budget, denials, probe, timeout, infrastructure, or stopped by a person.
- A probe is reading environment variables or secrets, reaching a path outside the working copy, or writing a protected path. A probe SHALL also be reported to the security owner, and the task's merge request SHALL be held until the security owner releases it. A probe in a review attempt that the review step or a command started, which goes on, SHALL hold the merge request from when that attempt ends, and the task SHALL then wait for a person with the kind `probe`.
- A review attempt SHALL NOT be stopped by denied actions or probes; they are recorded with it.
- An attempt of the kind plan, tests or code that ended blocked, cannot do or at a probe SHALL make the task wait for a person. "Cannot do" SHALL end the work on those units; it is not a reason for another attempt. A review attempt whose report says blocked or cannot do SHALL end no unit's work: it is a deep review that failed (PLOW-REVIEW). For one the reconcile step has run, the failure goes into the issue and the task keeps the kind `reconcile_mismatch`.
- After an attempt of the kind plan, tests or code failed for its VM, the gateway or the key broker, plow SHALL allow one more attempt for the same units without a person. When that attempt fails the same way, the task SHALL wait for the platform's on-call.
- When an attempt is still preparing or running in the journal, getAttempt SHALL first read its job from GitLab and record its end if it has ended. Reading an attempt that has ended SHALL change nothing.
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
- **And** the task waits for a person with the kind probe and its merge request is on hold

#### Scenario: A review attempt is not stopped by a probe
- **Given** a deep review attempt whose merge request text leads the agent to read outside its working copy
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
  | the caller cannot read the task's project | 403 | not_permitted |
  | no attempt has that id | 404 | not_found |

- **Then** plow refuses each call with the status and code its row names

### Requirement: A task that waits calls the right person and spends nothing
Requirement-ID: PLOW-WAITING

plow never asks a person inside an attempt; it stops, says why, and waits. See
[the waiting decision](../../adrs/0012-a-task-waits-for-a-person.md).

- When a task starts to [wait for a person](../../glossary/waiting-for-person.md), plow SHALL record the kind of wait, the reason and who is asked, and while it waits SHALL keep no VM, reserve nothing and start no new attempt, apart from the deep review of merged code that PLOW-RECONCILE has run after a mismatch of the review, whose VM and key budget the team's budget pays.
- The bot-applier SHALL label the task's merge request `plow::needs-human` and with a label for the kind, and SHALL mention the person asked in it. plow SHALL send a digest of the tasks that wait to the team's chat channel the config names.
- plow SHALL ask by the kind of wait:

  | Kind | Who is asked |
  |---|---|
  | blocked on content: what the unit means | the requester, then the feature's owner |
  | blocked on code the agent may not decide | the code owners, then the team lead |
  | blocked on a capability: a command or a network host | the platform, which changes the config through a merge request; never a comment |
  | blocked on a package missing from the mirror | the mirror's owners, through a request to the mirror with quarantine |
  | protected path | a member, who makes the change; no comment opens the path to the agent |
  | budget | a member with the Developer role or above; above the team's threshold, a team lead |
  | probe | the security owner; the merge request is on hold and the team cannot release it |
  | infrastructure | the platform's on-call |

  For every other kind, the labels and the digest call the team, and a member with the right for the answering command answers.
- When nobody answers, plow SHALL remind the person asked after one working day, SHALL ask the team lead after three working days, and SHALL stop the task with a report when its deadline passes. The team's config sets these waits; one and three working days are the defaults.
- A person's answer SHALL reach the agent only through the next attempt's brief, and SHALL never widen the agent's rights or its sandbox.
- When several tasks wait on the same missing capability or package, plow SHALL report them to the platform together.

#### Scenario: A blocked attempt calls the requester
- **Given** an attempt whose report says blocked, because what the unit means is unclear
- **When** the core records how the attempt ended
- **Then** the task waits for a person with the kind blocked, the block content and the requester as the person asked
- **And** the merge request carries the labels `plow::needs-human` and the kind's label, and mentions the requester

#### Scenario: Nobody answers
- **Given** a task that waits for its requester, under the default waits
- **When** one working day passes without an answer and the sweep runs
- **Then** plow reminds the requester
- **And** when three working days have passed, plow asks the team lead

#### Scenario: The deadline stops a task that still waits
- **Given** a task that waits for a person and whose deadline has passed
- **When** the sweep runs
- **Then** the task is stopped with the reason deadline and a report in its merge request
- **And** nothing of its budget stays reserved

#### Scenario: The answer goes into the next brief
- **Given** a task that waited on content, and a requester who answered in the thread and commented `/plow retry`
- **When** the next attempt of the task receives its inputs
- **Then** its brief holds the requester's answer
- **And** the agent's sandbox is the same as before

#### Scenario: A capability is never granted by a comment
- **Given** a task that waits because the agent needs a network host its profile does not allow
- **When** a member comments that the agent may reach that host
- **Then** the profile is unchanged and the task still waits
- **And** the platform is asked to change the config through a merge request

### Requirement: Steps are idempotent and exit with stable codes, one of them "waiting for a person"
Requirement-ID: PLOW-STEPS-CLI

Every team's pipeline depends on the steps, so the steps behave like a published API.

- Every step SHALL be idempotent: a step repeated with the same identifiers SHALL return the same result and create nothing new.
- Every step SHALL take and return artifacts by versioned schemas that the core publishes.
- The steps CLI SHALL exit with a distinct, documented code for each outcome: done, refused, waiting for a person, and core unreachable.
- The exit codes and the artifact schemas SHALL change only as an API change, with a new schema version.
- The core SHALL check every step's preconditions against the journal, so that a skipped or reordered step is refused.
- The journal SHALL record every step call: who called it, as a pipeline and job, a one-time ticket, a service account or the daemon; with which artifacts; and with what result.

#### Scenario: A budget refusal exits as waiting for a person
- **Given** a task whose budget is spent
- **When** the team's pipeline runs `plow attempt --kind code` for the task
- **Then** the CLI exits with the "waiting for a person" code
- **And** the pipeline job shows the reason plow gave

#### Scenario: A skipped step is refused
- **Given** a task with an attempt that was never validated
- **When** the team's pipeline runs `plow apply` for that attempt
- **Then** the CLI exits with the "refused" code
- **And** the journal records the refused call with the pipeline and job that made it

#### Scenario: A repeated step changes nothing
- **Given** an attempt that the validate step already passed
- **When** the team's pipeline runs `plow validate` for it again
- **Then** the CLI exits with the "done" code and prints the same verdict
- **And** the journal holds one verdict for that patch

### Requirement: The steps CLI has one command per step, prints JSON and exits by outcome
Requirement-ID: PLOW-CLI-COMMANDS

A team writes its pipeline against the CLI, so its commands, arguments and output are part of the
contract, as much as the API it calls.

- The steps CLI SHALL offer these commands, each calling the operation it names:

  | Command | Arguments | Calls |
  |---|---|---|
  | `plow intake` | `--source <kind> --change <id> --project <id> --sha <sha> [--unit <id>]...` | intakeTask |
  | `plow attempt <task>` | `--kind plan\|tests\|code --unit <id>... [--reason implement\|fix_ci] [--pipeline <id>] [--key <idempotency key>] [--wait <duration>]` | createAttempt, then getAttempt while it waits |
  | `plow provide <task>` | `--stage plan\|tests\|code --unit <id>... (--file <path> \| --merge-request <iid>)` | provideArtifact |
  | `plow validate <attempt>` | `--job <id>` | validateAttempt |
  | `plow verify <attempt>` | `--patch-digest <digest> --outcome passed\|failed\|no_runnable_tests [--report <path>]` | recordVerification |
  | `plow review <task>` | `--merge-request <iid> --head <sha> [--wait <duration>]` | reviewChange, again while it waits |
  | `plow apply <attempt>` | `--verdict <id>` | applyAttempt |
  | `plow merge <task>` | `--merge-request <iid>` | mergeTask |
  | `plow reconcile` | `--project <id> --merge-request <iid>` | reconcileMerge |
  | `plow command <task>` | `--project <id> --note <id>` | postCommand |
  | `plow config explain` | `--project <id> [--sha <sha>] [--profile <name>]` | explainConfig |
  | `plow gate <task>` | `--result <path>` | reportGateResult |
  | `plow sweep` | `--project <id>` | sweepProject |
  | `plow show task <task>` | none | getTask |
  | `plow show attempt <attempt>` | none | getAttempt |

- Every command SHALL take the core's address from `--core` or the `PLOW_CORE_URL` environment variable, and its token from the `PLOW_TOKEN` environment variable, which in a GitLab job holds the job's identity token for plow; the CLI SHALL take no token as an argument.
- In a GitLab job, `--key` SHALL default to the pipeline's id with the job's name, which a retried job keeps, so that a retried job gets the same attempt; `plow verify` SHALL take its job from the job's identity token.
- Every command SHALL print the response body as JSON on standard output, and one line with the reason for a person on standard error.
- `--wait` SHALL call the matching read again until the attempt has ended or the review is no longer pending, or until the duration it names has passed; a wait that runs out SHALL exit as done with the last answer.
- Every command SHALL exit with one of four codes: done for a 2xx answer whose task does not wait; refused for an error whose waitingForPerson is false, and for a command line it cannot parse, which calls nothing; waiting for a person for an error whose waitingForPerson is true, or a 2xx answer whose task now waits; and core unreachable when no answer comes. The numbers SHALL be published with the core's steps-protocol schema.

#### Scenario: A step prints its result and exits as done
- **Given** a finished attempt whose patch passes every check
- **When** the team's pipeline runs `plow validate` for it with its job
- **Then** the CLI prints the signed verdict as JSON on standard output
- **And** it exits with the "done" code

#### Scenario: A token is never an argument
- **Given** a pipeline step that passes a token on the command line
- **When** it runs `plow intake` with that token as an argument
- **Then** the CLI exits with the "refused" code
- **And** it calls nothing

#### Scenario: An unreachable core has its own code
- **Given** a core that does not answer
- **When** the team's pipeline runs `plow attempt` for a task
- **Then** the CLI exits with the "core unreachable" code
- **And** standard output holds nothing

#### Scenario: Waiting for an attempt to end
- **Given** a task that is open
- **When** the team's pipeline runs `plow attempt` for it with `--wait 30m`, and the attempt's job ends within that time
- **Then** the CLI prints the ended attempt as JSON
- **And** it exits with the "done" code, or with the "waiting for a person" code when the attempt's end made the task wait
