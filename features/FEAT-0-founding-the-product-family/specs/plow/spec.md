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
review, apply, merge and reconcile, plus `/plow` commands, a config explanation and the metrics
gate's result. Each step is one call of the steps application programming interface (API), made
through the steps command-line interface (CLI) or over Hypertext Transfer Protocol (HTTP). A
[driver](../../glossary/driver.md) decides which steps run and in what order: the team's CI
pipeline, a Jenkinsfile, a cron script, or plow's optional daemon. plow's
[sealed core](../../glossary/sealed-core.md) answers the calls. It checks each step's preconditions
against its [journal](../../glossary/journal.md) and refuses when they do not hold or cannot be
checked.

Each [attempt](../../glossary/attempt.md) runs one agent in a fresh, disposable virtual machine
(VM) that holds no model key and no write right. The patch and the report leave the VM as a job
artifact. The validate step runs plumb's [model-free checks](../../glossary/model-free-checks.md)
and a model check of the patch, refuses a patch that touches a
[protected path](../../glossary/protected-path.md), and returns a [verdict](../../glossary/verdict.md)
signed and bound to the patch digest. Only the [bot-applier](../../glossary/bot-applier.md) writes
to target projects, and only a patch with a valid verdict reaches it. plumb reviews every merge
request with a cheap model, which is [review level](../../glossary/review-level.md) 0; plow decides
when a deeper level runs, as a read-only attempt. A person approves, and by default a person also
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
- plow SHALL pin the task to that base SHA, to the SHA of its config and to the profile the config resolver chose, and SHALL keep all three for the life of the task.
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

- **Then** plow refuses each call with the status and code its row names
- **And** no task is recorded

### Requirement: An attempt of one kind runs in a fresh VM and gets its inputs once
Requirement-ID: PLOW-ATTEMPT
Operations: createAttempt, getAttemptInputs

An attempt is one agent run, and everything it may read is handed to it before it starts.

- plow SHALL start each attempt for named units of a task, with exactly one kind: plan, tests or code.
- plow SHALL run each attempt in a fresh, disposable VM, at the task's base SHA.
- plow SHALL give an attempt its inputs only during the VM's preparation phase, only once, and only to that attempt's own identity. The inputs are the code bundle at the base SHA, the brief, the rule packs at their pinned versions, the harness profile and, for an issue, the approved snapshot of its text and attachments.
- An attempt requested again with the same idempotency key, such as a CI job retried after a timeout, SHALL return the same attempt and SHALL reserve no new budget.
- plow SHALL refuse an attempt requested by a pipeline of a fork.

#### Scenario: A code attempt starts at the base SHA
- **Given** a task whose tests a person approved and froze by their hash
- **When** the driver calls createAttempt with the kind code for one unit
- **Then** plow answers 201 with an attempt of kind code at the task's base SHA
- **And** the journal records the pipeline and job that called the step

#### Scenario: The inputs are given in the preparation phase
- **Given** an attempt whose VM is in its preparation phase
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

#### Scenario: Calls that the attempt step refuses
- **Given** a task that is open
- **When** the driver calls createAttempt in each case below

  | Case | Status | Code |
  |---|---|---|
  | the call carries no valid token | 401 | identity_invalid |
  | the call comes from a pipeline of a fork | 403 | not_permitted |
  | the task waits for a person | 409 | precondition_failed |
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
Operations: createAttempt

The gateway knows only attempt keys, so plow holds the money a task and a team may spend.

- Before an attempt starts, plow SHALL check what is left of the task budget, and SHALL give the attempt key a budget equal to the smaller of the per-attempt limit and that remainder.
- After an attempt, plow SHALL charge the task with the spend sluice metered for the attempt's key.
- Before an attempt starts, plow SHALL check the team's daily ceiling against the sum of three amounts: the team's spend already charged that day; the full budgets of the attempts and checks whose spend is not yet charged; and the new attempt's budget with its model patch check.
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

### Requirement: A task stops when an attempt repeats the previous one
Requirement-ID: PLOW-NO-PROGRESS
Operations: createAttempt

