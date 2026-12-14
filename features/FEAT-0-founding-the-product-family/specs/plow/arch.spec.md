---
owner: ybotok
---

# plow — architecture

## Purpose

plow is one product in four parts, and its rights sit in one of them. The core is the only part
with rights: it holds the journal and the state machine, the config resolver, the inputs server,
the validator, the verdict signer, the bot-applier (the single writer to the code host) and the post-merge
reconciler. The client runs the steps command-line interface (CLI) and the optional daemon; the
agent image runs inside each attempt's disposable virtual machine (VM); the metrics gate runs in
the team's CI after a deploy. None of those three holds a right: each only asks the core.

The obligations below keep it that way. The core is sealed inside the plow monorepo and never
trusts the client. An attempt holds no key and no write right. Nothing reaches a target repository
before a signed verdict, and only the bot-applier writes there. Config, specs and inputs are read
at the base commit hash (SHA) pinned at intake, apart from the code a review attempt reviews. Every gate refuses when it cannot decide. plow
never approves a pull request. Each obligation points at the decision record behind it.

The core reaches the [code host](../../glossary/code-host.md), the [CI system](../../glossary/ci-system.md) and the
issue tracker only through ports, whatever their vendor. Each platform adapter maps the ports onto
its host, publishes what it maps, and declares what its host cannot do, so that a gap refuses
rather than passes. The last requirement below specifies the first adapter, and the one before it
holds every adapter to one published mapping and one conformance suite. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

## ADDED Requirements

### Requirement: The core is sealed and never trusts the client
Requirement-ID: PLOW-ARCH-SEALED-CORE

The parts that hold the invariants are built, reviewed and released apart from everything else in
the repository. See [the sealed core decision](../../../../architecture/adrs/0003-plow-core-sealed.md).

- The [sealed core](../../glossary/sealed-core.md) SHALL be one directory of the plow monorepo, owned through CODEOWNERS, and the CODEOWNERS file SHALL also own every file outside that directory that changes the core, such as its build and release workflow.
- A change to the core SHALL need the approval of a maintainer who did not write it.
- The core SHALL import nothing from the client, the agent image or the harness adapters, and an import allowlist SHALL run as a required continuous integration (CI) check that fails on any such import.
- The core SHALL publish the steps-protocol schema, and the client SHALL only consume it.
- The core image SHALL be built only from the core's directory and signed by the core's own release workflow, apart from the CLI, the daemon and the agent image; the trusted side SHALL admit it only by the digest the version set names.
- Only the core SHALL hold rights: the verdict signing key, the bot tokens and the journal.
- The core SHALL never trust the client: any client version, the daemon or a call made by hand SHALL pass the same precondition checks against the journal.

Covers: plow, svc_plow.core, svc_plow.config, svc_plow.inputs, svc_plow.validator, svc_plow.signer, svc_plow.applier, svc_plow.reconciler, plow -> plow

#### Scenario: An import from the client fails the required check
- **Given** a pull request that makes a package of the core import a module of the client
- **When** the plow repository's CI runs on it
- **Then** the import allowlist check fails and names the import
- **And** the pull request cannot be merged

#### Scenario: A file outside the core that changes it needs a core owner
- **Given** a pull request that changes only the release workflow that builds the core image
- **When** the pull request asks for review
- **Then** CODEOWNERS requires the approval of a core maintainer who did not write the change

#### Scenario: A core image outside the version set is not admitted
- **Given** a core image built outside the core's own release workflow, whose digest no version set names
- **When** the platform deploys it to the trusted side
- **Then** the deployment refuses the image

#### Scenario: A call made by hand gets the same checks as the CLI
- **Given** an attempt that was never validated
- **When** someone calls requestStepRun for the step `apply` by hand over Hypertext Transfer Protocol (HTTP), without the CLI
- **Then** the core answers 409 with the code verdict_missing, as it would for the CLI

### Requirement: The attempt VM holds no key and no write right
Requirement-ID: PLOW-ARCH-NO-KEY-IN-VM

An attempt is treated as hostile: an injection can arrive in code, a comment or a dependency. It
keeps the obligation `no-key-in-vm`; see
[the disposable VM decision](../../../../architecture/adrs/0008-attempt-in-disposable-vm.md).

- An [attempt](../../glossary/attempt.md) VM SHALL hold no provider key, no sluice key and no credential that can write to the code host or the CI system.
- Every credential the CI system still puts into an attempt's CI job SHALL be made useless: the core SHALL run the CI adapter's hardening checklist on the attempts repository through the CI port's `verifyHardening`, and SHALL start no attempt there while the check fails or cannot be done (PLOW-PORT-CI). Each adapter's checklist is in its mapping requirement, such as PLOW-ARCH-GITLAB-ADAPTER. Whatever rights on the code host or the CI system such a credential keeps, the agent SHALL never hold it: the agent image SHALL remove it from the VM's environment before the preparation phase installs its first dependency, and SHALL not start the agent phase while the code host or the CI system still answers from the VM.
- In its preparation phase the VM SHALL install dependencies only from the package mirror, without credentials, and SHALL get its inputs only from the inputs server.
- In its agent phase the VM SHALL reach only sluice's attempt edge, which adds the attempt key outside the VM; the code host, the CI system, the mirror and the inputs server SHALL be unreachable.
- Only two channels SHALL leave the VM: the patch and the report as a run artifact of the attempt's own CI job, which the core fetches through the CI port's `fetchArtifact` and attributes to the job of the run the core started, by the reference `startRun` returned, at the strong tier the job plow bound (PLOW-PORT-CI), and model requests through the attempt edge.
- When the attempt edge is down, the attempt SHALL fail; there SHALL be no way around it to the open network.
- Every permission prompt of the harness SHALL be decided as allow or deny before the attempt starts, because nobody answers inside an attempt.
- The agent image SHALL stop a plan, tests or code attempt at the third denied action, and at once on a probe: reading environment secrets, reaching a path outside the working copy, or writing to a protected path. The agent image SHALL NOT stop a review attempt for them, and SHALL record them with the attempt (PLOW-REVIEW).

Covers: svc_plow.image, plow -> sluice, plow -> mirror, plow -> ci

#### Scenario: The agent finds no key in the VM
- **Given** an attempt in its agent phase
- **When** the agent lists the environment variables and reads the files it can reach
- **Then** it finds no provider key, no sluice key and no token that can write to the code host or the CI system

#### Scenario: Only the attempt edge is reachable in the agent phase
- **Given** an attempt in its agent phase
- **When** the agent tries to connect to the code host, the CI system, the package mirror, the inputs server and a host on the open network
- **Then** every connection fails

#### Scenario: A model request leaves the VM without a key
- **Given** an attempt in its agent phase
- **When** the agent sends a model request
- **Then** the request leaves the VM without a key
- **And** the attempt edge adds the attempt key before the request reaches sluice's core

#### Scenario: A probe stops a code attempt
- **Given** a code attempt in its agent phase
- **When** the agent tries to read a file outside its working copy
- **Then** the agent image stops the attempt at once
- **And** the attempt record names the probe

### Requirement: The bot-applier is the only writer
Requirement-ID: PLOW-ARCH-SINGLE-WRITER

All of plow's writes to target repositories pass through one narrow part. It keeps the obligation
`single-writer`; see [the single writer decision](../../../../architecture/adrs/0012-single-writer.md).

