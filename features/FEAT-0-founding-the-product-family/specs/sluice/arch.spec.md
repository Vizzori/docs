---
owner: ybotok
---

# sluice — architecture

## Purpose

sluice is one code base run as several processes, and these are the obligations that keep the
money and the keys where they belong. The two edges are egress proxies: the attempt edge, in the
network of attempt virtual machines (VMs), and the trusted edge, for vizzori and plow's validator.
They parse the three request formats, check each request and add a key, and they hold no provider
key. The key broker, on the core's side, issues keys only to the two edges, and an attempt's key
only for the [attempt ticket](../../glossary/attempt-ticket.md) of an attempt plow has registered.
The core alone holds the provider keys; it reserves budget in the budget store (Postgres) when an
attempt is registered and before every request, meters the answer as it streams back, logs every
request and serves the admin application programming interface (API) on a listener of its own. The
mock provider stands in for real providers in tests and on plow's [rig](../../glossary/rig.md), and
never in production.

Two family obligations meet here. `no-key-in-vm`
([decision](../../../../architecture/adrs/0008-attempt-in-disposable-vm.md)): no provider key and
no sluice key is ever inside an attempt VM, because the attempt edge adds the key outside it. The
VM holds only its attempt ticket, which spends only its own attempt's budget, only through the
attempt edge and only until the key stops. `fail-closed`
([decision](../../../../architecture/adrs/0011-fail-closed.md)): a request the core
cannot reserve is refused, never passed. Why the family builds its own narrow gateway rather than
running a general-purpose one is recorded in
[decision 7](../../../../architecture/adrs/0007-own-narrow-gateway.md), and why sluice is a
product of its own in [decision 2](../../../../architecture/adrs/0002-sluice-is-its-own-product.md).
Why an attempt is registered before its job can have a key is
[this feature's decision 4](../../adrs/0004-attempts-registered-before-keys.md). sluice knows no
continuous integration (CI) system: plow checks the run it started for the attempt, the same way on
every CI, before it asks sluice for the ticket
([decision 15](../../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)).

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

The attempt VM is treated as hostile, so it holds no key, only a ticket that spends its own
attempt's budget and nothing else: the edge it talks to holds the key.

- The attempt edge SHALL run outside the attempt VM, in the network of attempt VMs, as the one address an attempt sends its model requests to.
- The VM presents its attempt ticket in the key header of each request: `x-api-key` in the Messages format, `Authorization: Bearer` in the two OpenAI formats. The attempt edge SHALL take the ticket out of each request before it forwards the request, SHALL replace whatever key or authorization header the VM sends with the attempt key, and SHALL set the Host header itself.
- The attempt edge SHALL get the attempt key from the key broker, in exchange for the ticket (SLUICE-TICKETS), and SHALL hold it only in memory, by the ticket's hash, for that attempt.
- The attempt edge SHALL send the source address of the request with each exchange, and SHALL refuse a ticket from any other address than the one that first exchanged it, with 401 and the code `key_invalid`. The key broker keeps that address with the key (SLUICE-ARCH-BROKER), so the rule holds across a restart of the edge and between its replicas. It rests on the network of attempt VMs giving each VM an address that no other VM can use while the key lives, which the deployment SHALL provide.
- The attempt edge SHALL answer a request whose key header holds no live ticket, or that has none, itself with 401 and the code `key_invalid`, sending nothing on, and SHALL limit the failed exchanges of each source address.
- The attempt edge SHALL serve only Transport Layer Security (TLS).
- The attempt edge SHALL pass only the three inference routes, `/v1/messages/count_tokens` and `/v1/models`, and SHALL answer any other path itself with 404 and the code `route_unknown`, sending nothing on.
- The attempt edge SHALL apply the request checks (top-level field allowlist, refused server-side tools, refused content addresses, size limit, output-token cap) before anything leaves it.

Covers: svc_sluice.edge, plow -> sluice, sluice -> sluice

#### Scenario: The key never enters the VM
- **Given** an attempt VM whose agent sends model requests through the attempt edge
- **When** the attempt finishes and the VM's disk, environment and network capture are searched
- **Then** no attempt key and no provider key is found
- **And** every request that reached the core carried the attempt key

#### Scenario: The ticket is replaced by the key
- **Given** an agent that sends a Messages request with its attempt ticket in the `x-api-key` header
- **When** the request passes the attempt edge
- **Then** the core receives it with the attempt key and not with the ticket

#### Scenario: A value that is no live ticket goes nowhere
- **Given** an agent that sends a Messages request with <value> in the `x-api-key` header
- **When** the request reaches the attempt edge
- **Then** the attempt edge answers 401 with the code `key_invalid`
- **And** the core receives nothing of the request

| value |
|---|
| a value the agent made up |
| a ticket that lapsed unused |
| a ticket a newer one voided |
| nothing |

#### Scenario: A ticket works only from the address that used it first
- **Given** a ticket one attempt VM has used, so that the attempt edge holds the attempt's key
- **When** another VM in the same network sends a Messages request with that ticket
- **Then** the attempt edge answers 401 with the code `key_invalid`
- **And** the attempt's spend is unchanged

#### Scenario: A route outside the data plane goes nowhere
- **Given** an attempt VM
- **When** the agent sends a request to an admin path through the attempt edge
- **Then** the attempt edge answers 404 with the code `route_unknown`
- **And** the core receives nothing

### Requirement: Attempt keys only for the tickets of registered attempts
Requirement-ID: SLUICE-ARCH-BROKER

The key broker turns an attempt ticket into a key with a budget, and is the only part that does. It
knows no CI: who may have a ticket is for plow to check, before it asks for one.

- The key broker SHALL run on the core's side and SHALL accept connections only from the two edges, over mTLS.
- The broker SHALL exchange a ticket only for the attempt edge the ticket names, which it knows by that edge's client certificate. The trusted edge SHALL get no key for a ticket.
- The broker SHALL exchange a ticket only when its hash is that of the live ticket of an attempt that is registered and neither lapsed nor revoked (SLUICE-REGISTER, SLUICE-TICKETS).
- The broker SHALL issue one key per attempt: a repeated exchange of the same ticket from the same source address SHALL return the same key while that key lives, and two concurrent exchanges SHALL produce one key. It SHALL keep the source address of the first exchange with the key, and SHALL refuse the ticket from any other.
- sluice SHALL verify no token a CI signs, SHALL hold no credential of a code host or a CI, and SHALL check no repository's settings itself ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)). plow checks the run before it asks for a ticket (PLOW-RUN-PROOF, PLOW-PORT-CI), and when its sweep finds an attempts repository that fails its hardening check, it revokes that repository's open attempts (SLUICE-REVOKE).
- For the trusted edge, the broker SHALL exchange the caller's client certificate for a caller key of the team the caller names, and only when the deployment configuration lets that certificate name that team (SLUICE-ARCH-TRUSTED-EDGE); the key lives 15 minutes unless the deployment sets otherwise (OQ-33). A caller key SHALL have a budget of its own, reserved from that team's monthly budget when the key is issued, exactly as an attempt key's is: sluice knows teams, not tasks. How a caller sets that budget and what one key covers is OQ-18 in [FEAT-0's intent](../../intent.md); until it is answered, a caller key's budget is the team's attempt budget.

