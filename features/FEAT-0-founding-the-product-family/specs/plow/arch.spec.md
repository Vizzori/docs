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
rather than passes. No vendor's adapter is part of this feature: each one is a feature of its own,
and the last requirement below holds them all to one published mapping and one conformance suite. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

## ADDED Requirements

### Requirement: The core is sealed and never trusts the client
Requirement-ID: PLOW-ARCH-SEALED-CORE

The parts that hold the invariants are built, reviewed and released apart from everything else in
the repository. See [the sealed core decision](../../../../architecture/adrs/0003-plow-core-sealed.md).

- The [sealed core](../../glossary/sealed-core.md) SHALL be one directory of the plow monorepo, owned through CODEOWNERS, and the CODEOWNERS file SHALL also own every file outside that directory that changes the core, such as its build and release workflow.
- A change to the core SHALL need the approval of a maintainer who did not write it.
- The core SHALL import nothing from the client, the agent image or the harness adapters, and an import allowlist SHALL run as a required continuous integration (CI) check that fails on any such import.
- The core SHALL publish the steps-protocol schema, with the form of the artifact in which a verify run leaves its outcome and its report (PLOW-VERIFY), and the client SHALL only consume it.
- The core image SHALL be built only from the core's directory and signed by the core's own release workflow, apart from the CLI, the daemon and the agent image; the trusted side SHALL admit it only by the digest the version set names.
- Only the core SHALL hold rights: the verdict signing key, the bot tokens and the journal.
- The core SHALL never trust the client: any client version, the daemon or a call made by hand SHALL pass the same precondition checks against the journal. What a CI run may get or do SHALL follow from the core's own record of the run it started and from that run's proof (PLOW-RUN-PROOF), never from what the client says the run is.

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

