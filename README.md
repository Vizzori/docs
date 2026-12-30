# docs

The design of three open-source products, loam, vizzori and sluice, kept as one
[loam](https://github.com/Vizzori/loam) docs repository. It holds their architecture models,
contracts, requirements with scenarios, the invariants every product keeps, and the decisions behind
them. It holds no code, and nobody installs it. Its continuous integration (CI) runs loam, which
checks that the documents agree with each other.

plow, a fourth product, was archived on 2026-12-21 (see the table below).

The design is being rewritten. The new design is in [research/](research/README.md).
Most other documents still describe the old design, with plow. They are rewritten stage by stage,
and the sections below say which.

## The repositories

vizzori was named plumb until 2026-12-21. GitHub forwards web and git requests from the old address,
but a CI `uses:` line must name the new one. The old Vizzori repository, which held Java code, was
deleted the same day to free the name.

| Repository | What it is | What it uses |
|---|---|---|
| [loam](https://github.com/Vizzori/loam) | A command-line tool (CLI). It keeps a system's design documents in one docs repository and checks that they agree. The documents are C4 architecture models (context, container and component diagrams) written in LikeC4, OpenAPI and AsyncAPI contracts, requirements with Given/When/Then scenarios, obligations, and architecture decision records (ADRs). | Nothing. |
| [vizzori](https://github.com/Vizzori/vizzori) | The product. It reviews pull requests, asks a named person when a question needs an answer, runs our own coding agents from stage 3, and gives one page for all of it: first for signing in and for setting up the review, from stage 4 for the rest. Today its repository holds the old code of a review service. The proposal is to freeze it and remove it in a separate commit once the ready-made review passes the trial. The trial ran on 2026-12-21, and on 2026-12-22 the owner judged it passed (see [Stages](#stages)), so that condition is met. Removing the code is still the owner's call ([research/services-we-need.md](research/services-we-need.md), section 10, question 2). New code goes in as folders, listed in [ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md). | For review, the model providers its reviewers name, directly. For agents from stage 3, sluice; another gateway can take its place. loam, only where a team keeps its requirements in loam. |
| [sluice](https://github.com/Vizzori/sluice) | The gateway between every agent of ours, reviewers included, and the model provider, from stage 1. It holds every provider key and counts what is spent, per key, per person and per run. It never lets a provider key out: a run holds only a pass for that run, and a person may hold a personal key with a limit of their own (ADR 0029). It is written in Rust; about half of it exists, and no request has reached a model through it yet. | Nothing. |
| [docs](https://github.com/Vizzori/docs) | This repository: the design of the other three. | Nothing. It describes the products and imports none. |
| [plow](https://github.com/Vizzori/plow), archived | Was to run AI coding agents in a team's own CI. Its core never got past a 116-line stub that could not create a machine. Archived on 2026-12-21; shepherd in vizzori takes its place, and the name plow is not used again. Its requirements still sit in FEAT-0. | Archived. |

Four of vizzori's new parts come up again below:

- The review program runs in one trusted service. CI, a schedule and the code host's events only
  wake it ([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md)). It runs the
  reviewers a team configures, each with its own check and model, many at once.
- shepherd creates and removes the agents' machines, through pluggable drivers, from images that
  carry any agent and its tools ([ADR 0027](architecture/adrs/0027-heavy-agents-plug-in.md)).
- The closed part holds the code host's key, checks people's rights and the agents' changes, and
  pushes code.
- The page shows everything in one place and holds no key. Its code has a repository of its own,
  `vizzori-page`, created when that code starts ([ADR 0025](architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)).

## Decisions that hold today

Ten rules shape the products now:

- New code goes into vizzori as folders. We make no new repository of our own
  ([ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md), which replaces
  [0001, five repositories](architecture/adrs/0001-five-repositories.md)). There are two exceptions:
  a code host requires a repository (a marketplace listing, or a test repository on each host), or
  a trust boundary cannot be held inside a repository. Listings and test repositories are not
  products. Since [ADR 0025](architecture/adrs/0025-the-page-has-a-repository-of-its-own.md), the page has a repository of its own as well, and since [ADR 0031](architecture/adrs/0031-the-test-platform-is-a-project-of-its-own.md) the test platform does.
- Inside vizzori, the closed part holds the code host's key. Its image is built only from its own
  code. The adapters for GitHub, GitLab and Bitbucket live inside the closed part's boundary, and a
  named person reviews every change to them. The review program takes the adapters from the closed
  part, never the reverse.
- New code is TypeScript; only sluice stays in Rust
  ([ADR 0020](architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), narrowed on
  2026-12-21). Of the old code of vizzori, plow and sluice, only sluice's code is carried over. From the rest we
  take ideas, not code. loam is untouched.
- sluice stays its own product, and every call to a model goes through it, review included
  ([ADR 0029](architecture/adrs/0029-every-model-call-goes-through-sluice.md), amending
  [ADR 0002](architecture/adrs/0002-sluice-is-its-own-product.md)). Provider keys live only in
  sluice. Each has an owner, the company, a team or a person, and a monthly limit at the provider.
  A run holds only a pass for that run. A person may hold a personal key with a limit of their own,
  for their own tools; it never contains a provider key. Review keeps a provider key of its own,
  apart from the agents' key, so the agents cannot spend what review needs. By default, stage 1
  has one provider key for review, an Anthropic key.
- There is no shared contracts package. Each repository publishes the schemas of what it issues:
  loam its `--json` output, vizzori its results, sluice its API
  ([ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md)).
- A team does not need loam. Its requirements can be plain files (in loam or any other form), a task
  in a tracker, or nothing.
- Review is a set of reviewers. Each reviewer checks one thing and has its own task text, tool,
  model, limits and mode (off, shadow or on). Two are built in: `bugs` looks for defects, and
  `naming` checks that new names match the team's glossary, its ubiquitous language. A team
  configures them in one settings file, read from the base branch, and, once it has the page, in
  the settings store in the closed part's database ([ADR 0030](architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)), never from the pull request
  ([ADR 0024](architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)). Reviewers are
  the first kind of agent profile: our own agents use the same profile shape from stage 3.
- CI and schedules only trigger. A trigger carries no right: the service reads the pull request
  and the settings again from the code host. Light agents, which only read through our own tools,
  run in one trusted service, many at once, with no machine of their own. An agent with a heavy
  harness, one that edits files, runs commands or is a ready-made tool such as Claude Code, gets a
  disposable machine for each run and reaches the model through sluice
  ([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md)).
- Heavy agents plug in. A machine driver creates the machine: Incus is built in, and a company may
  name its own script for VMware, plain KVM or anything else, admitted only after our driver test
  suite. An
  image, built by us from source and pinned by digest, carries the agent and its tools. A harness
  adapter inside it translates our run contract for that agent: Claude Code first. Who may use which
  image, tools and network is set by rules in files that the closed part enforces. sluice stays
  narrow and does not know which agent calls it
  ([ADR 0027](architecture/adrs/0027-heavy-agents-plug-in.md)).
- Work is a flow: steps that the decider runs. Flows, agents and skills live in the closed part's
  database, and anyone may make their own ([ADR 0030](architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). A step is an agent, a tool with no model, a person who approves or
  answers, or publish. Patterns where code decides come first; an agent may only ask for
  subtasks, and the decider starts them. A custom agent may bring its own program, which speaks
  our run contract and reaches the model only through sluice. From stage 4 a builder on the page
  writes the flow file ([ADR 0028](architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)).

A team that uses vizzori needs no extra repository at first: its review settings are one file on
its main branch, `.vizzori/review.yaml`. That file sets which reviewers run, on
which model, on which paths and with which limits. It also names the team's glossary. Once the settings store is there, right after the review service, the settings live in the
closed part's database instead, and a team needs no settings repository at all
([ADR 0030](architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). On GitLab, CI runs the pipeline file from the pull request author's branch.
Since CI only wakes the review service, that file no longer decides how the review runs
([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md)). The test repositories on each host are our own test
stand, not something a team keeps.

The other decisions in [architecture/adrs/](architecture/adrs/), ADRs 3 to 15 and 18,
still describe the old design. They are rewritten stage by stage, each when its stage begins. ADRs
4, 10 and 14 are not rewritten: they are expected to go when FEAT-0 is rewritten. For the new
design, [research/README.md](research/README.md) lists the notes and what is done,
[research/services-we-need.md](research/services-we-need.md) says which programs we need and when,
and [research/own-agents.md](research/own-agents.md) says how we run our own agents.

## Stages

The products arrive in five stages. Each stage is useful on its own, and the work can stop after
any of them ([research/services-we-need.md](research/services-we-need.md), section 4). The
[roadmap](research/roadmap.md) lists the stages and their pieces on one page. The last column of
the table says which programs are always on, so someone has to watch them. The sweep is a
scheduled trigger of the review service, every couple of minutes. It checks each reviewer that is on, and finds pull requests where one of them
has no result.

The first step wrote no code. On 2026-12-21, Claude Code's `/code-review` at medium effort, on
Opus 5.5, ran blind on 10 of the owner's own old pull requests from the old, private Vizzori code.
Seven had a bug the owner fixed later, and three were controls. It ran on the owner's Claude
subscription, at no extra cost. It gave 47 findings. An agent checked them against the code: 32
were true, 12 partly true and 3 wrong. 18 of the 47 (38%) were fixed later in the project's
history. It found 6 of the 7 known bugs, one of them only in part. The one it missed was a
TypeScript type error. On 2026-12-22 the owner read the findings and decided that the review is
needed. No formal marks were made: the owner's reading took their place. The one-third rule, that at
least a third of the findings must be worth fixing, is met either way (38% fixed later, 68% true). So
FEAT-1 was rewritten, not dropped. The trial measured one kind of check only, the one
that looks for bugs. Its pull requests come from private code, so this repository records only the
counts.

The same day the owner asked that reviewers differ. One reviewer checks one thing and can have its
own, stronger model. Checking that names match the team's ubiquitous language is a different
reviewer. Both must be configurable
([ADR 0024](architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md),
[research/reviewers.md](research/reviewers.md)).

| Stage | What we write | What is ready-made | What someone has to watch |
|---|---|---|---|
| 1. Review | The review service: triggers, the decider, the reviewers a team configures, and check and publish. Two reviewers are built in: `bugs`, and `naming` in shadow mode. Replies when a person disputes a finding. The sweep. sluice's first version, through which every model call goes ([ADR 0029](architecture/adrs/0029-every-model-call-goes-through-sluice.md)). Then the first piece of the page: sign-in, a start page, and the graph of a review, with the settings store and its locks behind it ([plan](research/admin-plan.md)). | The code host's events and CI, as triggers, the model providers, Postgres, in which sluice counts money, and Keycloak, for signing in | First two programs and a database: the review service, sluice and Postgres. With the page six: also the closed part, Keycloak and the page. The decider and check and publish are the first pieces of the closed part ([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md)). |
| 2. A question to a person, and another team | The same review service. Learned rules in the settings store. A record of who was asked what, by which day, and who is asked next. A guide: how to install it, what it stores, how to remove it. | The code host's notifications | The same six as in stage 1. |
| 3. Our own agent | shepherd and the rest of the closed part, started by hand. Personal keys in sluice | Claude Code as the agent, and Incus, which creates the agent's virtual machine (VM) | The same six. The rest is started by hand and runs only during a task. |
| 4. One place | The rest of the page. shepherd takes tasks from its queue by itself. The reminders move here. | Nothing new | Seven programs: sluice, shepherd, the closed part and the page, plus Postgres, Keycloak and Incus. |
| 5. Schedules, a second host and a second team | Schedules, and each team's share of machines and money | A package store: the one place besides sluice that the agent's VM may reach, to download packages | Eight: the same seven and the package store. |

At stage 1, review runs in one trusted service
([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md)). A round
every couple of minutes wakes it, and later code host events may; no trigger carries a key of ours. The keys stay split as the
three jobs of [ADR 0024](architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)
split them, now as processes of the service. Collect reads the pull request, the review settings
and the glossary with a read-only key. It reads the settings from the base branch or the settings
repository, never from the pull request. Think runs each reviewer that is on as its own request,
many at once. A reviewer is a light agent: our own harness, with tools that only read. It holds no
model key, only a pass for its run, and reaches the model through sluice
([ADR 0029](architecture/adrs/0029-every-model-call-goes-through-sluice.md)). Publish checks the findings of every reviewer the same way and writes
one message, with a line per reviewer, using the only key that can write to the host. Adding a
reviewer changes nothing in the team's CI.

Stage 1 is proposed to come in these pieces:

- 1a: `bugs` only, on GitHub, in the seven steps of the
  [plan for building the review](research/review-plan.md), which the owner accepted on 2026-12-27.
  First a command on a laptop, then the review service, which looks for new pull requests every
  couple of minutes, both built on a fake model; then the real model, a measurement on old changes,
  and test pull requests that try to subvert it.
- 1b: `naming`, in shadow mode: it runs and records its findings but posts nothing. Inside it, a
  free word check runs first: it looks in new names for the words a glossary term lists under
  `Avoid:`. Then a model pass runs on the reviewer's own model. A finding of the model pass is kept
  only if a program confirms it: the term is in the glossary at the recorded commit, the quote is
  part of that term's text, and the name is on the cited added line. `naming` is switched on once
  the owner's marks of its findings pass the one-third rule, over at least 20 marks.
- 1c: GitLab, with its own trigger. Its connection is built together with the one to GitHub, in 1a
  (decided on 2026-12-28).
- Bitbucket comes later, with its own connection and trigger. Review is not tied to one code host.

These are defaults, chosen without asking the owner, who can change them:

- stage 1 has one provider key for review, an Anthropic key, held in sluice apart from the agents' key;
- `bugs` runs on Opus 5.5 as a light agent, our own harness with read-only tools. The trial
  measured Claude Code, so at integration, step 6 of the plan, our harness is replayed on old changes. If it
  misses the bar, `bugs` runs Claude Code as a heavy agent on a machine of its own
  ([ADR 0026](architecture/adrs/0026-triggers-wake-one-trusted-service.md));
- `naming` runs on its own model, alias `cheap`, which is Claude Haiku 5.5 unless a team changes
  it, and starts in shadow mode;
- a team may set `bugs` to off. Its pull requests then show the line "bugs: off (team settings)".
  As always, a pull request that changes the review settings is marked "changed the check". Locks
  that forbid switching a reviewer off come with the settings store, together with the page;
- `naming` is first tried on vizzori's new code, with a glossary file of its own, once that code
  exists.

Stage 3 comes in three pieces. 3a: a locked-down VM, started by hand, runs one task and gives back a
patch as a file. 3b: the work survives when the VM stops, so a task can be stopped and resumed. 3c:
the work becomes a pull request, and we run the tests, not the agent. Whether the package store
comes at stage 3 or at stage 5 is not decided yet.

The order depends on who uses it. While the owner works alone: stage 1, then stage 3. Once a second
person or another team joins: stage 2 next, then the rest of the page (stage 4) together with the
closed part, and the agent waits. The first piece of the page does not depend on this: it comes right
after the review service (decided on 2026-12-30). Stage 1 already asks one person, for now the owner, one question with a
deadline. Only findings of `bugs` about security, data loss or a breaking change ask that person,
and the program picks the person, not the model. Reminders and who is asked next wait for a second
person.

## What is where

| Path | What it holds |
|---|---|
| `architecture/landscape.likec4` | The map: every product and the outside systems the products reach. |
| `architecture/adrs/` | Decisions meant to outlast any single change. |
| `architecture/obligations.yaml` | The invariants every product keeps, each pointing at the ADR that records it. |
| `architecture/services.likec4` | One overview view per product. loam generates it from the map; never edit it by hand. |
| `services/<id>/` | One product's living documents: its model, requirements, architecture requirements and contracts. |
| `features/<FEAT>/` | A change in flight, written as a difference against the living documents. |
| `features/archive/` | Finished features. |
| `glossary/` | Terms, once the feature that brings them is archived. Until then they sit in `features/<FEAT>/glossary/`. |
| `hosts/` | What is known about each code host and CI, one note for each, all in one form ([hosts/README.md](hosts/README.md)). A note holds facts that an adapter's own feature starts from, not requirements, and no adapter exists yet. |
| `research/` | Notes: the new design, the owner's decisions and the research behind them ([research/README.md](research/README.md)). The rest of this repository is rewritten toward them, stage by stage. |
| `AGENTS.md` | How to work in this repository, for people and for AI agents. loam generates it. |

Living documents describe what is true now. A feature describes one change as a difference against
them, and is reviewed as one. When a feature is finished, `loam archive` folds it into the living
documents and moves it to `features/archive/`.

Inside a feature, `intent.md` says why the change exists and what it leaves out. `delta.likec4` is
the change to the architecture. `specs/<service>/` holds that product's requirements (`spec.md`),
architecture requirements (`arch.spec.md`), contract (`openapi.yaml`) and flows inside the product
(`usecases/`). The feature's own `usecases/` holds flows across products, and its `adrs/` and
`glossary/` hold its decisions and terms.

## How to read it

1. Start with the new design, in [research/README.md](research/README.md), and
   its one-page plan, [research/roadmap.md](research/roadmap.md). The plan gives the stages in order,
   how an agent that fails escalates to a stronger agent and then to a person, and a list of ideas
   kept out of the plan for now. Most of what follows still describes the old design. How review
   runs a set of configurable reviewers is in [research/reviewers.md](research/reviewers.md).
2. Then the map, [architecture/landscape.likec4](architecture/landscape.likec4). Today it holds
   loam, the repository checkout loam reads and writes, and the model provider. The other products
   arrive on the map with the features in flight.
3. Then the features in flight, under [features/](features/), in their order below: FEAT-1, then
   FEAT-0, which builds on it, then FEAT-6, the core, FEAT-5, FEAT-7 and FEAT-8, the first piece of the page, and FEAT-9, what a company decides for
   all its teams. FEAT-1 describes the basic review we build now; FEAT-0 still
   describes the old design. The table below says what happens to each. Open each feature's `intent.md` first: it says which document to open next, and
   which questions are still open.
4. Then [services/](services/), the living documents of each product. Today that is loam's baseline
   in `services/loam/`, with a requirement for every loam command. It was written from loam's code,
   read against it claim by claim, and vouched for with `loam vouch`, so
   `loam validate --service loam` run in loam's repository says when the code moves out from under
   it.
5. Then the decisions in [architecture/adrs/](architecture/adrs/), starting with
   [0023, new code goes into vizzori](architecture/adrs/0023-new-code-goes-into-vizzori.md).
6. Last, [architecture/obligations.yaml](architecture/obligations.yaml): the invariants, each with
   the ADR that records it. For example: no key is ever inside the agent's VM; a step that cannot
   do its check refuses rather than passes. They still use the old design's words; each is reworded
   together with its ADR.

## Features in flight, and their order

| Order | Feature | What it holds today | What happens to it |
|---|---|---|---|
| 1 | [FEAT-1, Precise advisory pull request review](features/FEAT-1-precise-advisory-pull-request-review/intent.md) | The basic review: one reviewer, `bugs`, a second agent that verifies its findings, one message in the pull request, a command to run it by hand and measure it, and a service that runs it by itself. 21 product and 16 architecture requirements. | Rewritten on 2026-12-27 from the old review service, by the accepted [plan](research/review-plan.md). The owner reads it, then the code starts. What was taken out is listed in its `intent.md` and gets features of its own. |
| 2 | [FEAT-0, Founding the product family](features/FEAT-0-founding-the-product-family/intent.md) | sluice and plow, with their parts, APIs, requirements and flows; the ports through which plow reaches code hosts and CIs, and the conformance suite every platform adapter must pass; vizzori's place in the family; loam as a read-only process the other products run; the family-level decisions and the obligations. | Before any stage-1 code, it loses plow and keeps sluice. Whether shepherd and the closed part then join it or get a feature of their own is not decided yet. |
| 3 | [FEAT-5, Sign-in](features/FEAT-5-sign-in/intent.md) | How people sign in: through the company's directory (LDAP, FreeIPA), a provider such as Keycloak, accounts of our own, or several of these together. 9 product and 4 architecture requirements. | Written on 2026-12-30 for the page. It has open questions with defaults, and depends on neither of the two above. |
| 4 | [FEAT-6, The core leads work through its steps](features/FEAT-6-the-core-leads-work-through-its-steps/intent.md) | What starts each agent, what follows its answer, what it may cost, and the journal that shows afterwards who did what. 13 product and 10 architecture requirements. | Written on 2026-12-30 by the [plan for building the core](research/core-plan.md). It changes several places of FEAT-1, listed in its `intent.md`. |
| 5 | [FEAT-7, The start page](features/FEAT-7-the-start-page/intent.md) | The page joins the map as a service of its own, `vizzori-page`: the page of a person after signing in, what holds for every screen, and the first calls of the closed part. 7 product and 7 architecture requirements. | Written on 2026-12-30 by the accepted [plan](research/admin-plan.md). It is built together with FEAT-5. The list of a person's pull requests waits for the roles. |
| 6 | [FEAT-8, The settings store](features/FEAT-8-the-settings-store/intent.md) | The settings of a review at three levels with locks and versions, the commands and calls that change them, and the graph of a review on the page. 21 product and 5 architecture requirements. | Written on 2026-12-30 by the same plan. It is built after FEAT-7, and reading the store by a review waits for the review service. What it changes in FEAT-1, FEAT-6 and FEAT-9 is listed in its `intent.md`. |
| 7 | [FEAT-9, A company turns the review on for its teams](features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md) | What holds for a whole installation: which repositories are reviewed, which models are allowed, which paths no model gets, what a month may cost, who may make a review weaker, how many runs go on at once, and the load it is built for. 11 product and 8 architecture requirements. | Written on 2026-12-30. Its first parts are built with steps 3 and 4 of the core. The second person and the limits for each team need FEAT-8, so it is archived last. |

FEAT-1 comes first, because FEAT-0 calls two operations of vizzori's old review service
(`submitReview` and `getReview`) that only FEAT-1 names. Nobody builds them; they go from both
features in one change, when FEAT-0 is rewritten. `npx -y @ybotok/loam@0.2.0-alpha.22 dependencies` reports the same
order, and it is the default of open question OQ-8 in FEAT-0's `intent.md`, which the family owner
decides. Each feature also places the other's product on the map: FEAT-0 places vizzori, and FEAT-1
places sluice through vizzori's edge to it. FEAT-0 is not archived as it stands: it is
rewritten first.

The old FEAT-1's decisions answered most of the questions FEAT-0 asked vizzori's owner; most of them
went with the old service. Where the two still differ, the question is recorded under `## Open questions` in FEAT-0's `intent.md`, with the
default that is built if nobody answers.

When a feature is archived it moves to `features/archive/`, and this section changes with it.

## How to check it

You need Node.js 22.23.3 or newer. From the repository root:

```sh
npx -y @ybotok/loam@0.2.0-alpha.22 validate --all
```

It exits with 0 when it finds no error, and with 1 when it finds one. Warnings do not fail it.
While FEAT-0 and FEAT-1 are in flight, it reports 17 warnings, all expected. The other features add none:

- `obligation.unapplied`, one: an obligation counts as applied only once the feature that tags it
  is archived. FEAT-0 tags all seven.
- In FEAT-0, `c4-api.op-pending` and `c4.op-ungoverned`, two of each, and one each of
  `service.no-requirement-delta` and `c4.uncovered` for vizzori: FEAT-0 calls vizzori's
  `submitReview` and `getReview` and places vizzori on the map, while only FEAT-1 names those two
  operations and writes vizzori's requirements. No requirement governs the two: nobody builds them.
- In FEAT-1, one each of `service.no-requirement-delta` and `c4.uncovered` for sluice, the other way
  round: FEAT-1 draws vizzori's edges to sluice and places sluice on the map, while only FEAT-0 writes
  sluice's requirements (FEAT-1's decision 0001). This set and the one above clear when the two
  features are archived, or change when they are rewritten.
- In FEAT-1, `api.op-unconsumed`, two: `submitReview` and `getReview` stay named in its `openapi.yaml`
  only because FEAT-0 calls them. These go with the joint change to both features.
- `usecase.step-unlinked` and `usecase.step-contested`, two of each, all in FEAT-0's flows: flow
  hops over calls that have no operation, because vizzori runs loam as a process and plow runs
  vizzori's checks as a library. FEAT-0's decision 0002 explains why; they stay as long as those
  flows do.
- `content.stale`, two: loam's `spec.md` and `arch.spec.md` changed after their last vouch, when a
  requirement for every command was added. They clear when a person re-reads them
  (`loam vouch --pack --service loam`) and vouches again.

`sources.unverifiable-from-here` is printed after the summary line and is not one of the 17: loam's
baseline names files in loam's repository, which this one does not hold.
`loam validate --service loam` run in loam's repository checks them.

To learn what any finding means and how to fix it:

```sh
npx -y @ybotok/loam@0.2.0-alpha.22 explain <code>
```

To check one feature, run `npx -y @ybotok/loam@0.2.0-alpha.22 validate FEAT-0`. To see what each
feature is waiting for, run `npx -y @ybotok/loam@0.2.0-alpha.22 status`.

The workflow in [.github/workflows/validate.yml](.github/workflows/validate.yml) runs the same
`validate --all` on every pull request and on every push to `main`. It only reads the repository
and uses no secrets.

## How to render it

From the repository root:

```sh
npx likec4@1.61.1 start
```

This is the LikeC4 version loam 0.2.0-alpha.22 parses the models with. LikeC4 reads
[likec4.config.json](likec4.config.json), which makes the map and every product's model one project
and leaves `features/` and the sketch of the gateway out. Open the `fleet` view for the whole family.

A feature's `delta.likec4` declares its own copy of the map's kinds and ids, so a feature renders on
its own, and so does the sketch of the gateway:

```sh
npx likec4@1.61.1 start features/FEAT-1-precise-advisory-pull-request-review
npx likec4@1.61.1 start features/FEAT-0-founding-the-product-family
npx likec4@1.61.1 start research/gateway-sketch
```

A feature's views start with `feat_` and its number, such as `feat_0`. Its flows start with `flow_` (across products)
or `uc_` (inside one product).

## Changing the design

Every change to the design is a feature. Start one with:

```sh
npx -y @ybotok/loam@0.2.0-alpha.22 new FEAT-<n> --title "<title>" --touches <service>
```

[AGENTS.md](AGENTS.md) walks through the whole cycle. Do not edit the living documents to make a
change, and never edit a generated file by hand.
