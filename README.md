# docs

The design of four open-source products, loam, vizzori, sluice and plow, kept as one
[loam](https://github.com/Vizzori/loam) docs repository. It holds their architecture models,
contracts, requirements with scenarios, the invariants every product keeps, and the decisions behind
them. It holds no code, and nobody installs it. Its continuous integration (CI) runs loam, which
checks that the documents agree with each other.

## The five repositories

vizzori was named plumb until 2026-12-21. GitHub forwards web and git requests from the old address, but a CI `uses:` line must name the new one.

| Repository | What it is | What it uses |
|---|---|---|
| [loam](https://github.com/Vizzori/loam) | A command-line tool (CLI). It keeps a system's design documents in one docs repository and checks that they agree. The documents are C4 architecture models (context, container and component diagrams) written in LikeC4, OpenAPI and AsyncAPI contracts, requirements with Given/When/Then scenarios, obligations, and architecture decision records (ADRs). | Nothing. |
| [vizzori](https://github.com/Vizzori/vizzori) | Judges one change: any pull request, written by a person or by an agent. It has model-free checks that plow runs on a patch before it is pushed, model review at three levels (level 0: a cheap model reviews every pull request; levels 1 and 2: a coding agent in a disposable virtual machine looks deeper), and adapters that read a task from where its specification lives. It works without plow. So far it is requirements only, with no code. | loam, run as a process, and sluice's application programming interface (API). Both are optional. |
| [sluice](https://github.com/Vizzori/sluice) | A narrow gateway to model providers. Provider keys stay in its core, and neither CI jobs nor people hold one. An attempt, one run of a coding agent, is registered with sluice, and its whole budget reserved, before its CI run starts. plow checks that the run is the one it started, the same way on every CI, and only then gets a ticket for the attempt from sluice. sluice's edge, outside the machine the agent runs in, exchanges that ticket for the attempt's key. The job gets model access for that attempt alone, without ever holding a key, and sluice itself checks no CI job. Before every request, sluice reserves its cost from the team's budget, and it refuses the request when the budget cannot be checked. It works without plow; who sets up teams and registers attempts where plow is absent is FEAT-0's open question OQ-23. | Nothing. |
| [plow](https://github.com/Vizzori/plow) | Runs artificial intelligence (AI) coding agents in a team's own CI. The agent only proposes a patch, from a disposable virtual machine (VM) that holds no key and no write right. Everything else happens outside the VM. It reaches a team's code host and CI only through ports, the same for every host, with one adapter per host or CI, and turns off what an adapter cannot prove ([ADR 0015](architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)). plow has four parts: a sealed core (the only part with rights), a client, the agent image, and a metrics gate. | vizzori as a library and through its API, sluice's API, and loam through vizzori's loam adapter. |
| [docs](https://github.com/Vizzori/docs) | This repository: the design of the other four. | Nothing. It describes all four and imports none. |
Four decisions shape how they relate:

- There are five repositories and no more
  ([ADR 0001](architecture/adrs/0001-five-repositories.md)). A trust boundary, such as plow's
  sealed core, lives inside a repository. It never becomes a repository of its own.
- Dependencies point one way
  ([ADR 0014](architecture/adrs/0014-dependency-direction.md)). loam and sluice depend on nothing.
  vizzori and plow use the others as the table says.
- There is no shared contracts package. Each repository publishes the schemas of what it issues:
  loam its `--json` output, vizzori its verdict, sluice its API, plow its steps protocol, its
  configuration and the workload identity profile of each CI adapter whose CI signs tokens
  ([ADR 0015](architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)).
- plow's rig, a test stand that runs all four products together, pins one version of each and runs
  contract tests across them. A version set is tagged only when those tests pass
  ([ADR 0010](architecture/adrs/0010-version-set.md)).

A company that runs plow also keeps a few repositories of its own, created from plow's templates: a
configuration repository; for each team an attempts repository, where the agents run and which holds
no right anywhere else; and a trusted repository, whose CI definition is the company's own and where
plow starts the steps that need rights. They belong to the company, not to the product family.

What each combination gives:

| You run | You get |
|---|---|
| loam | Design documents that are checked. |
| loam and vizzori | Review of people's pull requests against their specifications, with no coding agents. |
| sluice | Access to models with a budget, and no provider key in CI or in people's hands. |
| vizzori and sluice | Model review in CI with no provider key in CI. |
| All four | A task goes from its source to a pull request that a bot opens. A person reviews and merges it, unless the team has turned on merge by plow, which plow allows only where the code host and the CI prove what a safe merge needs. |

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

1. Start with the map, [architecture/landscape.likec4](architecture/landscape.likec4). Today it
   holds loam, the repository checkout loam reads and writes, and the model provider. The other
   products arrive on the map with the features in flight.
2. Then read the features in flight, under [features/](features/), in their order below: FEAT-1,
   FEAT-0, which builds on it, then FEAT-2 and FEAT-3, which build on both, then FEAT-4, which builds on FEAT-3. Open each feature's `intent.md` first: it says which document to open next, and
   which questions are still open.
3. Then [services/](services/), the living documents of each product. Today that is loam's baseline
   in `services/loam/`, with a requirement for every loam command. It was written from loam's code,
   read against it claim by claim, and vouched for with `loam vouch`, so
   `loam validate --service loam` run in loam's repository says when the code moves out from under
   it.
4. Then the decisions in [architecture/adrs/](architecture/adrs/), starting with
   [0001, the five repositories](architecture/adrs/0001-five-repositories.md).
5. Last, [architecture/obligations.yaml](architecture/obligations.yaml): the invariants, each with
   the ADR that records it. For example: no key is ever inside an attempt's VM; a step that cannot
   do its check refuses rather than passes; only one part of plow writes to a team's repositories.

## Features in flight, and their order

| Order | Feature | What it brings |
|---|---|---|
| 1 | [FEAT-1, Precise advisory pull request review](features/FEAT-1-precise-advisory-pull-request-review/intent.md) | vizzori's review core: a review service with seven bounded contexts, its API, its requirements and five flows. It was first written in vizzori's repository and has since been edited here to match the family: vizzori reaches models only through sluice and holds no provider key. |
| 2 | [FEAT-0, Founding the product family](features/FEAT-0-founding-the-product-family/intent.md) | sluice and plow, with their parts, APIs, requirements and flows; the ports through which plow reaches code hosts and CIs, and the conformance suite every platform adapter must pass; vizzori's place in the family; loam as a read-only process the other products run; the family-level decisions and the obligations. |
| 3 | [FEAT-2, Spend governance](features/FEAT-2-spend-governance/intent.md) | The budget tree: company, division, team with a `people` and an `agents` lane, role-group allowances and persons in sluice; workflows and attempts in plow ([decision 16](architecture/adrs/0016-budget-tree.md)). People reach models through sluice with a short-lived person key ([decision 17](architecture/adrs/0017-people-reach-models-through-sluice.md)). sluice's ledger forecasts each pool's month, raises threshold, forecast and anomaly alerts, and closes a monthly statement for showback and chargeback; plow reports the cost of a task, failed attempts included, and the cost per successful task. Spend is never ranked ([decision 18](architecture/adrs/0018-spend-shown-by-outcome.md)). |
| 4 | [FEAT-3, The console](features/FEAT-3-console/intent.md) | plow's console, a web application with no right of its own ([decision 19](architecture/adrs/0019-the-console-holds-no-right.md)): the inbox of waits a person can answer, the agents' work on a feature, task by task and attempt by attempt, with what it spent, the budget pools with their forecasts and alerts, the statements, the hold of a pool, a dry run of a config change, the installation's health and the journal. |
| 5 | [FEAT-4, One place to manage the platform](features/FEAT-4-one-place-to-manage-the-platform/intent.md) | Sign-in with the account people already have: Keycloak or another OpenID Connect provider, and FreeIPA or another LDAP directory through a sign-in broker ([decision 21](architecture/adrs/0021-people-sign-in-with-openid-connect-only.md)). In the console, who has which role, what is installed, what a repository lacks before its first task, and changes of the company's config that plow's core applies at once and keeps in git ([decision 22](architecture/adrs/0022-the-core-applies-the-changes-people-make.md)). |

FEAT-1 comes first. FEAT-0 calls two of vizzori's operations that FEAT-1 defines
(`submitReview` and `getReview`), and both features place vizzori on the map.
`npx -y @ybotok/loam@0.2.0-alpha.22 dependencies` reports the same order. FEAT-1 in turn draws
vizzori's way to a model, an edge to sluice, so both features also place sluice on the map. Neither
archives cleanly alone: an archive rehearsal on a scratch copy measured that archiving FEAT-1 alone
leaves `landscape.binding-unknown`, an error, for sluice, and archiving FEAT-0 alone leaves the same
error for vizzori, while both together, FEAT-1 first, leave no errors. So the two are archived in one
change, FEAT-1 first. That order is the default of open question OQ-8 in FEAT-0's `intent.md`,
which the family owner decides.

FEAT-2 and FEAT-3 come after both, FEAT-2 first. FEAT-2 changes requirements and operations of
sluice and plow that only FEAT-0 introduces; its `intent.md` says what waits for FEAT-0's archive.
FEAT-3 builds on four of plow's operations that FEAT-0 defines (`postCommand`, `getTask`,
`getAttempt` and `explainConfig`) and shows the budgets, alerts and statements that FEAT-2 defines in sluice.

FEAT-4 comes last. It applies the config changes that FEAT-3 only dry-runs, and says how a person
gets the token that FEAT-3's `getMyAccess` reads.

FEAT-1's own decisions answer most of the questions FEAT-0 asked vizzori's owner. Where FEAT-0's
family design and FEAT-1 still differ, the question is recorded under `## Open questions` in
FEAT-0's `intent.md`, with the default that is built if nobody answers.

When a feature is archived it moves to `features/archive/`, and this section changes with it.

## How to check it

You need Node.js 22.23.3 or newer. From the repository root:

```sh
npx -y @ybotok/loam@0.2.0-alpha.22 validate --all
```

It exits with 0 when it finds no error, and with 1 when it finds one. Warnings do not fail it.
While the five features are in flight, it reports these warnings, all expected:

- `obligation.unapplied`: an obligation counts as applied only once the feature that tags it is
  archived. FEAT-0 tags all seven.
- In FEAT-0, `c4-api.op-pending` and `c4.op-ungoverned`, two of each, and one each of
  `service.no-requirement-delta` and `c4.uncovered` for vizzori: FEAT-0 calls vizzori's `submitReview`
  and `getReview` and places vizzori on the map, while only FEAT-1 defines vizzori, its operations and
  the requirements that govern them.
- In FEAT-1, one each of `service.no-requirement-delta` and `c4.uncovered` for sluice, the other way
  round: FEAT-1 draws vizzori's edge to sluice and places sluice on the map, while only FEAT-0 writes
  sluice's requirements (FEAT-1's decision 0001). This set and the one above clear when the two
  features are archived.
- In FEAT-2, nine `spec-api.op-pending`, five `c4-api.op-pending`, four `delta.modified-pending`,
  two `c4.op-ungoverned` and one `covers.unknown`: FEAT-2 governs, calls and changes operations and
  requirements of sluice and plow that only FEAT-0 defines, and one requirement it restates covers
  FEAT-0's edge from sluice to the model provider.
- In FEAT-3, eight `c4-api.op-pending` and five `spec-api.op-pending`, for plow's `postCommand`,
  `getTask`, `getAttempt` and `explainConfig`, which only FEAT-0 defines. This set and the one above clear when
  FEAT-0 is archived.
- In FEAT-4, one `spec-api.op-pending`, for plow's `getMyAccess`, which only FEAT-3 defines. It
  clears when FEAT-3 is archived.
- `usecase.step-unlinked` and `usecase.step-contested`, two of each: flow hops over calls that have
  no operation, because vizzori runs loam as a process and plow runs vizzori's checks as a library.
  They stay by design; FEAT-0's decision 0002 explains why.
- `content.stale`, two: loam's `spec.md` and `arch.spec.md` changed after their last vouch, when a
  requirement for every command was added. They clear when a person re-reads them
  (`loam vouch --pack --service loam`) and vouches again.
- `sources.unverifiable-from-here`, printed after the summary line: loam's baseline names files in
  loam's repository, which this one does not hold. `loam validate --service loam` run in loam's
  repository checks them.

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
npx likec4@1.61.1 start features/FEAT-2-spend-governance
npx likec4@1.61.1 start features/FEAT-3-console
npx likec4@1.61.1 start features/FEAT-4-one-place-to-manage-the-platform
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