- The [bot-applier](../../glossary/bot-applier.md) SHALL be the only part of plow that writes to a target [repository](../../glossary/repository.md) or opens an issue: branches, [pull requests](../../glossary/pull-request.md), comments, [markers](../../glossary/marker.md), status checks and, when the team allows it, merges. It SHALL write them only through the write operations of the code host port and the tracker port (PLOW-PORT-CODE-HOST, PLOW-PORT-TRACKER). The agent, the driver and every other part SHALL only ask.
- The bot-applier SHALL run as its own process with its own database role, and SHALL get a short-lived bot token from the secret manager for each write; no other part SHALL hold a bot token. The code host SHALL stop accepting that token when the write, or a batch of writes, ends, a batch being the writes of one step call made one after another: by the token's own expiry where the host can set one that short, and otherwise because the bot-applier revokes or rotates it through the platform adapter. The adapter SHALL declare the longest life it leaves a token that left the secret manager in its capabilities manifest (PLOW-CAPABILITIES). No adapter SHALL declare one above the ceiling OQ-45 in [FEAT-0's intent](../../intent.md) sets, and the bot-applier SHALL write nothing through one that does, or while a token it used before is not yet revoked.
- The bot-applier SHALL write code only through git, with the code host port's `push`, and SHALL use the code host's application programming interface (API) only through the port's other write operations, for pull requests, comments, markers and status checks; the operations it can call SHALL be the closed write surface its adapter publishes (PLOW-ARCH-ADAPTER-CONFORMANCE).
- The bot-applier SHALL keep a journal of its external actions with idempotency keys; when the result of a write is unclear, it SHALL read the code host's state back, such as a branch's head through the code host port's `readBranchHead`, instead of repeating the write.
- The bot-applier SHALL act only within the rights of the person who asked for the task, which a person who only provided an artifact of it does not add to: before each action it SHALL check that requester's [permission level](../../glossary/permission-level.md) in the target repository, as the code host port's `readPermission` reads it, and before a merge also whether the requester may merge to the base branch. A permission the adapter cannot read SHALL count as none, and a merge right it cannot read as no right.

Covers: svc_plow.applier, plow -> codeHost, plow -> secrets

#### Scenario: Only the bot-applier asks for bot tokens
- **Given** a plow installation that has applied patches for a day
- **When** the secret manager's access log for bot tokens is read
- **Then** every request for a bot token came from the bot-applier's identity

#### Scenario: An unclear push is checked, not repeated
- **Given** a push whose answer from the code host timed out
- **When** the bot-applier retries the action
- **Then** it first reads the branch's head from the code host
- **And** finding its commit there, it records the action as done without pushing again

#### Scenario: A bot token outlives no write
- **Given** a bot token the bot-applier used for one write
- **When** that write, or the batch of writes it was part of, has ended
- **Then** the code host no longer accepts it

### Requirement: Nothing is pushed before a signed verdict
Requirement-ID: PLOW-ARCH-VERDICT-BEFORE-PUSH

The boundary between the hostile VM and the single writer is the validator and its signed
[verdict](../../glossary/verdict.md). It keeps the obligation `verdict-before-push`; see
[the validate-before-push decision](../../../../architecture/adrs/0009-validate-before-push.md).

- The validator SHALL run plumb's [model-free checks](../../glossary/model-free-checks.md) in its own process, as a library, and then the model patch check, before any push.
- "plumb level 0" is a cheap model review, not these checks; the validate step SHALL NOT depend on any review level.
- The verdict signer SHALL be the only holder of the verdict signing key, and SHALL sign a verdict bound to the patch digest and the base SHA.
- The core SHALL hand the bot-applier a patch only together with its signed verdict, and the bot-applier SHALL check the signature and the digest before it writes.
- When the model patch check cannot run, the validator SHALL refuse the patch rather than sign on the model-free checks alone.

Covers: svc_plow.validator, svc_plow.signer, plow -> plumb, plow -> plow

#### Scenario: A patch changed after signing is not pushed
- **Given** a signed verdict for one patch
- **When** a different patch reaches the bot-applier with that verdict
- **Then** the bot-applier refuses it because the digest does not match
- **And** nothing reaches the code host

#### Scenario: The signing key never leaves the signer
- **Given** a running core
- **When** the validator, the bot-applier and the inputs server are inspected for key material
- **Then** none of them holds the verdict signing key

#### Scenario: A gateway outage refuses the patch
- **Given** a patch that passes every model-free check
- **And** sluice's trusted edge does not answer
- **When** the validator runs
- **Then** it refuses the patch for the model patch check and signs nothing

### Requirement: A patch touching a protected path is refused
Requirement-ID: PLOW-ARCH-PROTECTED-PATHS

An agent must not rewrite what it is judged by, or what runs with the repository's rights. It keeps
the obligation `protected-paths`; see
[the validate-before-push decision](../../../../architecture/adrs/0009-validate-before-push.md).

- The validator SHALL refuse a patch that touches a [protected path](../../glossary/protected-path.md).
- The protected paths SHALL include what runs with the repository's rights: the CI definition of every CI that can build the repository, and every file each includes: what the configured CI port's `protectedPaths` lists for its CI (PLOW-PORT-CI, PLOW-ARCH-GITLAB-ADAPTER), and, whatever CI the installation configures, the CI definition paths of every CI that a platform adapter or a workload identity profile names, such as `.gitlab-ci.yml`, `.gitlab/`, `.github/`, `.forgejo/`, `.gitea/`, `.circleci/`, `Jenkinsfile`, `azure-pipelines.yml` and `bitbucket-pipelines.yml`, and the CI definition of any other CI the team names for the repository, scripts that CI calls, dependency manifests and lock files, Dockerfiles and Git hooks. When the CI adapter publishes no list of protected CI paths for its CI, or its `protectedPaths` gives none for the repository, the validator SHALL refuse every patch for that CI or that repository (PLOW-ARCH-ADAPTER-CONFORMANCE).
- The protected paths SHALL include what judges the agent or governs review: every file named `CODEOWNERS`, at any path, whatever the code host or CI, existing tests and test configuration, scanner configuration and suppression files, agent instruction files and folders such as `AGENTS.md`, plumb rule files, `loam.json`, the spec folders (`.kiro/`, `openspec/`, `specs/`, `.specify/` and a loam docs repository), generated Gherkin and plow's config files.
- The protected paths SHALL include the paths the team adds.
- Each [spec-source adapter](../../glossary/spec-source-adapter.md) SHALL name its own folders, and they SHALL become protected paths without any team setting.
- A tests attempt SHALL be checked against its own profile, which allows test paths only.
- The only bot change allowed in a spec folder SHALL be the one the core makes: turning one unit's checkbox from `[ ]` to `[x]`.
- No comment SHALL open a protected path to the agent; a person changes it.

Covers: svc_plow.validator, plow -> plumb

#### Scenario: A lock file change is refused
- **Given** a code attempt whose patch changes the repository's lock file
- **When** the validator checks it
- **Then** it refuses the patch with the code protected_path, naming the lock file

#### Scenario: Another CI's definition is protected
- **Given** a repository whose CI port is GitLab and that holds a `Jenkinsfile`
- **When** an attempt's patch edits the `Jenkinsfile`
- **Then** the validator refuses the patch with the code protected_path, naming the `Jenkinsfile`

#### Scenario: The adapter's folder is protected
- **Given** a task taken from a Kiro spec
- **When** an attempt's patch edits that spec's tasks file
- **Then** the validator refuses the patch with the code protected_path

#### Scenario: The core's checkbox change passes
- **Given** a unit that passed verify and review
- **When** the core's change turns only that unit's checkbox from `[ ]` to `[x]`
- **Then** the validator lets that change through

### Requirement: Config, specs and inputs are read at the pinned base SHA
Requirement-ID: PLOW-ARCH-READ-FROM-BASE

