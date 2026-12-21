# 15. One API over code hosts and CIs

Status: accepted
Date: 2026-12-11

## Context

Teams keep their code on many code hosts and build it in many continuous integration (CI) systems,
and a team's CI is not always made by the vendor of its code host. plow runs in the team's own CI
and writes to the team's own code host. So it needs one application programming interface (API)
over all of them, and no rule that only one vendor can meet.

Libraries that already drive several hosts through one interface, such as Renovate's platform
layer, go-scm, Danger and reviewdog, share a common core: read, open and update a pull request,
comment, set a status, read a file at a commit, open an issue. They diverge exactly where plow's
guarantees sit:

- **Merge at an expected head.** Some hosts refuse a merge whose head moved, when the caller sends
  the head it expects; several of those libraries send none. Other hosts have no such field.
- **Required approvals.** On some hosts, and on some plans of a host, approvals do not block a
  merge.
- **Who did it.** Some hosts have no labels on a pull request, some record no actor for one, and
  who resolved a thread is not readable on every host.
- **Webhook authentication** ranges from a signature over the delivery id, a timestamp and the body
  to a shared token sent as plain text.
- **CI job identity.** Some CIs sign a token that proves the exact job of a run and the commit of
  the CI definition it ran. Some sign a token that proves only the run. Some sign none, or one whose
  claims are built from build variables, which whoever configures a job may be able to set.

A uniform API that smooths these gaps over, for example by merging without an expected head, passes
by default exactly where it cannot check, which [0011](0011-fail-closed.md) forbids. An API written
around the strongest host fails the other way: a guarantee that rests on what one CI's token says
leaves a team on any other CI with no way to start an attempt.

What plow needs from a CI is narrower than an identity for every job. plow's core itself starts
every attempt, and every run that signs, pushes, verifies or merges
([0004](0004-driver-sets-step-order.md)), and it holds the reference the CI gave for that run. So
the core asks one question: is this caller the run I started? A run can answer it on a CI that
signs no token, too.

## Decision

plow is built from the start against three ports, an event intake and one published profile, the
same for every code host, CI and tracker. No adapter is special: no requirement, contract or model
rests on one vendor, and every platform adapter is a feature of its own.

| Part | Credential it holds | What it answers for |
|---|---|---|
| Code host port (`codeHost`), over the [code host](../../features/FEAT-0-founding-the-product-family/glossary/code-host.md) | the bot-applier's write token and a read token | repositories and namespaces, files at a commit, pull requests, comments and threads, markers, approvals, permissions and actors, merges; the edge of the single writer ([0012](0012-single-writer.md)) and the source of every fact the core re-reads |
| CI port (`ci`), over the [CI system](../../features/FEAT-0-founding-the-product-family/glossary/ci-system.md) | the launcher identity, which starts attempt runs, a launcher identity of its own for step runs, the trigger identity, which restarts a team's CI, and an identity that only reads, for the hardening check (OQ-49) | runs, the proof that a caller is the run the core started, the runs' artifacts and logs, the protected paths of the CI definition, the hardening of the attempts repository and of the trusted repository |
| Tracker port (`tracker`) | read access and the right to open an issue | issue snapshots, start signals and the issues plow opens |
| Event intake, a sub-part of the code host and CI adapters | webhook secrets | authenticating a delivery, dropping repeats, handing the core a pointer |
| Workload identity profile, a part of a CI adapter and not a port | none; the issuer's key set is public | how plow verifies a token the CI signs, and which of its claims name the CI project, the run and the ref |

**Rules for every port.**

- One vendor's adapter may implement several ports; each port is still configured with its own
  credential.
- **References are opaque.** A repository, a namespace, a pull request, a CI run, a comment or an
  actor is a value tagged with its adapter and the host's stable id; a pull request's is its
  repository's reference with the host's number for it there. It is never a path or a display
  name, which change on rename and which another account can take. Where a host gives no stable id,
  the adapter says so in its manifest, and the reference carries the host instance, the name and a
  fingerprint of the project's settings, taken when the project was enabled; a changed fingerprint
  is another project until a person enables it again.
- **A CI project is not always a repository.** The config's company layer ties a CI project, by the
  CI's stable id, to a repository of the code host.
- **Evidence comes from the host.** Who wrote, who approved, which head was merged, which permission
  a person holds: the core reads it through a port, never from the caller or from an event.
