---
owner: ybotok
---

# sluice — architecture

## Purpose

sluice is one code base run as several processes, and these are the obligations that keep the
money and the keys where they belong. The two edges are egress proxies: the attempt edge, in the
network of attempt virtual machines (VMs), and the trusted edge, for plumb and plow's validator.
They parse the three request formats, check each request and add a key, and they hold no provider
key. The key broker, on the core's side, issues keys only to the two edges and only for an attempt
plow has registered: run by a continuous integration (CI) job whose workload identity token it
verifies by the profile sluice publishes for that CI, or holding a one-time ticket. The core alone holds the
provider keys; it reserves budget in the budget store (Postgres) when an attempt is registered and
before every request, meters the answer as it streams back, logs every request and serves the
admin application programming interface (API) on a listener of its own. The mock provider stands
in for real providers in tests and on plow's [rig](../../glossary/rig.md), and never in
production.

Two family obligations meet here. `no-key-in-vm`
([decision](../../../../architecture/adrs/0008-attempt-in-disposable-vm.md)): no provider key and
no sluice key is ever inside an attempt VM, because the attempt edge adds the key outside it.
`fail-closed` ([decision](../../../../architecture/adrs/0011-fail-closed.md)): a request the core
cannot reserve is refused, never passed. Why the family builds its own narrow gateway rather than
running a general-purpose one is recorded in
[decision 7](../../../../architecture/adrs/0007-own-narrow-gateway.md), and why sluice is a
product of its own in [decision 2](../../../../architecture/adrs/0002-sluice-is-its-own-product.md).
Why an attempt is registered before its job can have a key is
[this feature's decision 4](../../adrs/0004-attempts-registered-before-keys.md). Which CIs' tokens the
key broker trusts, and how far, is
[decision 15](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

## ADDED Requirements

### Requirement: Provider keys live only in the core
Requirement-ID: SLUICE-ARCH-KEYS-IN-CORE

Whoever holds a provider key can spend without a budget, so exactly one part holds them.

- The core SHALL be the only part of sluice that holds provider keys and cloud credentials; they SHALL reach it as deployment secrets, and SHALL never be written to the budget store, to a log, or to an answer.
- Neither edge, nor the key broker, nor the mock provider SHALL hold a provider key.
- The core SHALL sign or authenticate each provider request itself, and SHALL renew short-lived cloud credentials itself (for example a Bedrock signature or a Vertex access token); no caller ever sees them.
- The core SHALL be reachable only from the two edges and the key broker over mutual Transport Layer Security (mTLS), and from the admin network.
- Every mTLS certificate between sluice's parts (edge and core, edge and key broker) and the admin client certificate SHALL be issued by a root kept for sluice alone in the deployment's private certificate authority, with automatic issuance (ACME) off, and SHALL live 24 to 72 hours; a part SHALL refuse a certificate that has expired or that this root did not issue.
- Each team's requests SHALL go to the provider with that team's own provider key, named by the team's `providerKeyRef`.

Covers: sluice, svc_sluice.core, sluice -> llm

#### Scenario: A compromised edge yields no provider key
- **Given** an attacker with full control of an attempt edge's host
- **When** the attacker reads its memory, its files and its environment
- **Then** the attacker finds no provider key and no cloud credential

#### Scenario: No provider key in the store or the logs
- **Given** a day of requests from two teams with different provider keys
- **When** the budget store, the request log and the process logs are searched for either provider key
- **Then** neither key is found
- **And** every request the provider received for a team carried that team's key

#### Scenario: An expired certificate opens nothing
- **Given** an attempt edge whose client certificate expired
- **When** it connects to the core
- **Then** the core refuses the connection before any request is read

### Requirement: The attempt edge adds the key outside the VM
Requirement-ID: SLUICE-ARCH-KEY-AT-EDGE

The attempt VM is treated as hostile, so it holds nothing worth stealing: the edge it talks to
holds the key.

- The attempt edge SHALL run outside the attempt VM, in the network of attempt VMs, as the one address an attempt sends its model requests to.
- The attempt edge SHALL replace whatever key or authorization header the VM sends with the attempt key, and SHALL set the Host header itself.
- The attempt edge SHALL get the attempt key from the key broker, in exchange for the CI job's workload identity token or a one-time ticket, and SHALL hold it only in memory, for that attempt. Until OQ-34 in [FEAT-0's intent](../../intent.md) is answered, the VM presents its CI job's workload identity token in the key header of its requests, and the edge exchanges it once and never passes it on.
- The attempt edge SHALL pass only the three inference routes, `/v1/messages/count_tokens` and `/v1/models`, and SHALL answer any other path itself with 404 and the code `route_unknown`, sending nothing on.
- The attempt edge SHALL apply the request checks (top-level field allowlist, refused server-side tools, size limit, output-token cap) before anything leaves it.

Covers: svc_sluice.edge, plow -> sluice, sluice -> sluice

#### Scenario: The key never enters the VM
- **Given** an attempt VM whose agent sends model requests through the attempt edge
- **When** the attempt finishes and the VM's disk, environment and network capture are searched
- **Then** no attempt key and no provider key is found
- **And** every request that reached the core carried the attempt key

#### Scenario: A key the VM sends is replaced
- **Given** an agent that sends a Messages request with its own `x-api-key` header
- **When** the request passes the attempt edge
- **Then** the core receives it with the attempt key and not with the agent's value

#### Scenario: A route outside the data plane goes nowhere
- **Given** an attempt VM
- **When** the agent sends a request to an admin path through the attempt edge
- **Then** the attempt edge answers 404 with the code `route_unknown`
- **And** the core receives nothing

### Requirement: Keys only for registered attempts run by verified CI jobs
Requirement-ID: SLUICE-ARCH-BROKER

The key broker turns a CI job's identity into a key with a budget, and is the only part that does.

- The key broker SHALL run on the core's side and SHALL accept connections only from the two edges, over mTLS.
- The broker SHALL accept a workload identity token only when it verifies by a profile of the strong identity tier that the deployment accepts (SLUICE-ARCH-WORKLOAD-IDENTITY): its signature verifies, with an algorithm the profile allows, against the JSON Web Key Set (JWKS) of the issuer the profile pins, its `iss` claim is exactly the issuer the profile names, its audience is the broker, it has not expired, and it carries every field the profile requires.
- The broker SHALL apply its claim policy to the run identity that verification gives: `fork` is false, so that a pull request CI run from a fork is refused; `repositoryId` is an attempts repository of exactly one team; `refProtected` is true; and, where the profile maps a runner, `runnerId` is in the agent runner pool the deployment names.
- The broker SHALL then match the run identity against the attempt registered for its `executionId` (SLUICE-REGISTER): `profile`, `repositoryId`, `runId`, `triggerActor` (the launcher identity that started the CI run), `triggerKind` and `configDigest` SHALL equal the registered values. The broker SHALL never take a claim that is the same for every runner of a self-hosted installation as proof of the runner; the runner is bound by the `runnerId` check above. A token for a CI job no live registration names SHALL buy nothing. Which claims fill these fields, and from which version of each CI, is set by that CI's profile (SLUICE-ARCH-WORKLOAD-IDENTITY).
- The broker SHALL issue one key per `executionId`: a repeated exchange SHALL return the same key, and two concurrent exchanges SHALL produce one key.
- The broker SHALL refuse a token whose signing key it cannot find, even when the identity issuer cannot be reached to refresh its JWKS.
- For the trusted edge, the broker SHALL exchange the caller's client certificate for a caller key of the team the caller names, which lives 15 minutes unless the deployment sets otherwise (OQ-33). A caller key SHALL have a budget of its own, reserved from that team's monthly budget when the key is issued, exactly as an attempt key's is: sluice knows teams, not tasks. How a caller sets that budget and what one key covers is OQ-18 in [FEAT-0's intent](../../intent.md); until it is answered, a caller key's budget is the team's attempt budget.