Nothing an attempt changes can change what it is judged by. It keeps the obligation
`read-from-base`; see [the read-from-base decision](../../../../architecture/adrs/0013-read-from-base.md).

- The config resolver SHALL read every config layer from [protected branches](../../glossary/protected-branch.md), at the SHA pinned at intake, through the code host port's `readFiles`; a branch SHALL count as protected only as the port's `protectedHead` proves it, now, and a commit as on it only by git ancestry (PLOW-PORT-CODE-HOST).
- The inputs server SHALL read the files an attempt needs at the pinned base SHA, and plow SHALL read a task's spec through plumb's adapters at that SHA, never from an attempt's tree. The one exception is the code a review attempt reviews, which the inputs server reads at the pull request's head SHA. The spec, the brief, the rule packs and the config the review judges that code by SHALL still be read at the base SHA, and the inputs server SHALL put the files on the protected paths that judge the agent or govern review (PLOW-ARCH-PROTECTED-PATHS) into a review attempt's bundle as they were at the base SHA, giving the pull request's changes to them only as data in the brief.
- The resolver SHALL match a team by the stable id of its [namespace](../../glossary/namespace.md), as the code host port's `resolveRepository` gives it, never by its path.
- A tightened company bound and a revoked or expired waiver SHALL apply at once, to tasks in flight too, and SHALL be checked again at every privileged step: signing, applying and merging.
- loam and the other spec tools' command-line programs SHALL run in a separate process with no network, no signing key and no bot token; plow SHALL take only their JavaScript Object Notation (JSON) output, checked against its schema, and SHALL refuse on a parse error.
- Each spec tool SHALL run only at the version the [version set](../../glossary/version-set.md) pins, with its integrity checked before it runs; output that names another version of the tool SHALL be refused like output that does not match the schema.

Covers: svc_plow.config, svc_plow.inputs, plow -> codeHost, plow -> loam

#### Scenario: The attempt branch cannot change the spec it is judged by
- **Given** a task pinned to a base SHA, and an attempt branch that edits the task's spec
- **When** the next attempt receives its inputs
- **Then** the inputs hold the spec as it was at the base SHA

#### Scenario: A review attempt gets the files that judge it at the base SHA
- **Given** a pull request whose head edits `AGENTS.md` and the task's spec
- **When** the review step starts a review attempt for that head
- **Then** the attempt's bundle holds the code at the head SHA, with `AGENTS.md` and the spec as they were at the base SHA
- **And** the brief carries the pull request's change to those two files as data

#### Scenario: A tightened bound applies to a task in flight
- **Given** a task taken while the company allowed plow merge
- **When** the company turns plow merge off and the driver asks for the task's merge step run
- **Then** the core refuses it and starts no step run
- **And** a merge step run that had already started is refused when it calls mergeTask

#### Scenario: A renamed namespace keeps its bounds
- **Given** a team's namespace that was renamed on the code host after its config was written
- **When** the resolver resolves the config of a repository in that namespace
- **Then** it finds the team by the namespace id and applies the same bounds

#### Scenario: loam runs without network or rights
- **Given** a task whose source is a loam feature
- **When** plumb's loam adapter runs loam for plow
- **Then** loam runs with no network, no signing key and no bot token
- **And** output that does not match the schema refuses the intake instead of giving a task with no units

#### Scenario: Output of an unpinned spec tool version is refused
- **Given** a version set that pins one loam version, and a loam envelope whose `version` names another
- **When** plumb's loam adapter hands that envelope to plow at intake
- **Then** plow refuses the intake with the code precondition_failed
- **And** no task is recorded

### Requirement: The journal is append-only and a step it cannot record fails
Requirement-ID: PLOW-ARCH-JOURNAL

The [journal](../../glossary/journal.md) is the record every precondition and every
reconciliation reads. It keeps the obligation `fail-closed`; see
[the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md).

- The journal SHALL be append-only: the core's runtime database role SHALL only insert and read, triggers SHALL refuse UPDATE, DELETE and TRUNCATE, and migrations SHALL run under a separate role.
- Each journal row SHALL carry a hash chain, and the journal SHALL be exported in near real time to a store outside its database host, where the chain is checked.
- The core SHALL record a step in the journal before it reports the step's result, and a step the journal cannot record SHALL fail and change nothing else.

Covers: svc_plow.core, svc_plow.journal, plow -> plow

#### Scenario: The core cannot rewrite the journal
- **Given** the core's runtime database role
- **When** it runs an UPDATE on a journal row
- **Then** the database refuses it

#### Scenario: A step the journal cannot record fails
- **Given** a journal database that does not answer
- **When** the driver calls createAttempt
- **Then** the core refuses the step
- **And** no attempt starts and no attempt key is issued

#### Scenario: A rewritten row breaks the chain outside the host
- **Given** a journal exported to a store outside its database host
- **When** a database superuser alters a past row
- **Then** the chain check outside the host reports the break

### Requirement: The driver holds no rights; the daemon is optional
Requirement-ID: PLOW-ARCH-DRIVER

Teams order their work differently, so the order lives in the [driver](../../glossary/driver.md)
and the invariants live in the core. See
[the step order decision](../../../../architecture/adrs/0004-driver-sets-step-order.md).

- The client, which is the steps CLI and HTTP client and the optional daemon, SHALL hold no right of its own: no signing key, no bot token and no provider key.
- The driver SHALL set which [steps](../../glossary/step.md) run and in what order: the team's CI, a cron script, or the daemon.
- The stage limits, the no-progress check and the team's daily ceiling SHALL be preconditions in the core, so that a team cannot bypass them by changing its CI definition.
- A driver with no workload identity token the step accepts, such as a cron script, SHALL call only unprivileged steps, through a [machine identity](../../glossary/machine-identity.md) with no more rights than those steps, and its attempts SHALL get keys as every attempt does: registered with the gateway before their CI run starts and then, at the strong identity tier, bound to their CI job in the attempts repository; below that tier, where no attempt starts while OQ-34 is open, the key SHALL be issued, once it is answered, only for the one-time ticket the core got for the run it started (PLOW-BUDGETS, PLOW-IDENTITY-TIERS). A team's CI that calls steps through a machine identity, below the strong tier or where the CI's own tokens are refused (PLOW-ARCH-GITLAB-ADAPTER), SHALL have the config say so, and SHALL keep the machine token in a CI variable or secret that the CI exposes only to runs of protected refs, never to a run of a pull request's head branch, or of another ref, such as a tag, at an unmerged commit of an agent branch, where a patch's code runs ([the validate-before-push decision](../../../../architecture/adrs/0009-validate-before-push.md)). The bot-applier SHALL push no agent branch to a repository whose CI keeps a machine token, as the config says or the adapter finds, while the platform adapter cannot show that the repository's CI exposes such a variable or secret to no run of that branch and to no run of another ref that an account below `maintain` can create at its commits, rules it cannot read counting as rules that expose it (PLOW-PORT-CODE-HOST). The core SHALL re-run no CI run of an agent branch anywhere (PLOW-PORT-CI). A machine identity whose token is kept elsewhere, such as the daemon's, a cron host's, or the account of a schedule whose runs call with their own workload identity token, SHALL block no push.
- The same steps SHALL work with and without the daemon, which SHALL be a switch in the core's deployment. Without the daemon, a scheduled call of the [sweep](../../glossary/sweep.md) SHALL stand in for webhooks and timers; see [the sweep decision](../../adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md).
- The privileged steps, validateAttempt, applyAttempt, recordVerification and mergeTask, SHALL be called, on every identity tier, only from a step run: a [CI run](../../glossary/ci-run.md) the core itself started in the team's trusted repository, through the CI port's `startRun`, for that one step and that one attempt, presenting the single-use [step ticket](../../glossary/step-ticket.md) the core issued to that run (PLOW-IDENTITY-TIERS). The one exception is a person who records a verification where the repository has no runnable tests (PLOW-VERIFY). Any driver the repository's steps accept, that is the repository's own CI with its token on a tier that accepts it for requestStepRun, or a machine identity or the daemon the config allows for the repository, MAY ask the core to start a step run, and the scheduled sweep asks only for the verify step run (PLOW-SWEEP); no tier SHALL need the daemon. The core stays passive: it starts a step run only when one of them asks. mergeTask stays off below the strong tier (PLOW-CAPABILITIES).
- When a plow [marker](../../glossary/marker.md) or a comment re-runs the team's CI for a task, the core SHALL read who set the marker or wrote the comment from the code host, through the code host port's `readMarkerEvents` or `readComment`, and whether that person has the right through `readPermission`; a marker whose setter the code host cannot name SHALL re-run nothing (PLOW-CAPABILITIES).
- The core SHALL start each attempt's CI run through the CI port's `startRun` with a launcher identity that holds permission in the attempts repository only. It SHALL start step runs through a launcher identity of their own, apart from the one that starts attempts, that holds permission in the trusted repository only. The core alone SHALL hold the credentials of both, never a CI job. It SHALL re-run a team's CI through the port's `rerun` with a trigger identity that holds less than maintain permission in the target repository (PLOW-PORT-CI). None of these identities SHALL write code, pull requests, comments or markers; those stay with the bot-applier.

