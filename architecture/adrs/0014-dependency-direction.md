# 14. Which product may depend on which

Status: accepted
Date: 2026-12-11

## Context

Four products that call each other can grow a cycle, after which none of them can be installed,
tested or released alone. A shared contracts package looks like a cure, but it becomes a fifth
product every other one depends on, and every schema change becomes a release of all of them.

## Decision

Dependencies point one way:

| Product | Depends on | How |
|---|---|---|
| loam | nothing | |
| sluice | nothing | |
| vizzori | loam, optionally | runs loam as a read-only process and reads its JavaScript Object Notation (JSON) envelope |
| vizzori | sluice, optionally | calls it over the Hypertext Transfer Protocol (HTTP) |
| plow | vizzori | as a library (model-free checks, spec-source adapters) and through its review application programming interface (API) |
| plow | sluice | over HTTP |
| plow | loam | only through vizzori's loam adapter |
| docs | nobody | describes all four, imports none |

Each repository publishes the schemas of what it emits: loam its `--json` envelope, vizzori its
verdict, sluice its API, plow its brief, report, job, config, workload identity profile and steps
protocol. There is no shared contracts package.

sluice verifies no CI token. Only plow reads the tokens a CI signs, by the profile its CI adapter
publishes ([0015](0015-one-api-over-code-hosts-and-cis.md)), so no product depends on another for a
CI's rules.

## Consequences

- loam and sluice can be installed and released with no other product present; vizzori with loam,
  sluice, both or neither.
- A consumer pins the producer's schema version, and the [version set](0010-version-set.md) proves
  a set of versions works together.
- An edge drawn against this direction in the model is a design change, made in a feature and
  recorded here.
