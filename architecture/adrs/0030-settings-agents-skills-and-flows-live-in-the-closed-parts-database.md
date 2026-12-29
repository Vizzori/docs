# 30. Settings, agents, skills and flows live in the closed part's database

Status: accepted on 2026-12-23 for the requirement (agents, skills and flows are built all the time, and anyone may make their own; they are not necessarily shared; everything lives in the database). Amends [0023](0023-new-code-goes-into-vizzori.md) (a team's settings repository made from a template), [0024](0024-review-is-a-set-of-configurable-reviewers.md) (the settings file and the settings repository), [0027](0027-heavy-agents-plug-in.md) (rules for images, machines and networks in the settings repository) and [0028](0028-work-is-a-flow-the-decider-runs.md) (flow files changed through a pull request, the builder opening one). The levels, who approves what, who sees what, export and the stage order are proposals the owner can change
Date: 2026-12-23

## Context

At stage 1 a team's review settings are one file on the protected default branch,
`.vizzori/review.yaml`, read at base ([0024](0024-review-is-a-set-of-configurable-reviewers.md)).
From stage 2 the notes and records put the rest in a team's settings repository: locks, reviewers a
team writes itself, agent profiles, flow files and the rules for images, machines and networks
([0027](0027-heavy-agents-plug-in.md), [0028](0028-work-is-a-flow-the-decider-runs.md)). Every
change there goes through a reviewed pull request.

Two requirements of 2026-12-23 change this. First, every agent learns from what people answer in
pull requests, for a team or for a repository, but learning never lowers the security level or
anything an administrator sets separately; one store holds the settings, agents and skills
([Parts](../../research/parts.md), section 2.11). Second, agents, skills and flows are built all the
time, and anyone may make their own; they are not necessarily shared, and everything lives in the
database.

A repository fits this poorly:

- The code host decides who may write to a repository, not vizzori. A repository administrator can
  lift branch protection and merge a change to the locks.
- Everything in a repository is visible to everyone who can read it. A person's own agents and
  skills do not belong in a shared repository, and rules learned from a private repository's pull
  requests must not reach people who cannot read it.
- A reviewed commit for every small edit makes agents and skills that change all the time slow to
  build.

## Decision

**One store, in the closed part's database.** It holds settings, locks, agent profiles, skills,
flows, the question policy, the rules for images, machines and networks, and learned rules. It is a
Postgres database of its own beside sluice's, on the server with keys. Only the closed part reads
and writes it. No agent, light or heavy, and no agent machine can reach it. An agent receives only
what its run needs: its task, its profile's skills and the learned rules of its level.

**Four levels.**

| Level | Who changes it | Who sees it | What lives there |
|---|---|---|---|
| Company | Administrators only. Raising a limit or rights takes a second person | Administrators. A team sees the values that apply to it | Locks: the security level, money and limits, rights, networks, images, models. The floor of the question policy |
| Team | The team's owners | The team | Shared agents and skills, flows, where the glossary lies, style, learned rules widened to the team |
| Repository | People with write access to that repository on the host | People who can read that repository | Settings for this repository and rules learned from its pull requests |
| Person | The person | The person. Administrators see that an item exists and what it spent | The person's own agents, skills and flows |

A lower level adds or narrows; it never lifts what a higher level locked. Under all of them stays
the floor in code: security, data loss, breaking, raising limits or rights and editing checks
always wait for a person ([Parts](../../research/parts.md), section 2.2).

**Personal by default, shared on purpose.** Anyone may make an agent, a skill or a flow for
themselves, with no review. It runs with that person's rights and limit
([0029](0029-every-model-call-goes-through-sluice.md)) and inside the locks. Sharing it with a team
takes a team owner's approval; from then on it is a team item and changes like one.

**Versions instead of commits.** Every change is a new version with its author, time and reason.
Nothing is overwritten or deleted. Two versions can be compared, and an old version is restored as a
new one. A run records the versions it read, as it recorded the settings commit before. A pull
request still cannot change what judges it: settings come only from the store, never from the pull
request or from the repository under review.

**Learned rules are proposals.** The program writes a proposal into the store, and it changes
nothing until a person with rights at that level approves it. Until the page exists, the proposal
arrives as a message in that repository's pull request or issue, and a reply from a person with
write access approves it. From stage 4 it is approved on the page. A proposal that touches a lock
is rejected before a person sees it. Shadow mode and the replay stand stay as in
[Parts](../../research/parts.md), section 2.11.

**Files remain for import and export.** `vizzori settings export` writes a level as files: YAML for
settings and a folder for each skill. `vizzori settings import` reads them back as a new version
that a person confirms. So a team may keep a copy in git, and nothing is locked into vizzori. A
glossary or a requirements file may stay in a repository: the store names where it lies, and the run
records the commit it read.

**By stage.**

- Stage 1: as in [0024](0024-review-is-a-set-of-configurable-reviewers.md), the file on the
  protected default branch. One team, no store yet.
- Stage 2: the store comes with the agent that learns. Company, team and repository levels. The
  owner or an administrator changes them by a command on the server. A team's file from stage 1 is
  imported once.
- Stage 3: heavy agents' profiles, flows and the rules for images, machines and networks live in
  the store.
- Stage 4: the page edits the store through the closed part. With sign-in through Keycloak the
  personal level opens, and anyone makes their own agents, skills and flows. The flow builder saves
  a new version instead of opening a pull request.

## Consequences

- A team's settings repository and its template are no longer needed, on GitLab as well: since
  [0026](0026-triggers-wake-one-trusted-service.md) the CI file only wakes the service.
- A piece of the closed part moves to stage 2: the store and its commands. At stage 2 the service
  owns a database for the first time. At stage 1 it still has none. Replaced by
  [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md): the database comes at stage 1.
- We write ourselves what git gave for free: versions, comparison, restore, who changed what, and
  approval. Losing the database loses the settings, so it is backed up together with sluice's, and
  export to files is a second copy.
- Approving a change to shared settings moves from a pull request on the host to vizzori. Until the
  page exists there is no screen for it: a command and replies on the host stand in.
- After stage 2 a pull request's `.vizzori/` folder is data only and is no longer read. The
  "changed the check" mark still applies to tests, CI and the glossary file the store names.
- The README, [0023](0023-new-code-goes-into-vizzori.md), [0024](0024-review-is-a-set-of-configurable-reviewers.md),
  [0027](0027-heavy-agents-plug-in.md) and [0028](0028-work-is-a-flow-the-decider-runs.md) are
  amended. Where they put settings, locks, profiles, flows or the rules for images, machines and
  networks in a repository or a settings repository, this record wins.