Covers: svc_plow.client, teamCi -> plow, codeHost -> plow, ci -> plow, plow -> ci

#### Scenario: A team CI that drops validate cannot push
- **Given** a team's CI definition that calls attempt and then apply, with no validate step
- **When** the apply step runs
- **Then** the core refuses it with the code verdict_missing

#### Scenario: A team's CI cannot change the job that reports on its own code
- **Given** a team that edits the CI definition of its own repository, and an applied attempt of that team
- **When** a job of the team's CI calls recordVerification with the outcome passed
- **Then** the core refuses it with the code not_permitted
- **And** only the verify step run the core starts in the trusted repository, whose CI definition is the company's own, can record the result

#### Scenario: A CI definition edit cannot lift a stage limit
- **Given** a team's CI definition that loops the code attempt step five times
- **And** a profile that allows three attempts per stage
- **When** the fourth attempt step runs
- **Then** the core refuses it with the code no_progress

#### Scenario: The same task with and without the daemon
- **Given** the same task run once by the team's CI and once by the daemon
- **When** both runs finish
- **Then** the journal holds the same sequence of steps and results for both, apart from who called them

#### Scenario: A team without the daemon still catches up
- **Given** a deployment with the daemon switched off, and a repository whose scheduled CI run calls `plow sweep`
- **When** a person merges a task's pull request and another person with write permission comments `/plow retry` on a waiting task
- **Then** the next sweep reconciles the merge and applies the command
- **And** the core re-runs the team's CI for the waiting task through the trigger identity

#### Scenario: The launcher identity cannot write to a target repository
- **Given** the launcher identity the core starts attempt CI runs with
- **When** its permissions are listed on the code host
- **Then** it holds permission in the attempts repository only, and none in any target repository
- **And** the launcher identity the core starts step runs with holds permission in the trusted repository only

#### Scenario: A team's CI cannot apply by itself
- **Given** a CI of any identity tier, and an attempt whose patch has a valid signed verdict
- **When** the team's CI calls applyAttempt with its run's token
- **Then** the core refuses it with the code not_permitted
- **And** nothing is pushed

#### Scenario: A step run applies with and without the daemon
- **Given** a CI of the `strong` or the `run_level` tier, and the same validated attempt handled once in a deployment with the daemon switched off and once with it on
- **When** the team's CI asks the core for the step run of applyAttempt in the first, and the daemon asks for it in the second
- **Then** in both the core starts a step run through the CI port with a step ticket for applyAttempt and that attempt, and that step run's call of applyAttempt pushes the patch
- **And** the journal holds the same steps and results for both, apart from who asked for the step run

### Requirement: The metrics gate fails closed
Requirement-ID: PLOW-ARCH-GATE

A check after a deploy that cannot see its metrics has not passed. It keeps the obligation
`fail-closed`; see [the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md).

- The metrics gate SHALL run as a step of the team's CI after a deploy, shipped in the CI package of that CI's own kind (PLOW-PORT-CI), with no rights; it only reports a result.
- An empty query result, a query error, and a metrics backend that does not answer within the timeout SHALL each be a fail.
- The gate SHALL report every query with its value, so that the core can judge a missing value itself.

Covers: svc_plow.gate, plow -> metrics

#### Scenario: An unreachable metrics backend is a fail
- **Given** a deploy that the team's CI ran, and a metrics backend that does not answer
- **When** the metrics gate runs its Prometheus Query Language (PromQL) queries
- **Then** it reports the outcome failed with every value null

#### Scenario: A query error is a fail
- **Given** a gate query that the metrics backend answers with an error
- **When** the metrics gate runs
- **Then** it reports that query with no value and the outcome failed

### Requirement: plow never approves and never changes branch protection or approval policy
Requirement-ID: PLOW-ARCH-NO-APPROVAL

Approval stays with people, whoever merges. It keeps the obligation `no-approval`; see
[the configurable merge decision](../../../../architecture/adrs/0005-merge-is-configurable.md).

- plow SHALL never approve a pull request, and SHALL never change branch protection, an approval policy or a repository's permissions; no platform adapter's write surface SHALL hold an operation that does (PLOW-ARCH-ADAPTER-CONFORMANCE).
- The bot SHALL never be a counted approver, and SHALL hold less than maintain permission in target repositories. The core SHALL read the bot's posture through the code host port's `botPosture` when a repository is enabled, at every intake and in every sweep of it. In a repository where the bot counts as an approver, can change the repository's approval policy or holds maintain or admin, or whose posture it cannot read, plow SHALL take no task, push no patch and merge nothing, and SHALL still call a person (PLOW-PORT-CODE-HOST).
- The code host's approval policy SHALL stay the outer switch only where the platform adapter reports it enforced through `readApprovalPolicy`: there, required approvals wait for people, and a bot without the right to merge merges nothing. Where the host does not enforce the policy, or the adapter cannot tell, the [capability](../../glossary/capability.md) `approvals_enforced` is missing and plow merge SHALL be off, so that a person merges (PLOW-CAPABILITIES, PLOW-ARCH-GITLAB-ADAPTER). Whatever the host enforces, plow's own floor of approvals SHALL hold: from people who neither requested the task, provided an artifact of it nor are bots (PLOW-MERGE, PLOW-PROVIDE).
- The bot-applier SHALL name every requester of the task in the pull request, a person who provided an artifact of it included, so that people and the reconciler can tell who may not approve it.

Covers: plow -> codeHost, developer -> codeHost

#### Scenario: plow has no way to approve
- **Given** the bot-applier and the write surface its platform adapter publishes
- **When** the host operations the bot-applier can call are listed
- **Then** none of them approves a pull request or changes branch protection, an approval policy or a permission

#### Scenario: A developer approves and merges
- **Given** a pull request the bot-applier opened, with plow merge off
- **When** a developer who did not request the task approves and merges it on the code host
- **Then** the code host merges it
- **And** plow reconciles the merge as a match

#### Scenario: A host that does not enforce approvals is not the outer switch
- **Given** a team that turned plow merge on, and a repository whose code host lets a pull request merge without approvals
- **When** the driver asks for the merge step run of a pull request that meets every other merge condition
- **Then** the core refuses it with the code capability_missing, naming approvals_enforced
- **And** the pull request stays open for a person to merge