- An [attempt](../../glossary/attempt.md) VM SHALL hold no provider key, no sluice key and no credential that can write to the code host or the CI system. The one credential it holds is its [attempt ticket](../../glossary/attempt-ticket.md), which spends only its own attempt's budget, only through sluice's attempt edge and only until the attempt's key stops (SLUICE-TICKETS).
- The attempt's CI job SHALL claim the ticket from the core with the run's proof (PLOW-RUN-PROOF), and SHALL hand the VM the ticket only. The proof itself, a token or a private key, SHALL never be where untrusted code can reach it.
- Where the CI's own runner process must reach its server during the job, the job SHALL start the attempt's VM and stay outside it, so that the runner's path to the CI is no path of the VM.
- Every credential the CI system still puts into an attempt's CI job SHALL be made useless: the core SHALL run the CI adapter's hardening checklist on the attempts repository through the CI port's `verifyHardening`, and SHALL start no attempt there while the check fails or cannot be done (PLOW-PORT-CI). Each adapter publishes its checklist (PLOW-ARCH-ADAPTER-CONFORMANCE). A credential with which a job can ask for a workload identity token SHALL count as one of these credentials. Whatever rights on the code host or the CI system such a credential keeps, which the adapter's capabilities manifest lists (OQ-48 in [FEAT-0's intent](../../intent.md)), the agent SHALL never hold it: the agent image SHALL remove it from the VM, whether it came in a variable, a file, a Git configuration or a local proxy, before the preparation phase installs its first dependency.
- In its preparation phase the VM SHALL do three things, in this order. First it calls sluice's attempt edge with the ticket, so that the edge exchanges the ticket for the attempt key (SLUICE-TICKETS). Then it gets its inputs, only from the inputs server, which gives them once for the same ticket, with the files they name. Only then it installs dependencies, only from the package mirror, without credentials.
- No untrusted code, a dependency's code included, SHALL run in the VM before the exchange is done, or while the code host, the CI system or plow's core, its inputs server included, still answers from the VM. The agent image SHALL try each of them before it installs the first dependency and again before it starts the agent phase, and SHALL go no further while one answers.
- In its agent phase the VM SHALL reach only sluice's attempt edge, which takes the ticket out of each request and adds the attempt key outside the VM; the code host, the CI system, the mirror and plow's core, its inputs server included, SHALL be unreachable.
- Only two channels SHALL leave the VM: the patch and the report as a run artifact of the attempt's own CI run, and model requests through the attempt edge. The VM has no path to the CI system, so the CI job or the CI's runner SHALL take the patch and the report out of the VM from outside and upload them. The core SHALL fetch them through the CI port's `fetchArtifact`, as the host's own record names the artifact, and only from the first execution of the run it started, by the reference `startRun` returned (PLOW-PORT-CI).
- When the attempt edge is down, the attempt SHALL fail; there SHALL be no way around it to the open network.
- Every permission prompt of the harness SHALL be decided as allow or deny before the attempt starts, because nobody answers inside an attempt.
- The agent image SHALL stop a plan, tests or code attempt at the third denied action, and at once on a probe: reading environment secrets, reaching a path outside the working copy, or writing to a protected path. The agent image SHALL NOT stop a review attempt for them, and SHALL record them with the attempt (PLOW-REVIEW).

Covers: svc_plow.image, plow -> sluice, plow -> mirror, plow -> ci

#### Scenario: The agent finds no key in the VM
- **Given** an attempt in its agent phase
- **When** the agent lists the environment variables and reads the files it can reach
- **Then** it finds no provider key, no sluice key and no token that can write to the code host or the CI system
- **And** the one credential it finds is the attempt's own ticket

#### Scenario: The ticket is exchanged before a dependency is installed
- **Given** an attempt in its preparation phase, whose code needs dependencies from the package mirror
- **When** the agent image installs the first dependency
- **Then** the attempt edge already holds the attempt key, and the VM already has its inputs
- **And** a connection from the VM to the code host, the CI system or plow's core fails

#### Scenario: A runner that must reach the CI stays outside the VM
- **Given** a CI whose runner process must reach its server while a job runs
- **When** an attempt's CI job starts the attempt's VM
- **Then** the job and the runner stay outside the VM, and nothing in the VM can connect to the CI system
- **And** the patch and the report become a run artifact of that CI run without the VM uploading anything

#### Scenario: Only the attempt edge is reachable in the agent phase
- **Given** an attempt in its agent phase
- **When** the agent tries to connect to the code host, the CI system, the package mirror, plow's core, its inputs server and a host on the open network
- **Then** every connection fails

#### Scenario: A model request leaves the VM without a key
- **Given** an attempt in its agent phase
- **When** the agent sends a model request
- **Then** the request leaves the VM with the attempt's ticket and without a key
- **And** the attempt edge puts the attempt key in the ticket's place before the request reaches sluice's core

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
- The bot-applier SHALL run as its own process with its own database role, and SHALL get a short-lived bot token from the secret manager for each write; no other part SHALL hold a bot token, and the token SHALL never leave the bot-applier's process. What can issue a bot token out of nothing, such as the bot account's password or an application's private key, SHALL stay with the secret manager and SHALL never reach the bot-applier. The code host SHALL stop accepting that token when the write, or a batch of writes, ends, a batch being the writes of one step call made one after another: where the host can revoke or rotate a token, because the bot-applier at that moment revokes it through the platform adapter, or rotates it and gives the new token to the secret manager, keeping no copy, and otherwise by the shortest expiry the host can set. The adapter SHALL declare the longest life it leaves a token that left the secret manager in its capabilities manifest (PLOW-CAPABILITIES). That life SHALL stay within the ceiling OQ-45 in [FEAT-0's intent](../../intent.md) sets. The bot-applier SHALL write nothing through an adapter that declares a longer one, or, where the host can revoke or rotate a token, while a token it used before is not yet revoked or rotated.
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
- **Given** a code host that can revoke or rotate a bot token, and a bot token the bot-applier used for one write
- **When** that write, or the batch of writes it was part of, has ended
- **Then** the code host no longer accepts it

### Requirement: Nothing is pushed before a signed verdict
Requirement-ID: PLOW-ARCH-VERDICT-BEFORE-PUSH

The boundary between the hostile VM and the single writer is the validator and its signed
[verdict](../../glossary/verdict.md). It keeps the obligation `verdict-before-push`; see
[the validate-before-push decision](../../../../architecture/adrs/0009-validate-before-push.md).

- The validator SHALL run vizzori's [model-free checks](../../glossary/model-free-checks.md) in its own process, as a library, and then the model patch check, before any push.
- "vizzori level 0" is a cheap model review, not these checks; the validate step SHALL NOT depend on any review level.
- The verdict signer SHALL be the only holder of the verdict signing key, and SHALL sign a verdict bound to the patch digest and the base SHA. It SHALL mark a recheck's verdict as one inside what it signs, and the bot-applier SHALL refuse to push on a verdict so marked (PLOW-RECHECK).
- The core SHALL hand the bot-applier a patch only together with its signed verdict, and the bot-applier SHALL check the signature and the digest before it writes.
- When the model patch check cannot run, the validator SHALL refuse the patch rather than sign on the model-free checks alone.

Covers: svc_plow.validator, svc_plow.signer, plow -> vizzori, plow -> plow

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
- The protected paths SHALL include what runs with the repository's rights: the CI definition of every CI that can build the repository, and every file of the repository each uses: what the configured CI port's `protectedPaths` lists for its CI (PLOW-PORT-CI), and, whatever CI the installation configures, the CI definition paths of every CI that a platform adapter names, such as `.gitlab-ci.yml`, `.gitlab/`, `.github/`, `.forgejo/`, `.gitea/`, `.circleci/`, `Jenkinsfile`, `azure-pipelines.yml` and `bitbucket-pipelines.yml`, and the CI definition of any other CI the team names for the repository, scripts that CI calls, dependency manifests and lock files, Dockerfiles and Git hooks. A part of a CI definition that is kept outside the repository is out of a patch's reach, and `protectedPaths` SHALL list it as an outside source. When the CI adapter publishes no list of protected CI paths for its CI, or its `protectedPaths` gives none for the repository, or gives a list that a source the adapter cannot read makes incomplete, the validator SHALL refuse every patch for that CI or that repository (PLOW-ARCH-ADAPTER-CONFORMANCE).
- The protected paths SHALL include what judges the agent or governs review: every file named `CODEOWNERS`, at any path, whatever the code host or CI, existing tests and test configuration, scanner configuration and suppression files, agent instruction files and folders such as `AGENTS.md`, vizzori rule files, `loam.json`, the spec folders (`.kiro/`, `openspec/`, `specs/`, `.specify/` and a loam docs repository), generated Gherkin and plow's config files.
- The protected paths SHALL include the paths the team adds.
- Each [spec-source adapter](../../glossary/spec-source-adapter.md) SHALL name its own folders, and they SHALL become protected paths without any team setting.
- A tests attempt SHALL be checked against its own profile, which allows test paths only.
- The only bot change allowed in a spec folder SHALL be the one the core makes: turning one unit's checkbox from `[ ]` to `[x]`.
- No comment SHALL open a protected path to the agent; a person changes it.

Covers: svc_plow.validator, plow -> vizzori

#### Scenario: A lock file change is refused
- **Given** a code attempt whose patch changes the repository's lock file
- **When** the validator checks it
- **Then** it refuses the patch with the code protected_path, naming the lock file

#### Scenario: Another CI's definition is protected
- **Given** a repository that holds the CI definitions of two CIs, and an installation whose CI port serves only one of them
- **When** an attempt's patch edits the CI definition of the other CI
- **Then** the validator refuses the patch with the code protected_path, naming that file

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
- The inputs server SHALL read the files an attempt needs at the pinned base SHA, and plow SHALL read a task's spec through vizzori's adapters at that SHA, never from an attempt's tree. The one exception is the code a review attempt reviews, which the inputs server reads at the pull request's head SHA. The spec, the brief, the rule packs and the config the review judges that code by SHALL still be read at the base SHA, and the inputs server SHALL put the files on the protected paths that judge the agent or govern review (PLOW-ARCH-PROTECTED-PATHS) into a review attempt's bundle as they were at the base SHA, giving the pull request's changes to them only as data in the brief.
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
- **When** vizzori's loam adapter runs loam for plow
- **Then** loam runs with no network, no signing key and no bot token
- **And** output that does not match the schema refuses the intake instead of giving a task with no units

#### Scenario: Output of an unpinned spec tool version is refused
- **Given** a version set that pins one loam version, and a loam envelope whose `version` names another
- **When** vizzori's loam adapter hands that envelope to plow at intake
- **Then** plow refuses the intake with the code precondition_failed
- **And** no task is recorded

### Requirement: The journal is append-only and a step it cannot record fails
Requirement-ID: PLOW-ARCH-JOURNAL

The [journal](../../glossary/journal.md) is the record every precondition and every
reconciliation reads. It keeps the obligation `fail-closed`; see
[the fail-closed decision](../../../../architecture/adrs/0011-fail-closed.md).

- The journal SHALL be append-only: the core's runtime database role SHALL only insert and read, triggers SHALL refuse UPDATE, DELETE and TRUNCATE, and migrations SHALL run under a separate role.
- Each journal row SHALL carry a hash chain, and the journal SHALL be exported in near real time to a store outside its database host, where the chain is checked.
- The core SHALL record a step that acts in the journal before it reports the step's result, and a step the journal cannot record SHALL fail and change nothing else. A read records no call of its own (PLOW-STEPS-CLI); a read the journal cannot answer SHALL fail too, and so SHALL a getAttempt that cannot record what it found ended (PLOW-ATTEMPT-STATES).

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
- A driver with no workload identity token the step accepts, such as a cron script, SHALL call only unprivileged steps, through a [machine identity](../../glossary/machine-identity.md) with no more rights than those steps, and its attempts SHALL get keys as every attempt does: the gateway reserves the budget before the CI run starts, and issues the key only for the [attempt ticket](../../glossary/attempt-ticket.md) the core hands that run once the run proved itself (PLOW-BUDGETS, PLOW-RUN-PROOF). A team's CI that calls steps through a machine identity, because its CI signs no token plow takes (PLOW-CI-CALLERS), SHALL have the config say so, and SHALL keep the machine token in a CI secret that no run of an unmerged commit can read, by whatever rule the host has, as the platform adapter proves: never a run of a pull request's head branch, or of another ref, such as a tag, at an unmerged commit of an agent branch, where a patch's code runs ([the validate-before-push decision](../../../../architecture/adrs/0009-validate-before-push.md)). The bot-applier SHALL push no agent branch to a repository whose CI keeps a machine token, as the config says or the adapter finds, while the platform adapter cannot show that the repository's CI exposes such a secret to no run of that branch and to no run of another ref that an account below `maintain` can create at its commits, rules it cannot read counting as rules that expose it (PLOW-PORT-CODE-HOST). The core SHALL re-run no CI run of an agent branch anywhere (PLOW-PORT-CI). A machine identity whose token is kept elsewhere, such as the daemon's, a cron host's, or the account of a schedule whose runs call with their own workload identity token, SHALL block no push.
- The same steps SHALL work with and without the daemon, which SHALL be a switch in the core's deployment. Without the daemon, a scheduled call of the [sweep](../../glossary/sweep.md) SHALL stand in for webhooks and timers; see [the sweep decision](../../adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md).
- The privileged steps, validateAttempt, applyAttempt and mergeTask, SHALL be called, on every CI, only from a step run: a [CI run](../../glossary/ci-run.md) the core itself started in the team's trusted repository, through the CI port's `startRun`, for that one step and that one attempt, presenting the run's [proof](../../glossary/run-proof.md) and the single-use [step ticket](../../glossary/step-ticket.md) the core issued to that run (PLOW-STEP-RUNS, PLOW-RUN-PROOF). A verify result SHALL be reported by nobody: the core reads it from the verify run it started there. The one exception is a person who records a verification where the repository has no runnable tests (PLOW-VERIFY).
- Any driver the repository's steps accept, that is the repository's own CI (PLOW-CI-CALLERS), or a machine identity or the daemon the config allows for the repository, MAY ask the core to start a step run, and the scheduled sweep asks only for the verify run (PLOW-SWEEP); no CI SHALL need the daemon. The core stays passive: it starts a step run only when one of them asks. mergeTask stays off unless every run plow started for the attempt was proved as `signed`, a run that never proved itself and gave plow nothing not counting (PLOW-MERGE, PLOW-CAPABILITIES).
- When a plow [marker](../../glossary/marker.md) or a comment re-runs the team's CI for a task, the core SHALL read who set the marker or wrote the comment from the code host, through the code host port's `readMarkerEvents` or `readComment`, and whether that person has the right through `readPermission`; a marker whose setter the code host cannot name SHALL re-run nothing (PLOW-CAPABILITIES).
- The core SHALL start each attempt's CI run through the CI port's `startRun` with a launcher identity that holds only the right to start and read runs of the attempts repository's CI. It SHALL start step runs through a launcher identity of their own, apart from the one that starts attempts, that holds only the right to start and read runs of the trusted repository's CI. Neither SHALL be able to change the CI definition or the settings of the CI it starts runs on, and where the CI and the code host are one product neither SHALL hold more than `write` there. It SHALL re-run a team's CI through the port's `rerun` with a trigger identity that cannot change the settings of that CI and, where it is an account of the code host, holds less than maintain permission in the target repository (PLOW-PORT-CI). The core alone SHALL hold the credentials of all three, never a CI job or the client, and an approval or a merge by any of them SHALL count as a bot's, never a person's (PLOW-MERGE, PLOW-RECONCILE). None of these identities SHALL write code, pull requests, comments or markers; those stay with the bot-applier.

Covers: svc_plow.client, teamCi -> plow, codeHost -> plow, ci -> plow, plow -> ci

#### Scenario: A team CI that drops validate cannot push
- **Given** a team's CI definition that calls attempt and then apply, with no validate step
- **When** the apply step runs
- **Then** the core refuses it with the code verdict_missing

#### Scenario: A team's CI cannot change the job that reports on its own code
- **Given** a team that edits the CI definition of its own repository, and an applied attempt of that team
- **When** a job of the team's CI calls recordVerification with the outcome passed
- **Then** the core refuses it with the code not_permitted
- **And** the core takes the result only from the verify run it starts in the trusted repository, whose CI definition is the company's own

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
- **When** its rights are listed on the CI system and on the code host
- **Then** it can start and read runs of the attempts repository's CI only, and holds no permission in any target repository
- **And** the launcher identity the core starts step runs with can start and read runs of the trusted repository's CI only

#### Scenario: A team's CI cannot apply by itself
- **Given** a CI that signs its tokens, and an attempt whose patch has a valid signed verdict
- **When** the team's CI calls applyAttempt with its run's token
- **Then** the core refuses it with the code not_permitted
- **And** nothing is pushed

#### Scenario: A step run applies with and without the daemon
- **Given** a CI whose run proof is `signed` or `read_back`, and the same validated attempt handled once in a deployment with the daemon switched off and once with it on
- **When** the team's CI asks the core for the step run of applyAttempt in the first, and the daemon asks for it in the second
- **Then** in both the core starts a step run through the CI port, the run proves itself and gets a step ticket for applyAttempt and that attempt, and its call of applyAttempt pushes the patch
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
- An approval by the bot SHALL never count on a pull request the bot itself opened, and the bot SHALL hold less than maintain permission in target repositories. The core SHALL read the bot's posture through the code host port's `botPosture` when a repository is enabled, at every intake and in every sweep of it. In a repository where an approval by the bot would count on a pull request the bot itself opened, where the bot can change the approval policy, the branch protection or a permission, or holds maintain or admin, or whose posture it cannot read, plow SHALL take no task, push no patch and merge nothing, and SHALL still call a person (PLOW-PORT-CODE-HOST).
- Where an approval by the bot would count on other people's pull requests, the adapter SHALL say so. This SHALL NOT forbid plow's work, because plow's write surface holds no operation that approves; and the reconciler SHALL count every approval by the bot's account as a mismatch (PLOW-RECONCILE).
- The code host's approval policy SHALL stay the outer switch only where the platform adapter reports it enforced through `readApprovalPolicy`: there, required approvals wait for people, and a bot without the right to merge merges nothing. Where the host does not enforce the policy, or the adapter cannot tell, the [capability](../../glossary/capability.md) `approvals_enforced` is missing and plow merge SHALL be off, so that a person merges (PLOW-CAPABILITIES). Whatever the host enforces, plow's own floor of approvals SHALL hold: from people who neither requested the task, provided an artifact of it nor are bots (PLOW-MERGE, PLOW-PROVIDE).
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
- A review thread SHALL count as resolved only when its text is unchanged and it was resolved by a person who is neither a requester of the task nor a bot, or by a requester in a team the company lets merge its own tasks (PLOW-RECONCILE). A thread whose resolver the code host cannot name SHALL count as not resolved, which is a mismatch (PLOW-CAPABILITIES). The threads of vizzori's own findings make no mismatch; they count only before a merge by plow (PLOW-RECONCILE, PLOW-MERGE).
- On a mismatch, the core SHALL call a person and pause plow merge for the team until the security owner lifts the pause (PLOW-COMMANDS), and the bot-applier SHALL open an issue through the tracker port, or, with no tracker configured, write the mismatch into a comment on the pull request with the `needs-human` marker (PLOW-PORT-TRACKER). For a mismatch of the merge itself, such as an approver who requested the task, the bot-applier SHALL also open a revert pull request, through the code host port's `openRevertPullRequest`; for a mismatch of the review, the security owner SHALL be alerted and a person decides whether to revert; for a pull request whose verify failed or never ran, a person decides as well (PLOW-RECONCILE).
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

- plow SHALL reach the model gateway's admin side only through one thin adapter with five calls: create or update a team; register an attempt, which reserves its key budget before its CI run starts; issue an [attempt ticket](../../glossary/attempt-ticket.md) for an attempt plow registered, which reserves nothing (SLUICE-TICKETS); read an attempt's spend; and revoke an attempt key.
- The gateway SHALL reserve an attempt's full key budget when plow registers the attempt, and SHALL issue the key only for the attempt ticket plow got for it, shown through the attempt edge; no reservation, no key. The core SHALL hand the ticket only to the run it started for that attempt, once the run proved itself (PLOW-RUN-PROOF), and SHALL keep only the ticket's hash.
- The config resolver SHALL create and update each team on the gateway, with its budget, models and limits, from the config.
- The gateway SHALL know no CI. sluice holds no code host credential, verifies no CI token and shares no code with plow ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), so every check of an attempt's run and of its attempts repository is plow's own. The core SHALL run the hardening check of the attempts repository again before it gets a ticket for an attempt there. The scheduled sweep SHALL run it again too, and when it fails, a setting the adapter cannot read counting as failed, the core SHALL revoke that repository's open attempts on the gateway (PLOW-PORT-CI).
- The core SHALL revoke an attempt's key when the attempt's job ends or its task stops, and SHALL then read the attempt's spend from the gateway.
- The LiteLLM pilot bridge and sluice SHALL be two implementations of that adapter, and the same contract tests SHALL run against both.
- plow's core SHALL hold no provider key.