Covers: svc_sluice.broker, sluice -> sluice, sluice -> ci

#### Scenario: A token is checked before its claims
- **Given** <token>
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker issues no key

| token |
|---|
| a token signed by a key that is not in the JWKS of the issuer its profile pins |
| a token whose issuer is not the one its profile names |
| a token whose audience is not the broker |
| an expired token |
| a token from a CI job in a repository no team names as an attempts repository |
| a token whose run identity has `refProtected` false |
| a token from a runner outside the agent runner pool |
| a token whose run identity comes from a fork |

#### Scenario: A token must match its registered attempt
- **Given** an attempt plow registered for a CI job, and a token of that job whose <field> differs from the registered value
- **When** the attempt edge exchanges the token with the key broker
- **Then** the broker issues no key
- **And** the attempt stays `registered`, with its budget reserved

| field |
|---|
| `runId` |
| `triggerActor` |
| `triggerKind` |
| `configDigest` |

#### Scenario: Two concurrent exchanges for one job make one key
- **Given** a verified CI job's workload identity token for a registered attempt
- **When** two exchanges of it reach the key broker at the same time
- **Then** both get the same attempt key
- **And** the team's budget holds one reservation for the attempt

#### Scenario: Only the edges reach the broker
- **Given** a process in the attempt VM network without an edge's client certificate
- **When** it connects to the key broker
- **Then** the connection is refused before any token is read

