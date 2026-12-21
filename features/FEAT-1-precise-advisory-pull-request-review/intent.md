---
feature: FEAT-1
title: Precise advisory pull request review
status: proposed
owner: ybotok
---

# Precise advisory pull request review

## Why

AI review bots were meant to take load off human reviewers. In practice most of them add to it.
The research behind vizzori ([open-source AI code review, November 2026](https://github.com/Vizzori/vizzori/blob/main/research/2026-11-23-oss-ai-code-review.md))
found the same picture across tools:

- **Their comments are mostly ignored.** Across 16 open-source review tools that run in CI, in 178
  repositories, code changed after only 0.9–19.2% of valid AI comments, against 60% of human ones
  (arXiv 2508.18771). On the SWR-Bench benchmark of real pull requests the best approach scores an
  F1 of about 19%.
- **The same complaints recur in every tracker:** the whole diff re-reviewed on every push,
  duplicate comments, comments on the wrong lines, green checks with no review behind them,
  breakage when a model changes, and no memory of what a team already rejected.
- **What works is the machinery around the model, not the model.** Uber, ByteDance, Atlassian and
  Greptile reached 40–75% of comments addressed only by verifying findings, suppressing what nobody
  acts on, deduplicating across pushes and filtering with what developers actually did (Greptile:
  19% to 55% addressed). Rules matter as much: without its 219-rule taxonomy, ByteDance's precision
  fell from 57% to 17%. Filters trained on real outcomes are the one lever almost no open-source
  tool has.
- **A reviewer is an attack surface.** Crafted pull request text made AI reviewers miss
  re-introduced vulnerabilities in 32 of 33 attempts (arXiv 2603.18740), and a hosted reviewer that
  ran a repository's linter configuration exposed a key with write access to about a million
  repositories.

Teams also differ: one models domain data with value objects, another with thin data transfer
objects (DTOs); one keeps requirements in loam, another in OpenSpec, a knowledge base or a single
tracker ticket. A reviewer that hard-codes one practice is wrong for everyone else.

vizzori exists to be the reviewer those findings describe, and nothing more: a review core with a
contract. It returns few findings, each verified and placed on the line it discusses; reviews by
the rules each project registered; never repeats itself; never decides; cannot be steered by what
it reads; and becomes measurably better over time, adopting a change to how it reviews only when a
replay on stored requests proves it.

## Scope

One new service, **vizzori**, and the first of what it ships: its review service, a daemon made of
seven bounded contexts — Intake (the contract edge, which keeps nothing), Archive, Review engine,
Rule registry, Outcomes, Tuning (started only by its own scheduler) and Model access. Each owns its
store, is entered only through its port and left only through its own client for each dependency.
Models are reached only through Model access, which leads only to sluice, the family's model
gateway; vizzori holds no model provider key (Q18). The service's boundary is the contract in
[specs/vizzori/openapi.yaml](specs/vizzori/openapi.yaml): review and audit requests in, results out,
feedback in, rules and the report for maintainers.

vizzori's library, command-line tool (CLI) and continuous integration (CI) package, which hold the
model-free checks and the spec-source adapters, come in a later vizzori feature (Q19 to Q21). sluice
is designed by FEAT-0, the feature that founds the product family; this feature draws it at the
product level only ([decision 0001](adrs/0001-sluice-placed-by-two-features.md)).

Deliberately out of scope, because they belong to whoever integrates vizzori:

- Talking to a code host, whichever one it is, and publishing anything there.
- Gathering context in the review service: following links, reading trackers, knowledge bases or
  specification tools. vizzori's spec-source adapters do that in the integrator's process (Q20).
- Deciding which human roles exist; vizzori takes the role the integrator states.
- Scheduling: nightly audits are requests the integrator sends.
- A user interface, and committing fixes on anyone's behalf. vizzori's CLI comes in a later vizzori
  feature (Q19).

Also out of scope: running the code under review — builds, tests or its linters — and blocking,
approving or merging anything. A refusal on vizzori's model-free checks is plow's validator's, never
the review service's (Q21).

## How to read this feature

One new service, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first — what an
integrator and a maintainer get from vizzori — then [specs/vizzori/openapi.yaml](specs/vizzori/openapi.yaml),
the contract, and [specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md), the obligations that keep it
safe and honest. The pictures are the views in [delta.likec4](delta.likec4): `feat_1` shows who
talks to vizzori, `feat_1_vizzori` the seven contexts with the stores each one owns, and one view per
context shows its inside. Five flows under [specs/vizzori/usecases/](specs/vizzori/usecases/)
walk through them step by step: a review of one revision, feedback becoming outcomes, a disputed
finding, an escalation that starts an area audit, and a learned rule earning its place.

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| vizzori works with any integration and any requirements practice | CONTRACT-REVIEW-REQUEST, CONTRACT-REVIEW-RESULT, CONTRACT-CONTEXT, CONTRACT-FEEDBACK, CONTRACT-REFUSALS, ARCH-CONTRACT-BOUNDARY | spec.md, openapi.yaml, arch.spec.md |
| Each project reviews by its own rules, and a change cannot rewrite them | RULES-LAYERS, RULES-CONVENTIONS, RULES-REGISTERED-ONLY, RULES-CITED, ARCH-RULE-RESOLUTION | spec.md, arch.spec.md |
| Every number in vizzori's behaviour is configurable | RULES-PARAMETERS | spec.md |
| Each part of vizzori owns its data and is reached only through its port | ARCH-CONTRACT-BOUNDARY, ARCH-DATA-OWNERSHIP, ARCH-PORTS-ONLY | arch.spec.md |
| A reviewer gets few findings, and each one is worth reading | REVIEW-SILENCE, REVIEW-FAILURE-SCENARIO, REVIEW-VERIFIED, REVIEW-INTRODUCED-ONLY, REVIEW-CATEGORIES, REVIEW-BUDGET, ARCH-PIPELINE-ORDER | spec.md, arch.spec.md |
| A finding points exactly where the problem is | REVIEW-ANCHOR | spec.md |
| A new revision never brings back a finding already made | REVIEW-INCREMENTAL, ARCH-FINDING-IDENTITY | spec.md, arch.spec.md |
| Whoever fixed a finding learns whether the fix works | REVIEW-FIX-CHECK, ARCH-FIX-CHECK | spec.md, arch.spec.md |
| The requirements of a change are checked, whatever form they take | REVIEW-EXPECTATIONS, REVIEW-CONTEXT-TRUST | spec.md |
| People stay the decision-makers, and a missing review never looks clean | REVIEW-ADVISORY, REVIEW-FAIL-LOUD | spec.md |
| Cost and time stay bounded | REVIEW-LIMITS, ARCH-SINGLE-EGRESS, ARCH-LIMITS-AT-GATEWAY, ARCH-GATEWAY-RETRIES | spec.md, arch.spec.md |
| vizzori looks as deep as the change needs, and says how sure it is | DEPTH-CONFIDENCE, DEPTH-BANDS, DEPTH-EXTENDED, AUDIT-REQUEST, AUDIT-ON-ESCALATION, ARCH-ASYNC-AUDIT | spec.md, arch.spec.md |
| A disputed finding gets one honest second look | DIALOG-REVERIFY, ARCH-REVERIFY-ONCE, uc_dispute | spec.md, arch.spec.md, usecases/dispute.likec4 |
| It improves by itself, and proves each improvement | LEARN-OUTCOMES, LEARN-REPLIES, LEARN-METRIC, LEARN-RULE-CANDIDATES, LEARN-RULE-VALIDATION, LEARN-RULE-LIFECYCLE, LEARN-GATE, LEARN-MISSED, LEARN-DEPTH-CALIBRATION, ARCH-OUTCOMES-FROM-FACTS, ARCH-LEARNING-PIPELINE, ARCH-REPLAY-ISOLATION | spec.md, arch.spec.md |
| Learning can never switch safety off | LEARN-RULE-EFFECTS, REVIEW-CONTEXT-TRUST | spec.md |
| Safe to feed with attacker-controlled text | REVIEW-UNTRUSTED, ARCH-NO-EXECUTION, ARCH-SINGLE-EGRESS, ARCH-PURE-ENGINE, ARCH-IMMUTABLE-RECORDS, ARCH-PROJECT-ISOLATION | spec.md, arch.spec.md |
| No lock-in to one model vendor | MODEL-CHOICE, ARCH-SINGLE-EGRESS | spec.md, arch.spec.md |

## Decisions

Answered on 2026-11-24 from the options compared for each question. Each decision is already
written into the requirements, the contract or the model named beside it.

| ID | Decision | Applied in |
|---|---|---|
| Q1 | PostgreSQL with one schema per context, each read and written only through its own repository's database role; snapshot file blobs in object storage that only Archive reaches | ARCH-DATA-OWNERSHIP; `archive.blobs` |
| Q2 | Results are fetched, and a fetch may wait up to 60 seconds (long polling). vizzori never calls an integrator back; webhooks, if ever needed, come as a Notifier context of their own | CONTRACT-REVIEW-RESULT; `wait` in openapi.yaml |
| Q3 | A snapshot is a manifest of paths and content digests, and each file is uploaded once (`putSnapshot`, `uploadBlob`). Requests, manifests and feedback are kept for good; a blob is removed only when no pinned replay request references it and it is older than the retention period the deployment configures | CONTRACT-REVIEW-REQUEST, ARCH-IMMUTABLE-RECORDS |
| Q4 | The verifier uses a model of a different provider family than the proposer; a verdict below 0.7 confidence gets a second sample and both must confirm. Calibration on outcomes follows once about 200 outcomes per project exist | REVIEW-VERIFIED |
| Q5 | Expert starting weights as parameters — public symbols 0.3, cross-cutting code 0.3, dependency manifests 0.2, modules touched 0.15, size 0.05, declared architecture 0.3; a dependency the code adds and a C4 delta in the context does not declare is a hard trigger; per-project calibration after about 200 decisions | DEPTH-CONFIDENCE, LEARN-DEPTH-CALIBRATION |
| Q6 | The architecture components the context names for the changed paths and their neighbours; otherwise the changed symbols and their callers to depth 2, found by parsing; otherwise top-level modules and their importers | AUDIT-ON-ESCALATION |
| Q7 | Two levels: touched (the lines or their enclosing function changed) and confirmed addressed (the final revision no longer produces the finding); the usefulness figure counts confirmed addressed only | LEARN-OUTCOMES, LEARN-METRIC, ARCH-OUTCOMES-FROM-FACTS |
| Q8 | Two stages: deterministic groups by category or rule, path scope and syntax shape, then embedding similarity of claims inside a group, starting at 0.85 and tuned by replay | LEARN-RULE-CANDIDATES |
| Q9 | A hard floor — no confirmed addressed high or critical finding lost, no new miss — then utility (addressed − 0.5 × dismissed − 2 × missed) up by at least 1 with its bootstrap lower bound above zero, on a stratified sample of 300 with every reported miss, within a spend limit per replay | LEARN-GATE |
| Q10 | Risk-based: a downgrade within a path or a layer activates by itself; a withholding rule, or one covering the whole project, waits for a maintainer; the mode is a parameter | LEARN-RULE-LIFECYCLE |
| Q11 | Security, data loss and concurrency by default; security and data loss can never be removed | LEARN-RULE-EFFECTS |
| Q12 | One daemon per organization; every record carries its organization and project, so a multi-tenant daemon later is a migration, not a rewrite | ARCH-PROJECT-ISOLATION |
| Q13 | Never in vizzori. Requiring an acknowledgement of critical or high findings before merge is the integrator's policy, fed by vizzori's severities | REVIEW-ADVISORY |
| Q15 | Keys live in the daemon's deployment secrets as hashes only, with up to two active keys per role and project for rotation without downtime; short-lived OIDC tokens from CI come later, as a feature of their own | ARCH-CONTRACT-BOUNDARY |
| Q16 | Model access's deployment configuration defines each connection profile as one of the request formats sluice passes through and a reference to the client certificate sluice's trusted edge accepts, kept in a vault or a cloud secret manager; a project only names a profile. Until 2026-12-11 a profile named a provider endpoint and its secret; Q18 replaced that | ARCH-SINGLE-EGRESS, MODEL-CHOICE |
| Q17 | Learning splits into Outcomes (per event) and Tuning (on schedule, entered only by its scheduler); Tuning pulls reported misses from Outcomes, so the dependencies stay acyclic | `outcomes`, `tuning` in delta.likec4; ARCH-PORTS-ONLY, ARCH-LEARNING-PIPELINE |

Answered on 2026-12-11, to bring vizzori in line with the product family that FEAT-0 founds. Each one
closes a question FEAT-0's intent asked vizzori's owner, named beside it.

| ID | Decision | Applied in |
|---|---|---|
| Q14 | Rust, decided on 2026-12-19 ([decision 0020](../../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md)); until then TypeScript on Node.js 22 or newer. vizzori's library is a Rust crate that plow, also in Rust, depends on in its own process ([decision 0014](../../architecture/adrs/0014-dependency-direction.md)), so the review service, the library and plow share one language. The requirements and the contract do not depend on it | all requirements; FEAT-0's OQ-32 |
| Q18 | In this feature, sluice is vizzori's only way to a model, and vizzori holds no model provider key: every model call in the family passes the gateway that holds those keys ([decision 0002](../../architecture/adrs/0002-sluice-is-its-own-product.md), [decision 0007](../../architecture/adrs/0007-own-narrow-gateway.md)). The Model gateway context becomes Model access: its profile router resolves a connection profile, and its sluice client, the only code that opens a connection out, reaches only sluice's trusted edge. Retries follow sluice's answers: a rate limit after its `Retry-After`, a server error with backoff, a spent budget never. vizzori where no sluice is installed is Q24 | ARCH-SINGLE-EGRESS, ARCH-LIMITS-AT-GATEWAY, ARCH-GATEWAY-RETRIES, MODEL-CHOICE, REVIEW-FAIL-LOUD; `gateway` in delta.likec4; FEAT-0's OQ-1 |
| Q19 | vizzori ships this review service with its API, as FEAT-0's description of vizzori says, and also the library, CLI, CI package and verdict schema that [decision 0001](../../architecture/adrs/0001-five-repositories.md) lists. The library and the CLI hold the model-free checks and the spec-source adapters, and come in a later vizzori feature; this feature designs the review service only. What the verdict holds is FEAT-0's OQ-30, still open | Scope; `svc_vizzori` in delta.likec4; FEAT-0's OQ-2 |
| Q20 | The spec-source adapters, the loam adapter among them, run in the integrator's process: in plow, or in vizzori's CLI in a team's CI. The review service still fetches nothing: the units and their scenarios reach it as context in `submitReview` ([decision 0006](../../architecture/adrs/0006-plow-works-without-loam.md), [decision 0014](../../architecture/adrs/0014-dependency-direction.md)) | CONTRACT-CONTEXT; FEAT-0's OQ-3 |
| Q21 | The model-free checks live in vizzori's library beside the adapters and run in the integrator's process. A refusal on them is plow's validator's, never vizzori's: the review service stays advisory and blocks nothing ([decision 0006](../../architecture/adrs/0006-plow-works-without-loam.md)) | REVIEW-ADVISORY; FEAT-0's OQ-4 |
| Q22 | A connection profile names one of the three request formats sluice passes through ([decision 0002](../../architecture/adrs/0002-sluice-is-its-own-product.md)); FEAT-0's flows draw the Messages format | MODEL-CHOICE; `ModelChoice` in openapi.yaml; FEAT-0's OQ-12 |
| Q23 | The review service holds a client certificate that sluice's trusted edge accepts, and uses it for every review whoever its integrator is: an integrator reaches a model only through the review contract, never with a prompt of its own. vizzori's CLI run in a team's CI is not a trusted caller: it never reaches the trusted edge, holds no provider key, asks sluice for a short-lived key for its job, and gives an advisory result that is never a validate verdict. How that key is issued, and who checks the job it is for, is FEAT-0's OQ-6 | ARCH-SINGLE-EGRESS; vizzori's side of FEAT-0's OQ-6 |

Answered on 2026-12-15, with FEAT-0's OQ-53.

| ID | Decision | Applied in |
|---|---|---|
| Q27 | On each later revision vizzori checks the findings it returned before whose code changed, and answers `fixed`, `still_present` or `unclear` in the result, from the code alone. It stays advice: whether an answer closes a finding for a merge is the integrator's setting | REVIEW-FIX-CHECK, ARCH-FIX-CHECK; `earlierFindings` in openapi.yaml |

## Open questions

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| Q24 | Can vizzori reach a model where no sluice is installed? [Decision 0014](../../architecture/adrs/0014-dependency-direction.md) makes sluice an optional dependency of vizzori, and [decision 0001](../../architecture/adrs/0001-five-repositories.md) says vizzori with sluice gives model review with no key in CI | vizzori without sluice | vizzori owner | not in this feature, which reaches models only through sluice; a deployment without sluice gets model review from a later vizzori feature, which may bring back a provider connection of vizzori's own, as Q16 first had it |
| Q25 | Which sluice team pays for a project's model requests? sluice takes the paying team from the `Sluice-Team` header, and vizzori knows organizations and projects, not teams. A sluice team holds one provider key, so Q4's verifier from another provider family needs a second team | ARCH-SINGLE-EGRESS, REVIEW-VERIFIED | vizzori owner | the deployment configuration of Model access names the paying team for each project and connection profile; nothing in a request can change it |
| Q26 | sluice passes through only the three request formats, with no embeddings route, so the `embed` step has no way to a model. Where do the embeddings of Q8's second stage come from: a route sluice adds, or an embedding model vizzori runs itself, opening no connection? | LEARN-RULE-CANDIDATES; the `embed` step of MODEL-CHOICE | vizzori owner, sluice owner | until one exists, rule candidates are grouped by Q8's first, deterministic stage only |

The family leaves more questions that touch vizzori open, in FEAT-0's intent: OQ-5 (how review levels
0 to 2 map onto this feature's depth and area audit), OQ-6 (how vizzori's CLI gets a key, and
who checks its job), and OQ-27 (which loam commands the loam adapter runs). This feature does not decide them.