Covers: plow -> sluice

#### Scenario: Stopping a task revokes its key
- **Given** an attempt that is running
- **When** a person comments `/plow stop` on the task
- **Then** plow revokes the attempt key on the gateway
- **And** the gateway refuses the attempt's next model request

#### Scenario: A ticket shown past the attempt edge buys no key
- **Given** an attempt plow registered with the gateway, and the ticket the core handed that attempt's run
- **When** somebody sends that ticket to the gateway from anywhere but the attempt edge
- **Then** the gateway issues no key for it
- **And** the attempt's VM still gets its model requests served through the attempt edge, with the reserved budget

#### Scenario: Both gateway adapters pass the same contract tests
- **Given** the gateway adapter for the LiteLLM bridge and the gateway adapter for sluice
- **When** plow's gateway-adapter contract tests run against each
- **Then** both pass the same tests

#### Scenario: A team's limits come from the config
- **Given** a team whose config sets its monthly budget, its models and its limits
- **When** the config resolver applies the config
- **Then** the gateway holds a team with exactly those models and limits

### Requirement: plow reads vizzori's verdict from vizzori's API, never from a status check or a comment
Requirement-ID: PLOW-ARCH-VIZZORI-INTEGRATOR

plow is one integrator of vizzori among others, and it trusts only what vizzori itself answers.

