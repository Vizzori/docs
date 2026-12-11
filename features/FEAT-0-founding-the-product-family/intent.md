---
feature: FEAT-0
title: Founding the product family
status: proposed
owner: ybotok
---

# Founding the product family

## Why

Teams want artificial intelligence (AI) coding agents to take on routine work inside their own continuous integration
(CI): one unit of a feature, a failing test, a dependency bump. They want a pull request a person
can review at the end. Running an agent that way today means handing it what it should never hold.

- **Keys and write rights.** An agent's command-line tool (CLI) expects a model provider key in its
  environment, and a CI job usually carries a token that can push. The agent reads text it did not
  write: the repository, issues, dependency code. Any of that text can carry instructions. If the
  environment holds a key or a write token, a crafted text can use it.
- **Checks that run too late.** A patch that edits the CI configuration, weakens the test that
  judges it, or hides an instruction in invisible characters does its harm when it is pushed,
  before any person reviews it.
- **Money with no natural stop.** An agent loop spends tokens until something stops it. A budget on
  a key is not a budget on a task, and an outage of whatever counts the money must not turn into
  unlimited spending.
- **One process for everyone.** Teams work differently: tests first with a gate, code first and tests after,
  or code and tests in two separate CI runs. A few keep their requirements in loam; many use OpenSpec,
  Kiro, Spec Kit or a plain issue. A tool that fixes one order or one spec format fits only its
  authors.
- **A gateway in the chain of trust.** Whatever holds the provider keys and counts the money is as
  sensitive as an identity provider. A large general-purpose gateway brings its upstream's code and
  release lines into that chain.

The family answers each of these with a product that also works on its own. **loam** keeps the
design as checked plain files. **plumb** judges one change, from a person or an agent. **sluice**
holds the model keys and the budgets. **plow** carries a task from its spec to a pull request,
while the agent only proposes a patch: the key is added outside the agent's virtual machine (VM),
the patch is checked before any push, only a bot writes to the code host, and people approve. All four
together are "the conveyor".

This feature founds that family in this docs repo. It brings in sluice and plow, places the systems
around them, and records the decisions and obligations that hold the four products together.

## Scope

What this feature does:

- **Introduces sluice**, the narrow model gateway: the attempt edge, the trusted edge, the key
  broker, the core, the budget store and the mock provider. Its requirements and contract are in
  [specs/sluice/](specs/sluice/).
- **Introduces plow**, which carries a task to a pull request. Its sealed core is the core service, the journal, the config
  resolver, the inputs server, the validator, the verdict signer, the bot-applier and the
  post-merge reconciler. Its parts without rights are the client, the agent image and the metrics
  gate. It reaches code hosts, CIs and trackers only through ports, each served by a platform
  adapter, and a capability an adapter lacks turns its feature off
  ([decision 0015](../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)). Requirements
  and contract are in [specs/plow/](specs/plow/).
- **Places the systems outside the family** that plow and sluice reach: the code host, the CI
  system, the package mirror,
  the metrics backend, the secret manager, the team CI that drives plow, and the developer.
- **Draws plumb's place in the family** at the product level only, co-tagged with FEAT-1
  ([decision 0003](adrs/0003-plumb-placed-by-two-features.md)).
- **Adds one architecture requirement to loam**: other products run it as a read-only process and
  read its JavaScript Object Notation (JSON) envelope ([specs/loam/](specs/loam/)). loam's own baseline is adopted from its code
  separately, as a draft, under `services/loam/`.
- **Records the family's decisions**: fifteen system decisions in `architecture/adrs/`, seven
  obligations in `architecture/obligations.yaml`, and eight fleet flows in [usecases/](usecases/),
  each applying one obligation.

What it deliberately leaves to FEAT-1: plumb's interior, its stores, and its review contract
(`submitReview`, `getReview`), which this feature only calls. FEAT-1 was written before this
feature and has since been edited to match it: plumb reaches models only through sluice and holds
no provider key, its review service is one of plumb's deliverables, and FEAT-1 draws sluice at the
product level only, by its own decision 0001. FEAT-1's decisions answer most of the open questions
below that asked plumb's owner, and each such row names the decision. Where FEAT-1 and the family
design still differ, the difference is an open question below.

What it leaves to later plumb features: the model-free checks as a library, the spec-source
adapters, plumb's CLI and CI package, and review levels 1 and 2 (OQ-2, OQ-4, OQ-5). No feature
yet gives the library's calls, what each check returns or an adapter's output schema, so no part of
plow that uses them can be built against plumb until the plumb feature that defines them is written:
intake and the sweep read units through the adapters (PLOW-INTAKE, PLOW-SWEEP), the review step
reads its spec context through them (PLOW-REVIEW), the validate step runs the model-free checks
(PLOW-VALIDATE, PLOW-ARCH-VERDICT-BEFORE-PUSH), the adapters name the protected folders (PLOW-ARCH-PROTECTED-PATHS), the spec is
read through them at the base SHA (PLOW-ARCH-READ-FROM-BASE), and plow loads the library in its own
process (PLOW-ARCH-PLUMB-INTEGRATOR).