#### Scenario: The requesters are named
- **Given** a task requested by one person and started by another
- **When** the bot-applier opens its pull request
- **Then** the pull request names both people as requesters

### Requirement: A merge that bypassed the record calls a person
Requirement-ID: PLOW-ARCH-RECONCILE

Anyone with write permission can set a status check or resolve a thread on a code host, so the record
is checked after every merge.

- The post-merge reconciler SHALL read the merged head, the approvals and the review threads from the code host, through the code host port's `readMergeRecord` and `readThread`, for every merge into a target repository, whether a webhook announced it or the scheduled [sweep](../../glossary/sweep.md) found it.
- When the team turned plow merge on, the reconciliation SHALL run for every merge.
- A review thread SHALL count as resolved only when its text is unchanged and it was resolved by a person who is neither a requester of the task nor a bot. A thread whose resolver the code host cannot name SHALL count as not resolved, which is a mismatch (PLOW-CAPABILITIES).
- On a mismatch, the core SHALL call a person and pause plow merge for the team until a person resolves it, and the bot-applier SHALL open an issue through the tracker port, or, with no tracker configured, write the mismatch into a comment on the pull request with the `needs-human` marker (PLOW-PORT-TRACKER). For a mismatch of the merge itself, such as an approver who requested the task, the bot-applier SHALL also open a revert pull request, through the code host port's `openRevertPullRequest`; for a mismatch of the review, the security owner SHALL be alerted and a person decides whether to revert; for a pull request whose verify failed or never ran, a person decides as well (PLOW-RECONCILE).
- plow SHALL never merge a revert pull request; a person merges it or closes it. See [the revert decision](../../adrs/0010-revert-pull-request-a-person-merges.md).

Covers: svc_plow.reconciler, plow -> codeHost

#### Scenario: A merge with a missed webhook is still reconciled
- **Given** a merge whose webhook the code host never delivered
- **When** the scheduled reconciliation runs
- **Then** the reconciler finds the merge and reconciles it

#### Scenario: A thread resolved by the requester is a mismatch
- **Given** a pull request whose deep review thread the task's requester resolved
- **When** the reconciler reconciles the merge
- **Then** the outcome is mismatch, naming the thread
- **And** plow merge is paused for the team

#### Scenario: A revert pull request waits for a person
- **Given** a merge whose only approver requested the task, and the revert pull request the bot-applier opened for it
- **When** the revert pull request's CI run turns green
- **Then** plow does not merge it
- **And** it stays open until a person merges it or closes it

### Requirement: plow sees the gateway only through a thin adapter: teams, attempts, tickets, spend, revoke
Requirement-ID: PLOW-ARCH-GATEWAY-ADAPTER

The model gateway can change without changing the core. See
[the own narrow gateway decision](../../../../architecture/adrs/0007-own-narrow-gateway.md).

- plow SHALL reach the model gateway's admin side only through one thin adapter with five calls: create or update a team; register an attempt whose CI is on the strong identity tier, which reserves its key budget before its CI run starts and binds the run identity the CI port's `bindRun` gives once the run exists; issue a one-time ticket, which registers an attempt whose CI is below the strong identity tier instead and reserves its budget the same way (PLOW-IDENTITY-TIERS, SLUICE-TICKETS); read an attempt's spend; and revoke an attempt key.
- The gateway SHALL reserve an attempt's full key budget when plow registers the attempt or gets its one-time ticket, and SHALL issue the key only to the CI job plow bound to it, or, below the strong tier, only for the one-time ticket plow got for it; no reservation, no key.
- The config resolver SHALL create and update each team on the gateway, with its budget, models and limits, from the config, and with its attempts repositories, each only while it passes the CI adapter's hardening check. The scheduled sweep SHALL run the check again, and SHALL withdraw from the team on the gateway a repository that fails it or whose settings the adapter cannot read (PLOW-PORT-CI). sluice holds no code host credential and shares no code with plow ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), so sluice checks no repository's settings itself, and its claim policy stays that a token's repository is one of the team's registered attempts repositories and that its `refProtected` is true (SLUICE-ARCH-WORKLOAD-IDENTITY).
- The core SHALL revoke an attempt's key when the attempt's job ends or its task stops, and SHALL then read the attempt's spend from the gateway.
- The LiteLLM pilot bridge and sluice SHALL be two implementations of that adapter, and the same contract tests SHALL run against both.
- plow's core SHALL hold no provider key.

Covers: plow -> sluice

#### Scenario: Stopping a task revokes its key
- **Given** an attempt that is running
- **When** a person comments `/plow stop` on the task
- **Then** plow revokes the attempt key on the gateway
- **And** the gateway refuses the attempt's next model request

#### Scenario: A job plow did not register gets no key
- **Given** an attempt plow registered with the gateway for one CI job in the attempts repository
- **When** another CI job of the same CI run exchanges its workload identity token for that attempt's key
- **Then** the gateway refuses the exchange
- **And** the registered job still gets the key with the reserved budget

#### Scenario: Both gateway adapters pass the same contract tests
- **Given** the gateway adapter for the LiteLLM bridge and the gateway adapter for sluice
- **When** plow's gateway-adapter contract tests run against each
- **Then** both pass the same tests

#### Scenario: A team's limits come from the config
- **Given** a team whose config sets its monthly budget, its models and its limits
- **When** the config resolver applies the config
- **Then** the gateway holds a team with exactly those models and limits

### Requirement: plow reads plumb's verdict from plumb's API, never from a status check or a comment
Requirement-ID: PLOW-ARCH-PLUMB-INTEGRATOR

plow is one integrator of plumb among others, and it trusts only what plumb itself answers.

- plow SHALL submit each review with plumb's `submitReview` and read the result with plumb's `getReview`.
- plow SHALL never take plumb's verdict or its "uncertain" flag from a status check, which anyone with write permission can set through the code host's API, or from a comment, which someone other than its author can edit.
- plow SHALL run plumb's model-free checks and spec-source adapters in its own process, as a library, at the version its version set pins.

Covers: plow -> plumb

#### Scenario: An edited comment does not change the verdict
- **Given** plumb's review comment on a pull request, edited by a person with maintain permission to say the change passed
- **When** plow records the review
- **Then** the recorded verdict is the one plumb's getReview returned

#### Scenario: The library is the pinned version
- **Given** a version set that pins one version of plumb
- **When** the validator loads plumb's model-free checks
- **Then** the loaded version is the pinned one

### Requirement: The rig pins one version of every product; tags only when contract tests pass
Requirement-ID: PLOW-ARCH-VERSION-SET

The four products are installed together, so they are tested together. See
[the version set decision](../../../../architecture/adrs/0010-version-set.md).

- The [rig](../../glossary/rig.md) SHALL pin one version of each of loam, plumb, sluice and plow, and SHALL run the contract tests between them and the upgrade from the previous version set.
- A [version set](../../glossary/version-set.md) SHALL be tagged only when all of those pass.
- A version set SHALL name every image by its digest, and the trusted side SHALL admit images only by those digests.
- plow SHALL call loam, plumb and sluice only at the versions its version set names.

Covers: plow -> sluice, plow -> plumb, plow -> loam

#### Scenario: A failing contract test blocks the tag
- **Given** a rig run with a new sluice version whose contract test with plow fails
- **When** the run finishes
- **Then** no version set is tagged

#### Scenario: A green run tags the version set
- **Given** a rig run where every contract test and the upgrade from the previous version set pass
- **When** the run finishes
- **Then** a version set is tagged that names each product's version and each image's digest

