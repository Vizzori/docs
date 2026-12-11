# 15. One API over code hosts and CIs

Status: accepted
Date: 2026-12-11

## Context

plow was first written against one platform. A single `gitlab` element stood for the code host,
the continuous integration (CI) system and the issuer of CI job identities, and GitLab's words ran
through every contract: merge request, project, group, Developer and Maintainer, pipeline, job,
scoped label. Teams run plow in their own CI, and a team's CI is not always made by the vendor of
its code host: Jenkins, CircleCI and Azure Pipelines run against code hosts of other vendors.

Libraries that already drive several hosts through one interface, such as Renovate's platform
layer, go-scm, Danger and reviewdog, share a common core: read, open and update a pull request,
comment, set a status, read a file at a commit, open an issue. They diverge exactly where plow's
guarantees sit:

- **Merge at an expected head.** GitLab, GitHub, Gitea and Forgejo refuse a merge whose head moved,
  when the caller sends the head it expects. Several of those libraries send none; Bitbucket
  Cloud's merge API has no expected-head field, and for Azure DevOps none has been confirmed.
- **Required approvals.** On GitLab Free, and on Bitbucket Cloud without Premium, approvals do not
  block a merge.
- **Who did it.** Bitbucket Cloud pull requests have no labels, Azure DevOps tags record no actor,
  and who resolved a thread is not readable on every host.
- **Webhook authentication** ranges from a signature over the delivery id, a timestamp and the body
  to a shared token sent as plain text.
- **CI job identity.** Some tokens prove the exact job of a run and the commit of the CI definition
  it ran. Some prove only the run. Some identify only a service connection, or carry claims that a
  controller builds from build variables; a published advisory for the Jenkins plugin
  (CVE-2025-47884) showed that anyone who could configure a job could override them and forge
  another job's token.

A uniform API that smooths these gaps over, for example by merging without an expected head, passes
by default exactly where it cannot check, which [0011](0011-fail-closed.md) forbids. Two products
verify CI tokens, sluice's key broker and plow's core, and [0014](0014-dependency-direction.md)
rules out a shared contracts package between them.

Writing plow against GitLab alone also left claims that do not hold on GitLab itself. Approvals do
not block a merge on GitLab Free, so the host is not always the outer switch
([0005](0005-merge-is-configurable.md)). A GitLab access token's expiry is a date and it lapses at
00:00 UTC that day, so expiry alone cannot make a bot token short-lived
([0012](0012-single-writer.md)); rotating or revoking it through GitLab's API can. A trusted
project that takes its top-level CI definition from another project gets tokens whose
`ci_config_sha` is null, so the binding to the company's own CI definition that
[0004](0004-driver-sets-step-order.md) relies on cannot be made. A draft marked by a title prefix
can be undone by anyone with write permission, so it holds nothing back.

## Decision

plow is built from the start against three ports and one published profile. GitLab is the first
platform adapter; every other host is a later feature.

| Part | Credential it holds | What it answers for |
|---|---|---|
| Code host port (`codeHost`), over the [code host](../../features/FEAT-0-founding-the-product-family/glossary/code-host.md) | the bot-applier's write token and a read token | repositories and namespaces, files at a commit, pull requests, comments and threads, markers, approvals, permissions and actors, merges; the edge of the single writer ([0012](0012-single-writer.md)) and the source of every fact the core re-reads |
| CI port (`ci`), over the [CI system](../../features/FEAT-0-founding-the-product-family/glossary/ci-system.md) | the launcher identity, which starts attempt runs, a launcher identity of its own for step runs below the strong tier (OQ-42), and the trigger identity, which restarts a team's CI | runs, their artifacts and logs, the protected paths of the CI definition, the hardening of the attempts repository and of the trusted repository |
| Tracker port (`tracker`) | read access and the right to open an issue | issue snapshots, start signals and the issues plow opens |
| Event intake, a sub-part of the code host and CI adapters | webhook secrets | authenticating a delivery, dropping repeats, handing the core a pointer |
| Workload identity profile, a part and not a port | none; the issuer's key set is public | how one CI's token becomes a run identity, and which tier that CI reaches |

**Rules for every port.**

- One vendor's adapter may implement several ports; each port is still configured with its own
  credential. The GitLab adapter implements all three ports and event intake.
