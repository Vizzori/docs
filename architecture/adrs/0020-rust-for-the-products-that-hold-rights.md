# 20. sluice is written in Rust, and new code in TypeScript

Status: accepted; narrowed on 2026-12-21 (only sluice stays in Rust; new code is TypeScript)
Date: 2026-12-19; narrowed 2026-12-21

Until 2026-12-21 this record was titled "sluice, vizzori and plow are written in Rust". Its file
name is kept so that links to it still resolve.

## Context

### 2026-12-19

sluice, vizzori and plow had no code yet. FEAT-1's Q14 chose TypeScript on Node.js for vizzori,
because plow, a pnpm monorepo ([0003](0003-plow-core-sealed.md)), loads vizzori's library in its own
process ([0014](0014-dependency-direction.md)). sluice's language was never decided.

All three held rights or ran where others are trusted less:

- sluice held every model provider key and reserved money before every request, on the path of
  every streamed answer ([0002](0002-sluice-is-its-own-product.md),
  [0007](0007-own-narrow-gateway.md)).
- plow's core held the signing key, the bot token and the journal. Its steps CLI and daemon ran in
  teams' own CI, on any CI system ([0015](0015-one-api-over-code-hosts-and-cis.md)). Its agent image
  ran beside untrusted code in a disposable VM ([0008](0008-attempt-in-disposable-vm.md)).
- vizzori's model-free checks read text an agent wrote, and plow's validator refused a patch on them
  ([0009](0009-validate-before-push.md)).

A fault in any of them is a leaked key, wrong money or a patch that should have been refused, not a
slow page. The rule that a step which cannot check refuses ([0011](0011-fail-closed.md)) is easiest
to keep where the compiler makes every state and every error be handled.

The library edge from plow to vizzori decided the rest. With vizzori in Rust and plow in TypeScript,
plow would load a native Node.js module built for every platform; with both in Rust, plow would
depend on vizzori's library as an ordinary crate.

### 2026-12-21

- plow is archived. Our own runner is new code in vizzori, written from scratch: no line of plow
  creates a VM ([0023](0023-new-code-goes-into-vizzori.md)). The library edge from plow to vizzori,
  which decided the language of the rest, is gone.
- Almost no old vizzori code moves over. Its service, databases, the part that learns rules from
  findings people rejected, rule storage and old path to a model, about 61% of its code, are
  proposed for removal: freeze the old code, then remove it in a separate commit once the
  ready-made review passes the trial. The trial ran on 2026-12-21, and the owner judged it passed on 2026-12-22.
  Removing the old code is still question 2 of section 10, the owner's call. Ideas move over; code
  does not ([services we need](../../research/services-we-need.md), sections 2, 7 and 10).
- sluice is half written in Rust. Its control part passes its own tests, which we have not run
  ourselves, and 74 tests are already written for the missing half. Finishing it is estimated at
  1,100 to 1,800 lines without tests; rewriting the control part with its tests is estimated at
  3,500 to 5,600 lines. Rewriting costs more than finishing
  ([own agents](../../research/own-agents.md), section 5).
- loam is TypeScript, and Node.js is on the owner's machine while Rust is not
  ([services we need](../../research/services-we-need.md), section 7). One person writes the code.

## Decision

- **sluice is written in Rust**, on a stable toolchain that its repository pins in its
  `rust-toolchain.toml`. It ships a static binary and a small image. Its quality gate is `rustfmt`,
  `clippy` with warnings as errors, the tests, and a coverage threshold.
- **All new code is TypeScript on Node.js**: the review program, the adapters for code hosts, the
  runner, the closed part and the page. It lives in vizzori as folders
  ([0023](0023-new-code-goes-into-vizzori.md)).
- **loam stays in TypeScript.** It exists and ships on npm, and vizzori runs it only as a process and
  reads its JSON envelope ([0014](0014-dependency-direction.md)).
- **Contracts stay language-neutral**: each product's `openapi.yaml`, the schemas each repository
  publishes ([0014](0014-dependency-direction.md)), and the Gherkin loam generates from the
  requirements. Integration tests are written against them before the code, and run against the
  built program.

What the 2026-12-19 version decided and no longer holds, because vizzori's new code is TypeScript
and plow is archived:

- vizzori and plow written in Rust;
- vizzori's library as a Rust crate that plow depends on, at the version the
  [version set](0010-version-set.md) pins;
- plow as one Cargo workspace, with the sealed core of [0003](0003-plow-core-sealed.md) read in
  Cargo's terms;
- plow's steps CLI as a static binary that runs in any CI with no language runtime;
- the console's server in Rust inside plow's workspace
  ([0019](0019-the-console-holds-no-right.md)). The page that takes the console's place is
  TypeScript. It has no server of its own ([0019](0019-the-console-holds-no-right.md)).

## Consequences

- Two languages for one person. sluice is built in Docker or in CI, so the owner's machine needs no
  Rust toolchain, and CI needs Node.js for everything else.
- No old vizzori code moves over as is. Its ideas do: the prompts, a second request that rechecks
  each finding, the rule that an unclear answer is a failure, and the line checks
  ([services we need](../../research/services-we-need.md), section 7).
- The argument of 2026-12-19, that the compiler makes every state and every error be handled, now
  covers sluice only. The closed part holds the code host's key in TypeScript; what protects it is
  the boundary of [0023](0023-new-code-goes-into-vizzori.md) and the checks the closed part runs,
  not the language.
- If sluice cannot be finished, a pinned LiteLLM takes its place behind the closed part's four calls
  ([0002](0002-sluice-is-its-own-product.md), [0007](0007-own-narrow-gateway.md); the stop rule is
  in [own agents](../../research/own-agents.md), section 5).
- FEAT-1's Q14 and FEAT-0's OQ-32 were answered by the 2026-12-19 version of this record, and both
  features still say Rust. They follow this narrowed record when they are rewritten.
- In [0003](0003-plow-core-sealed.md), the reading of plow's tooling as a Cargo workspace lapses with
  plow. 0003 still describes plow, and like the other records of the old design it is edited stage
  by stage.