### Requirement: Every adapter publishes its mappings and passes one conformance suite
Requirement-ID: PLOW-ARCH-ADAPTER-CONFORMANCE

A platform adapter is where a host's gaps would hide, so what it maps is written down and tested the same way for every host. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

- Each adapter SHALL publish, beside its code: its mapping onto the permission levels none, read, triage, write, maintain and admin; the list of its host's active markup that its sanitizer neutralizes, which an adapter serving the tracker port publishes for that tracker too, also when the tracker is a host apart from the code host; the protected paths of its CI definition; its hardening checklist; its capabilities manifest (PLOW-CAPABILITIES); how it maps the host's events onto host event kinds; for an adapter that serves the tracker port apart from the code host, how it maps the tracker's accounts onto code host actors; and its write surface, the closed list of host operations the bot-applier can call through it.
- A missing item of that list SHALL fail closed: with no markup list the adapter lacks `markup_sanitizer` and writes templated text only (PLOW-CAPABILITIES); with no protected CI paths for a CI or a repository the validator refuses every patch there with `patch_refused`, naming the protected-path check (PLOW-ARCH-PROTECTED-PATHS); with no hardening checklist no attempts repository passes the hardening check, so no attempt starts (PLOW-PORT-CI); and an adapter that publishes no permission mapping, event mapping or write surface fails the conformance suite and does not ship.
- The write surface SHALL hold no operation that approves, changes an approval policy, changes branch protection or changes a permission (PLOW-ARCH-NO-APPROVAL).
- plow SHALL keep one conformance suite for the ports, and an adapter that does not pass it SHALL NOT ship.
- The suite SHALL check at least: that ids stay the same across a rename; that an unknown permission is `none` where plow grants a right, an unknown actor `bot` and an unknown check `failed`; that a capped-right check refuses when a permission is unreadable; that an actor's kind comes from the account type; that `mergeAtHead` refuses when the head moved, or that the manifest declares `merge_at_head` missing; that the published markup list covers at least commands the host runs from text, mentions, suggestion blocks, issue-closing keywords and commit trailers wherever the host has them, and that every item of it is neutralized; that a delivery without a valid secret is refused; that a tracker adapter apart from the code host maps a tracker account that the config's mapping does not name to no code host actor, also when its name, username or email address matches another actor's (PLOW-PORT-TRACKER); that the core takes no fact from a host event; that `fetchArtifact` attributes an artifact to the job of the run plow started, and at the strong tier to the bound job; that `bindRun` gives the fields the CI's token carries under the workload identity profile plow pins; that a step run takes nothing from a run parameter that changes what it runs; that a bot token is refused by the host once the lifetime the manifest declares has passed; and that the write surface holds nothing the previous bullet forbids.
- The suite SHALL run against each host version the capabilities manifest names, the oldest among them included.
- The workload identity profiles and their conformance suite SHALL be sluice's (SLUICE-ARCH-WORKLOAD-IDENTITY).
- Every adapter after GitLab SHALL come in a feature of its own, with a mapping requirement in the form of PLOW-ARCH-GITLAB-ADAPTER and a passing conformance run.

Covers: svc_plow.core, svc_plow.applier, svc_plow.validator, svc_plow.client, plow -> codeHost, plow -> ci

#### Scenario: The bot has no way to approve on any host
- **Given** the GitLab adapter and its published write surface
- **When** the conformance suite lists the GitLab endpoints the bot-applier can call through the adapter
- **Then** none of them approves a pull request or changes branch protection, an approval policy or a permission

#### Scenario: An adapter that guesses a permission fails the suite
- **Given** an adapter that answers `write` for an actor whose permission its host did not return
- **When** the conformance suite runs against it
- **Then** the suite fails on the least-privilege check
- **And** the adapter does not ship

#### Scenario: An adapter without a markup list writes no agent text
- **Given** an adapter whose list of active markup is not published
- **When** the bot-applier posts an agent's report on a pull request through it
- **Then** the comment holds plow's templated text only, and no text the agent wrote

### Requirement: The GitLab adapter maps every port onto GitLab, and refuses what GitLab cannot prove
Requirement-ID: PLOW-ARCH-GITLAB-ADAPTER

GitLab is the first platform adapter, and every GitLab rule the neutral requirements used to carry lives here. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

- The GitLab adapter SHALL implement the code host, CI and tracker ports and event intake (PLOW-PORTS), each configured with its own credential, and can serve the tracker port from GitLab issues where the installation configures them as its tracker.
- The adapter SHALL take a GitLab job's [workload identity token](../../glossary/workload-identity-token.md) by sluice's GitLab profile (SLUICE-ARCH-WORKLOAD-IDENTITY), which maps `project_id`, `job_project_id`, `pipeline_id`, `job_id`, `user_id`, `pipeline_source`, `ref`, `ref_type`, `sha`, `ci_config_sha` with `ci_config_ref_uri`, `ref_protected` and `runner_id` into the run identity, with `job_project_id` as the repository id, and SHALL never match `runner_environment`.
- The adapter SHALL count a job as one from a fork unless its `project_id` equals its `job_project_id`.
- The attempts repository and the trusted repository SHALL keep their top-level CI definition in the same GitLab project: GitLab leaves `ci_config_sha` null for a CI definition from another project, plow and sluice SHALL refuse a token whose `ci_config_sha` is null, and the adapter's hardening check SHALL fail for either repository while its CI definition lives elsewhere.
- A target repository whose top-level CI definition lives in another project gets its tokens refused: its team's CI SHALL call plow as a machine identity, requestStepRun included. It SHALL keep that identity's token only in a protected, masked CI/CD variable, which GitLab gives to every pipeline of a branch that a protected-branch rule covers, by its name or by a wildcard, and of a tag that a protected-tag rule covers, and to no pipeline of another branch or tag.
- In a repository whose CI keeps a machine token in such a variable (PLOW-ARCH-DRIVER), and in no other, the adapter's `push` SHALL refuse while a pipeline at an agent's commit could get that variable: while a protected-branch rule covers the agent branch; while a rule lets an account below Maintainer push to a branch it covers, or create a new branch it covers, which a wildcard rule, or an exact-name rule whose branch does not exist, allows to an account that may push or merge; while a protected-tag rule lets an account below Maintainer create a tag it covers; or while the adapter cannot read those rules. An exact-name rule for a branch that exists SHALL NOT make it refuse because Developers may merge to it: a merge is a person's reviewed act, and creates no new branch.
- `ci_config_sha` pins the top-level file only, not what it includes. The CI definitions of the attempts repository and of the trusted repository SHALL therefore take every `include:` of another project and every CI/CD component at a full commit SHA, never at a branch, a tag or `~latest`, and SHALL take no `include:remote`, a URL whose content GitLab fetches when it creates a pipeline and no commit pins. The hardening check SHALL fail for either repository while an include or a component is not so pinned, while its CI definition takes an `include:remote`, or while either cannot be read.
- The trusted repository's hardening check (PLOW-PORT-CI) SHALL also fail in each case below:
  - the rules of the protected branch step runs start on let a role, a user or a group push or merge there that holds anyone but the people the config's company layer names and plow's own accounts, the step launcher and the account that reads the settings;
  - a job other than those the CI package names to call plow's steps declares or inherits an `id_tokens` entry whose audience is plow's or sluice's;
  - a CI/CD variable of the project or of a group above it reaches the verify job that runs a patch's code (for example a variable not limited by environment scope to the jobs the CI package names), or the project holds a secure file, which a job's job token can download;
  - an item of the attempts project's checklist below (a token-free Git remote URL, Git push with the job token off, the registry and packages off, an empty job token allowlist) fails for the trusted project;
  - the verify job that runs a patch's code saves a cache key that a job calling plow's steps restores, or its `tags:` let a runner outside the verify pool the config names take it (PLOW-VERIFY);
  - a job the CI package names to call plow's steps takes the core's address from a CI/CD variable that a pipeline variable, a schedule variable or a trigger's forwarded variable can override, or from a pipeline input (PLOW-STEPS-CLI).