- **References are opaque.** A repository, a namespace, a pull request, a CI run, a comment or an
  actor is a value tagged with its adapter and the host's stable id; a pull request's is its
  repository's reference with the host's number for it there. It is never a path or a display
  name, which change on rename and which another account can take.
- **Evidence comes from the host.** Who wrote, who approved, which head was merged, which permission
  a person holds: the core reads it through a port, never from the caller or from an event.
- **Unknown is the answer that refuses.** An adapter that cannot read a value answers with the value
  under which the check refuses: permission `none` where a right is granted, `admin` where a right
  is capped (the bot's posture, the launcher and trigger identities, and the code host account of
  a machine identity), actor kind `bot`, check `failed`, counted approver true.
- **One writer.** Only the bot-applier calls the operations that write to a target repository, and
  that write surface is a closed list with no operation to approve, to change an approval policy or
  to change a permission ([0005](0005-merge-is-configurable.md)).
- **Read at the pinned base.** Config and inputs are read through the code host port at the commit
  pinned at intake ([0013](0013-read-from-base.md)).

**Event intake is low trust.** It authenticates a delivery over its raw body with the strongest
scheme the host offers, refuses a webhook that has no secret, applies a replay window only where
the timestamp is signed, drops a delivery whose id it has seen, and hands the core a host event: a
kind, a repository and a reference. The core uses no value of the payload as a fact; it re-reads
everything through the ports. Where a host offers no way to authenticate a delivery, the daemon is
off for it and the scheduled sweep runs alone; the sweep is authoritative either way (FEAT-0's
[decision 0011](../../features/FEAT-0-founding-the-product-family/adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)).

**The workload identity profile is published by sluice and pinned by plow.** sluice publishes the
schema `sluice/workload-identity-profile` and the profiles it supports; plow pins the version its
[version set](0010-version-set.md) names, as any consumer pins a producer's schema
([0014](0014-dependency-direction.md)). Each product verifies tokens itself. A profile names the
issuer, the address of its key set, the audiences, the allowed signing algorithms, a claim map into
a run identity, the fields it requires and its tier. The issuer is not always the CI: for Azure
Pipelines it is Microsoft Entra ID for current service connections (the older Azure DevOps issuer
is being retired), for Jenkins the controller. A token is accepted only when its signature verifies,
with an algorithm the profile allows, against the pinned issuer's key set, its issuer claim is that
issuer, its audience and expiry hold, and every required field is present and not null, as a stable
id and never a path.

**Identity tiers.** What a CI's token proves sets what it may do:

| Tier | What the token proves | What it may do |
|---|---|---|
| strong | the repository, the run, the exact job, who or what started the run, that the ref is protected, and the commit of the CI definition the job ran (on GitLab, with every include of another project and CI/CD component pinned to a commit, and no remote include: PLOW-ARCH-GITLAB-ADAPTER) | buy an attempt key, record a verify result, and call any step the caller's identity allows; plow merge may be turned on |
| run-level | the repository and the run, but not both the exact job and the commit of the CI definition | call intake, the sweep, the reads of a task and an attempt, the request for a step run and, from the step run the core started, the fetch of that run's step ticket only, whose authority is checked elsewhere (a start signal and a protected commit; what the hosts record, the sweep starting only verify runs; what the hosts record, as for the sweep; the step run's own ticket and the step's preconditions; the match to the run the core started); attempt keys go through the one-time ticket once the later feature that adds such a CI answers OQ-34, and until then no attempt starts there; validate, apply and verify are called only from a step run the core started, with a [step ticket](../../features/FEAT-0-founding-the-product-family/glossary/step-ticket.md); plow merge is off |
| ticket | no run: a service connection, or claims a controller builds | the token is not a run identity; attempt keys go through the [one-time ticket](../../features/FEAT-0-founding-the-product-family/glossary/one-time-ticket.md) the core gets from sluice for the run it started, once the later feature that adds such a CI answers OQ-34, and until then no attempt starts there; validate, apply and verify are taken only from a step run, as for run-level, once the later feature that adds such a CI decides with OQ-34 and OQ-42 how a step run there gets its step ticket, and until then no step run starts there; plow merge is off |

