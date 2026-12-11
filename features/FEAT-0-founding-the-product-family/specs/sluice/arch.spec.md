---
owner: ybotok
---

# sluice — architecture

## Purpose

sluice is one code base run as several processes, and these are the obligations that keep the
money and the keys where they belong. The two edges are egress proxies: the attempt edge, in the
network of attempt virtual machines (VMs), and the trusted edge, for plumb and plow's validator.
They parse the three request formats, check each request and add a key, and they hold no provider
key. The key broker, on the core's side, issues keys only to the two edges and only for a verified
continuous integration (CI) job. The core alone holds the provider keys; it reserves budget in the
budget store (Postgres) before every request, meters the answer as it streams back, logs every
request and serves the admin application programming interface (API) on a listener of its own.
The mock provider stands in for real providers in tests and on plow's [rig](../../glossary/rig.md),
and never in production.

Two family obligations meet here. `no-key-in-vm`
([decision](../../../../architecture/adrs/0008-attempt-in-disposable-vm.md)): no provider key and
no sluice key is ever inside an attempt VM, because the attempt edge adds the key outside it.
`fail-closed` ([decision](../../../../architecture/adrs/0011-fail-closed.md)): a request the core
cannot reserve is refused, never passed. Why the family builds its own narrow gateway rather than
running a general-purpose one is recorded in
[decision 7](../../../../architecture/adrs/0007-own-narrow-gateway.md), and why sluice is a
product of its own in [decision 2](../../../../architecture/adrs/0002-sluice-is-its-own-product.md).

## ADDED Requirements

### Requirement: Provider keys live only in the core
Requirement-ID: SLUICE-ARCH-KEYS-IN-CORE

Whoever holds a provider key can spend without a budget, so exactly one part holds them.

- The core SHALL be the only part of sluice that holds provider keys and cloud credentials; they SHALL reach it as deployment secrets, and SHALL never be written to the budget store, to a log, or to an answer.
- Neither edge, nor the key broker, nor the mock provider SHALL hold a provider key.
- The core SHALL sign or authenticate each provider request itself, and SHALL renew short-lived cloud credentials itself (for example a Bedrock signature or a Vertex access token); no caller ever sees them.
- The core SHALL be reachable only from the two edges and the key broker over mutual Transport Layer Security (mTLS), and from the admin network.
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

### Requirement: The attempt edge adds the key outside the VM
Requirement-ID: SLUICE-ARCH-KEY-AT-EDGE

The attempt VM is treated as hostile, so it holds nothing worth stealing: the edge it talks to
holds the key.

- The attempt edge SHALL run outside the attempt VM, in the network of attempt VMs, as the one address an attempt sends its model requests to.
- The attempt edge SHALL replace whatever key or authorization header the VM sends with the attempt key, and SHALL set the Host header itself.
- The attempt edge SHALL get the attempt key from the key broker, in exchange for the job's identity token or a one-time ticket, and SHALL hold it only in memory, for that attempt.
- The attempt edge SHALL pass only the three inference routes, `/v1/messages/count_tokens` and `/v1/models`, and SHALL answer any other path itself, sending nothing on.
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
- **Then** the attempt edge refuses it
- **And** the core receives nothing

### Requirement: Keys only for verified CI jobs
Requirement-ID: SLUICE-ARCH-BROKER

The key broker turns a CI job's identity into a key with a budget, and is the only part that does.

- The key broker SHALL run on the core's side and SHALL accept connections only from the two edges, over mTLS.
- The broker SHALL accept a GitLab job identity token only when its RS256 signature (RSA with SHA-256) verifies against the JSON Web Key Set (JWKS) of the configured GitLab instance, its issuer is that instance, its audience is the broker, and it has not expired.
- The broker SHALL apply a claim policy: `project_id` equals `job_project_id`, so that a merge request pipeline from a fork is refused; `job_project_id` is an attempts project of exactly one team; `ref_protected` is true; and `runner_id` is in the agent runner pool.
- The broker SHALL issue one key per job identifier: a repeated exchange SHALL return the same key, and two concurrent exchanges SHALL produce one key.
- The broker SHALL refuse a token whose signing key it cannot find, even when GitLab cannot be reached to refresh the JWKS.
- For the trusted edge, the broker SHALL exchange the caller's client certificate for a short-lived caller key of the team the caller names.

Covers: svc_sluice.broker, sluice -> sluice, sluice -> gitlab

#### Scenario: A token is checked before its claims
- **Given** <token>
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker issues no key

| token |
|---|
| a token signed by a key that is not in the GitLab instance's JWKS |
| a token whose audience is not the broker |
| an expired token |
| a token from a job in a project no team names as an attempts project |
| a token with `ref_protected` false |
| a token from a runner outside the agent runner pool |
| a token whose `project_id` differs from its `job_project_id` |

#### Scenario: Two concurrent exchanges for one job make one key
- **Given** a verified job's identity token
- **When** two exchanges of it reach the key broker at the same time
- **Then** both get the same attempt key
- **And** the team's budget holds one reservation for the job

#### Scenario: Only the edges reach the broker
- **Given** a process in the attempt VM network without an edge's client certificate
- **When** it connects to the key broker
- **Then** the connection is refused before any token is read

