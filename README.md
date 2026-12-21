# docs

The design of three open-source products, loam, vizzori and sluice, kept as one
[loam](https://github.com/Vizzori/loam) docs repository. It holds their architecture models,
contracts, requirements with scenarios, the invariants every product keeps, and the decisions behind
them. It holds no code, and nobody installs it. Its continuous integration (CI) runs loam, which
checks that the documents agree with each other.

plow, a fourth product, was archived on 2026-12-21 (see the table below).

The design is being rewritten. The new design is in [research/](research/README.md), in Russian.
Most other documents still describe the old design, with plow. They are rewritten stage by stage,
and the sections below say which.

## The repositories

vizzori was named plumb until 2026-12-21. GitHub forwards web and git requests from the old address,
but a CI `uses:` line must name the new one. The old Vizzori repository, which held Java code, was
deleted the same day to free the name.

| Repository | What it is | What it uses |
|---|---|---|
| [loam](https://github.com/Vizzori/loam) | A command-line tool (CLI). It keeps a system's design documents in one docs repository and checks that they agree. The documents are C4 architecture models (context, container and component diagrams) written in LikeC4, OpenAPI and AsyncAPI contracts, requirements with Given/When/Then scenarios, obligations, and architecture decision records (ADRs). | Nothing. |
| [vizzori](https://github.com/Vizzori/vizzori) | The product. It reviews pull requests, asks a named person when a question needs an answer, runs our own coding agents from stage 3, and gives one page for all of it from stage 4. Today its repository holds the old code of a review service. The proposal is to freeze it and remove it in a separate commit once the ready-made review passes the trial (see [Stages](#stages)). The owner has not decided this yet ([research/services-we-need.md](research/services-we-need.md), section 10, question 2). New code goes in as folders, listed in [ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md). | For review, the model provider directly. For agents from stage 3, sluice; another gateway can take its place. loam, only where a team keeps its requirements in loam. |
| [sluice](https://github.com/Vizzori/sluice) | The gateway between our agents and the model provider, from stage 3. It holds the model key the agents use and counts what they spend. It never lets a key into the agent's machine: the agent holds only a pass for one run. Review does not use it. It is written in Rust; about half of it exists, and no request has reached a model through it yet. | Nothing. |
| [docs](https://github.com/Vizzori/docs) | This repository: the design of the other three. | Nothing. It describes the products and imports none. |
| [plow](https://github.com/Vizzori/plow), archived | Was to run AI coding agents in a team's own CI. Its core never got past a 116-line stub that could not create a machine. Archived on 2026-12-21; the runner in vizzori takes its place, and the name plow is not used again. Its requirements still sit in FEAT-0. | Archived. |

Four of vizzori's new parts come up again below:

- The review program runs in the code host's CI and exits when it is done.
- The runner creates and removes the agents' machines.
- The closed part holds the code host's key, checks people's rights and the agents' changes, and
  pushes code.
- The page shows everything in one place and holds no key.

## Decisions that hold today

Six rules shape the products now:

- New code goes into vizzori as folders. We make no new repository of our own
  ([ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md), which replaces
  [0001, five repositories](architecture/adrs/0001-five-repositories.md)). There are two exceptions:
  a code host requires a repository (a marketplace listing, or a test repository on each host), or
  a trust boundary cannot be held inside a repository. Listings and test repositories are not
  products.
- Inside vizzori, the closed part holds the code host's key. Its image is built only from its own
  code. The adapters for GitHub, GitLab and Bitbucket live inside the closed part's boundary, and a
  named person reviews every change to them. The review program takes the adapters from the closed
  part, never the reverse.
- New code is TypeScript; only sluice stays in Rust
  ([ADR 0020](architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), narrowed on
  2026-12-21). Of the old code of vizzori, plow and sluice, only sluice's code is carried over. From the rest we
  take ideas, not code. loam is untouched.
- sluice stays its own product, but review does not go through it
  ([ADR 0002](architecture/adrs/0002-sluice-is-its-own-product.md), changed). Review reaches the
  model provider directly, under the provider's own limit. Review and the agents use separate model
  keys, each with its own monthly limit, so the agents cannot spend what review needs. Giving people
  their own model keys through sluice is postponed.
- There is no shared contracts package. Each repository publishes the schemas of what it issues:
  loam its `--json` output, vizzori its results, sluice its API
  ([ADR 0023](architecture/adrs/0023-new-code-goes-into-vizzori.md)).
- A team does not need loam. Its requirements can be plain files (in loam or any other form), a task
  in a tracker, or nothing.

A team that uses vizzori needs no extra repository at first: its review rules are a file on its
main branch. A settings repository comes only when the team uses GitLab or a second team joins. It
belongs to the team, not to us, and is made from a template in vizzori, so the repository rule above
does not count it. On GitLab, CI runs the pipeline file from the pull request author's branch, so an
author could change how the review runs. That is why on GitLab the review's pipeline file lives in a
separate project, the settings repository. The test repositories on each host are our own test
stand, not something a team keeps.

The other decisions in [architecture/adrs/](architecture/adrs/), ADRs 3 to 15, 18, 19, 21 and 22,
still describe the old design. They are rewritten stage by stage, each when its stage begins. ADRs
4, 10 and 14 are not rewritten: they are expected to go when FEAT-0 is rewritten. For the new
design, [research/README.md](research/README.md) lists the notes and what is done,
[research/services-we-need.md](research/services-we-need.md) says which programs we need and when,
and [research/own-agents.md](research/own-agents.md) says how we run our own agents.

## Stages

The products arrive in five stages. Each stage is useful on its own, and the work can stop after
any of them ([research/services-we-need.md](research/services-we-need.md), section 4). The last
column of the table says which programs are always on, so someone has to watch them. The sweep is a
CI run once an hour that finds pull requests with no review result.

The first step writes no code. This is proposed: the owner has not yet answered question 5 in
section 10 of [research/services-we-need.md](research/services-we-need.md), or how much money the
trial gets. Claude Code's `/code-review` runs on 5 to 10 real pull requests, and
the owner marks which findings were worth fixing. If fewer than a third were, we do not build the
review program, drop FEAT-1 and choose a new plan.

| Stage | What we write | What is ready-made | What someone has to watch |
|---|---|---|---|
| 1. Review | The review program: collect, think and publish. Replies when a person disputes a finding. The sweep. | The code host's CI, Claude Code, the model provider | Nothing always on. Once a week, check that the sweep still runs. |
| 2. A question to a person, and another team | The same review program. A record of who was asked what, by which day, and who is asked next. A guide: how to install it, what it stores, how to remove it. | The code host's notifications | Nothing always on, as in stage 1. |
| 3. Our own agent | sluice, the runner and the closed part, started by hand | Claude Code as the agent, Incus, which creates the agent's virtual machine (VM), and Postgres | Nothing always on yet: they are started by hand and run only during a task. |
| 4. One place | The page. The runner takes tasks from its queue by itself. The sweep and the reminders move here from CI. | Keycloak, for signing in | Seven programs: sluice, the runner, the closed part and the page, plus Postgres, Keycloak and Incus. |
| 5. Schedules, a second host and a second team | Schedules, and each team's share of machines and money | A package store: the one place besides sluice that the agent's VM may reach, to download packages | Eight: the same seven and the package store. |

At stage 1, review runs in the code host's CI as three jobs, each with a different key. Collect
reads the pull request with a read-only key. Think hands it to a ready-made AI tool, such as Claude
Code, or sends a plain model request, with review's model key. Publish writes the comments with a key
that can only comment.

Stage 3 comes in three pieces. 3a: a locked-down VM, started by hand, runs one task and gives back a
patch as a file. 3b: the work survives when the VM stops, so a task can be stopped and resumed. 3c:
the work becomes a pull request, and we run the tests, not the agent. Whether the package store
comes at stage 3 or at stage 5 is not decided yet.

The order depends on who uses it. While the owner works alone: stage 1, then stage 3. Once a second
person or another team joins: stage 2 next, then the page (stage 4) together with the closed part,
and the agent waits. Stage 1 already asks one person, for now the owner, one question with a
deadline. Reminders and who is asked next wait for a second person.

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
| `research/` | Notes in Russian: the new design, the owner's decisions and the research behind them ([research/README.md](research/README.md)). The rest of this repository is rewritten toward them, stage by stage. |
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

1. If you read Russian, start with the new design, in [research/README.md](research/README.md). Most
   of what follows still describes the old design.
2. Then the map, [architecture/landscape.likec4](architecture/landscape.likec4). Today it holds
   loam, the repository checkout loam reads and writes, and the model provider. The other products
   arrive on the map with the features in flight.
3. Then the features in flight, under [features/](features/), in their order below: FEAT-1, then
   FEAT-0, which builds on it. Both still describe the old design; the table below says what
   happens to each. Open each feature's `intent.md` first: it says which document to open next, and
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
| 1 | [FEAT-1, Precise advisory pull request review](features/FEAT-1-precise-advisory-pull-request-review/intent.md) | vizzori's old review service: seven bounded contexts, its API, its requirements and five flows. In it, review reaches models only through sluice; [ADR 0002](architecture/adrs/0002-sluice-is-its-own-product.md) has since dropped that. | It is rewritten for stage 1 after the `/code-review` trial, or dropped if fewer than a third of the trial's findings are worth fixing. |
| 2 | [FEAT-0, Founding the product family](features/FEAT-0-founding-the-product-family/intent.md) | sluice and plow, with their parts, APIs, requirements and flows; the ports through which plow reaches code hosts and CIs, and the conformance suite every platform adapter must pass; vizzori's place in the family; loam as a read-only process the other products run; the family-level decisions and the obligations. | Before any stage-1 code, it loses plow and keeps sluice. Whether the runner and the closed part then join it or get a feature of their own is not decided yet. |

FEAT-1 comes first, because FEAT-0 calls two of vizzori's operations that FEAT-1 defines
(`submitReview` and `getReview`). `npx -y @ybotok/loam@0.2.0-alpha.22 dependencies` reports the same
order, and it is the default of open question OQ-8 in FEAT-0's `intent.md`, which the family owner
decides. Each feature also places the other's product on the map: FEAT-0 places vizzori, and FEAT-1
places sluice through vizzori's edge to it. Neither feature is archived as it stands: FEAT-0 is
rewritten first, and FEAT-1 is rewritten or dropped after the trial.

FEAT-1's own decisions answer most of the questions FEAT-0 asked vizzori's owner. Where the two
still differ, the question is recorded under `## Open questions` in FEAT-0's `intent.md`, with the
default that is built if nobody answers.

When a feature is archived it moves to `features/archive/`, and this section changes with it.

## How to check it

You need Node.js 22.23.3 or newer. From the repository root:

```sh
npx -y @ybotok/loam@0.2.0-alpha.22 validate --all
```

It exits with 0 when it finds no error, and with 1 when it finds one. Warnings do not fail it.
While FEAT-0 and FEAT-1 are in flight, it reports 15 warnings, all expected:

- `obligation.unapplied`, one: an obligation counts as applied only once the feature that tags it
  is archived. FEAT-0 tags all seven.
- In FEAT-0, `c4-api.op-pending` and `c4.op-ungoverned`, two of each, and one each of
  `service.no-requirement-delta` and `c4.uncovered` for vizzori: FEAT-0 calls vizzori's
  `submitReview` and `getReview` and places vizzori on the map, while only FEAT-1 defines vizzori,
  its operations and the requirements that govern them.
- In FEAT-1, one each of `service.no-requirement-delta` and `c4.uncovered` for sluice, the other way
  round: FEAT-1 draws vizzori's edge to sluice and places sluice on the map, while only FEAT-0 writes
  sluice's requirements (FEAT-1's decision 0001). This set and the one above clear when the two
  features are archived, or change when they are rewritten.
- `usecase.step-unlinked` and `usecase.step-contested`, two of each, all in FEAT-0's flows: flow
  hops over calls that have no operation, because vizzori runs loam as a process and plow runs
  vizzori's checks as a library. FEAT-0's decision 0002 explains why; they stay as long as those
  flows do.
- `content.stale`, two: loam's `spec.md` and `arch.spec.md` changed after their last vouch, when a
  requirement for every command was added. They clear when a person re-reads them
  (`loam vouch --pack --service loam`) and vouches again.

`sources.unverifiable-from-here` is printed after the summary line and is not one of the 15: loam's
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
and leaves `features/` out. Open the `fleet` view for the whole family.

A feature's `delta.likec4` declares its own copy of the map's kinds and ids, so a feature renders on
its own:

```sh
npx likec4@1.61.1 start features/FEAT-1-precise-advisory-pull-request-review
npx likec4@1.61.1 start features/FEAT-0-founding-the-product-family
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
