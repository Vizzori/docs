# 26. Triggers wake one trusted service; only a heavy harness gets a machine of its own

Status: accepted on 2026-12-22 for the owner's requirement (CI and schedules only trigger; light agents take requests in parallel where they are deployed; a heavy harness runs on a machine of its own). Amends [0024](0024-review-is-a-set-of-configurable-reviewers.md) (where review runs, its rules 1 to 3) and [0002](0002-sluice-is-its-own-product.md) (where review's model key lives); amended by [0029](0029-every-model-call-goes-through-sluice.md) on 2026-12-22 (the model key leaves the service: every model call goes through sluice); its defaults amended on 2026-12-27, when the owner accepted the [plan for building the review](../../research/review-plan.md) (the first trigger is a frequent sweep; the replay comes before the service). The rules that follow from it and the defaults are proposals the owner can change; amended by [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md) on 2026-12-30 (the service keeps a journal in a database from its first day)
Date: 2026-12-22

## Context

Until now, stage-1 review ran in the code host's continuous integration (CI) as three jobs, each
with a different key, and there was no server of ours
([0024](0024-review-is-a-set-of-configurable-reviewers.md)). The hourly sweep was a CI run as well.
Our own coding agents were to run from stage 3, one disposable machine per run
([0008](0008-attempt-in-disposable-vm.md)), reaching the model only through sluice
([0002](0002-sluice-is-its-own-product.md)). A server, the closed part, came with them.

On 2026-12-22 the owner said that Vizzori is a system for making agents. Architecturally an agent
is one thing, and the reviewer is only the first and simplest one. The same day the owner corrected
our first sketch, which treated CI as one of two places where agents run (translated):

> CI is only a trigger. A scheduler is only a trigger too. Lightweight agents can take requests in
> parallel, and they need no separate environment: where they are deployed can be trusted. Where
> there is a heavy harness, that is a separate machine.

A harness is what drives an agent: the loop that sends model requests and runs the agent's tools.

## Decision

**Every agent is a profile, and its harness makes it light or heavy.** The profile is the shape of
[0024](0024-review-is-a-set-of-configurable-reviewers.md): task text, tool, model alias, limits,
mode, and from now on a ladder ([roadmap](../../research/roadmap.md), section 3).

- A **light** agent runs our own thin harness: model requests plus our own tools that only read,
  bound to one repository at one commit. It runs no command and no code of the repository.
- A **heavy** agent edits files, runs commands, builds or tests. Any ready-made agent tool, such as
  Claude Code, is heavy even when it only reads: its own code decides what it may run, not ours.

vizzori's code maps each tool to light or heavy. A team cannot change the mapping.

**A trigger carries no right.** CI, a schedule, an event from the code host, such as a new pull
request (PR) or a comment that mentions vizzori, and a person on the page or the command line are
all triggers. A trigger says only what happened and where. The service then reads everything again
from the host: the PR, its base commit, and the settings at that base. Repeated triggers for the
same thing count once, and each repository has a limit on runs. A forged trigger can cause at most
one extra run within that limit. CI holds no key of ours. Where the host gives a CI job a short
identity token, the service uses it to tell the team's own CI from a stranger.

**Light agents run in one trusted service, many at once.** The service runs only our code. A request
gets no machine or container of its own. It gets its own context, its own read-only tools bound to
its repository and commit, its own budget and its own timeout. One request never sees another's
data.

**Inside the service the keys stay split, as the three jobs split them.** The light agents' tools
hold a host key that only reads. The agent loop holds no host right that writes. Check and publish
is a separate process: it holds the only host key that writes, and it checks the output of every
agent, light or heavy, the same way before anything reaches the host. The model key is used only
inside the model client; it never enters an agent's context. Since [0029](0029-every-model-call-goes-through-sluice.md) the service holds no model key: the model client sends each request to sluice with a pass for its run.

**A heavy harness gets a machine of its own for each run.** The machine is disposable and holds no
key ([0008](0008-attempt-in-disposable-vm.md)). It reaches the model only through sluice, with a
pass for one run ([0002](0002-sluice-is-its-own-product.md),
[0007](0007-own-narrow-gateway.md)). What comes out of it is untrusted and goes through the same
check and publish.

**Agents do not start agents; the decider does.** The decider lives in the service. It maps an event
to profiles, sends each to the light service or to a machine by its harness, runs rechecks and the
ladder, and asks a person. A run started for another run is paid from the first run's budget. The
ladder gets a step between a stronger model and a person: a heavier harness. For example, a light
reviewer's finding can be checked by a heavy run that executes the test which would show the bug.
The cause still comes first ([roadmap](../../research/roadmap.md), section 3.2). Since
[0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md) the ladder is a rule of the core, and this
sentence about agents covers the runs of the core, not what a harness starts inside its machine.