#### Scenario: GitLab unreachable, unknown signing key
- **Given** GitLab cannot be reached
- **And** an identity token signed by a key the broker has not seen
- **When** the attempt edge exchanges it
- **Then** the broker issues no key

### Requirement: Budget is reserved before every request; a store outage refuses
Requirement-ID: SLUICE-ARCH-RESERVE-FIRST

A request the core cannot pay for in advance is not sent; this is where sluice fails closed.

- Before a key exists, the core SHALL reserve the key's whole budget from the team's monthly budget in the budget store; no reservation, no key.
- Before it sends a request, the core SHALL reserve, in one transaction, the request's highest possible cost against both the key's budget and the team's budget: the estimated input plus the output-token limit, at the highest price that can apply.
- The core SHALL estimate the input of a Claude model with the provider's token count for the target model, and of any other model with a documented safety margin.
- When the budget store cannot be reached or the reservation fails, the core SHALL refuse the request before anything is sent to the provider.
- After the answer, the core SHALL settle the reservation at the metered cost and release the rest. A request that was cut off SHALL stay reserved until it is settled or a sweep releases it; the sweep SHALL never record less than was metered.
- The core SHALL keep the concurrency limit of a key as a lease apart from the money: a restart releases every lease, and never a reservation.

Covers: svc_sluice.core, svc_sluice.store, sluice -> sluice

#### Scenario: The store is down and nothing is sent
- **Given** an attempt key with budget left
- **And** a budget store that cannot be reached
- **When** the agent sends a Messages request
- **Then** the core answers 503 with the code `store_unavailable`
- **And** the provider receives nothing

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

### Requirement: The trusted edge serves only plumb and plow's validator, and reserves like any other
Requirement-ID: SLUICE-ARCH-TRUSTED-EDGE

The trusted edge lets a trusted caller use a model without an attempt, and lets nobody else in.

- The trusted edge SHALL accept connections only with a client certificate issued to plow's core or to the trusted project, over mTLS.
- The trusted edge SHALL be unreachable from the network of attempt VMs and from the runners of team pipelines.
- The trusted edge SHALL run the same request checks as the attempt edge and SHALL add a short-lived caller key from the key broker, for the team named in the `Sluice-Team` header.
- Every request through the trusted edge SHALL be reserved, metered, logged and refused exactly as through the attempt edge: no caller is exempt from the budget.

Covers: svc_sluice.trustedEdge, plumb -> sluice, plow -> sluice

#### Scenario: A review prompt is paid by the team
- **Given** plumb, called by plow's core, with the trusted edge's client certificate
- **When** it sends a Messages request through the trusted edge for the team `team-a`
- **Then** the request is reserved and metered against the budget of `team-a`
- **And** the request log names the trusted edge's caller key

#### Scenario: The attempt network cannot reach the trusted edge
- **Given** an attempt VM
- **When** the agent tries to connect to the trusted edge
- **Then** the connection does not open

#### Scenario: A caller without the certificate is turned away
- **Given** a job on a team pipeline's runner, without the trusted edge's client certificate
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

### Requirement: Spend is metered from the stream, priced by a pinned table, logged for the configured retention period
Requirement-ID: SLUICE-ARCH-METERING

What sluice charges is what the provider reports, priced by a table a person has reviewed.

- The core SHALL meter each answer from the provider's own usage as it passes: in Messages from `message_start` and the last `message_delta`, in Responses from `response.completed`, in Chat Completions from the final usage chunk, which the core asks for on every stream.
- The core SHALL price usage by the model and service tier the answer reports, not the ones the request asked for, and by each class of token the provider bills (input, output, cache write, cache read).
- The core SHALL price from a copy of a price table pinned to one commit, holding only the models sluice serves. A change to it SHALL be reviewed by a person and SHALL pass a reference test against the provider's published prices before it is used.
- When an answer carries a usage field the core does not know, the core SHALL raise an alert and charge the whole reservation; it SHALL not refuse the answer.
- The core SHALL write one request log row per request, with the key, the attempt, the team, the model, the tokens by class and the cost, and SHALL keep each row for at least the retention period the deployment configures; the retention job SHALL never delete a younger row.
- The most a key can overrun its budget SHALL be documented: the gap between a reservation and what a provider actually bills.

Covers: svc_sluice.core, svc_sluice.store

#### Scenario: The answer's model sets the price
- **Given** a request that names one model and an answer that reports another
- **When** the core settles the request
- **Then** the cost is priced at the answered model's prices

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

### Requirement: The mock provider is off in production; conformance tests run all three formats against it
Requirement-ID: SLUICE-ARCH-MOCK

Tests need a provider that can be made to fail on purpose; production must never have one.

- The mock provider SHALL record real provider streams, replay them, and break them on purpose: before the first byte, after the first event, in the middle of the text, and after the last usage event.
- The core SHALL refuse to start in a production configuration with the mock provider enabled.
- sluice's conformance tests SHALL run all three request formats against the mock provider, and SHALL check that nothing passes by default: no reservation or no budget store means no key and no provider call.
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