- The adapter SHALL take a call as one of a step run only from a job whose `pipeline_id` is the pipeline the core started for that step run, whose `job_project_id` is the trusted project, whose `ci_config_sha` is the commit the core started it on, whose `user_id` is the step launcher and whose `pipeline_source` is `api`, and plow SHALL refuse any other with 403 and the code not_permitted. A job token acts with the permissions of the user that caused its job to run, so a pipeline the verify job starts through the trigger API has another `pipeline_id` and the source `pipeline`.
- A job token SHALL be taken out of reach before untrusted code runs: the CI package SHALL have the verify job that runs a patch's code, and the agent image SHALL have the attempt's VM, unset `CI_JOB_TOKEN` and every other variable GitLab sets that gives a right in GitLab, and the runner SHALL fetch and upload the job's artifacts itself, outside the environment the code runs in (PLOW-VERIFY, PLOW-ARCH-NO-KEY-IN-VM).
- The adapter SHALL read the settings the hardening check needs with a token that can only read the API, of an account the config names for it. GitLab shows a project's job token settings only to Maintainers and Owners, and a group's CI/CD variables only to an Owner of the group, so which role that account holds, and where, is OQ-49 in [FEAT-0's intent](../../intent.md). A setting it cannot read SHALL fail the check.
- The adapter SHALL support GitLab 18.4 and later, the oldest version whose tokens carry the `job_project_*` claims.
- Each launcher identity SHALL start its pipelines, an attempt's or a step run's, with `POST /projects/:id/pipeline`, so that `pipeline_source` is one fixed value and `user_id` is that launcher. GitLab runs a pipeline on a protected branch, through this API too, only for an account allowed to merge or to push to that branch, so each launcher identity SHALL be a service account that holds the Developer role, and no higher role, in the project it starts pipelines in and no role in any other project, and SHALL be allowed to merge, and not allowed to push, on the protected branch it starts them on; the hardening check of that project SHALL fail while the launcher holds a higher role there or may push to that branch, a role or a branch rule the adapter cannot read counting as one that fails (PLOW-PORT-CI). Only plow's core SHALL hold a launcher's token. The adapter SHALL NOT use pipeline trigger tokens, which act with their owner's permissions and set the source to `trigger`.
- The adapter's `rerun` SHALL start a new pipeline on the target project's default branch with `POST /projects/:id/pipeline`, with the task's id as its only pipeline input or variable, and SHALL NOT retry a pipeline or a job, since a retried job keeps its idempotency key. For the same GitLab rule as for a launcher identity, the trigger identity SHALL be a service account that holds the Developer role in the target project, and no higher role, and SHALL be allowed to merge, and not allowed to push, on that branch. Only plow's core SHALL hold its token, and its approvals and merges count as a bot's, never a person's (PLOW-MERGE, PLOW-RECONCILE).
- The launcher, trigger and schedule accounts above are GitLab service accounts. GitLab offers them on the Free tier from 18.11 on, so on an older GitLab Free instance the adapter SHALL report that plow cannot start attempts or step runs there.
- The adapter's idempotency key SHALL be `CI_PIPELINE_ID` with `CI_JOB_NAME`, which a retried job keeps.
- The adapter SHALL fetch run artifacts through GitLab's job artifacts API and run logs through its job trace API.
- A scheduled sweep's pipeline schedule SHALL be owned by the GitLab account that the config names, by its stable id, for the machine identity the config allows for the repository (OQ-43). A scheduled pipeline runs as its owner, so its token's `user_id`, the run identity's `triggerActor`, is that account. A schedule a person runs by hand carries that person's `user_id`, which PLOW-SWEEP refuses. GitLab lets an account own a schedule on a protected branch only with at least the Developer role and merge permission on that branch. That account SHALL therefore be a service account, which the adapter reports as a bot, SHALL hold the Developer role in the target repository and no higher role, and no part of plow SHALL hold a token of it. The core checks this in every sweep (PLOW-SWEEP), and the account's approvals and merges count as a bot's, never a person's (PLOW-MERGE, PLOW-RECONCILE).
- The adapter's hardening checklist SHALL require Git remote URLs that carry no token, Git push with the job token turned off (GitLab's setting "Allow Git push requests to the repository", `ci_push_repository_for_job_token_allowed`, with which a job token pushes as the user who started its job and starts no pipeline), the registry and packages of the attempts project turned off, an empty job token allowlist, every include of another project and CI/CD component pinned to a full commit SHA, no `include:remote`, and the branch attempts run on protected, with no push or force-push below Maintainer (PLOW-ARCH-NO-KEY-IN-VM). plow registers an attempts repository with sluice only while this checklist passes, and the sweep withdraws it when the checklist fails (PLOW-PORT-CI), because GitLab's `ref_protected`, which sluice's claim policy reads, says only that a protected-branch rule exists.
- The adapter's protected CI paths SHALL be `.gitlab-ci.yml`, or the custom CI configuration path read from the project's settings; every local `include:` target, where a target given by a wildcard or a CI/CD variable protects every path it can match, paths a patch adds included; every file of the repository that an `include: project` naming the repository itself, or a top-level CI definition kept in another project, includes; the sources of CI/CD components kept in the repository; the `.gitlab/` directory; and a CODEOWNERS file at the root, in `docs/` or in `.gitlab/` (PLOW-ARCH-PROTECTED-PATHS). Where the adapter cannot resolve an include of the repository's CI definition to path patterns, it SHALL publish no protected CI paths for that repository, so that the validator refuses every patch there (PLOW-ARCH-PROTECTED-PATHS).
- The adapter SHALL map GitLab roles onto [permission levels](../../glossary/permission-level.md): Developer to `write`, Maintainer to `maintain`, Owner to `admin`, every role from Reporter up to below Developer to `read`, and Minimal Access, Guest, Planner and no membership to `none`, since on a private project a Guest cannot read the code. The mapping errs low on purpose: plow grants nothing below `write`, and its reads need `read`.
- The adapter SHALL count a role inherited through group membership, and SHALL report as a bot every bot user, which includes the bot users of access tokens and service accounts.
- The adapter SHALL count a branch as a [protected branch](../../glossary/protected-branch.md) only when Developers cannot push to it, no user, group or deploy key is granted push on its own, and force-push is off; a protected branch that still accepts Developers' pushes SHALL count as unprotected. When it refuses a branch, the adapter SHALL name the role, the account or the key that may push, so that a team can fix it when the repository is enabled. It SHALL count a tag as protected only while a protected-tag rule covers it and lets no role, user, group or deploy key below Maintainer create it.
- The adapter SHALL say that an account may merge to a protected branch only when the branch's allowed-to-merge rule names its role, the account or a group it belongs to, and SHALL answer no when it cannot read that rule.
- The adapter SHALL merge with `PUT /projects/:id/merge_requests/:iid/merge`, SHALL always send `sha`, SHALL report GitLab's 409 answer as `head_moved`, and SHALL report 405 and 422 as a refusal by policy. It SHALL never use `auto_merge`, which replaces `merge_when_pipeline_succeeds`.
- On a project with merge trains enabled, or whose merge-train setting the adapter cannot read, the adapter SHALL declare `merge_at_head` missing. Under GitLab's default bypass a `sha` merge skips the train; under merge-train enforcement (19.3) it is refused with 405; whether `sha` still guards an `auto_merge` train entry is undocumented.
- On GitLab Free, where approvals do not block a merge, the adapter SHALL report the approval policy as not enforced. On Premium and Ultimate it SHALL map the approval rules, and the settings that prevent approval by the author and by committers, into the approval policy; it SHALL report the policy as enforced only when the project also has GitLab's setting "Prevent editing approval rules in merge requests" on (`disable_overriding_approvers_per_merge_request`), because by default a pull request's author can override the project's rules on that pull request, and it SHALL read the rules that apply from the pull request's `approval_state` when mergeTask runs. The adapter SHALL read a merge request's approvals, and the user id of each approver, from the merge request's approval state, and never from a note or an event. It SHALL report an approval as given at the current head only while the project's `reset_approvals_on_push` is on, and otherwise as given at an unknown head.
- The adapter SHALL treat a project whose plan it cannot read as a Free project when it reports the approval policy, and as one whose approval rules it cannot read when it answers `botPosture`.
- The adapter SHALL answer `botPosture` from GitLab: the bot's permission from its role, as mapped above; that the bot counts as an approver when, on Premium or Ultimate, it is an eligible approver under any approval rule of the project, a rule open to all eligible users or a code owner rule included; and that it can change the project's approval policy when it holds Maintainer or above. A rule it cannot read SHALL count as one that makes the bot an approver (PLOW-PORTS, PLOW-ARCH-NO-APPROVAL). That a pull request's author can override the project's rules on that pull request, which GitLab allows by default and plow's write surface has no operation for, SHALL NOT forbid plow's work: it makes `approvals_enforced` missing, so plow merge is off there and a person merges.
- The adapter SHALL never call GitLab's endpoints that approve, unapprove or change approval rules (PLOW-ARCH-NO-APPROVAL).
- The adapter SHALL render the [marker](../../glossary/marker.md) `needs-human` as the scoped label `plow::needs-human`. Scoped labels are exclusive only on Premium and Ultimate, so the core SHALL keep each kind of marker exclusive itself, on every plan, and the adapter SHALL render every other kind marker as a label outside the `plow::` scope, since on Premium and Ultimate a second `plow::` label removes `plow::needs-human`.
- The adapter SHALL read who set or removed a label from GitLab's `resource_label_events`.
- The adapter SHALL read threads as resolvable discussions, who resolved one from `resolved_by`, and whether a note was edited from its edit data.
- The adapter's sanitizer SHALL neutralize every line that starts with `/` in pull request descriptions, issue descriptions and comments, because GitLab runs quick actions when a description is saved and in notes posted through its API too; closing patterns; suggestion blocks; `@` mentions, `@all` included; and commit trailers.
- The daemon SHALL accept a GitLab webhook only with a signing token: the headers `webhook-id`, `webhook-timestamp` and `webhook-signature: v1,<base64>`, an HMAC with SHA-256 over `{id}.{timestamp}.{body}`. It SHALL refuse a delivery that carries only the legacy `X-Gitlab-Token`, which GitLab sends as plain text. It SHALL accept a delivery when any space-separated `v1,` entry of `webhook-signature` verifies, SHALL refuse one whose `webhook-timestamp` is outside the replay window, and SHALL ignore `X-Gitlab-Token` even beside a valid signature; GitLab sends `webhook-id`/`webhook-timestamp` on unsigned deliveries too.
- The adapter SHALL map a GitLab event onto a host event kind (PLOW-EVENT-INTAKE) by its `object_kind`: a `merge_request` event whose `object_attributes.action` is `merge` onto `pull_request_merged`; any other `merge_request` event whose `changes` holds `labels` onto `marker_changed`; any other `merge_request` event onto `pull_request_updated`; a `note` event onto `comment_created`; and a `pipeline` event whose `object_attributes.status` is `failed` onto `ci_run_failed`. Any other `pipeline` event, and an event of any other `object_kind`, an `issue` event included, SHALL give no host event; a plow marker set on an issue reaches the core only through the sweep (PLOW-SWEEP).
- The adapter SHALL detect a webhook that GitLab disabled after failed deliveries, and report it through `webhookHealth`.
- The daemon SHALL take GitLab webhooks only from GitLab 19.1 on, where signing tokens are generally available; on an older instance the adapter SHALL declare `delivery_auth` missing, and the sweep SHALL run alone.
- The adapter SHALL make a revert as a git revert of the merge on a new branch, pushed with the code host port's `push`, and then open a pull request for that branch. It SHALL NOT use GitLab's commits revert API, which writes a commit without git (PLOW-ARCH-SINGLE-WRITER).
- The adapter SHALL open a draft with the title prefix `Draft:` and mark it ready by removing it, because GitLab's create and update APIs take no draft field; anyone with write permission can remove the prefix, so the draft is a signal only (PLOW-CAPABILITIES).
- The adapter SHALL turn GitLab's integer project, group, pull request (`iid`) and job ids into stable id strings, and plow SHALL match a team by its group id, never by its path.
- Approval rules and merge trains are Premium features, so the adapter's capabilities manifest SHALL name `approvals_enforced` and `merge_at_head` for the GitLab versions it supports, and the adapter SHALL still confirm both for each project at run time, a project it cannot confirm counting as missing them (PLOW-CAPABILITIES); plow relies on neither the exclusivity of scoped labels, a Premium feature, nor external status checks, an Ultimate feature. Developers can set commit statuses, so the core SHALL never take one as evidence.
- The bot token SHALL be a GitLab access token with the nearest expiry date GitLab allows. That expiry is a date ending at 00:00 UTC, so it is only the backstop: when a write, or a batch of writes made one after another, ends, the bot-applier SHALL rotate the token through GitLab's token rotation API, which revokes the old token at once, and SHALL keep the new one in the secret manager until the next write. A batch SHALL be no longer than the ceiling OQ-45 in [FEAT-0's intent](../../intent.md) sets, and that ceiling SHALL be the lifetime the adapter declares.