#### Scenario: Identity issuer unreachable, unknown signing key
- **Given** the identity issuer a profile pins cannot be reached
- **And** a workload identity token by that profile, signed by a key the broker has not seen
- **When** the attempt edge exchanges it
- **Then** the broker issues no key

### Requirement: A CI's token is verified by a workload identity profile that sluice publishes
Requirement-ID: SLUICE-ARCH-WORKLOAD-IDENTITY

The key broker trusts a CI's token only as far as that CI's profile says the token proves, and plow verifies the same tokens by the same published profile, with no code shared. See [the one API decision](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md) and [the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md).

- sluice SHALL publish the schema `sluice/workload-identity-profile`, the schema `sluice/run-identity`, and one profile by that schema for each CI it supports. A consumer such as plow pins the version its version set names; sluice SHALL share no code package with it.
- A profile SHALL name the issuer, the address of the issuer's key set (`jwksUri`), the audiences, the allowed signing algorithms, a claim map from the token's claims into a run identity, the fields it requires, how it tells a fork, and its tier: `strong`, `run_level` or `ticket`.
- A deployment SHALL name the profiles it accepts, each pinned to one issuer. The issuer is not always the CI: for Azure Pipelines it is Microsoft Entra ID for current service connections (the older Azure DevOps issuer is being retired), and for Jenkins the controller.
- The key broker SHALL verify a token with `verify(token, audience)`, which gives a run identity: the profile, `repositoryId`, `runId`, `ref`, `refKind` and `fork` always, and `executionId`, `triggerActor`, `triggerKind`, `refProtected`, `sha`, `configDigest` and `runnerId` where the profile maps them. `refKind` says whether the ref is a `branch` or a `tag`, and is `unknown` where the token cannot tell.
- `verify` SHALL refuse a token whose signature does not verify, with an algorithm the profile allows, against the key set of the issuer the profile pins; whose `iss` claim is not exactly the issuer the profile names; whose audience is not the one asked for; that has expired; or that lacks a field the profile requires. A required field that is present but null SHALL count as missing.
- `verify` SHALL refuse a token whose signing key is not in the pinned key set, also when the issuer cannot be reached to refresh it.
- Every id in a run identity SHALL be the CI's stable id, never a path or a name. sluice SHALL refuse to load a profile that fills an id field from a path claim, or from a subject built from paths.
- A profile SHALL require these fields by its tier:

  | Tier | What the token proves | Fields the profile requires |
  |---|---|---|
  | `strong` | the repository, the run, the exact job, who or what started the run, that the ref is protected, and the commit of the CI definition the job ran | `repositoryId`, `runId`, `executionId`, `triggerActor`, `triggerKind`, `ref`, `refProtected`, `configDigest`, `fork` |
  | `run_level` | the repository and the run, but not both the exact job and the commit of the CI definition | `repositoryId`, `runId`, `ref`, `fork` |
  | `ticket` | no run | none: the token is not taken as a run identity |

