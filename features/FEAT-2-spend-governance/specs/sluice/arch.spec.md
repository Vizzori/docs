---
owner: ybotok
---

# sluice — architecture

## Purpose

Three parts carry the budget tree. The core reserves through every pool on a request's path in one
transaction, as it reserved through a team before. The person edge is a third egress proxy, on the
company's network, for people's own tools; the key broker turns a person's sign-in with the
company's identity provider into a person key. The ledger is a process of its own that only reads
money: it forecasts, detects anomalies, records and delivers alerts, and closes the monthly
statements, in tables of its own. The family obligation `fail-closed`
([decision](../../../../architecture/adrs/0011-fail-closed.md)) holds at every new level: a
reservation that cannot be made through every pool is refused, and a sign-in that cannot be checked
issues no key. Why the tree is split between sluice and plow is
[decision 16](../../../../architecture/adrs/0016-budget-tree.md); why people come through sluice at
all is [decision 17](../../../../architecture/adrs/0017-people-reach-models-through-sluice.md).

## ADDED Requirements

### Requirement: One transaction reserves through the whole path, locking from the root
Requirement-ID: SLUICE-ARCH-TREE-RESERVE

A limit that two reservations can pass together is no limit, and two reservations that wait for
each other stop the gateway.

- The core SHALL keep, for each pool, team, lane and person allowance and each month, what has been charged and what reservations hold, and SHALL change them only in the transaction that reserves or settles a request, a registration or a caller key.
- That transaction SHALL lock every row of the path, from the key or allowance up to the company, in one order, the company first and then each level down, so that two reservations that share a pool cannot deadlock.
- A path SHALL hold at most twelve rows: the key or allowance, the lane, the team, up to eight divisions and the company.
- When the transaction cannot complete, the core SHALL refuse the request before anything is sent to the provider, and nothing SHALL stay reserved on any pool of the path.
- Only the core's database role SHALL write these rows. The ledger's role SHALL read them and write none.

Covers: sluice, svc_sluice.core, plow -> sluice

#### Scenario: Many teams under one division cannot overrun it
- **Given** a division with 100 EUR left this month, ten teams under it with budget left, and a reservation of 15 EUR for each request
- **When** each team sends a request at the same moment
- **Then** at most six requests are reserved and sent
- **And** the division's charged spend and held reservations never add up to more than its limit

#### Scenario: A failed transaction leaves no reservation behind
- **Given** a request whose path holds a team, a division and the company
- **When** the budget store fails after the team's row is locked and before the transaction commits
- **Then** the core answers 503 with the code `store_unavailable`
- **And** none of the three pools holds a reservation for the request

### Requirement: The person edge serves people's tools on the company network
Requirement-ID: SLUICE-ARCH-PERSON-EDGE

A person's tool is outside the family's control, so the edge it talks to holds nothing that spends
more than that person's allowance.

- The person edge SHALL run on the company's network, SHALL serve only Transport Layer Security (TLS), and SHALL be unreachable from the network of attempt virtual machines (VMs).
- The person edge SHALL pass only the three inference routes, `/v1/messages/count_tokens`, `/v1/models`, `createPersonKey` and `getMySpend`, and SHALL answer any other path itself with 404 and the code `route_unknown`, sending nothing on.
- The person edge SHALL take a person key from the key header the format uses (`x-api-key` in the Messages format, `Authorization: Bearer` in the two OpenAI formats), SHALL forward the request to the core with that key over mutual TLS (mTLS), and SHALL set the Host header itself. It SHALL remove a `Sluice-Team` header, because a person key already belongs to one team.
- The person edge SHALL answer a request with no key, or with a key that is not a live person key, itself with 401 and the code `key_invalid`, sending nothing on, and SHALL limit the failed requests of each source address.
- The person edge SHALL apply the same request checks as the other edges (top-level field allowlist, refused server-side tools, refused content addresses, size limit, output-token cap) before anything leaves it.
- The person edge SHALL hold no provider key and no key but the one in the request it is forwarding.