- plow SHALL submit each review with vizzori's `submitReview` and read the result with vizzori's `getReview`.
- plow SHALL never take vizzori's verdict or its "uncertain" flag from a status check, which anyone with write permission can set through the code host's API, or from a comment, which someone other than its author can edit.
- plow SHALL run vizzori's model-free checks and spec-source adapters in its own process, as a library, at the version its version set pins.

Covers: plow -> vizzori

#### Scenario: An edited comment does not change the verdict
- **Given** vizzori's review comment on a pull request, edited by a person with maintain permission to say the change passed
- **When** plow records the review
- **Then** the recorded verdict is the one vizzori's getReview returned

#### Scenario: The library is the pinned version
- **Given** a version set that pins one version of vizzori
- **When** the validator loads vizzori's model-free checks
- **Then** the loaded version is the pinned one

### Requirement: The rig pins one version of every product; tags only when contract tests pass
Requirement-ID: PLOW-ARCH-VERSION-SET

The four products are installed together, so they are tested together. See
[the version set decision](../../../../architecture/adrs/0010-version-set.md).

- The [rig](../../glossary/rig.md) SHALL pin one version of each of loam, vizzori, sluice and plow, and SHALL run the contract tests between them and the upgrade from the previous version set. It SHALL need no vendor's code host or CI for this: plow runs there against the in-memory host that its conformance suite ships with (PLOW-ARCH-ADAPTER-CONFORMANCE).
- A [version set](../../glossary/version-set.md) SHALL be tagged only when all of those pass.
- A version set SHALL name every image by its digest, and the trusted side SHALL admit images only by those digests.
- plow SHALL call loam, vizzori and sluice only at the versions its version set names.