- **Unknown is the answer that refuses.** An adapter that cannot read a value answers with the value
  under which the check refuses: permission `none` where a right is granted, `admin` where a right
  is capped (the bot's posture, the launcher and trigger identities where they are accounts of the
  code host, and the code host account of a machine identity), actor kind `bot`, check `failed`, counted approver true.
- **One writer.** Only the bot-applier calls the operations that write to a target repository, and
  that write surface is a closed list with no operation to approve, to change an approval policy or
  to change a permission ([0005](0005-merge-is-configurable.md)).
- **Read at the pinned base.** Config and inputs are read through the code host port at the commit
  pinned at intake ([0013](0013-read-from-base.md)).

**Event intake is low trust.** It authenticates a delivery over its raw body with the strongest
scheme the host offers, refuses a webhook that has no secret, applies a replay window only where
the timestamp is signed, drops a delivery whose id it has seen, and hands the core a host event: a
kind, a repository and a reference. The core uses no value of the payload as a fact; it re-reads
everything through the ports. Where a host sends no deliveries, or offers no way to authenticate
one, the daemon is off for it and the scheduled sweep runs alone; the sweep is authoritative either
way (FEAT-0's
[decision 0011](../../features/FEAT-0-founding-the-product-family/adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)).

**One proof of a run, in two kinds.** Before the core gives an attempt run or a step run anything,
the CI port's `proveRun` shows that the caller is the job the CI package names, in the first
execution of the run the core started, under the CI definition at the commit the core accepted.
This is the [run proof](../../features/FEAT-0-founding-the-product-family/glossary/run-proof.md).

| Kind | What proves the run | What it allows |
|---|---|---|
| `signed` | a [workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md) the CI signs, with plow as its audience, that names the run. What the token does not carry of the repository, the execution, the job and the commit of the CI definition, the core reads from the CI's own API, for the run it started. The job is also shown when only the one job the CI package names can get such a token, which the hardening check proves | attempts, step runs and, when the team turned it on, plow merge |
| `read_back` | a key pair the CI package makes in the run before any other code. The run publishes only the public key, with the start value the core gave it, in an output the CI attributes to that run; the core reads the first such line through the CI port and takes calls signed by that key. The private key goes into nothing the CI stores and is destroyed before any untrusted code starts | attempts and step runs; a person merges |
| `none` | anything else | no attempt and no step run starts on that CI |

- **The adapter fixes the kind.** Its manifest names the kind for the CI, as the capability
  `run_proof`, and the adapter confirms it for each repository. A call never chooses it, and the
  core takes no weaker proof in its place.
- **One proof opens one thing.** A run proves itself once, before any untrusted code in it starts.
  It then gets exactly one thing, which the core's record of the run decides: an attempt its
  [attempt ticket](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md), a
  validate, apply or merge run its
  [step ticket](../../features/FEAT-0-founding-the-product-family/glossary/step-ticket.md), a verify
  run the code it tests. Any other key or token of that run is refused from then on, and each later
  call of a step run carries the proof again.
- **Only the first execution counts.** A retry, a re-run or a second execution of any job voids the
  run.
- **The core trusts its own start, and reads the rest back.** It takes the reference of a run only
  from the CI's answer to its own call and never searches for a run. Most CIs start a run on a
  branch and not at a commit, so the core also reads back the commit the run really runs and every
  source of its CI definition. It gives the run nothing unless that is a commit on a protected
  branch at which the repository passed plow's hardening check.

PLOW-RUN-PROOF holds these rules in full, and PLOW-PORT-CI the hardening check.

**Why the weaker proof allows attempts and step runs, but not plow merge.** `signed` rests on the
CI's signing key. `read_back` rests on the CI's word about which run wrote an output, and on the CI
package writing there first. Whoever could write that line earlier, or change what the CI serves as
the run's output, could pass as the run. That is acceptable while something else stands behind the
run:

- An attempt gets a ticket that spends only one attempt's budget, and its patch still has to pass
  the validator and people.
- A validate or an apply run decides nothing. The core checks every condition of the step itself,
  signs only a patch that passed its own validator, and pushes only a patch with a signed verdict,
  to an agent branch.
- A verify result takes a pull request out of draft. A person still reviews it and merges it.

After a merge the change is already on the base branch, and a later check can only ask for a revert.
So plow merges only when every run it started for the attempt, the merge run included, was proved as
`signed`, as the journal records it and not as the CI could prove it today. A run that never proved
itself, and that plow gave nothing and took nothing from, does not count. Everywhere else a person
merges.