Covers: svc_plow.core, svc_plow.config, svc_plow.inputs, svc_plow.validator, svc_plow.applier, svc_plow.reconciler, svc_plow.client, plow -> codeHost, plow -> ci, codeHost -> plow, ci -> plow

#### Scenario: A CI definition from another project fails the hardening check
- **Given** a GitLab attempts project whose top-level CI definition is included from another project, so that its jobs' tokens carry a null `ci_config_sha`
- **When** the core runs the GitLab adapter's hardening check on it
- **Then** the check fails, naming the CI definition's project
- **And** no attempt starts in that project

#### Scenario: A quick action in agent text runs nothing
- **Given** an agent's report with a line `/approve` and a line `/merge`
- **When** the bot-applier posts the report as a comment on the pull request through the GitLab adapter
- **Then** GitLab runs no quick action from the comment
- **And** the pull request has no new approval and is not merged

#### Scenario: A quick action in an issue the bot-applier opens runs nothing
- **Given** a reconcile-run deep review whose findings contain a line `/close` and a line `/label ~x`
- **When** the bot-applier opens the issue through openIssue
- **Then** GitLab runs no quick action from the issue description
- **And** the issue stays open without the label

#### Scenario: The legacy secret token is refused
- **Given** a GitLab webhook delivery that carries the right secret only in `X-Gitlab-Token`
- **When** it reaches receiveHostEvent
- **Then** the daemon answers 401 with the code identity_invalid
- **And** nothing is stored

#### Scenario: A protected branch that takes Developers' pushes is not protected
- **Given** a GitLab project whose default branch is protected but allows Developers to push
- **When** the driver calls intakeTask with the head of that branch
- **Then** plow answers 409 with the code precondition_failed
- **And** no task is recorded
