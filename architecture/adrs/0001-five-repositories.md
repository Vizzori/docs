# 1. Five repositories

Status: superseded by [0023](0023-new-code-goes-into-vizzori.md) on 2026-12-21
Date: 2026-12-11

0023 keeps one idea of this record: a trust boundary is drawn inside a repository, not by adding
one, unless it cannot be held there. The rest no longer holds and is kept as history.

## Context

The design that became this family started as fourteen separate parts: a gateway, metering, a
price table, a mock provider, a patch validator, a test-weakening analyser, a hidden-Unicode check,
a personal-data check, a bot that applies patches, a post-merge reconciler, a sandbox, a test
stand, a contracts package and a metrics gate. Fourteen parts are fourteen installs, fourteen
release lines and fourteen version pairs to keep compatible. Nobody outside the authors would
install them.

The parts also sit in different trust zones. Some hold rights (provider keys, a token that writes
to code repositories, a key that signs verdicts); others hold none and run next to untrusted code. It is
tempting to draw every trust boundary as a repository boundary, which brings the count back up.

## Decision

There are exactly five repositories:

| Repository | What it is | What it ships |
|---|---|---|
| loam | Keeps a system's design as checked plain files in one docs repo. One possible task source, never a required one | a command-line tool (CLI) on npm |
| vizzori | Judges one change, from a person or an agent, with or without plow: model-free checks, model review, spec-source adapters | a review service, a CLI, a continuous integration (CI) package, a library, the verdict schema |
| sluice | The narrow model gateway: no key in CI or with people, a budget per team and per job, metering | one image, with compose and Helm packaging |
| plow | Takes a task from any spec source to a pull request, and to a merge when the team allows it | the core, daemon and agent images, Helm and compose for the core, the steps CLI and CI packages, all of one version |
| docs | This repository: the blueprint of the whole family, kept as a loam docs repo | nothing; nobody installs it, and loam runs in its CI |

Each product is installed once, even when its parts run in different trust zones. A trust boundary
is drawn inside a repository, with directory ownership (CODEOWNERS), an import check that CI
enforces and a release workflow of its own ([0003](0003-plow-core-sealed.md)). It is never drawn
by adding a repository.

Two things a user needs are not repositories of this family. A company keeps its own config
repository (bounds, allowlists, waivers), and a trusted repository runs the privileged steps. Both are
created on the user's side from plow templates.

"The conveyor" means all four products working together. It is not a product and has no
repository.

## Consequences

- Each product is useful alone or in a small set: loam alone checks design documents; loam with
  vizzori reviews people's pull requests against their specs, with no agents; sluice alone gives
  safe model access with budgets; vizzori with sluice gives model review in CI with no key in CI;
  all four together carry a task to a pull request written by a bot.
- A new part goes into one of the five repositories, or onto the user's platform. A proposal for a
  sixth repository is answered by this record.
- Because a trust boundary lives inside a repository, it has to be enforced there, by checks a
  pull request cannot skip. [0003](0003-plow-core-sealed.md) says how for plow's core;
  [0002](0002-sluice-is-its-own-product.md) says why sluice is the one exception that is its own
  product.
- Each repository publishes the schemas of what it emits; there is no shared contracts package
  ([0014](0014-dependency-direction.md)).