**One way to a model key.** An attempt gets its key the same way on every CI. plow registers the
attempt with sluice, which reserves its whole budget. The core starts the run, and the run proves
itself. The core then asks sluice for a short-lived attempt ticket and hands it to the run. sluice's
attempt edge, outside the attempt's virtual machine (VM), exchanges the ticket for the attempt's
key and keeps the key (FEAT-0's
[decision 0004](../../features/FEAT-0-founding-the-product-family/adrs/0004-attempts-registered-before-keys.md)).
sluice reads no CI token and knows no CI. The other answer, a key that sluice issues for the CI's
own token, was turned down: it works only on a CI whose token proves everything, so it needs a
second way for the others, and it puts the rules of each CI into a product that needs none of them.

**The core starts the privileged calls on every CI.** validateAttempt, applyAttempt and mergeTask
are taken only from a step run: a CI run the core itself starts, in the team's trusted repository,
when a driver asks, with a single-use step ticket for that one step and one attempt
([0004](0004-driver-sets-step-order.md)). No driver and no job reports a verify result: the core
reads it from the verify run it started, and only where a repository has no runnable tests does a
person record it. One mechanism serves every CI, so a team's CI definition reads the same
everywhere, and a team cannot change the job that reports on its own code. The other answer, the
team's own CI making these calls where its token is strong enough, was turned down: it needs a
second mechanism for the other CIs, and it puts the job that reports a test result where the team
that wrote the code can edit it.

**A team's own CI calls the other steps.** Where its CI signs a token that names the CI project, the
run, the ref and its kind, and tells a run from a fork, plow takes that token for every step a
driver calls (PLOW-CI-CALLERS). Otherwise the CI calls as a
[machine identity](../../features/FEAT-0-founding-the-product-family/glossary/machine-identity.md)
the config allows. The token need not name the job. Any job of that run can make these calls on any
CI, so plow does not check which one it was, and none of these calls signs, pushes, verifies or
merges.

**The workload identity profile is published by the CI's adapter.** Only plow reads CI tokens. An
adapter whose CI signs tokens publishes a profile by plow's schema `plow/workload-identity-profile`.
A profile names the issuer, the address of its key set, the audiences, the allowed signing
algorithms, a map from the token's claims onto plow's fields, and the fields it requires. The issuer
is not always the CI. A token is accepted only when its signature verifies, with an algorithm the
profile allows, against the pinned issuer's key set, its issuer claim is that issuer, its audience
and expiry hold, and every required field is present and not null, as a stable id and never a path.

**Capabilities fail closed.** Each platform adapter ships a capabilities manifest, by plow's schema
`plow/capabilities`, that says which
[capabilities](../../features/FEAT-0-founding-the-product-family/glossary/capability.md) it has.
The config resolver's invariant layer refuses to turn on a feature whose capability is missing, and
`plow config explain` names the capability. A capability found missing at run time, such as
approvals that a repository's plan does not enforce, refuses the step with the stable code
`capability_missing`. A capability the adapter cannot confirm counts as missing. This is
[0011](0011-fail-closed.md) applied to adapters. The main cases:

- plow merge needs the run proof `signed` for every run plow started for the attempt, a merge that
  the host refuses when the head moved, and approvals the host enforces. Without any of the three it
  is off, and a person merges.
- An attempt and a step run need a run proof, and the reference of the run the adapter started.
  Without either, none starts on that CI.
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

**Host facts live in one place.** What is known about each code host and CI is a note of one form,
one file for each host, in [hosts/](../../hosts/README.md): its words, its versions and plans, what
its tokens carry and what its API cannot do. A note is what an adapter's own feature starts from. It
is not a requirement, and no rule rests on it.