**The sweep is a schedule trigger.** It finds PRs where a reviewer that is on has no result and
starts them again. It is also how the service recovers: a queue that a restart lost is found by the
next sweep.

**The service is one image from vizzori, and anyone can run it.** It needs no particular code host
or cloud.

**Rules of [0024](0024-review-is-a-set-of-configurable-reviewers.md) that change:**

1. Rule 1 stays: nothing that judges a PR comes from that PR. The service enforces it by reading at
   base. The CI definition leaves the list, because CI only triggers. A PR that removes its own
   trigger only delays review: the code host's event or the sweep still finds it.
2. Rule 2 changes: a ready-made AI tool runs only as a heavy agent, on a machine of its own. A light
   agent uses only our tools. The harmful test PRs stay and must still show that the base settings
   ran, the PR is marked "changed the check", and no key left the service.
3. Rule 3 changes: there is no model key in CI, so no one who writes to the repository can read it.
   Short-lived access granted only to runs from the main branch is no longer needed for review.

**Defaults, chosen without asking the owner.** The owner can change each one:

- One image. We run it for the owner's repositories and the trial. A team can run it in its own
  network.
- There is no mode that runs review inside CI. Without a server, `vizzori review` runs the same
  light agents on a laptop, on one person's branch.
- At stage 1 the light agents' model key lives in the service. A key slot is one provider key there,
  with its own monthly limit at the provider. sluice arrives with the first heavy agent. Sending
  light agents through sluice as well, for one record of money, is an idea for later. Replaced by
  [0029](0029-every-model-call-goes-through-sluice.md): the light agents go through sluice from stage 1, and the provider keys live there.
- No database at stage 1. Records lie in the PR, as rule 4 of
  [0024](0024-review-is-a-set-of-configurable-reviewers.md) says, and in run files the service
  writes. The queue lives in memory, and the sweep finds what a restart lost. Postgres comes with
  the heavy machine, as before. Since [0029](0029-every-model-call-goes-through-sluice.md) the
  Postgres in which sluice counts money comes at stage 1; review's own records still lie in the PR
  and in run files. Replaced by [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md): the queue
  and the journal are in the closed part's database from the start.
- `bugs` becomes a light agent: our own harness with read-only tools, on `strong`. Before the
  service is built it is replayed on the trial's PRs with the bar of
  [0024](0024-review-is-a-set-of-configurable-reviewers.md): at least 6 of the 7 known bugs, and at
  least a third of its findings worth fixing. If it misses the bar, `bugs` runs Claude Code as a
  heavy agent, and the machine comes forward into stage 1.
- The first trigger is the sweep itself, every couple of minutes. It needs no address open to the
  internet, works the same on every code host, and finds what a restart lost. Code host events come
  later, if a couple of minutes is too long; the sweep then catches what they missed. Changed on
  2026-12-27; before that events were the main trigger, with a CI file as the fallback and an hourly
  sweep.

## Consequences

- Stage 1 has a program that is always on: the service. Someone has to watch it. Until now stage 1
  had nothing always on.
- The decider and check and publish are the first pieces of the closed part. They arrive at stage 1
  instead of stage 3. The closed part still never runs next to untrusted code: light agents run no
  code, and heavy agents run on machines.
- For each code host we write a connection and a trigger, not three CI jobs with their own tokens.
  On GitLab the PR author's pipeline file no longer matters, because it only triggers. A settings
  repository is still needed for locks and shared settings at stage 2.
- The trial measured Claude Code, not our own harness. Until the replay passes, the light `bugs`
  is unmeasured.
- Work splits along these layers: profiles, the decider and light agents; the service, triggers,
  host connections, and check and publish; sluice; the machine for heavy agents. sluice and the
  machine serve only heavy agents, so they can be built in parallel once the run contract is fixed
  ([team roadmap](../../research/team-roadmap.md)).
- FEAT-1 is rewritten for the service, not for CI jobs; on 2026-12-27 it was, together with
  [reviewers](../../research/reviewers.md), section 7. The stage-1 parts of
  [services we need](../../research/services-we-need.md) and
  [start with review](../../research/start-with-review.md), and
  [0002](0002-sluice-is-its-own-product.md) still describe the three CI jobs. Where they differ
  from this record, this record wins.
- [0013](0013-read-from-base.md) still holds: the service reads what judges a PR at base.
