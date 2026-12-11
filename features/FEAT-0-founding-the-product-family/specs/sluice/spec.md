---
owner: ybotok
---

# sluice

## Purpose

sluice is a narrow model gateway. It stands between the programs that ask a language model for
something — a coding agent running an [attempt](../../glossary/attempt.md) in a disposable
virtual machine (VM), plumb's reviewer, plow's validator — and the model providers. It holds the
providers' keys, so nobody else has to, and it holds the money: every key it issues has a budget,
and every request is paid for before it is sent.

sluice speaks three request formats — Anthropic Messages, OpenAI Responses and OpenAI Chat
Completions — and passes each to a provider that speaks the same format, unchanged. It checks
only what it must: the top-level fields of a request, the tools it asks for, its size, its model
and its output-token limit. It converts no format, caches nothing, falls back to no other model
and has no user interface.

A request reaches sluice through one of two edges. The
[attempt edge](../../glossary/attempt-edge.md) sits in the network of attempt VMs: the agent
sends its request without a key, and the edge adds the attempt's key outside the VM. The
[trusted edge](../../glossary/trusted-edge.md) serves plumb and plow's validator. Behind both,
the [key broker](../../glossary/key-broker.md) issues one key per attempt, and only for a
continuous integration (CI) job it has verified: by the job's OpenID Connect (OIDC) identity
token (`id_token`), or by a [one-time ticket](../../glossary/one-time-ticket.md) where the CI
issues no identity token sluice can trust. The core holds the provider keys, makes a
[reservation](../../glossary/reservation.md) against the budget before each request, meters what
the provider sends back and logs every request. When it cannot reserve, it refuses: nothing
passes by default.