**Vocabulary.** The neutral words are used everywhere, in prose and in contracts:
[pull request](../../features/FEAT-0-founding-the-product-family/glossary/pull-request.md) (whatever
a host calls it; never a change, which is what a spec source names),
[repository](../../features/FEAT-0-founding-the-product-family/glossary/repository.md),
[namespace](../../features/FEAT-0-founding-the-product-family/glossary/namespace.md), the
[permission levels](../../features/FEAT-0-founding-the-product-family/glossary/permission-level.md)
none, read, triage, write, maintain and admin, each defined by what it allows,
[CI run](../../features/FEAT-0-founding-the-product-family/glossary/ci-run.md) and
[CI job](../../features/FEAT-0-founding-the-product-family/glossary/ci-job.md), run artifact and run
log, run proof, workload identity token, CI definition and CI package, head branch and base branch,
comment, marker, approval policy and counted approver, active markup, and machine, launcher and
trigger identity.
[Protected branch](../../features/FEAT-0-founding-the-product-family/glossary/protected-branch.md),
draft, approval and webhook keep their names, because hosts share them; label names only a host's
rendering of a marker, never a plow object; the one contract word that carries it, the capability
`label_history`, is about whether the host records who set or cleared its labels. Contract names
follow: `pullRequest`, `PullRequestRef`, `revertPullRequest`, `--pull-request`, `claimRun`,
`receiveHostEvent` at `/v1/events/{adapter}`, `sweepRepository`.

**Every adapter is a feature of its own.** FEAT-0 specifies the ports, the capability mechanism and
the one form an adapter's mapping is written in. Which adapter is built first is a plan, not a part
of this decision. Every adapter publishes its permission mapping, its list of active markup, the
protected paths of its CI definition, its hardening checklist, its capabilities, its closed write
surface and, where its CI signs tokens, its workload identity profile. It passes plow's conformance
suite before it ships. The suite comes with an in-memory host that implements every port, so the
core, the rig and the suite run with no vendor.

## Consequences

- In the model the code host (`codeHost`) and the CI (`ci`) are two elements, and `ci` stands for
  the CI and the issuer of its workload identity. So a CI of one vendor in front of a code host of
  another can be drawn.
- The host's enforcement of approvals is a capability ([0005](0005-merge-is-configurable.md)).
  Without it plow merge is off, while the core keeps its own floor of approvals from people who
  neither requested the task, nor brought any of its work, nor are bots.
- The trusted and attempts repositories hold their top-level CI definition themselves, so that one
  commit, which the core reads back from the CI, says which definition ran.
- The core holds one more launcher identity, for step runs, with rights in the trusted repository
  only. Each step run costs one CI run there. Any driver, such as the team's CI, a machine
  identity or the daemon, may ask for one, and the scheduled sweep asks only for the verify run, so
  the daemon stays optional on every CI, as FEAT-0's
  [decision 0011](../../features/FEAT-0-founding-the-product-family/adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)
  requires.
- The proof costs work in every run. The core reads the run's commit, the sources of its definition
  and its executions from the CI. At `read_back` the run also waits until the CI shows its public
  key. The CI package has to run before any other code of the job. A person who runs one of plow's
  runs again from the CI's own page gets nothing from it: a driver has to ask plow for a new one.
- The attempt ticket passes through the attempt's VM. It spends only its own attempt's budget, only
  through the attempt edge, only from the address that first used it and only until the attempt's
  key stops, so it is worth no more to a thief than a CI's token in the same place.
- The proof ties a verify result to a run and a patch digest, not to the truth. The patch's code
  runs in the same job as its tests and could fake their outcome. What guards that is the
  test-weakening check, the tests kept from attempts, and vizzori's review.
- sluice makes no second check of the job that gets a key. Each thing such a check would find is a
  refusal test of plow's conformance suite: a run from a fork, an unprotected ref, a runner outside
  the pool, another job, a second execution and a changed CI definition.
- A product that serves CI jobs with no plow checks the job itself and asks sluice for a ticket as
  an admin client (OQ-6 and OQ-23 in
  [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md)).
- The bot token of [0012](0012-single-writer.md) ends with the write, or the short batch of writes,
  it was fetched for: the bot-applier revokes or rotates it where the host offers that, and
  otherwise the host's shortest expiry ends it. The ceiling on the lifetime an adapter declares is
  OQ-45 in [FEAT-0's intent](../../features/FEAT-0-founding-the-product-family/intent.md).
- A draft is a signal, not a control. The guarantee is that plow never merges a head that did not
  pass verify, and the reconciler flags a person's merge of a pull request whose verify failed or
  never ran.
- A team on a host that lacks `merge_at_head` or `approvals_enforced`, or on a CI whose run proof is
  `read_back`, still gets attempts, validation, verify and review, and a person merges. Without
  `run_reference`, or with the run proof `none`, no attempt and no step run starts on that CI;
  without `run_artifact` no attempt and no verify run starts there. A refusal names the capability
  that is missing, rather than passing.
- Each new adapter costs a feature and a conformance run. `proveRun` and the hardening check, with
  the workload identity profile where the CI signs tokens, are its most security-critical part.