- A CI whose token carries no protected-ref claim, such as GitHub Actions, SHALL NOT reach the strong tier at the key broker: sluice holds no code host credential to prove the ref protected ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), so the broker counts its `refProtected` as false and its attempts get keys only through one-time tickets. plow may still prove such a ref through its code host port's `protectedHead` for its own checks.
- The key broker's claim policy SHALL be the same for every profile: the run identity's repository is one of the team's registered attempts repositories (SLUICE-TEAMS), `refProtected` is true, `fork` is false, the runner is in the agent runner pool where the profile maps a runner, and the token equals the registration (SLUICE-REGISTER) on the profile, the repository, the run, the job, the trigger actor, the trigger kind and the CI definition's commit. A value the profile cannot establish SHALL count as the least-privileged one: a token whose profile cannot tell a fork counts as one from a fork, and a ref it cannot prove protected counts as unprotected. The broker SHALL issue one key per `executionId`.
- sluice SHALL take a team's attempts repositories only as plow registers them through the admin API (SLUICE-TEAMS), and SHALL hold no code host credential and check no repository's settings itself. plow registers a repository there only while it passes plow's hardening check, and withdraws it when its scheduled sweep finds the check failing (PLOW-PORT-CI); from the withdrawal on, the broker SHALL issue no key for a CI job of that repository. A token's `refProtected` SHALL never stand in for that registration: a CI's protected-ref claim may say only that a protection rule covers the ref, not that the branch attempts run on takes no push or force-push from anyone below the `maintain` permission, which is what plow's hardening check proves.
- The broker SHALL issue an attempt key for a token only when its profile's tier is strong. For a CI of the run-level or the ticket tier, an attempt's key SHALL be issued only for a [one-time ticket](../../glossary/one-time-ticket.md) (SLUICE-TICKETS).
- The GitLab profile SHALL map the claims in the GitLab column below, and ships with this feature. The other columns are not requirements of this feature: each is to be confirmed, against the CI's own documentation, by the later feature that adds that CI's profile. Every Bitbucket Pipelines cell is to be confirmed, because Bitbucket's official documentation shows the token's payload only as an image.

  | Field | GitLab | GitHub Actions | Forgejo Actions | Bitbucket Pipelines | CircleCI | Azure Pipelines | Jenkins, with its identity token plugin |
  |---|---|---|---|---|---|---|---|
  | `repositoryId` | `job_project_id`; a token whose `project_id` differs is from a fork | `repository_id` | `repository_id` | `repositoryUuid`, to be confirmed | `project-id` | none: the token identifies a service connection | none: the default claims carry the job's URL, a path, which this requirement forbids as an id |
  | `runId` | `pipeline_id` | `run_id` with `run_attempt` | `run_id` with `run_attempt` | `pipelineUuid`, to be confirmed | `workflow-id` or `run-id` | none | `build_number`, a claim of its own |
  | `ref`, `refKind`, `sha` | `ref`, `ref_type`, `sha` | to be confirmed by its feature | to be confirmed by its feature | to be confirmed | to be confirmed by its feature | none | none |
  | `executionId` | `job_id` | `check_run_id` | none | `stepUuid`, to be confirmed | `job-id` | none | none |
  | `triggerActor`, `triggerKind` | `user_id`, `pipeline_source` | `actor_id`, `event_name` | `actor_id`, `event_name` | none seen, to be confirmed | the user in `sub`; none | none | none |
  | `configDigest` | `ci_config_sha`, with `ci_config_ref_uri` | `workflow_sha`, or `job_workflow_sha` for a reusable workflow | none: `sha` and `workflow_ref` only | none seen, to be confirmed | none: `config-ref` is a ref, not a commit | none | none |
  | `refProtected` | `ref_protected` | none: to be confirmed by its feature, without a code host credential in sluice | `ref_protected` | none seen, to be confirmed | none | none | none |
  | `runnerId` | `runner_id` | none | none | none seen, to be confirmed | none | none | none |
  | Tier | `strong`, when the CI definition is in the same project, every include of another project and CI/CD component it takes is pinned to a commit, and it takes no remote file (PLOW-ARCH-GITLAB-ADAPTER) | to be confirmed by its feature; `ticket` at the key broker until then | `run_level` once its claims are confirmed; `ticket` until then | `run_level` once its claims are confirmed; `ticket` until then | `run_level` once its claims are confirmed; `ticket` until then | `ticket` | `ticket` |

- sluice SHALL treat Gitea Actions and Bitbucket Pipelines as the ticket tier until a later feature's profile confirms their claims, and SHALL keep Azure Pipelines at ticket unless a profile shows that a token names one CI run.
- The GitLab profile SHALL pin the GitLab instance the deployment names as its issuer and RS256 as its algorithm; SHALL count a token as one from a fork unless `project_id` equals `job_project_id`; SHALL refuse a token whose `ci_config_sha` is null, as GitLab leaves it when the CI definition lives in another project; SHALL never match `runner_environment`, which is the same for every runner of a self-managed instance; and SHALL hold for GitLab 18.4 and later, the oldest version whose tokens carry the `job_project_*` claims. That floor is the profile's own: sluice takes no webhook, and the later GitLab version that signed webhooks need binds only plow's event intake (PLOW-ARCH-GITLAB-ADAPTER).
- sluice SHALL NOT take GitLab's `ref_protected` as proof that the branch attempts run on takes no push or force-push below the `maintain` permission, GitLab's Maintainer role: it says only that a protected-branch rule covers the ref. That proof is plow's GitLab hardening check, which a repository passes before plow registers it as an attempts repository (PLOW-ARCH-GITLAB-ADAPTER). Nor does `ci_config_sha` prove what the top-level file includes: that every include of another project and CI/CD component is pinned to a commit, and that no remote file is included, is plow's GitLab hardening check too.
- sluice SHALL keep a conformance suite for its profiles, and a profile SHALL ship only when it passes: a forged signature, a token signed with an algorithm the profile does not allow, a token from another issuer, a wrong audience, an expired token, a missing or null required field, an id filled from a path, and a token from a fork are each refused, and a token of a tier below strong buys no key.