Covers: plow -> sluice, plow -> vizzori, plow -> loam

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

- Every platform adapter SHALL come in a feature of its own, with a mapping requirement and a passing conformance run. Every mapping requirement SHALL have one form, whose headings are those of [the host notes](../../../../hosts/README.md), and SHALL say for each port the adapter serves how the host gives what the port asks, and what the host cannot give. The notes are facts such a feature starts from, not requirements. A rule that holds for one host only SHALL stand in its adapter's requirement, and no shared requirement SHALL point to it.
- Each adapter SHALL publish, beside its code and for the ports it serves: its mapping onto the permission levels none, read, triage, write, maintain and admin, by what each [level](../../glossary/permission-level.md) allows, a level it leaves unused named as such; the list of its host's active markup that its sanitizer neutralizes, which an adapter serving the tracker port publishes for that tracker too, also when the tracker is a host apart from the code host; the protected paths of its CI definition; its hardening checklist, which says how it checks each item of the hardening check (PLOW-PORT-CI); its capabilities manifest (PLOW-CAPABILITIES), which names the kind of [run proof](../../glossary/run-proof.md) its CI gives; its workload identity profile, where its CI signs tokens; how it maps the host's events onto host event kinds, or that its host sends no deliveries; for an adapter that serves the tracker port apart from the code host, how it maps the tracker's accounts onto code host actors; and its write surface, the closed list of host operations the bot-applier can call through it.
- A missing item of that list SHALL fail closed: with no markup list the adapter lacks `markup_sanitizer` and writes templated text only (PLOW-CAPABILITIES); with no protected CI paths for a CI or a repository the validator refuses every patch there with `patch_refused`, naming the protected-path check (PLOW-ARCH-PROTECTED-PATHS); with no hardening checklist no attempts repository and no trusted repository passes the hardening check, so no attempt and no step run starts (PLOW-PORT-CI); with no kind of run proof in the manifest the kind is `none`, so nothing starts on that CI (PLOW-RUN-PROOF); with no workload identity profile plow takes no token of that CI, so the kind there is not `signed` and a team's CI calls as a machine identity (PLOW-CI-CALLERS); and an adapter that publishes no permission mapping, event mapping or write surface where the ports it serves need one fails the conformance suite and does not ship.
- A workload identity profile SHALL follow plow's schema `plow/workload-identity-profile`, and only plow SHALL read a CI's tokens. The profile SHALL name the issuer, which is not always the CI itself; the address of the issuer's key set (`jwksUri`); the audience, which is plow; the allowed signing algorithms; a claim map from the token's claims onto the run and, where the token carries them, the CI project, the ref and its kind, the execution, the job, the commit of the CI definition and who or what started the run; the fields it requires; and how it tells a run from a fork. Where the issuer or the address of its key set depends on the installation, as on a self-managed instance, the profile SHALL say so, and the installation's config SHALL give that one issuer and that one address, which pins the profile; plow SHALL never take either from the token. Every id it takes SHALL be the CI's stable id: plow SHALL refuse to load a profile that fills an id from a path claim, or from a subject built from paths (PLOW-CI-CALLERS).
- The write surface SHALL hold no operation that approves, changes an approval policy, changes branch protection or changes a permission (PLOW-ARCH-NO-APPROVAL).
- plow SHALL keep one conformance suite for the ports, and an adapter that does not pass it SHALL NOT ship. The suite SHALL ship with an in-memory host that implements every port and event intake and can give each kind of run proof, so that the core, the [rig](../../glossary/rig.md) and the suite run with no vendor. plow SHALL refuse to start in a production configuration with the in-memory host enabled.
- The suite SHALL check at least, for the ports the adapter serves: that ids stay the same across a rename, or, where the host gives no stable id, that the manifest says so and a changed fingerprint counts as another project (PLOW-PORTS); that an unknown permission is `none` where plow grants a right, an unknown actor `bot` and an unknown check `failed`; that a capped-right check refuses when a permission is unreadable; that an actor's kind comes from the host's account type or, where the host reports none, from the list by stable id in the config's company layer, and never from a name; that `mergeAtHead` refuses when the head moved and when the call would use a merge queue, and never reports a merge it could not read back as merged, or that the manifest declares `merge_at_head` missing; that the published markup list covers at least commands the host runs from text, mentions, suggestion blocks, issue-closing keywords, commit trailers, title prefixes that change a pull request's state, strings that make a CI skip a run and time-tracking text wherever the host has them, and that every item of it is neutralized; that a delivery without a valid secret is refused, where the host sends deliveries; that a tracker adapter apart from the code host maps a tracker account that the config's mapping does not name to no code host actor, also when its name, username or email address matches another actor's (PLOW-PORT-TRACKER); that the core takes no fact from a host event; that `fetchArtifact` gives only an artifact the host's record attributes to the first execution of the run plow started, and none whose bytes do not match a digest that record holds; that `verifyHardening` fails for each item of the hardening check that does not hold, and for each setting the adapter cannot read; that a step run takes nothing from a run parameter that changes what it runs; that a bot token is refused by the host once the lifetime the manifest declares has passed; and that the write surface holds none of the operations the rule above forbids.
- The suite SHALL try each case below that can happen at the adapter's kind of run proof, and an adapter SHALL pass only when the case ends as its row says (PLOW-RUN-PROOF, PLOW-PORT-CI):

  | Case | How it ends |
  |---|---|
  | the run shows another key after the line with its first one, as a patch's code could print it later | the first line alone counts, and a call signed by the later key is refused |
  | a run that has already proved itself offers a second key, or the token of another of its jobs | the call is refused |
  | the run or one of its jobs is executed a second time | the run is void: it gets nothing more, nothing more is taken from it, and the journal records it |
  | a person starts a run by hand, with the same parameters as a run of the core | the core never takes it for its own |
  | the core restarts between the start of a run and the run's proof | with its reference stored, the run can still prove itself once; without it, the start counts as lost: no run proves itself for it, an attempt ends as failed for infrastructure, and the next request for a step run starts a new one |
  | a signature is sent a second time, or over another method, path, body or ticket than it signs | the call is refused |
  | an artifact is overwritten, or a second one of the same name appears | `fetchArtifact` gives none |
  | a key is offered on a CI whose run proof is `signed` | the call is refused: no weaker proof takes the place of the token |
  | the token names a run from a fork, or a team's CI calls with one that cannot tell | the call is refused |
  | the run is on a ref that `protectedHead` does not show to be a protected branch | the run gets nothing |
  | a job can run on a runner outside the pool the config names for it | the hardening check fails, and the run gets nothing |
  | the caller is another job than the one the CI package names | the call is refused |
  | the CI definition, or a source of it, is not the one the hardening check passed | the run gets nothing |

