# 20. sluice, vizzori and plow are written in Rust

Status: accepted
Date: 2026-12-19

## Context

sluice, vizzori and plow have no code yet. FEAT-1's Q14 chose TypeScript on Node.js for vizzori,
because plow, a pnpm monorepo ([0003](0003-plow-core-sealed.md)), loads vizzori's library in its own
process ([0014](0014-dependency-direction.md)). sluice's language was never decided.

All three hold rights or run where others are trusted less:

- sluice holds every model provider key and reserves money before every request, on the path of
  every streamed answer ([0002](0002-sluice-is-its-own-product.md),
  [0007](0007-own-narrow-gateway.md)).
- plow's core holds the signing key, the bot token and the journal. Its steps CLI and daemon run in
  teams' own CI, on any CI system ([0015](0015-one-api-over-code-hosts-and-cis.md)). Its agent image
  runs beside untrusted code in a disposable VM ([0008](0008-attempt-in-disposable-vm.md)).
- vizzori's model-free checks read text an agent wrote, and plow's validator refuses a patch on them
  ([0009](0009-validate-before-push.md)).

A fault in any of them is a leaked key, wrong money or a patch that should have been refused, not a
slow page. The rule that a step which cannot check refuses ([0011](0011-fail-closed.md)) is easiest
to keep where the compiler makes every state and every error be handled.

The library edge from plow to vizzori decides the rest. With vizzori in Rust and plow in TypeScript,
plow would load a native Node.js module built for every platform; with both in Rust, plow depends
on vizzori's library as an ordinary crate.

## Decision

- **sluice, vizzori and plow are written in Rust**, on a stable toolchain that each repository pins
  in its `rust-toolchain.toml`.
- **vizzori's library is a Rust crate** that plow depends on, at the version the
  [version set](0010-version-set.md) pins. No foreign-function boundary lies between them.
- **plow is one Cargo workspace** instead of one pnpm monorepo. The sealed core stays as
  [0003](0003-plow-core-sealed.md) decides it, in Cargo's terms: the core's crates live in one
  directory; CODEOWNERS covers that directory, the root `Cargo.toml`, `Cargo.lock`, the
  dependency-check config, the core's Dockerfile and its release workflow; and the import allowlist
  is a required check over the workspace's dependency graph, in which a core crate depends only on
  core crates, vizzori's crates and external crates pinned in `Cargo.lock`.
- **Each product ships static binaries and small images.** plow's steps CLI runs in any CI with no
  language runtime installed.
- **loam stays in TypeScript.** It exists and ships on npm, and vizzori runs it only as a process and
  reads its JSON envelope ([0014](0014-dependency-direction.md)).
- **The console's browser front end is TypeScript**; its server is a part of plow's workspace, in
  Rust, and holds no right ([0019](0019-the-console-holds-no-right.md)).
- **Contracts stay language-neutral**: each product's `openapi.yaml`, the schemas each repository
  publishes ([0014](0014-dependency-direction.md)), and the Gherkin loam generates from the
  requirements. Integration tests are written against them before the code, and run against the
  built binary.

## Consequences

- Code is slower to write than in TypeScript, and plow, the largest product, pays the most. That
  is accepted for the parts that hold rights.
- Not every code host has a maintained Rust client. plow's adapters call each host's API
  themselves, which the per-host guarantees of [0015](0015-one-api-over-code-hosts-and-cis.md)
  required anyway.
- FEAT-1's Q14 and FEAT-0's OQ-32 are answered by this record. In
  [0003](0003-plow-core-sealed.md), "pnpm monorepo", "the lock file and root pnpm files" and "the
  import-check config" now read as the Cargo workspace, `Cargo.lock` with the root `Cargo.toml`, and
  the dependency-check config; the rest of 0003 holds unchanged.
- The three products share one toolchain and one quality gate: `rustfmt`, `clippy` with warnings
  as errors, the tests, and a coverage threshold.