Covers: svc_sluice.broker, sluice -> ci

#### Scenario: A GitLab token with no CI definition commit buys nothing
- **Given** an attempt plow registered for a GitLab job whose top-level CI definition comes from another project, so that the job's token carries a null `ci_config_sha`
- **When** the attempt edge exchanges that token with the key broker
- **Then** the broker issues no key
- **And** the attempt stays `registered`, with its budget reserved

#### Scenario: A run-level token buys no key
- **Given** a deployment with a profile of the `run_level` tier, and a token by that profile that `verify` accepts
- **When** the attempt edge exchanges that token with the key broker
- **Then** the broker issues no key
- **And** nothing is reserved

#### Scenario: A profile that takes an id from a path is not loaded
- **Given** a profile whose claim map fills `repositoryId` from GitLab's `project_path` claim
- **When** a deployment loads that profile
- **Then** sluice refuses to load it, naming the field
- **And** no token is verified by it

### Requirement: Budget is reserved before every request; a store outage refuses
Requirement-ID: SLUICE-ARCH-RESERVE-FIRST

A request the core cannot pay for in advance is not sent; this is where sluice fails closed.

- When an attempt is registered or its ticket issued, the core SHALL reserve the attempt's whole budget from the team's monthly budget in the budget store; no reservation, no registration, no ticket and no key.
- Before it sends a request, the core SHALL reserve, in one transaction, the request's highest possible cost against both the key's budget and the team's budget: the estimated input plus the output-token limit, at the highest price that can apply.
- The core SHALL estimate the input of a Claude model with the provider's token count for the target model, and of any other model with a documented safety margin.
- When the budget store cannot be reached or the reservation fails, the core SHALL refuse the request before anything is sent to the provider.
- After the answer, the core SHALL settle the reservation at the metered cost and release the rest. A request that was cut off SHALL stay reserved until it is settled or a sweep releases it (OQ-19 in [FEAT-0's intent](../../intent.md)). The sweep SHALL touch only a reservation that no running request holds any more and that is older than the sweep age (15 minutes unless the deployment sets otherwise, OQ-33), and SHALL never record less than was metered.
- The core SHALL keep the concurrency limit of a key as a lease apart from the money: a restart releases every lease, and never a reservation.
- The budget store's tables (teams, registrations, tickets, keys, reservations, spend and the logs) SHALL belong to sluice's own database role. No other product's role, plow's included, SHALL have any right on them, even where the products share one database server: the budget changes only through sluice.

Covers: svc_sluice.core, svc_sluice.store, sluice -> sluice

#### Scenario: The store is down and nothing is sent
- **Given** an attempt key with budget left
- **And** a budget store that cannot be reached
- **When** the agent sends a Messages request
- **Then** the core answers 503 with the code `store_unavailable`
- **And** the provider receives nothing

#### Scenario: The store is down and nothing is registered
- **Given** a budget store that cannot be reached
- **When** plow registers an attempt
- **Then** the core answers 503 with the code `store_unavailable`
- **And** no key can be issued for the attempt

#### Scenario: Another product cannot touch the budget
- **Given** plow's database role, on the database server that holds sluice's budget store
- **When** it tries to read or change a reservation in sluice's tables
- **Then** the database refuses it
- **And** the reservation is unchanged

#### Scenario: Concurrent requests do not overrun a budget
- **Given** an attempt key whose budget covers the reservation of exactly one request
- **And** a concurrency limit above one
- **When** the agent sends several requests at the same moment
- **Then** exactly one is reserved and sent
- **And** the others are answered 422 with the code `budget_exceeded`

#### Scenario: The core is killed in the middle of a stream
- **Given** a stream in flight with its reservation held
- **When** the core process is killed and restarted
- **Then** the key's concurrency lease is free again
- **And** the money stays reserved until the request is settled or swept
- **And** the request log never shows less than was metered

### Requirement: The trusted edge serves only plumb's review service and plow's validator, and reserves like any other
Requirement-ID: SLUICE-ARCH-TRUSTED-EDGE

The trusted edge lets a trusted caller use a model without an attempt, and lets nobody else in.

- The trusted edge SHALL accept connections only with a client certificate issued to plow's core, to plumb's review service or to the trusted repository, over mTLS.
- The trusted edge SHALL be unreachable from the network of attempt VMs and from the runners of teams' CI. plumb's command-line interface (CLI) run in a team's CI is not a trusted caller and never reaches it; how it gets a key is OQ-6 in [FEAT-0's intent](../../intent.md).
- The trusted edge SHALL run the same request checks as the attempt edge and SHALL add a short-lived caller key from the key broker, for the team named in the `Sluice-Team` header. Which teams a certificate may name is OQ-18 in [FEAT-0's intent](../../intent.md); until it is answered, a certificate issued to plow's core or to the trusted repository may name any team. plumb's review service puts in that header the team its own deployment configuration sets for the project and connection profile; whether sluice holds its certificate to that team is part of OQ-18 too.
- The trusted edge SHALL refuse a request without the `Sluice-Team` header with 400 `request_refused`, and one naming a team sluice does not hold with 404 `team_unknown`, before anything is reserved.
- Every request through the trusted edge SHALL be reserved, metered, logged and refused exactly as through the attempt edge: no caller is exempt from the budget.

Covers: svc_sluice.trustedEdge, plumb -> sluice, plow -> sluice

#### Scenario: A review prompt is paid by the team
- **Given** plumb's review service, called by plow's core, with the client certificate issued to it
- **When** it sends a Messages request through the trusted edge for the team `team-a`
- **Then** the request is reserved and metered against the budget of `team-a`
- **And** the request log names the trusted edge's caller key

#### Scenario: A request that names no team is refused
- **Given** a caller of the trusted edge with its client certificate
- **When** it sends a Messages request without the `Sluice-Team` header
- **Then** the trusted edge answers 400 with the code `request_refused`
- **And** nothing is reserved and the provider receives nothing

#### Scenario: The attempt network cannot reach the trusted edge
- **Given** an attempt VM
- **When** the agent tries to connect to the trusted edge
- **Then** the connection does not open

#### Scenario: A caller without the certificate is turned away
- **Given** plumb's CLI in a CI job on a runner of a team's CI, without a client certificate the trusted edge accepts
- **When** it connects to the trusted edge
- **Then** the connection is refused before any request is read

### Requirement: The admin API has its own listener and network; every call is logged
Requirement-ID: SLUICE-ARCH-ADMIN-LISTENER

The admin API decides who may spend how much, so it is kept apart from everything that spends.

- The core SHALL serve the admin API only on a listener of its own, on a network separate from both edges' networks, and SHALL serve no admin path on the data plane.
- The admin listener SHALL accept only plow's admin client certificate, over mTLS.
- The core SHALL record every admin call in an append-only admin log: who called, what was asked, the answer, and the team or attempt before and after. The admin log SHALL be kept at least as long as the request log.

Covers: svc_sluice.core, plow -> sluice

#### Scenario: An admin path through an edge gets nowhere
- **Given** a caller of the trusted edge
- **When** it sends a request to `/v1/admin/teams/team-a`
- **Then** the request does not reach the admin API
- **And** the team is unchanged

#### Scenario: Every team change is on record
- **Given** plow puts the team `team-a` with a new monthly budget
- **When** an operator reads the admin log
- **Then** the log holds the call with its caller, its time, and the budget before and after

#### Scenario: Every registration is on record
- **Given** plow registers an attempt of `team-a`
- **When** an operator reads the admin log
- **Then** the log holds the call with its caller, its time, the attempt, its budget and its run identity

### Requirement: Spend is metered from the stream, priced by a pinned table, logged for the configured retention period
Requirement-ID: SLUICE-ARCH-METERING

What sluice charges is what the provider reports, priced by a table a person has reviewed.

- The core SHALL meter each answer from the provider's own usage as it passes: in Messages from `message_start` and the last `message_delta`, in Responses from `response.completed`, in Chat Completions from the final usage chunk, which the core asks for on every stream.
- The core SHALL price usage by the model and service tier the answer reports, not the ones the request asked for, and by each class of token the provider bills (input, output, cache write by its duration, cache read). Where a Messages answer reports `usage.iterations`, because the provider ran the request more than once on its own side, the core SHALL price each iteration.
- The core SHALL bring each provider's token classes to one meaning before pricing: the OpenAI formats count cached and cache-written tokens inside `input_tokens`, while the Anthropic format counts them apart, and neither SHALL be charged twice or not at all.
- The price table SHALL carry every rule that changes a price: each cache-write duration, long-context thresholds above which a whole request costs more, faster or priority modes, flexible (cheaper, slower) tiers, and surcharges for regional or geographically pinned endpoints.
- The core SHALL price from a copy of a price table pinned to one commit, holding only the models sluice serves. The table SHALL be versioned in sluice's repository under code owners and pinned by the version set. A change to it SHALL be reviewed by a person and SHALL pass a reference test against the provider's published prices before it is used.
- When an answer carries a usage field the core does not know, the core SHALL raise an alert and charge the whole reservation; it SHALL not refuse the answer.
- The core SHALL write one request log row per request, with the key, the attempt, the team, the provider, the provider's request identifier, the model, the tokens by class and the cost, so that each team's spend can be reconciled with each provider's billing every day. It SHALL keep each row for at least the retention period the deployment sets, which has no product default; the retention job SHALL never delete a younger row.
- The most a key can overrun its budget SHALL be documented: the gap between a reservation and what a provider actually bills.

Covers: svc_sluice.core, svc_sluice.store

#### Scenario: The answer's model sets the price
- **Given** a request that names one model and an answer that reports another
- **When** the core settles the request
- **Then** the cost is priced at the answered model's prices

#### Scenario: Cached tokens are charged once
- **Given** a Responses answer whose `input_tokens` include cached tokens
- **When** the core settles the request
- **Then** the cached tokens are charged at the cache-read price and the rest of the input at the input price
- **And** no token is charged twice

#### Scenario: An unknown usage field charges the whole reservation
- **Given** a provider answer whose usage carries a field the core has never seen
- **When** the core settles the request
- **Then** the core charges the whole reservation
- **And** an alert names the field
- **And** the client receives the answer unchanged

#### Scenario: A price change waits for review
- **Given** a new copy of the price table that changes one model's price
- **When** it has not been reviewed by a person or has not passed the reference test
- **Then** the core goes on pricing with the pinned copy

#### Scenario: Request log rows are kept for the configured retention period
- **Given** a configured retention period, and request log rows younger than it
- **When** the retention job runs
- **Then** those rows are still in the request log

#### Scenario: A day of spend can be matched to the provider's bill
- **Given** a day of requests of one team to one provider
- **When** the request log rows of that team, provider and day are summed
- **Then** every row names the provider's request identifier
- **And** the sum is what sluice charged the team for that day

### Requirement: The mock provider is off in production; conformance tests run all three formats against it
Requirement-ID: SLUICE-ARCH-MOCK

Tests need a provider that can be made to fail on purpose; production must never have one.

- The mock provider SHALL record real provider streams, replay them, and break them on purpose: before the first byte, after the first event, in the middle of the text, and after the last usage event.
- The core SHALL refuse to start in a production configuration with the mock provider enabled.
- sluice's conformance tests SHALL run all three request formats against the mock provider, and SHALL check that nothing passes by default: no reservation or no budget store means no registration, no key and no provider call.
- The mock provider SHALL ship in the same image as the rest of sluice, so that plow's rig can run every product's contract tests against the same recorded streams.

Covers: svc_sluice.mock, sluice -> sluice

#### Scenario: Production refuses the mock
- **Given** a production configuration with the mock provider enabled
- **When** the core starts
- **Then** the core refuses to start and says why

#### Scenario: A broken stream is metered the same way every time
- **Given** a recorded Messages stream that the mock breaks in the middle of the text
- **When** the conformance tests replay it through the attempt edge
- **Then** the request is settled by the same rule on every run
- **And** the request log never shows less than the usage the stream reported before the break

#### Scenario: Conformance covers every format
- **Given** the conformance suite
- **When** it runs against the mock provider
- **Then** it passes requests in the Messages, Responses and Chat Completions formats
- **And** it shows that a budget store that cannot be reached means no key and no provider call