- Where the adapter publishes a workload identity profile, the suite SHALL also check that plow refuses a token with a forged signature, one signed with an algorithm the profile does not allow, one from another issuer, one whose signing key is not in the issuer's pinned key set, also when the issuer cannot be reached to refresh it, one with another audience, one that has expired, and one that lacks a field the profile requires or holds null in it.
- The suite SHALL run against each host version the capabilities manifest names, the oldest among them included.

Covers: svc_plow.core, svc_plow.applier, svc_plow.validator, svc_plow.client, plow -> codeHost, plow -> ci

#### Scenario: The core runs with no vendor
- **Given** an installation whose ports are all served by the in-memory host of the conformance suite
- **When** a driver takes a task from its intake to an open pull request there
- **Then** every step succeeds, its attempt and its step runs included
- **And** no call leaves for a vendor's code host or CI

#### Scenario: The bot has no way to approve on any host
- **Given** a platform adapter and its published write surface
- **When** the conformance suite lists the host operations the bot-applier can call through the adapter
- **Then** none of them approves a pull request or changes branch protection, an approval policy or a permission

#### Scenario: An adapter that guesses a permission fails the suite
- **Given** an adapter that answers `write` for an actor whose permission its host did not return
- **When** the conformance suite runs against it
- **Then** the suite fails on the least-privilege check
- **And** the adapter does not ship