On what the CIs publish today, GitLab CI reaches strong when the attempts and trusted repositories
keep their top-level CI definition in the same project, take every include of another project
and CI/CD component at a full commit SHA, and take no remote file, which plow's hardening check proves
(PLOW-ARCH-GITLAB-ADAPTER). A GitHub Actions token carries no
protected-ref claim, and sluice holds no code host credential to prove the ref protected
([0014](0014-dependency-direction.md)), so the key broker counts its `refProtected` as false and its
attempts get keys only through one-time tickets; its tier is to be confirmed by its feature, and
plow may still prove such a ref through its code host port's `protectedHead` for its own checks.
Forgejo Actions and CircleCI would reach run-level once their features confirm the claims that tier
requires, the ref and a way to tell a fork among them; Azure Pipelines and Jenkins are ticket. A CI counts as
ticket until a later feature confirms its tier against the CI's own documentation. That holds today for Gitea Actions (tokens
unreleased, no job id) and Bitbucket Pipelines (claims not in official text).

**Capabilities fail closed.** Each platform adapter ships a capabilities manifest, by plow's schema
`plow/capabilities`, that says which
[capabilities](../../features/FEAT-0-founding-the-product-family/glossary/capability.md) it has.
The config resolver's invariant layer refuses to turn on a feature whose capability is missing, and
`plow config explain` names the capability. A capability found missing at run time, such as
approvals that a repository's plan does not enforce, refuses the step with the stable code
`capability_missing`. A capability the adapter cannot confirm counts as missing. This is
[0011](0011-fail-closed.md) applied to adapters. The main cases:

- plow merge needs a strong identity tier, a merge that the host refuses when the head moved, and
  approvals the host enforces. Without any of the three it is off, and a person merges.
- Label input needs a label history that records who set each label. Without it, plow renders its
  [markers](../../features/FEAT-0-founding-the-product-family/glossary/marker.md) as a pinned
  comment and a status, takes no label as input, and `/plow` comments take its place.
- A thread counts as in order only when the host says who resolved it. A thread whose resolver the
  host cannot name counts as not in order, a reconcile mismatch; a later adapter's feature may add
  a command for it.
- An adapter without a written list of its host's active markup writes templated text only, never
  text an agent wrote.
- With no tracker, the issue spec source is off, and plow reports a mismatch in a pull request
  comment with a marker.