Covers: svc_sluice.broker, sluice -> sluice

#### Scenario: A ticket is checked before it buys a key
- **Given** <ticket>
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker issues no key

| ticket |
|---|
| a value that is the ticket of no attempt |
| a ticket that lapsed unused |
| a ticket a newer one voided |
| the ticket of an attempt whose registration lapsed |
| the ticket of an attempt plow revoked |
| a ticket that names another attempt edge |
| a ticket that another source address has already exchanged |

#### Scenario: The trusted edge exchanges no ticket
- **Given** the live ticket of a registered attempt
- **When** the trusted edge presents it to the key broker
- **Then** the broker issues no key
- **And** the ticket still buys the attempt's key at the attempt edge it names

#### Scenario: Two concurrent exchanges of one ticket make one key
- **Given** the live ticket of a registered attempt
- **When** two exchanges of it reach the key broker at the same time
- **Then** both get the same attempt key
- **And** the team's budget holds one reservation for the attempt

#### Scenario: Only the edges reach the broker
- **Given** a process in the attempt VM network without an edge's client certificate
- **When** it connects to the key broker
- **Then** the connection is refused before any ticket is read

### Requirement: Budget is reserved before every request; a store outage refuses
Requirement-ID: SLUICE-ARCH-RESERVE-FIRST