A loop that makes no progress is stopped before it spends the budget.

- plow SHALL record a progress fingerprint for every attempt that produced a patch: the patch hash, the failing tests and the unit steps.
- When the fingerprints of the last two attempts of a task are equal, plow SHALL stop the task and refuse further attempts, however much budget is left.
- plow SHALL also stop the task when a stage has used the profile's limit of attempts, or the task has used its limit of rounds that fix a failed CI pipeline.
- A finding of the test-weakening check SHALL NOT count as progress.
- A stopped task SHALL wait for a person.

#### Scenario: The same patch twice stops the task
- **Given** a task whose last two code attempts produced the same patch and the same failing tests
- **When** the driver calls createAttempt for the task
- **Then** plow answers 422 with the code no_progress and waitingForPerson true
- **And** the task is stopped with the reason no progress

#### Scenario: A stage that used its limit stops the task
- **Given** a profile that allows three attempts per stage and a task that already made three code attempts
- **When** the driver calls createAttempt with the kind code
- **Then** plow answers 422 with the code no_progress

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
- On a mismatch, plow SHALL run a deep review of the merged code if none ran, open an issue, mark the task as waiting for a person, record the mismatch in the journal, and pause plow merge for the team until a person resolves it.
- plow SHALL NOT revert a merge itself; a person decides.
- Reconciling the same merge again SHALL return the same reconciliation and open no second issue.

#### Scenario: A merge that matches the record
- **Given** a merge request merged by a person who did not request the task, at the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome match

#### Scenario: A merge with a commit outside the record
- **Given** a merge request merged by the bot whose source head at merge is not the commit the bot-applier made from the verdict
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch
- **And** plow opens an issue, marks the task as waiting for a person and pauses plow merge for the team

#### Scenario: The requester approved their own task
- **Given** a merge request whose only approver is the person who requested the task
- **When** the driver calls reconcileMerge for that merge
- **Then** plow answers 200 with the outcome mismatch, naming the approval rule

#### Scenario: The same merge reconciled twice
- **Given** a merge already reconciled as a mismatch with an issue opened
- **When** the driver calls reconcileMerge for that merge again
- **Then** plow answers 200 with the same reconciliation
- **And** no second issue is opened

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

- plow SHALL accept these commands in a comment on the task's merge request or issue: `/plow budget +N`, `/plow retry`, `/plow stop`, `/plow review deep`, `/plow review skip`, `/plow wontfix` and `/plow fix`.
- plow SHALL apply a command only when its author has the right that command needs, as GitLab reports the comment's author.
- plow SHALL ignore commands in text written by a bot, by the model or by a person outside the project.
- A requester of a task SHALL NOT skip or lift the review escalation of that task, and plow SHALL record every skip in the journal.
- A budget raise above the team's threshold SHALL need a team lead.
- A command SHALL never widen an agent's rights or its sandbox; those change only through the config.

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
- On a fail plow SHALL mark the task as waiting for a person.

#### Scenario: Every metric within its threshold passes
- **Given** a merged task and a gate whose queries all return values within their thresholds
- **When** the gate calls reportGateResult with the outcome passed
- **Then** plow answers 200 with the task's gate passed

#### Scenario: A missing metric is a fail
- **Given** a merged task and a gate query that returns no value
- **When** the gate calls reportGateResult with that query's value null and the outcome failed
- **Then** plow answers 200 with the task's gate failed
- **And** the task waits for a person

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
Operations: receiveGitlabEvent

The optional daemon reacts to GitLab, which may deliver an event twice or not at all.

- The daemon SHALL accept a webhook only with a valid signature over its raw body and a timestamp within the allowed window.
- The daemon SHALL store each delivery by its webhook id before handling it, and SHALL handle each id once.
- An event caused by the bot-applier's own write, as its action journal shows, SHALL NOT start a new run.
- Because GitLab does not guarantee delivery, plow SHALL also reconcile through the GitLab API on a schedule, and SHALL detect a webhook that GitLab disabled.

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