Covers: svc_sluice.personEdge, developer -> sluice, sluice -> sluice

#### Scenario: An attempt VM cannot reach the person edge
- **Given** an attempt VM
- **When** the agent tries to connect to the person edge
- **Then** the connection does not open

#### Scenario: A value that is no live person key goes nowhere
- **Given** a person's tool that sends a Messages request with <value> in the `x-api-key` header
- **When** the request reaches the person edge
- **Then** the person edge answers 401 with the code `key_invalid`
- **And** the core receives nothing of the request

| value |
|---|
| an attempt ticket |
| a person key past its time to live |
| a person key plow revoked |
| nothing |

#### Scenario: An admin path through the person edge goes nowhere
- **Given** a person with a live person key
- **When** their tool sends a request to `/v1/admin/pools/acme`
- **Then** the person edge answers 404 with the code `route_unknown`
- **And** the core receives nothing

### Requirement: The ledger only reads money, and its outage changes no spending decision
Requirement-ID: SLUICE-ARCH-LEDGER

Forecasts, anomalies, alerts and statements matter, but a reservation must never wait for them,
and nothing that computes them may move money.

- The ledger SHALL run as a process of its own, with a database role of its own that may read the core's tables and may write only the ledger's own: forecasts, alerts, their deliveries and statements. It SHALL hold no provider key, no admin client certificate and no key of any caller, and SHALL issue no key.
- The ledger SHALL never reserve, refuse, settle or change a limit or a hold. The core SHALL reserve and refuse exactly as it would with the ledger stopped.
- The ledger SHALL check each hour once, in order, and an hour it missed while it was down SHALL be checked when it runs again.
- The core SHALL answer `getPoolSpend` and `getMySpend` from its own figures while the ledger is down, with the forecast of the ledger's last completed run and the time of that run.
- A closed statement SHALL be kept in a table that refuses UPDATE, DELETE and TRUNCATE.
- The ledger SHALL send alerts only to the alert receiver the deployment names, over TLS, signed with a key the deployment sets.

Covers: svc_sluice.ledger, sluice -> sluice, sluice -> alertReceiver

#### Scenario: The ledger cannot move money
- **Given** the ledger's database role
- **When** it tries to change a team's limit, a reservation or a hold in the core's tables
- **Then** the database refuses it
- **And** the team, the reservation and the hold are unchanged

#### Scenario: A stopped ledger stops no request
- **Given** a ledger that has been stopped for three hours, and a team with budget left
- **When** an agent of the team sends a request
- **Then** the core reserves it and sends it to the provider
- **And** a read of the team's spend carries the time of the ledger's last completed run, three hours ago

#### Scenario: Missed hours are checked late
- **Given** a ledger that was down from 10:00 to 13:00
- **When** it runs again at 13:05
- **Then** it checks the hours from 10:00, 11:00 and 12:00 for anomalies, each once

#### Scenario: A closed statement cannot be edited
- **Given** the closed statement of November
- **When** any database role tries to update or delete one of its lines
- **Then** the database refuses it

## MODIFIED Requirements

### Requirement: Provider keys live only in the core
Requirement-ID: SLUICE-ARCH-KEYS-IN-CORE

Whoever holds a provider key can spend without a budget, so exactly one part holds them.

- The core SHALL be the only part of sluice that holds provider keys and cloud credentials; they SHALL reach it as deployment secrets, and SHALL never be written to the budget store, to a log, or to an answer.
- No edge, nor the key broker, the ledger or the mock provider SHALL hold a provider key.
- The core SHALL sign or authenticate each provider request itself, and SHALL renew short-lived cloud credentials itself (for example a Bedrock signature or a Vertex access token); no caller ever sees them.
- The core SHALL be reachable only from the three edges (the attempt edge, the trusted edge and the person edge), the key broker and the ledger over mutual Transport Layer Security (mTLS), and from the admin network.
- Every mTLS certificate between sluice's parts (edge and core, edge and key broker, ledger and core) and the admin client certificate SHALL be issued by a root kept for sluice alone in the deployment's private certificate authority, with automatic issuance (ACME) off, and SHALL live 24 to 72 hours; a part SHALL refuse a certificate that has expired or that this root did not issue.
- Each team's requests SHALL go to the provider with that team's own provider key, named by the team's `providerKeyRef`.