Teams, tickets, the spend of an attempt and the revocation of its key are managed through an
admin application programming interface (API) on a separate listener, whose only client is plow.
sluice also has users without plow, such as plumb run from a team's own pipeline, but every caller
still comes through one of the two edges with a key the key broker issued. How such callers get
keys and teams without plow is open (OQ-6 and OQ-23 in [FEAT-0's intent](../../intent.md)).

## ADDED Requirements

### Requirement: Three request formats pass through unchanged
Requirement-ID: SLUICE-PASS-THROUGH
Operations: createMessage, createResponse, createChatCompletion

sluice is a gateway, not a translator: what a client sends is what the provider receives.

- sluice SHALL accept a request in the Anthropic Messages format at `/v1/messages`, in the OpenAI Responses format at `/v1/responses` and in the OpenAI Chat Completions format at `/v1/chat/completions`, and SHALL send it to a provider that speaks the same format, without converting it.
- sluice SHALL pass the request body to the provider unchanged, nested fields it does not know included, except for two documented edits: the output-token limit, which it caps, and, on a Chat Completions stream, `stream_options.include_usage`, which it sets so that the stream can be metered.
- sluice SHALL pass the `anthropic-version` and `anthropic-beta` headers to the provider unchanged.
- sluice SHALL return the provider's answer unchanged: a single body, or, when the request asks for a stream, the provider's Server-Sent Events (SSE) stream, event by event.
- sluice SHALL answer 502 with the code `provider_error` when the provider cannot be reached or fails before it answers, and SHALL release the request's reservation.

#### Scenario: A nested field sluice does not know reaches the provider
- **Given** an attempt key of a team that may use an Anthropic model
- **When** the agent sends a Messages request whose message content carries a nested field sluice has never seen
- **Then** the provider receives the same request body the agent sent
- **And** the agent receives the provider's answer unchanged

#### Scenario: A stream comes back event by event
- **Given** a Responses request with `stream` set to true
- **When** the provider streams its answer
- **Then** the client receives every event as the provider sent it, in the same order
- **And** the last event the client receives is the provider's `response.completed` with its usage

#### Scenario: The beta header reaches the provider
- **Given** a Messages request with an `anthropic-beta` header
- **When** sluice sends the request on
- **Then** the provider receives the same `anthropic-beta` header

#### Scenario: A provider failure is reported and nothing stays reserved
- **Given** a Chat Completions request whose reservation has been made
- **When** the provider cannot be reached
- **Then** sluice answers 502 with the code `provider_error`
- **And** the request's reservation is released

### Requirement: A request outside the allowed shape is refused
Requirement-ID: SLUICE-REQUEST-CHECKS
Operations: createMessage, createResponse, createChatCompletion

sluice reads a request only to decide whether it may pass, and decides before anything reaches a
provider.

- sluice SHALL refuse with 400 and the code `request_refused` a request that carries a top-level field outside the allowlist for its format, asks for a tool the provider would run itself, names a model the key may not use, or is larger than the size limit.
- The tools the provider runs itself SHALL include, for Messages, web search, web fetch, code execution and the Model Context Protocol (MCP) connector (`mcp_servers`), and for Responses, `web_search` and `mcp`: they reach the internet past every check, and their output is not bounded by the output-token limit.
- sluice SHALL lower an output-token limit above the team's cap to the cap, and SHALL set the limit to the cap when the request carries none: `max_tokens` for Messages, `max_output_tokens` for Responses, `max_completion_tokens` (or the older `max_tokens`) for Chat Completions.
- A refused request SHALL reach no provider and SHALL cost nothing.

#### Scenario: A request outside the allowed shape never reaches the provider
- **Given** an attempt key of a team
- **When** the agent sends a <format> request that <breaks>
- **Then** sluice answers 400 with the code `request_refused`
- **And** the provider receives nothing
- **And** the key's spend is unchanged

| format | breaks |
|---|---|
| Messages | carries a top-level field `api_base` |
| Messages | asks for the web search tool |
| Messages | carries `mcp_servers` |
| Responses | asks for the `mcp` tool |
| Chat Completions | names a model outside the team's models |
| Messages | is larger than the size limit |

#### Scenario: A missing output limit is set to the cap
- **Given** a team with an output-token cap
- **When** the agent sends a Responses request without `max_output_tokens`
- **Then** the provider receives the request with `max_output_tokens` equal to the team's cap
- **And** the request's reservation is made from that cap

#### Scenario: An output limit above the cap is lowered
- **Given** a team with an output-token cap
- **When** the agent sends a Messages request whose `max_tokens` is above the cap
- **Then** the provider receives the request with `max_tokens` equal to the team's cap

### Requirement: Tokens can be counted before sending
Requirement-ID: SLUICE-TOKEN-COUNT
Operations: countMessageTokens

A client can ask how many input tokens a Messages request would take before it pays for one.

- sluice SHALL check a request to `/v1/messages/count_tokens` as it checks a Messages request, pass it to the provider of the model with the team's provider key, and return the provider's count.
- sluice SHALL neither reserve nor charge budget for a count, so a key whose budget is spent can still count, and SHALL count it against the key's requests per minute.
- sluice SHALL refuse a count with the same codes it uses for a model request: 400 `request_refused`, 401 `key_invalid`, 429 `rate_limited`, 502 `provider_error` and 503 `store_unavailable`.

#### Scenario: Counting costs nothing, even on a spent budget
- **Given** an attempt key whose budget is fully spent
- **When** the agent asks to count the input tokens of a Messages request
- **Then** sluice answers with the provider's count
- **And** the key's spend is unchanged

#### Scenario: A count is refused like a model request
- **Given** <state>
- **When** the agent asks to count the input tokens of a Messages request
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a request that carries a top-level field outside the allowlist | 400 | request_refused |
| an attempt key that was revoked | 401 | key_invalid |
| an attempt key that has used its requests for the minute | 429 | rate_limited |
| a provider that cannot be reached | 502 | provider_error |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: A key lists only its team's models
Requirement-ID: SLUICE-MODEL-LIST
Operations: listModels

A client picks its model from the list sluice gives it, and that list is the team's, not the
provider's.

- sluice SHALL answer `/v1/models` with exactly the models the calling key's team may use, from its own record, without asking a provider.
- sluice SHALL refuse the list with 401 `key_invalid` for a key that is unknown, revoked or past its time to live, and with 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: The list is the team's
- **Given** a team that may use two models of a provider that offers many
- **When** the agent lists the models with an attempt key of that team
- **Then** the answer holds exactly those two models

#### Scenario: The list is refused when it cannot be trusted
- **Given** <state>
- **When** the agent lists the models
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| an attempt key that was revoked | 401 | key_invalid |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: An exhausted budget is final; a busy key may retry
Requirement-ID: SLUICE-BUDGET-REFUSAL
Operations: createMessage, createResponse, createChatCompletion

Every refusal tells the client whether sending the same request again can help, with the status
codes harnesses already handle from other model gateways.

- Before it sends a request, sluice SHALL reserve the request's highest possible cost from the key's budget and from the team's monthly budget, and when either cannot cover it SHALL answer 422 with the code `budget_exceeded`. That refusal is final: the same request cannot succeed later.
- When a key has as many requests in flight as its concurrency limit allows, or has used its tokens or its requests for the minute, sluice SHALL answer 429 with the code `rate_limited` and a `Retry-After` header. The same request may be sent again after that delay.
- When the budget store cannot be reached, sluice SHALL answer 503 with the code `store_unavailable` and send nothing to the provider: a request that cannot be reserved is refused, never passed.
- sluice SHALL answer a key that is unknown, revoked or past its time to live with 401 and the code `key_invalid`; that refusal is final too.

#### Scenario: A refused request never reaches the provider
- **Given** an attempt key and <state>
- **When** the agent sends a Messages request
- **Then** sluice answers <status> with the code <code>
- **And** the provider receives nothing

| state | status | code |
|---|---|---|
| a key budget that cannot cover the request's reservation | 422 | budget_exceeded |
| a team monthly budget that cannot cover the request's reservation | 422 | budget_exceeded |
| as many requests of the key in flight as its concurrency limit allows | 429 | rate_limited |
| a key that has used its tokens for the minute | 429 | rate_limited |
| a budget store that cannot be reached | 503 | store_unavailable |
| a key that was revoked | 401 | key_invalid |
| a key past its time to live | 401 | key_invalid |

#### Scenario: A busy key succeeds when it retries
- **Given** an attempt key that was answered 429 because its requests in flight reached its concurrency limit
- **And** one of those requests has since finished
- **When** the agent sends the same request again after the `Retry-After` delay
- **Then** sluice reserves the request and sends it to the provider

#### Scenario: A spent budget stays spent
- **Given** an attempt key that was answered 422 with the code `budget_exceeded`
- **When** the agent sends the same request again
- **Then** sluice answers 422 with the code `budget_exceeded` again
- **And** the provider receives nothing

### Requirement: One key for one attempt, only for a verified CI job
Requirement-ID: SLUICE-ATTEMPT-KEY

An attempt's model requests are paid with a key made for that attempt alone, and the attempt never
holds it.

- The key broker SHALL issue an attempt key only in exchange for the identity token of a CI job that passes its claim policy, or for a one-time ticket that is unused, unexpired and not revoked.
- The broker SHALL give the key to the attempt edge only; the key SHALL never reach the attempt VM.
- The broker SHALL issue at most one key per CI job: a second exchange for the same job SHALL return the key already issued, never a second key with a second budget.
- Before a key exists, sluice SHALL reserve the key's whole budget from the team's monthly budget: the team's attempt budget for an identity token, the ticket's budget for a ticket. When the reservation cannot be made, no key SHALL be issued.
- An attempt key SHALL expire with the job's identity token, or after the lifetime its ticket names, and SHALL allow only the team's models and limits.

#### Scenario: A verified job gets a key the VM never sees
- **Given** a CI job of an attempts project that a team names, running on the agent runner pool
- **When** the attempt edge exchanges the job's identity token with the key broker
- **Then** the broker gives the attempt edge an attempt key of that team
- **And** the agent's requests reach the core with that key
- **And** no request, file or answer inside the VM holds the key

#### Scenario: A pipeline from a fork gets no key
- **Given** an identity token whose `project_id` differs from its `job_project_id`, as in a merge request pipeline from a fork
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker refuses it and issues no key
- **And** every request the agent sends through the edge is answered 401 with the code `key_invalid`

#### Scenario: A second exchange for the same job gets the same key
- **Given** a CI job whose identity token was exchanged for an attempt key
- **When** the attempt edge exchanges the same job's identity token again
- **Then** the broker returns the key already issued
- **And** the team's budget holds one reservation for the job, not two

#### Scenario: No reservation, no key
- **Given** a team whose monthly budget cannot cover one more attempt budget
- **When** the attempt edge exchanges a verified job's identity token
- **Then** the broker issues no key
- **And** nothing is reserved

### Requirement: Teams change only through the admin API
Requirement-ID: SLUICE-TEAMS
Operations: putTeam

A team is what a key belongs to: its money, its models and its limits. Only the admin API changes
it.

- sluice SHALL create or replace a team only through `putTeam` on the admin listener: its monthly budget, the models its keys may use, its limits (concurrency per key, tokens and requests per minute, the output-token cap and the budget of one attempt), the reference to its provider key, and the attempts projects whose CI jobs may get its keys.
- `putTeam` SHALL replace the whole team, so the same team sent twice leaves one team, unchanged.
- The provider key SHALL never pass through the admin API: `providerKeyRef` names a key the core already holds.
- sluice SHALL refuse with 400 `request_refused` a team whose provider key reference names no key the core holds, or which names a model that has no price in sluice's price table, and with 503 `store_unavailable` when the budget store cannot be reached.
- A change SHALL apply to the next reservation of every key of the team.

#### Scenario: A team is created and can be read back
- **Given** no team called `team-a`
- **When** plow puts the team `team-a` with a monthly budget, two models, its limits and a provider key reference the core holds
- **Then** sluice answers 200 with the team as it now holds it
- **And** an attempt key of `team-a` lists exactly those two models

#### Scenario: Sending the same team twice changes nothing
- **Given** the team `team-a` as plow last put it
- **When** plow puts the same team again
- **Then** sluice holds one team `team-a`, unchanged

#### Scenario: A lower budget applies to the next request
- **Given** a team whose spend this month is close to its monthly budget
- **When** plow puts the team with a monthly budget below what it has already spent
- **Then** the next request of any key of the team is answered 422 with the code `budget_exceeded`

#### Scenario: A team sluice cannot serve is refused
- **Given** <state>
- **When** plow puts the team
- **Then** sluice answers <status> with the code <code>
- **And** the team is as it was before

| state | status | code |
|---|---|---|
| a team whose provider key reference names no key the core holds | 400 | request_refused |
| a team that names a model with no price in the price table | 400 | request_refused |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: A one-time ticket stands in for a CI without usable id_tokens
Requirement-ID: SLUICE-TICKETS
Operations: createTicket

Some CI systems issue no identity token sluice can trust. For their attempts, plow asks sluice for
a ticket and hands it to the attempt edge itself, never through the CI's own variables.

- sluice SHALL issue, through `createTicket`, a ticket for one attempt of one team, with the attempt's budget and a short lifetime, SHALL show it only in that answer, and SHALL store only its hash.
- Before the ticket exists, sluice SHALL reserve the attempt's budget from the team's monthly budget; when it cannot, it SHALL answer 422 `budget_exceeded` and issue nothing.
- The key broker SHALL exchange a ticket for an attempt key once, and SHALL refuse a ticket that is used, expired or revoked.
- sluice SHALL issue one ticket per attempt: a second request for the same attempt SHALL be answered 409 `ticket_exists`.
- sluice SHALL answer 404 `team_unknown` for a team it does not hold, 400 `request_refused` for a budget larger than the team's attempt budget, and 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: A ticket buys one key, once
- **Given** a ticket plow got for an attempt
- **When** the attempt edge exchanges the ticket with the key broker
- **Then** the broker gives the edge an attempt key with the ticket's budget
- **And** a second exchange of the same ticket is refused, and no second key exists

#### Scenario: An expired ticket buys nothing
- **Given** a ticket whose lifetime has passed without an exchange
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker refuses it and issues no key

#### Scenario: A ticket sluice cannot issue
- **Given** <state>
- **When** plow asks for a ticket for an attempt
- **Then** sluice answers <status> with the code <code>
- **And** no ticket is issued

| state | status | code |
|---|---|---|
| a budget larger than the team's attempt budget | 400 | request_refused |
| a team sluice does not hold | 404 | team_unknown |
| an attempt that already has a ticket | 409 | ticket_exists |
| a team whose monthly budget cannot cover the attempt's budget | 422 | budget_exceeded |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: The spend of one attempt can be read
Requirement-ID: SLUICE-ATTEMPT-SPEND
Operations: getAttemptSpend

sluice knows keys, not tasks: plow reads what each attempt spent and charges it to the task
itself.

- sluice SHALL answer `getAttemptSpend` with the attempt's budget, its metered spend, what requests still in flight hold, its tokens by class (input, output, cache read, cache write), its request count and its state.
- sluice SHALL write spend when each request settles, so the answer is current.
- sluice SHALL mark the spend final only when the key can no longer spend and none of its requests is in flight.
- sluice SHALL answer 404 `attempt_unknown` for an attempt it has issued no ticket and no key for, and 503 `store_unavailable` when the budget store cannot be reached, never a spend of zero.

#### Scenario: Spend is final once the key is revoked and idle
- **Given** an attempt whose key was revoked and has no request in flight
- **When** plow reads the attempt's spend
- **Then** the answer holds the metered spend of every request the key made
- **And** the answer says the spend is final

#### Scenario: Spend in flight is not final
- **Given** an attempt whose key has a stream in flight
- **When** plow reads the attempt's spend
- **Then** the answer shows what that stream holds as reserved
- **And** the answer says the spend is not final

#### Scenario: Spend sluice cannot give
- **Given** <state>
- **When** plow reads the attempt's spend
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| an attempt sluice issued no ticket and no key for | 404 | attempt_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: An attempt key can be revoked
Requirement-ID: SLUICE-REVOKE
Operations: revokeAttemptKey

When a task stops, its attempt stops spending at once.

- sluice SHALL revoke an attempt's key on `revokeAttemptKey`: from then on every request with it SHALL be answered 401 `key_invalid`, and a stream in flight SHALL be closed.
- sluice SHALL return what the key has not spent to the team's budget once its requests in flight settle.
- Revoking SHALL be idempotent, and SHALL work before a key exists: the attempt's ticket becomes void, and no key is ever issued for the attempt.
- sluice SHALL answer 503 `store_unavailable` when the budget store cannot be reached, and the key then stays as it was.

#### Scenario: A revoked key stops at once
- **Given** an attempt key with a stream in flight
- **When** plow revokes the attempt's key
- **Then** sluice answers 204
- **And** the stream in flight is closed
- **And** the agent's next request is answered 401 with the code `key_invalid`

#### Scenario: Revoking before the key exists
- **Given** an attempt whose ticket has not been exchanged yet
- **When** plow revokes the attempt's key
- **Then** sluice answers 204
- **And** a later exchange of the ticket is refused, and no key is issued

#### Scenario: Revoking twice
- **Given** an attempt whose key plow has revoked
- **When** plow revokes it again
- **Then** sluice answers 204 and nothing changes

#### Scenario: A revocation sluice cannot record
- **Given** a budget store that cannot be reached
- **When** plow revokes an attempt's key
- **Then** sluice answers 503 with the code `store_unavailable`
- **And** plow can send the same revocation again