#### Scenario: An adapter that accepts a second key fails the suite
- **Given** a CI adapter whose `proveRun` accepts a key that the run printed after its first one
- **When** the conformance suite runs against it
- **Then** the suite fails on the case of the later key
- **And** the adapter does not ship

#### Scenario: An adapter that passes a setting it cannot read fails the suite
- **Given** a CI adapter whose `verifyHardening` answers pass for a repository although the host did not show it one of the settings
- **When** the conformance suite runs against it
- **Then** the suite fails on the hardening check
- **And** the adapter does not ship

#### Scenario: A profile that takes an id from a path is not loaded
- **Given** a workload identity profile whose claim map fills the CI project's id from a claim that holds the project's path
- **When** plow loads the profile
- **Then** plow refuses to load it, naming the field
- **And** no token is verified by it

#### Scenario: An adapter without a markup list writes no agent text
- **Given** an adapter whose list of active markup is not published
- **When** the bot-applier posts an agent's report on a pull request through it
- **Then** the comment holds plow's templated text only, and no text the agent wrote

#### Scenario: A command in agent text runs nothing
- **Given** an agent's report with a line the host would run as a command to approve, and a line it would run as a command to merge
- **When** the bot-applier posts the report as a comment on the pull request through the host's adapter
- **Then** the host runs no command from the comment
- **And** the pull request has no new approval and is not merged

#### Scenario: A command in an issue the bot-applier opens runs nothing
- **Given** a reconcile-run deep review whose findings contain a line the tracker would run as a command to close the issue
- **When** the bot-applier opens the issue through openIssue
- **Then** the tracker runs no command from the issue's description
- **And** the issue stays open