A request the core cannot pay for in advance is not sent; this is where sluice fails closed.

- When an attempt is registered, the core SHALL reserve the attempt's whole budget from the team's monthly budget in the budget store; no reservation, no registration, no ticket and no key.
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

### Requirement: The trusted edge serves only vizzori's review service and plow's validator, and reserves like any other
Requirement-ID: SLUICE-ARCH-TRUSTED-EDGE

The trusted edge lets a trusted caller use a model without an attempt, and lets nobody else in.

- The trusted edge SHALL accept connections only with a client certificate issued to plow's core, to vizzori's review service or to the trusted repository, over mTLS.
- The trusted edge SHALL be unreachable from the network of attempt VMs and from the runners of teams' CI. vizzori's command-line interface (CLI) run in a team's CI is not a trusted caller and never reaches it; how it gets a key is OQ-6 in [FEAT-0's intent](../../intent.md).
- The trusted edge SHALL run the same request checks as the attempt edge and SHALL add a short-lived caller key from the key broker, for the team named in the `Sluice-Team` header. vizzori's review service puts in that header the team its own deployment configuration sets for the project and connection profile.
- sluice's deployment configuration SHALL name, for each client certificate the trusted edge accepts, the teams that certificate may name, whoever holds it: plow's core, vizzori's review service or the trusted repository. A certificate with no such list may name no team. The list SHALL change only in the deployment configuration, never through the admin API, so that neither a stolen caller certificate nor the admin client can widen it.
- The trusted edge SHALL refuse a request without the `Sluice-Team` header with 400 `request_refused`, and one naming a team sluice does not hold, or a team the caller's certificate may not name, with 404 `team_unknown`, before anything is reserved. The two cases SHALL give the caller the same answer, so that a certificate learns nothing about other teams; the request log SHALL say which it was and which certificate asked.
- Every request through the trusted edge SHALL be reserved, metered, logged and refused exactly as through the attempt edge: no caller is exempt from the budget.

Covers: svc_sluice.trustedEdge, vizzori -> sluice, plow -> sluice

#### Scenario: A review prompt is paid by the team
- **Given** vizzori's review service, called by plow's core, with the client certificate issued to it
- **When** it sends a Messages request through the trusted edge for the team `team-a`
- **Then** the request is reserved and metered against the budget of `team-a`
- **And** the request log names the trusted edge's caller key

#### Scenario: A request that names no team is refused
- **Given** a caller of the trusted edge with its client certificate
- **When** it sends a Messages request without the `Sluice-Team` header
- **Then** the trusted edge answers 400 with the code `request_refused`
- **And** nothing is reserved and the provider receives nothing

#### Scenario: A certificate cannot spend another team's budget
- **Given** a deployment that holds the teams `team-a` and `team-b`, and a client certificate whose list names only `team-a`
- **When** its holder sends a Messages request through the trusted edge for the team `team-b`
- **Then** the trusted edge answers 404 with the code `team_unknown`
- **And** nothing is reserved from the budget of `team-b` and the provider receives nothing

#### Scenario: The attempt network cannot reach the trusted edge
- **Given** an attempt VM
- **When** the agent tries to connect to the trusted edge
- **Then** the connection does not open

#### Scenario: A caller without the certificate is turned away
- **Given** vizzori's CLI in a CI job on a runner of a team's CI, without a client certificate the trusted edge accepts
- **When** it connects to the trusted edge
- **Then** the connection is refused before any request is read

### Requirement: The admin API has its own listener and network; every call is logged
Requirement-ID: SLUICE-ARCH-ADMIN-LISTENER

The admin API decides who may spend how much, so it is kept apart from everything that spends.

- The core SHALL serve the admin API only on a listener of its own, on a network separate from both edges' networks, and SHALL serve no admin path on the data plane.
- The admin listener SHALL accept only plow's admin client certificate, over mTLS. Which other admin clients a deployment may name, and for which teams and operations, is OQ-23 in [FEAT-0's intent](../../intent.md).
- The core SHALL record every admin call in an append-only admin log: who called, what was asked, the answer, and the team or attempt before and after. Of a ticket it SHALL record only the hash. The admin log SHALL be kept at least as long as the request log.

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
- **Then** the log holds the call with its caller, its time, the attempt, its budget and the `reference` plow gave with it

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