Out of scope altogether:

- how a platform deploys the family: runner pools, the VM isolation technology, network policy;
- the company's config repository and the trusted repository, which users create from plow templates;
- the learning loop around review: review sets (all findings on one pull request head, answered by one fix attempt) and rules learned from rejected findings, beyond what FEAT-1 designs inside plumb;
- the agent harness registry and each harness adapter in detail (a harness is the agent's command-line tool an attempt runs, such as OpenCode, Claude Code or Codex);
- every platform adapter other than GitLab's, each a later feature; the ports, the capability
  mechanism and the GitLab adapter are in scope;
- using this docs repo as plow's own task source.

## How to read this feature

Start with the picture: the `feat_0` view in [delta.likec4](delta.likec4) shows who talks to whom
across the family, `feat_0_sluice` and `feat_0_plow` show the inside of the two new products, and
`feat_0_sealed_core` shows the parts of plow that hold rights and every system they reach.
Then read the decisions, [0001](../../architecture/adrs/0001-five-repositories.md) first, and the
seven obligations they ground. Then each product: [specs/sluice/spec.md](specs/sluice/spec.md) and
[specs/plow/spec.md](specs/plow/spec.md) say what each promises a caller, the `openapi.yaml` beside
each is the contract, and each `arch.spec.md` says how the obligations are kept. The eight flows in
[usecases/](usecases/) walk one obligation each across the products; the flows under
`specs/<product>/usecases/` walk inside one product.

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| An agent never holds a model key or a write right | PLOW-ATTEMPT, PLOW-ARCH-NO-KEY-IN-VM, SLUICE-ATTEMPT-KEY, SLUICE-ARCH-KEY-AT-EDGE, SLUICE-ARCH-KEYS-IN-CORE, `flow_attempt` | [plow](specs/plow/arch.spec.md), [sluice](specs/sluice/arch.spec.md), [attempt.likec4](usecases/attempt.likec4) |
| Nothing reaches a code repository unchecked | PLOW-VALIDATE, PLOW-APPLY, PLOW-ARCH-VERDICT-BEFORE-PUSH, PLOW-ARCH-PROTECTED-PATHS, `flow_validate_and_apply`, `flow_protected_path_refused` | [plow](specs/plow/spec.md), [validate-and-apply.likec4](usecases/validate-and-apply.likec4), [protected-path-refused.likec4](usecases/protected-path-refused.likec4) |
| One writer to code repositories, and plow never approves | PLOW-ARCH-SINGLE-WRITER, PLOW-ARCH-NO-APPROVAL, PLOW-MERGE, `flow_bot_writes`, `flow_merge` | [plow](specs/plow/arch.spec.md), [bot-writes.likec4](usecases/bot-writes.likec4), [merge.likec4](usecases/merge.likec4) |
| Spending stops before the money runs out, and never passes by default | PLOW-BUDGETS, PLOW-NO-PROGRESS, SLUICE-BUDGET-REFUSAL, SLUICE-ATTEMPT-SPEND, SLUICE-REVOKE, SLUICE-ARCH-RESERVE-FIRST, SLUICE-ARCH-METERING, `flow_budget` | [sluice](specs/sluice/spec.md), [plow](specs/plow/spec.md), [budget.likec4](usecases/budget.likec4) |
| Any agent tool works through the gateway unchanged | SLUICE-PASS-THROUGH, SLUICE-REQUEST-CHECKS, SLUICE-TOKEN-COUNT, SLUICE-MODEL-LIST | [sluice](specs/sluice/spec.md) |
| Each team runs its own process, and a person can do any stage | PLOW-STEPS-CLI, PLOW-PROVIDE, PLOW-CONFIG-EXPLAIN, PLOW-COMMANDS, PLOW-EVENTS, PLOW-ARCH-DRIVER | [plow](specs/plow/spec.md) |
| plow works without loam, and a task cannot change what judges it | PLOW-INTAKE, PLOW-ARCH-READ-FROM-BASE, LOAM-ARCH-RUN-AS-PROCESS, `flow_task_from_source` | [plow](specs/plow/arch.spec.md), [loam](specs/loam/), [task-from-source.likec4](usecases/task-from-source.likec4) |
| Every change is reviewed, and a missing review never looks clean | PLOW-REVIEW, PLOW-ARCH-PLUMB-INTEGRATOR, SLUICE-ARCH-TRUSTED-EDGE, `flow_review` | [plow](specs/plow/spec.md), [review.likec4](usecases/review.likec4) |
| A merge that bypassed the record calls a person | PLOW-RECONCILE, PLOW-ARCH-RECONCILE, `flow_merge` | [plow](specs/plow/spec.md), [merge.likec4](usecases/merge.likec4) |
| Every step is on record, and verification is its own step | PLOW-VERIFY, PLOW-ARCH-JOURNAL | [plow](specs/plow/arch.spec.md) |
| A deploy whose metrics are missing is not healthy | PLOW-GATE, PLOW-ARCH-GATE | [plow](specs/plow/spec.md) |
| The trusted parts cannot be changed or reached from the untrusted ones | PLOW-ARCH-SEALED-CORE, SLUICE-TEAMS, SLUICE-TICKETS, SLUICE-ARCH-BROKER, SLUICE-ARCH-ADMIN-LISTENER | [plow](specs/plow/arch.spec.md), [sluice](specs/sluice/arch.spec.md) |
| No lock-in to one gateway | PLOW-ARCH-GATEWAY-ADAPTER, [decision 0007](../../architecture/adrs/0007-own-narrow-gateway.md) | [plow](specs/plow/arch.spec.md) |
| plow is built against one API over code hosts and CIs, and a capability an adapter lacks turns its feature off, never on | PLOW-PORTS, PLOW-PORT-CODE-HOST, PLOW-PORT-CI, PLOW-PORT-TRACKER, PLOW-EVENT-INTAKE, PLOW-CAPABILITIES, PLOW-IDENTITY-TIERS, PLOW-ARCH-ADAPTER-CONFORMANCE, PLOW-ARCH-GITLAB-ADAPTER, SLUICE-ARCH-WORKLOAD-IDENTITY, [decision 0015](../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md) | [plow](specs/plow/spec.md), [sluice](specs/sluice/arch.spec.md) |
| Four products released apart and proven together | PLOW-ARCH-VERSION-SET, SLUICE-ARCH-MOCK | [plow](specs/plow/arch.spec.md), [sluice](specs/sluice/arch.spec.md) |

## Decisions

The system decisions are meant to outlive this feature, so they live in `architecture/adrs/`:

| # | Decision |
|---|---|
| [0001](../../architecture/adrs/0001-five-repositories.md) | Five repositories; trust boundaries go inside a repository |
| [0002](../../architecture/adrs/0002-sluice-is-its-own-product.md) | sluice is its own product; plow's core holds no provider key |
| [0003](../../architecture/adrs/0003-plow-core-sealed.md) | plow's core is sealed inside its monorepo |
| [0004](../../architecture/adrs/0004-driver-sets-step-order.md) | The driver sets the order of steps; the core and sluice are passive |
| [0005](../../architecture/adrs/0005-merge-is-configurable.md) | Merge is configurable; plow never approves |
| [0006](../../architecture/adrs/0006-plow-works-without-loam.md) | plow works without loam; the spec-source adapters live in plumb |
| [0007](../../architecture/adrs/0007-own-narrow-gateway.md) | Our own narrow gateway; LiteLLM only as a pilot bridge |
| [0008](../../architecture/adrs/0008-attempt-in-disposable-vm.md) | Each attempt runs in a disposable VM with no key |
| [0009](../../architecture/adrs/0009-validate-before-push.md) | A patch is validated before any push |
| [0010](../../architecture/adrs/0010-version-set.md) | One version set for the whole family |
| [0011](../../architecture/adrs/0011-fail-closed.md) | Every gate fails closed |
| [0012](../../architecture/adrs/0012-single-writer.md) | One writer to target repositories |
| [0013](../../architecture/adrs/0013-read-from-base.md) | Config and specs are read at the pinned base |
| [0014](../../architecture/adrs/0014-dependency-direction.md) | Which product may depend on which |
| [0015](../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md) | One API over code hosts and CIs; a missing capability fails closed |

Seven decisions stay with this feature, in [adrs/](adrs/). Three are only about how this feature
draws:
[0001 parts as containers](adrs/0001-parts-as-containers.md),
[0002 process and library edges](adrs/0002-process-and-library-edges.md) and
[0003 plumb placed by two features](adrs/0003-plumb-placed-by-two-features.md).
Four settle a point of one product's design. sluice's is
[0004 attempts registered before keys](adrs/0004-attempts-registered-before-keys.md); plow's are
[0010 a revert pull request a person merges](adrs/0010-revert-pull-request-a-person-merges.md),
[0011 a scheduled sweep stands in for the daemon](adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)
and [0012 a task waits for a person](adrs/0012-a-task-waits-for-a-person.md). These numbers count
apart from the system decisions above: this feature's 0010 is not the system's 0010.

The obligations, each tagged in [delta.likec4](delta.likec4) and applied by one fleet flow:

| Obligation | Decision | Fleet flow |
|---|---|---|
| `no-key-in-vm` | [0008](../../architecture/adrs/0008-attempt-in-disposable-vm.md) | `flow_attempt` |
| `fail-closed` | [0011](../../architecture/adrs/0011-fail-closed.md) | `flow_review`, `flow_budget` |
| `single-writer` | [0012](../../architecture/adrs/0012-single-writer.md) | `flow_bot_writes` |
| `verdict-before-push` | [0009](../../architecture/adrs/0009-validate-before-push.md) | `flow_validate_and_apply` |
| `protected-paths` | [0009](../../architecture/adrs/0009-validate-before-push.md) | `flow_protected_path_refused` |
| `read-from-base` | [0013](../../architecture/adrs/0013-read-from-base.md) | `flow_task_from_source` |
| `no-approval` | [0005](../../architecture/adrs/0005-merge-is-configurable.md) | `flow_merge` |

The words this feature brings are defined in [glossary/](glossary/), starting with
[attempt](glossary/attempt.md), [task](glossary/task.md) and [step](glossary/step.md). The words of
the one API over code hosts and CIs start with [code host](glossary/code-host.md),
[CI system](glossary/ci-system.md), [capability](glossary/capability.md) and
[step ticket](glossary/step-ticket.md).

## Open questions

FEAT-1 was edited to match the family design. A row that asked plumb's owner and that one of
FEAT-1's decisions answers names that decision; where FEAT-1 and the family design still differ,
the row stays open. The others are questions that the family, sluice, plow and loam documents leave
open. Each row states the default that is built if nobody answers it.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| OQ-1 | FEAT-1 gives plumb a model gateway of its own whose provider adapters hold the credentials (FEAT-1's Q16, MODEL-CHOICE, ARCH-SINGLE-EGRESS). The family keeps every provider key in sluice's core, and plumb calls sluice's trusted edge. Which holds? | the meaning of plumb → sluice; FEAT-1's Model gateway context | plumb owner | Answered in FEAT-1 (Q18, 2026-12-11): sluice holds every provider key. FEAT-1's Model gateway became Model access, whose sluice client reaches only sluice's trusted edge, with the edge's client certificate ([decision 0002](../../architecture/adrs/0002-sluice-is-its-own-product.md), [decision 0007](../../architecture/adrs/0007-own-narrow-gateway.md)) |
| OQ-2 | FEAT-1 draws plumb as one daemon with an application programming interface (API). The family also ships plumb as an npm CLI, a CI package and a library. Both? | the library edge plow → plumb | plumb owner | Answered in FEAT-1 (Q19, 2026-12-11): both. FEAT-1 designs the review service; the library, CLI and CI package, with the model-free checks and the spec-source adapters, come in a later plumb feature ([decision 0001](../../architecture/adrs/0001-five-repositories.md)) |
| OQ-3 | FEAT-1 says plumb fetches nothing and follows no link. In the family, plumb's loam adapter runs loam. Where does the adapter run? | plumb → loam; `flow_review` | plumb owner | Answered in FEAT-1 (Q20, 2026-12-11): in the integrator's process (plow, or the plumb CLI in a team's CI); the review service still fetches nothing and gets the units and scenarios in `submitReview` ([decision 0006](../../architecture/adrs/0006-plow-works-without-loam.md), [decision 0014](../../architecture/adrs/0014-dependency-direction.md)) |
| OQ-4 | The model-free checks (patch schema, `git apply --check`, limits, protected paths, hidden Unicode, secrets and personal data, test weakening) and the spec-source adapters are absent from FEAT-1. FEAT-1 goes further: it puts reading specification tools out of plumb's scope, as the integrator's job, and says plumb never blocks anything. [Decision 0006](../../architecture/adrs/0006-plow-works-without-loam.md) puts the adapters in plumb, and plow's validate step refuses a patch on these checks. Which holds? | the validator's library call, plow → plumb; the spec-source adapters | plumb owner | Answered in FEAT-1 (Q21, 2026-12-11): a later plumb feature adds both to plumb's library, which runs in the integrator's process; FEAT-1's review service still reads no specification tool, and the refusal is plow's validator's, never plumb's ([decision 0006](../../architecture/adrs/0006-plow-works-without-loam.md)) |
| OQ-5 | plumb's review levels 0 to 2 (level 0: a cheap-model review by plumb through the trusted edge; levels 1 and 2: a harness in a VM at plumb's request) differ from FEAT-1's triage-and-depth model. How do they map? | [review level](glossary/review-level.md), PLOW-REVIEW | plumb owner | level 0 is FEAT-1's normal depth; levels 1 and 2 are its escalation |
| OQ-6 | plumb run from a team's CI without plow cannot reach the trusted edge, which only plow's core and the trusted repository reach. What does it call? | plumb without plow | plumb owner, sluice owner | plumb's side answered in FEAT-1 (Q23, 2026-12-11): plumb's review service uses the trusted edge; plumb's CLI in a team's CI never does, holds no provider key, asks sluice for a short-lived key for its CI job, and gives an advisory result that is never a validate verdict. Still open for the sluice owner: how that key is issued, by default the way an attempt gets one (the key broker verifies the CI job's OpenID Connect (OIDC) workload identity token by the workload identity profile of its CI, and reserves the key's budget from the team's budget); and sluice's claim policy (SLUICE-ARCH-BROKER, SLUICE-ARCH-WORKLOAD-IDENTITY) admits only CI jobs of a CI on the strong identity tier, in one of the team's registered attempts repositories, on a protected ref and, where the CI's profile names the runner, on the agent runner pool, run for an attempt plow registered, so this path needs a policy of its own |
| OQ-7 | Which product owns the model patch check? | plow's validator → sluice's trusted edge | family owner | plow's validator, through the trusted edge |
| OQ-8 | Archive order: FEAT-0 calls FEAT-1's `submitReview` and `getReview`, and co-tags `svc_plumb`. | archiving FEAT-0 | family owner | FEAT-1 first ([decision 0003](adrs/0003-plumb-placed-by-two-features.md)) |
| OQ-9 | How is a one-time ticket minted and checked: registered through sluice's admin API, or signed by plow with a key sluice trusts? | `createTicket`, SLUICE-TICKETS | sluice owner | **Answered:** registered through `createTicket`, which reserves the attempt's budget and stores only the ticket's hash; plow's core hands the ticket to the attempt edge itself, never through the CI's variables (SLUICE-TICKETS). Reason: the design notes have plow's core issue a short-lived ticket bound to one attempt, which the gateway exchanges for a key, and none has plow sign tickets |
| OQ-10 | Who receives host webhooks, and how does reconciliation run without the daemon? | `receiveHostEvent`, `reconcileMerge` | plow owner | **Answered:** the daemon receives them, takes each only once the event intake of the platform adapter has authenticated it, and calls the matching steps. Without it, a scheduled `sweepRepository` reconciles every merge not yet reconciled through the code host port and reports a webhook the host turned off; the daemon calls the sweep too, so a missed delivery is caught, and from a host whose deliveries cannot be authenticated the daemon takes no webhook and the sweep works alone; `reconcileMerge` stays a step a team's CI may call after a merge (PLOW-SWEEP, PLOW-EVENTS, PLOW-EVENT-INTAKE, [decision 0011](adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)). Reason: the design notes reconcile on a schedule as well as by webhook, and run plow from a team's CI or cron without the daemon; gathering this into one scheduled call is this feature's own choice |
| OQ-11 | Do `/plow` commands work without the daemon? | PLOW-COMMANDS | plow owner | **Answered:** yes. The daemon hands each comment to the core; without it, the scheduled sweep applies the commands and plow markers it finds, and a marker whose setter the code host cannot name counts for nothing. Either way the core checks the author's right through the code host port, and re-runs a released task's CI through the CI port with the trigger identity, which holds less than maintain permission in the target repository (PLOW-COMMANDS, PLOW-SWEEP, PLOW-PORT-CODE-HOST, PLOW-PORT-CI, PLOW-CAPABILITIES, [decision 0011](adrs/0011-scheduled-sweep-stands-in-for-the-daemon.md)). Reason: the design notes let a marker or a comment re-run the team's CI in a team without the daemon, after the core checked the person's right; finding the comments through the scheduled sweep is this feature's own choice |
| OQ-12 | Which request formats does plumb send through sluice? | plumb → sluice operations | plumb owner | Answered in FEAT-1 (Q22, 2026-12-11): any of the three formats sluice passes through, named by a connection profile; Anthropic Messages is the one drawn ([decision 0002](../../architecture/adrs/0002-sluice-is-its-own-product.md)) |
| OQ-13 | What exactly is the top-level field allowlist for each request format, and the cap on output tokens (`max_tokens`)? | SLUICE-REQUEST-CHECKS | sluice owner | the fields each vendor documents for text and tool use, minus server-side tools |
| OQ-14 | What thresholds must sluice's canary meet before the LiteLLM bridge is switched off: the gap between metered spend and the provider's billing per team and day, a key's overspend at its budget under parallel requests, and the added latency? | [decision 0007](../../architecture/adrs/0007-own-narrow-gateway.md) | family owner | the bridge is switched off once one team has run on sluice through a canary with daily billing reconciliation inside the thresholds and the other teams have moved; the thresholds are recorded before work on sluice starts |
| OQ-15 | Are agent transcripts a third artifact out of the VM, with a schema and a size limit, or not kept? | [decision 0008](../../architecture/adrs/0008-attempt-in-disposable-vm.md) | plow owner | not kept: two channels only |
| OQ-16 | Does plow ever open a revert pull request itself, after a reconcile mismatch or a failed metrics gate? The design notes have the bot-applier open one (which a person merges) when a merge by plow disagrees with its record. PLOW-RECONCILE pauses plow merge for the team, opens an issue and calls a person, and reverts nothing; PLOW-GATE marks the task as waiting for a person. | PLOW-RECONCILE, PLOW-GATE | plow owner | **Answered:** yes, for a mismatch of the merge itself (who merged, the head or base of a merge by the bot, an approver who requested the task or is a bot) and for a failed metrics gate: the bot-applier opens a revert pull request, which plow never merges; a person merges or closes it. For a mismatch of the review, plow opens an issue, or writes a comment on the pull request where no tracker is configured (PLOW-PORT-TRACKER), has the merged code reviewed in depth and alerts the security owner, and a person decides whether to revert (PLOW-RECONCILE, PLOW-GATE, PLOW-ARCH-RECONCILE, [decision 0010](adrs/0010-revert-pull-request-a-person-merges.md)). Reason: the design notes open a revert pull request for an approval or merge mismatch and after a failed gate, and leave the revert to a person for a review mismatch |
| OQ-17 | On the identity-token path, how does sluice tie an attempt key to plow's record of the attempt? The key broker is meant to check the CI run and CI job against that record, and plow wants the key's budget to be the lower of the attempt limit and what is left of the task's budget, but sluice cannot see plow's record and no operation registers an attempt. | SLUICE-ATTEMPT-KEY, SLUICE-ARCH-BROKER, PLOW-BUDGETS; the `attemptId` of `getAttemptSpend` and `revokeAttemptKey` | sluice owner, plow owner | **Answered:** plow registers every attempt whose CI is on the strong identity tier through a new admin operation, `registerAttempt`, with the attempt's key budget (PLOW-BUDGETS), the key's lifetime and the run identity of its CI job, before the job exchanges its workload identity token; sluice reserves the whole budget at registration, and the key broker issues a key only for a token whose run identity matches the registration (SLUICE-REGISTER, SLUICE-ARCH-BROKER, SLUICE-ARCH-WORKLOAD-IDENTITY, [decision 0004](adrs/0004-attempts-registered-before-keys.md)). Below the strong tier the one-time ticket registers the attempt instead and reserves its budget the same way, and no run identity is registered (SLUICE-TICKETS). Reason: the design notes reserve the attempt's whole budget in the gateway's store when the attempt is created (no reservation, no key) and have the broker check the job against plow's record of the attempt. plow's side is written in PLOW-BUDGETS and PLOW-ARCH-GATEWAY-ADAPTER |
| OQ-18 | Which team pays for a request through the trusted edge, and may any trusted certificate name any team? | SLUICE-ARCH-TRUSTED-EDGE, SLUICE-ARCH-BROKER, the `Sluice-Team` header | sluice owner | **Partly answered:** the team named in `Sluice-Team` pays, and each caller key has a budget of its own reserved from that team's monthly budget (SLUICE-ARCH-BROKER). Reason: the design notes reserve every trusted-edge call on the caller's key from the team's budget, because the gateway knows no tasks. Still open: whether any trusted certificate may name any team, and how a caller sets its key's budget and scope (the design notes give plumb a key per team and pull request with a limit per pull request, and the validator a limit plow takes from the task's budget, but no operation carries either). Until it is answered, a certificate issued to plow's core or to the trusted repository may name any team, and a caller key's budget is the team's attempt budget |
| OQ-19 | When a client cuts a stream off, does sluice settle it by reading the provider's stream to its usage or by cancelling it, for each provider, and what does such a request cost until that is measured? | SLUICE-ARCH-RESERVE-FIRST, SLUICE-ARCH-METERING | sluice owner | the request stays reserved until it is settled or swept, and the record never shows less than was metered |
| OQ-20 | Does `revokeAttemptKey` close a stream that is still in flight, or let it finish? | SLUICE-REVOKE | sluice owner, plow owner | close it, and charge what was metered |
| OQ-21 | How long does an unused one-time ticket live, and how long does the key it buys live? | SLUICE-TICKETS, `TicketRequest` | sluice owner | **Partly answered:** the key lives for `keyTimeToLive`, which plow sets to the CI job's timeout, and never longer (reason: the design notes give the key a lifetime no longer than the job). Still open: the unused ticket's lifetime, which the design notes only call short; until it is answered, it expires after 300 seconds by default and 900 at most |
| OQ-22 | Do token counting (`count_tokens`) and the model list (`/v1/models`) stay open for a key whose budget is spent? | SLUICE-TOKEN-COUNT, SLUICE-MODEL-LIST | sluice owner | **Answered:** yes; both are free, so a spent budget never refuses them; the refusals they can still give are the ones SLUICE-TOKEN-COUNT and SLUICE-MODEL-LIST list (SLUICE-TOKEN-COUNT, SLUICE-MODEL-LIST). Reason: the design notes keep token counting free under a per-minute request limit, and pass both through the edge because coding agents need them to manage their context and pick a model |
| OQ-23 | sluice has users without plow ([decision 0002](../../architecture/adrs/0002-sluice-is-its-own-product.md)), but teams change only through the admin API, and its listener accepts only plow's admin client certificate. Who sets up teams, registers attempts, issues tickets and revokes keys where sluice runs without plow? | SLUICE-TEAMS, SLUICE-ARCH-ADMIN-LISTENER | sluice owner | as written: only plow's admin client; a deployment without plow has no admin client yet |
| OQ-24 | What are the numeric exit codes of the steps CLI for done, refused, waiting for a person and core unreachable? | PLOW-STEPS-CLI | plow owner | four distinct codes, published in the core's steps-protocol schema; the numbers are fixed at the first release and then change only as an API change |
| OQ-25 | Several values the requirements use have no product default: the review time after a green CI run, the daily cap per team on "no verdict" escalations, the budget above which a team lead must approve, the attempts allowed per stage, the rounds allowed to fix a failed CI run, the review budget per pull request and how much one deep review may spend, from that budget or, when the reconcile step has it run, from the team's budget, and the webhook timestamp window for a host that signs a delivery's timestamp. | PLOW-REVIEW, PLOW-BUDGETS, PLOW-RECONCILE, PLOW-COMMANDS, PLOW-NO-PROGRESS, PLOW-EVENTS, PLOW-EVENT-INTAKE | plow owner | **Answered in part:** the attempts per stage default to three and the rounds to fix a failed CI run to two, and a profile may change both (PLOW-NO-PROGRESS). Reason: the design notes set these stage limits. Still open, each set per profile in the config with no product default: the review time after a green CI run, the daily cap per team on "no verdict" escalations, the budget above which a team lead must approve, the review budget per pull request and how much one deep review may spend, from that budget or, when the reconcile step has it run, from the team's budget, and the webhook timestamp window for a host that signs a delivery's timestamp |
| OQ-26 | Should the edge from plow's validator to sluice carry the operation `createMessage`, so that plow's own validate flow can draw the model patch check as a hop? | `uc_plow_validate_apply`; the edge `svc_plow.validator -> svc_sluice` | family owner | no operation on that edge; the fleet flow `flow_validate_and_apply` draws the check as `createMessage`, and plow's own flow names it in the signer hop's title |
| OQ-27 | Which loam commands does plumb's loam adapter run? loam's half is answered: LOAM-READ-ONLY-CHECKS in `services/loam/spec.md` now names every command that writes nothing, `show`, `context` and `delta` among them, and says that `archive --dry-run` and `rebase --dry-run` take the docs lock and can complete an interrupted commit, so they are writers. Which of the read commands the adapter runs is plumb's choice. | LOAM-ARCH-RUN-AS-PROCESS | plumb owner | any command LOAM-READ-ONLY-CHECKS names, and never a `--dry-run` of a writer |
| OQ-28 | Does plumb's loam adapter refuse an envelope whose `version` is not the loam version the version set pins? | LOAM-ARCH-RUN-AS-PROCESS, [decision 0010](../../architecture/adrs/0010-version-set.md) | plow owner | **Answered:** yes. Every spec tool runs only at the version the version set pins, with its integrity checked, and output that names another version is refused like output that fails its schema (PLOW-INTAKE, PLOW-ARCH-READ-FROM-BASE). Reason: the design notes pin each spec tool's version and accept only output the adapter can check. The check itself belongs to plumb's loam adapter, which a later plumb feature builds |
| OQ-29 | Should loam's no-network promise say what holds in a partial clone, where a local `git show` can fetch from the remote? | LOAM-ARCH-NO-NETWORK in `services/loam/arch.spec.md` | loam owner | answered in LOAM-ARCH-NO-NETWORK: loam opens no connection itself and starts git with its own environment unchanged. In a partial clone git fetches what the clone lacks when loam asks for it (`loam diff --base` does); with `GIT_NO_LAZY_FETCH=1` nothing is fetched, and `loam diff` reports the base file unreadable and exits 1 |
| OQ-30 | plow reads "plumb's verdict" and its "uncertain" flag from `getReview`, but FEAT-1's `ReviewResult` carries a status, findings and a depth decision (`level`, `audit`, `confidence`), and neither a verdict nor a flag. What does plow read as each? A second question stays open after that one: PLOW-MERGE merges only when "plumb's verdict meets the profile's level", and no requirement says what that compares: the findings, the depth decision, or a level the profile names. | PLOW-REVIEW, PLOW-MERGE, `mergeTask`, PLOW-ARCH-PLUMB-INTEGRATOR, `flow_review` | plumb owner, plow owner | the verdict is a `completed` result with its findings; the flag is a depth decision whose `audit` is `suggested` or `recommended`, or whose `confidence` is below the profile's threshold; FEAT-1 unchanged. For PLOW-MERGE nothing defines the comparison yet, so when a team turns plow merge on, the condition cannot be checked and mergeTask refuses with `precondition_failed`, as for any merge condition it cannot read ([decision 0011](../../architecture/adrs/0011-fail-closed.md)); plow merge is off unless a team turns it on, and a person merges. Until this is answered no pull request meets every merge condition, so PLOW-MERGE's scenarios "Shadow mode only records the decision" and "plow merges with the verdict's commit" can be verified only after the answer |
| OQ-31 | PLOW-ATTEMPT gives an attempt its inputs only once, so the inputs server must record the handover, but its edge to the journal is `reads` and no part draws that write. Which part records it? | PLOW-ATTEMPT, `getAttemptInputs` | plow owner | the inputs server records the handover in the journal in the transaction that reads it; its edge to the journal becomes `readsWrites` |
| OQ-32 | FEAT-1 leaves plumb's implementation language open (its Q14: TypeScript on Node.js, or Java). The family has plow, a pnpm monorepo, call plumb's model-free checks and spec-source adapters in process, as a library. Which language does plumb's library ship in? | the library edge plow → plumb; [decision 0014](../../architecture/adrs/0014-dependency-direction.md) | plumb owner | Answered in FEAT-1 (Q14, 2026-12-11): TypeScript on Node.js 22 or newer, so that plow can load the library in its own process ([decision 0014](../../architecture/adrs/0014-dependency-direction.md)) |
| OQ-33 | Several values sluice needs have no decided number: the largest request body, the time zone in which a team's month turns, how long a trusted caller key lives, and how old a reservation that no running request holds must be before it is swept. | SLUICE-REQUEST-CHECKS, SLUICE-BUDGET-REFUSAL, SLUICE-ARCH-BROKER, SLUICE-ARCH-RESERVE-FIRST | sluice owner | each is set per deployment; sluice's defaults are 32 MiB, UTC, 15 minutes and 15 minutes |
| OQ-34 | How does the attempt edge know which attempt a request belongs to, and how does a one-time ticket reach the edge without passing through the attempt VM or the CI's own variables? | SLUICE-ARCH-KEY-AT-EDGE, SLUICE-TICKETS, the `attemptKey` scheme | sluice owner, plow owner | the VM presents its CI job's workload identity token in the key header of its requests, and the edge exchanges it once and never passes it on; how plow's core hands a ticket to the edge is decided by the later feature that adds the first adapter for a CI below the strong identity tier, which is the first that needs tickets. plow's `attemptToken` scheme and [decision 0004](../../architecture/adrs/0004-driver-sets-step-order.md) also call the credential a VM shows plow's inputs server a one-time ticket; whether that is the same ticket, which would then pass through the VM, is part of this question |
| OQ-35 | After an attempt failed for its VM, the gateway or the key broker, plow allows one more attempt for the same units without a person. Does that attempt count toward the stage's limit of attempts, by default three? | PLOW-ATTEMPT-STATES, PLOW-NO-PROGRESS | plow owner | it counts like any attempt of the stage: PLOW-NO-PROGRESS exempts none, and the limit is checked before the retry as before every plan, tests or code attempt |
| OQ-36 | When as many tasks of a team as its profile allows, by default four, have an attempt preparing or running, does the daemon queue an attempt for another task of the team, or is that attempt refused? | PLOW-ATTEMPT, PLOW-EVENTS | plow owner | refused: the core answers 409 with the code `precondition_failed` and records no attempt, and a driver, the daemon included, may ask again later |
| OQ-37 | A reconcile mismatch pauses plow merge for the team until a person resolves it. Which action of a person lifts the pause, and who has the right for it? | PLOW-RECONCILE, PLOW-MERGE, PLOW-COMMANDS, PLOW-ARCH-RECONCILE | plow owner | none is written yet: no command, marker or step lifts the pause, so plow merge stays paused for the team and a person merges |
| OQ-38 | Who receives the report of a task stopped at its deadline, and who is asked when a task waits with the kind `gate_failed`, `reconcile_mismatch` or `no_progress`, which PLOW-WAITING's routing table does not name? | PLOW-WAITING, PLOW-TASK-STATES, PLOW-SWEEP; the `addressee` of `WaitingFor` | plow owner | the team: the deadline report goes into the task's pull request; for those kinds the markers on the pull request and the digest in the team's chat call the team, and a person with the right for the answering command answers; a review mismatch also alerts the security owner |
| OQ-39 | When the agent image stops an attempt at its third denied action, what happens to the task? An attempt that ended blocked, cannot do or at a probe makes the task wait for a person; one that ended with `denials` does not. | PLOW-ATTEMPT-STATES, PLOW-TASK-STATES, PLOW-NO-PROGRESS | plow owner | the task stays open, and the next attempt counts toward the stage's limit of attempts |
| OQ-40 | What is a task's deadline when its profile sets none? PLOW-INTAKE sets the deadline at intake only from the profile, and the sweep stops a task whose deadline has passed. | PLOW-INTAKE, PLOW-WAITING, PLOW-TASK-STATES | plow owner | no deadline: only a profile sets one, there is no default across profiles, and a task whose profile sets none is never stopped for its deadline |
| OQ-41 | PLOW-ATTEMPT refuses an attempt while another attempt of the same task is preparing or running, and limits how many tasks of a team have an attempt at once; PLOW-BUDGETS starts no attempt for a team while the spend of a finished attempt of the team is unknown. Do these rules hold for a review attempt, which plow starts itself, and what happens to a deep review that one of them holds back? | PLOW-ATTEMPT, PLOW-BUDGETS, PLOW-REVIEW, PLOW-RECONCILE, PLOW-WAITING, `reviewChange`, `reconcileMerge` | plow owner | they hold for a review attempt as written. A deep review the review step or a command starts that one of them holds back makes the task wait for a person with the kind `review`, as one that found no money does, once no other attempt of the task is preparing or running, so that the waiting task keeps no VM (PLOW-WAITING). One the reconcile step has run starts once nothing holds it back, as when the team's daily ceiling holds it back, and the task keeps the kind `reconcile_mismatch` |
| OQ-42 | Below the strong tier, plow takes validateAttempt, applyAttempt and recordVerification only from a step run: a CI run the core starts itself through the CI port, which presents the [step ticket](glossary/step-ticket.md) the core issued to it for one step and one attempt (PLOW-IDENTITY-TIERS, [decision 0015](../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)). Which repository do these core-started verify runs and other step runs run in, and which identity starts them? | PLOW-IDENTITY-TIERS, PLOW-PORT-CI | plow owner | the team's trusted repository, started through a launcher identity of their own that holds permission in the trusted repository only, apart from the launcher identity that starts attempts in the attempts repository |