**Vocabulary.** The neutral words are used everywhere, in prose and in contracts:
[pull request](../../features/FEAT-0-founding-the-product-family/glossary/pull-request.md)
(GitLab's merge request; never a change, which is what a spec source names),
[repository](../../features/FEAT-0-founding-the-product-family/glossary/repository.md),
[namespace](../../features/FEAT-0-founding-the-product-family/glossary/namespace.md), the
[permission levels](../../features/FEAT-0-founding-the-product-family/glossary/permission-level.md)
none, read, triage, write, maintain and admin,
[CI run](../../features/FEAT-0-founding-the-product-family/glossary/ci-run.md) and
[CI job](../../features/FEAT-0-founding-the-product-family/glossary/ci-job.md), run artifact and run
log, [workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md),
CI definition and CI package, head branch and base branch, comment, marker, approval policy and
counted approver, active markup, and
[machine](../../features/FEAT-0-founding-the-product-family/glossary/machine-identity.md), launcher
and trigger identity.
[Protected branch](../../features/FEAT-0-founding-the-product-family/glossary/protected-branch.md),
draft, approval and webhook keep their names, because every host has them; label names only a
host's rendering of a [marker](../../features/FEAT-0-founding-the-product-family/glossary/marker.md),
never a plow object; the one contract word that carries it, the capability `label_history`, is
about whether the host records who set or cleared its labels. Contract names
follow: `pullRequest`, `PullRequestRef`, `revertPullRequest`, `--pull-request`, `receiveHostEvent`
at `/v1/events/{adapter}`, `sweepRepository`, `attemptRepositories`.

**GitLab is the first adapter.** FEAT-0 specifies the ports, the capability mechanism and the GitLab
adapter. GitHub, Gitea and Forgejo, Bitbucket, Azure DevOps and Jenkins each come in a later
feature, with a mapping section of its own. Every adapter publishes its permission mapping, its
list of active markup, the protected paths of its CI definition, its hardening checklist, its
capabilities and its closed write surface, and passes plow's conformance suite before it ships.

## Consequences

- The model's `gitlab` element splits into a code host element (`codeHost`) and a CI element (`ci`),
  which stands for the CI and the issuer of its workload identity. A pairing such as Jenkins in
  front of another vendor's code host can now be drawn.
- Nothing is archived yet, so the family's decisions are edited in place, and this record says
  why. [0005](0005-merge-is-configurable.md) changes its decision: the host's enforcement of
  approvals becomes a capability, and without it plow merge is off, while the core keeps its own
  floor of approvals from people who neither requested the task nor are bots.
  [0004](0004-driver-sets-step-order.md) and FEAT-0's
  [decision 4](../../features/FEAT-0-founding-the-product-family/adrs/0004-attempts-registered-before-keys.md)
  change too: the identity a step trusts is set per adapter, by tier, and the trusted and attempts
  repositories hold their top-level CI definition themselves.
- At the strong tier validateAttempt and applyAttempt, the privileged steps that sign and push, take
  only a CI job whose token proves the job and its CI definition, since a machine identity calls
  only unprivileged steps ([0004](0004-driver-sets-step-order.md)); recordVerification takes only
  the isolated verify runner's job. Below the strong tier those three steps are called only from a
  step run: a CI run the core itself started through the CI port, presenting a single-use
  [step ticket](../../features/FEAT-0-founding-the-product-family/glossary/step-ticket.md) the core
  issued to that run for that one step and that attempt. Any driver, such as the team's CI, a
  machine identity or the daemon, may ask the core to start one, and the scheduled sweep asks
  only for the verify run, so
  the daemon stays optional on every tier,
  as FEAT-0's [decision 0011](../../features/FEAT-0-founding-the-product-family/adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)
  requires. Which repository and which identity start step runs is OQ-42 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md); until it is
  answered, the core starts them in the team's trusted repository, through a launcher identity of
  their own that holds permission there only, apart from the one that starts attempts.
- The bot token of [0012](0012-single-writer.md) is held to the life the adapter
  declares for it, by expiry or rotation. On GitLab the bot-applier rotates the access token
  through GitLab's rotate API at least daily, sets the nearest expiry date GitLab allows, and
  fetches it from the secret manager for each write, so a GitLab bot token lives up to a day; the
  ceiling on the lifetime an adapter declares is OQ-45 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md).
- A draft is a signal, not a control. The guarantee is that plow never merges a head that did not
  pass verify, and the reconciler flags a person's merge of one.
- A team on a host that lacks `merge_at_head` or `approvals_enforced` still gets attempts,
  validation and review, and a person merges; without `run_reference` no attempt starts on that
  CI, and below the strong tier no step run either; without `job_artifact` no attempt starts on
  that CI. On the run-level tier, validation through step runs, which run the CI definition at the
  commit the core started them at, as the CI port requires every adapter to prove, and plumb's
  review work as
  designed here, and a person merges, but attempts, deep reviews included, wait for the later
  feature that adds such a CI to answer OQ-34 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md): how the one-time
  ticket reaches the attempt edge without passing through the attempt's VM or the CI's own
  variables, and which credential the VM shows plow's inputs server. On the ticket tier validation
  waits for that feature too. A refusal names the capability that is missing, rather than passing.
- On GitLab, event intake needs the signing token, which is generally available from GitLab 19.1;
  on older instances the daemon is off and the sweep runs alone. The oldest GitLab plow supports is
  18.4.
- Each new adapter costs a feature and a conformance run. The workload identity profile is the most
  security-critical part and has a conformance suite of its own in sluice.
- To be confirmed: whether GitLab's `sha` still guards a merge that `auto_merge` puts on a merge
  train (until it is, the GitLab adapter declares a merge at an expected head missing on a
  repository with merge trains enabled or whose merge-train setting it cannot read, so plow merge
  stays off there; under merge-train enforcement GitLab refuses a direct merge anyway); and, for
  later adapters, Azure DevOps' `lastMergeSourceCommit` as a guard, the claims of Gitea's workload
  identity tokens, and Bitbucket Pipelines' token claims.