Covers: sluice, svc_sluice.core, sluice -> llm

#### Scenario: A compromised edge yields no provider key
- **Given** an attacker with full control of the host of an attempt edge or of the person edge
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

### Requirement: Attempt keys only for the tickets of registered attempts
Requirement-ID: SLUICE-ARCH-BROKER

The key broker turns an attempt ticket into a key with a budget, and a person's sign-in into a person
key, and is the only part that does. It knows no CI: who may have a ticket is for plow to check,
before it asks for one.

- The key broker SHALL run on the core's side and SHALL accept connections only from the three edges, over mTLS.
- The broker SHALL exchange a ticket only for the attempt edge the ticket names, which it knows by that edge's client certificate. Neither the trusted edge nor the person edge SHALL get a key for a ticket.
- The broker SHALL exchange a ticket only when its hash is that of the live ticket of an attempt that is registered and neither lapsed nor revoked (SLUICE-REGISTER, SLUICE-TICKETS).
- The broker SHALL issue one key per attempt: a repeated exchange of the same ticket from the same source address SHALL return the same key while that key lives, and two concurrent exchanges SHALL produce one key. It SHALL keep the source address of the first exchange with the key, and SHALL refuse the ticket from any other.
- sluice SHALL verify no token a CI signs, SHALL hold no credential of a code host or a CI, and SHALL check no repository's settings itself ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)). plow checks the run before it asks for a ticket (PLOW-RUN-PROOF, PLOW-PORT-CI), and when its sweep finds an attempts repository that fails its hardening check, it revokes that repository's open attempts (SLUICE-REVOKE).
- For the person edge, the broker SHALL exchange an OpenID Connect (OIDC) ID token for a person key only as SLUICE-PERSON-KEYS says. It SHALL fetch the signing keys the identity provider publishes itself, over TLS, from the issuer the deployment names, keep them at most one hour, and fetch them again when a token names a key it does not hold. When it cannot get them, it SHALL issue no person key and SHALL answer 503 `sign_in_unavailable`: a sign-in it cannot check is refused, never taken.
- The broker SHALL keep with each person key the person's subject, team and role group, and SHALL give the key to the person edge only in the answer to the sign-in, never again.
- For the trusted edge, the broker SHALL exchange the caller's client certificate for a caller key of the team the caller names, and only when the deployment configuration lets that certificate name that team (SLUICE-ARCH-TRUSTED-EDGE); the key lives 15 minutes unless the deployment sets otherwise (FEAT-0's OQ-33). A caller key SHALL have a budget of its own, reserved from that team's monthly budget when the key is issued, exactly as an attempt key's is: sluice knows teams, not tasks. How a caller sets that budget and what one key covers is OQ-18 in [FEAT-0's intent](../../../FEAT-0-founding-the-product-family/intent.md); until it is answered, a caller key's budget is the team's attempt budget.

Covers: svc_sluice.broker, sluice -> sluice, sluice -> idp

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

#### Scenario: The person edge exchanges no ticket
- **Given** the live ticket of a registered attempt
- **When** the person edge presents it to the key broker
- **Then** the broker issues no key
- **And** the ticket still buys the attempt's key at the attempt edge it names

#### Scenario: A sign-in the broker cannot check issues nothing
- **Given** an identity provider whose published signing keys cannot be fetched, and a token signed with a key the broker does not hold
- **When** a person's tool sends the token to `createPersonKey`
- **Then** sluice answers 503 with the code `sign_in_unavailable`
- **And** no person key is issued
