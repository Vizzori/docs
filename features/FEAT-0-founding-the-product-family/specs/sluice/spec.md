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
the [key broker](../../glossary/key-broker.md) issues one [attempt key](../../glossary/attempt-key.md)
per attempt, and only for an attempt plow has registered with sluice beforehand: by the
[workload identity token](../../glossary/workload-identity-token.md) of the continuous integration
(CI) job the attempt was registered for, where that CI's token proves everything the strong
identity tier requires, the exact job and the commit of its CI definition among them, or by a
[one-time ticket](../../glossary/one-time-ticket.md) where it does not. Which CIs' tokens sluice
trusts, and how far, is set by the workload identity profiles it publishes
(SLUICE-ARCH-WORKLOAD-IDENTITY). Registering an attempt, or issuing its ticket, reserves the
attempt's whole budget from its team's monthly budget; no reservation, no key. The core holds the
provider keys, makes a [reservation](../../glossary/reservation.md) against the budget before each
request, meters what the provider sends back and logs every request. When it cannot reserve, it
refuses: nothing passes by default.

Teams, attempt registrations and tickets, the spend of an attempt and the revocation of its key are
managed through an admin application programming interface (API) on a separate listener, whose
only client is plow. sluice also has users without plow, such as plumb run from a team's own
CI, but every caller still comes through one of the two edges with a key the key broker
issued. How such callers get keys and teams without plow is open (OQ-6 and OQ-23 in
[FEAT-0's intent](../../intent.md)). plumb has settled its side of OQ-6: its command-line interface
(CLI) in a team's CI never uses the trusted edge, and asks sluice for a short-lived key for its
job. How sluice issues that key, and which of those jobs its claim policy admits, is still OQ-6.

A deployment sets a few values that no decision fixes yet; until OQ-33 is answered sluice builds
these defaults: the largest request body is 32 MiB, a team's month turns at midnight UTC on the
first day of the month, a trusted caller key lives 15 minutes, and a reservation that no running
request holds any more is swept after 15 minutes.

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

- sluice SHALL refuse with 400 and the code `request_refused` a request that carries a top-level field outside the allowlist for its format, asks for a tool the provider would run itself, or is larger than the size limit the deployment sets (32 MiB by default, OQ-33). Which top-level fields each format allows is OQ-13 in [FEAT-0's intent](../../intent.md); until it is answered, the allowlist is the fields each vendor documents for text and tool use, minus the server-side tools below.
- The tools the provider runs itself SHALL include, for Messages, web search, web fetch, code execution and the Model Context Protocol (MCP) connector (`mcp_servers`), and for Responses, `web_search` and `mcp`: they reach the internet past every check, and their output is not bounded by the output-token limit.
- sluice SHALL refuse with 403 and the code `model_not_allowed` a request that names a model outside the key's team's models.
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
| Messages | is larger than the size limit |

#### Scenario: A model outside the team's models is not allowed
- **Given** an attempt key of a team that may use two models
- **When** the agent sends a Chat Completions request that names a third model
- **Then** sluice answers 403 with the code `model_not_allowed`
- **And** the provider receives nothing
- **And** the key's spend is unchanged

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

A client can ask how many input tokens a Messages request would take before it pays for one;
agent tools ask for counts to manage their context.

- sluice SHALL check a request to `/v1/messages/count_tokens` as it checks a Messages request, pass it to the provider of the model with the team's provider key, and return the provider's count.
- sluice SHALL neither reserve nor charge budget for a count, so a key whose budget is spent, or whose team's monthly budget is spent, can still count, and SHALL count it against the key's requests per minute.
- sluice SHALL refuse a count with the same codes it uses for a model request: 400 `request_refused`, 401 `key_invalid`, 403 `model_not_allowed`, 429 `rate_limited`, 502 `provider_error` and 503 `store_unavailable`.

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
| a request that names a model outside the team's models | 403 | model_not_allowed |
| an attempt key that has used its requests for the minute | 429 | rate_limited |
| a provider that cannot be reached | 502 | provider_error |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: A key lists only its team's models
Requirement-ID: SLUICE-MODEL-LIST
Operations: listModels

A client picks its model from the list sluice gives it, and that list is the team's, not the
provider's.

- sluice SHALL answer `/v1/models` with exactly the models the calling key's team may use, from its own record, without asking a provider, whether or not the key's budget is spent.
- sluice SHALL refuse the list with 401 `key_invalid` for a key that is unknown, revoked or past its time to live, and with 503 `store_unavailable` when the budget store cannot be reached. On the trusted edge it SHALL refuse a list request without the `Sluice-Team` header with 400 `request_refused`, and one naming a team it does not hold with 404 `team_unknown`.

#### Scenario: The list is the team's
- **Given** a team that may use two models of a provider that offers many
- **When** the agent lists the models with an attempt key of that team
- **Then** the answer holds exactly those two models

#### Scenario: The list is refused when it cannot be trusted
- **Given** <state>
- **When** the caller lists the models
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a trusted caller that names no team in `Sluice-Team` | 400 | request_refused |
| an attempt key that was revoked | 401 | key_invalid |
| a trusted caller that names a team sluice does not hold | 404 | team_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: An exhausted budget is final; a busy key may retry
Requirement-ID: SLUICE-BUDGET-REFUSAL
Operations: createMessage, createResponse, createChatCompletion

Every refusal tells the client whether sending the same request again can help, with the status
codes harnesses already handle from other model gateways.

- Before it sends a request, sluice SHALL reserve the request's highest possible cost from the key's budget and from the team's monthly budget, and when either cannot cover it SHALL answer 422 with the code `budget_exceeded`. That refusal is final: retrying cannot help until the budget is raised through the admin API, and a key's own budget is never raised.
- A team's monthly budget SHALL cover the calendar month in the time zone the deployment sets (UTC by default, OQ-33); when the month turns, the team's spend starts again from zero, and what attempts still hold stays reserved.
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

#### Scenario: A raised team budget lets the team spend again
- **Given** a team whose monthly budget is spent, so that a request with an attempt key of the team that has budget left was answered 422
- **When** plow puts the team with a higher monthly budget
- **And** the agent sends the same request again
- **Then** sluice reserves the request and sends it to the provider

### Requirement: An attempt is registered, and its whole budget reserved, before it can have a key
Requirement-ID: SLUICE-REGISTER
Operations: registerAttempt

sluice cannot see plow's record of an attempt, so plow tells sluice about each attempt before its
CI job asks for a key: which team pays, how much the attempt may spend, how long its key may live,
and the run identity its CI job will present.

- sluice SHALL register an attempt through `registerAttempt` on the admin listener, with the team that pays, the attempt's budget (which plow works out, for example the smaller of the attempt limit and what is left of the task's budget), the key's lifetime in seconds (the job's timeout), and the run identity of its CI job (`runIdentity`) as the workload identity profile of the job's CI will give it (SLUICE-ARCH-WORKLOAD-IDENTITY): the profile, the repository (`repositoryId`), the CI run (`runId`), the CI job (`executionId`), the trigger actor (the launcher identity that started the run), the trigger kind, and the commit of the CI definition the job runs (`configDigest`). Every id SHALL be the CI's stable id, never a path or a name.
- sluice SHALL register an attempt by its run identity only for a profile the deployment accepts at the strong identity tier. The attempts of a CI below that tier SHALL get their keys only through a one-time ticket (SLUICE-TICKETS).
- Before the registration exists, sluice SHALL reserve the attempt's whole budget from the team's monthly budget; when it cannot, it SHALL answer 422 `budget_exceeded` and register nothing.
- sluice SHALL answer 400 `request_refused` for a budget above the team's attempt budget, a run identity whose repository is not one of the team's attempts repositories (SLUICE-TEAMS), or a run identity whose profile is not one the deployment accepts at the strong identity tier; 404 `team_unknown` for a team it does not hold; and 503 `store_unavailable` when the budget store cannot be reached.
- Registering SHALL be idempotent: the same registration sent again SHALL answer 200, unchanged, and reserve nothing more. A registration made without its run identity SHALL take the run identity from a later registration that differs only by adding it, so plow can reserve before its CI port starts the CI run and bind the run identity once the run exists (PLOW-PORT-CI). Any other difference, or an attempt that already has a ticket, SHALL be answered 409 `attempt_exists`, and nothing changes.
- A registration that no CI job has exchanged SHALL lapse when its key lifetime has passed since it was made: it becomes `expired`, and its reservation goes back to the team's budget.

#### Scenario: A registration reserves the attempt's whole budget
- **Given** a team whose monthly budget has room for one more attempt budget
- **When** plow registers an attempt of the team with that budget and its run identity
- **Then** sluice answers 201 with the attempt in the state `registered`
- **And** the team's monthly budget has the attempt's whole budget less to give to any other reservation

#### Scenario: The run identity is bound after the CI run exists
- **Given** an attempt plow registered with its team, budget and key lifetime, and without its run identity
- **When** plow registers the same attempt again with the same values and its run identity
- **Then** sluice answers 200 with the attempt bound to that run identity
- **And** nothing more is reserved

#### Scenario: Registering the same attempt twice reserves once
- **Given** an attempt plow has registered
- **When** plow sends the same registration again
- **Then** sluice answers 200 with the attempt as it stands
- **And** the team's budget holds one reservation for the attempt

#### Scenario: A registration sluice cannot make
- **Given** <state>
- **When** plow registers an attempt
- **Then** sluice answers <status> with the code <code>
- **And** nothing is registered and nothing more is reserved

| state | status | code |
|---|---|---|
| a budget larger than the team's attempt budget | 400 | request_refused |
| a run identity whose repository is not one of the team's attempts repositories | 400 | request_refused |
| a run identity whose profile is of a tier below strong | 400 | request_refused |
| a team sluice does not hold | 404 | team_unknown |
| the same attempt registered before with a different budget | 409 | attempt_exists |
| an attempt that already has a ticket | 409 | attempt_exists |
| a team whose monthly budget cannot cover the attempt's budget | 422 | budget_exceeded |
| a budget store that cannot be reached | 503 | store_unavailable |

#### Scenario: An unused registration lapses and gives its budget back
- **Given** an attempt plow registered whose CI job never exchanged its workload identity token
- **When** the key lifetime has passed since the registration
- **Then** the attempt's state is `expired`
- **And** its reservation is back in the team's monthly budget
- **And** a later exchange for its job is refused, and no key is issued

### Requirement: One key for one attempt, only for a registered and verified CI job
Requirement-ID: SLUICE-ATTEMPT-KEY

An attempt's model requests are paid with a key made for that attempt alone, and the attempt never
holds it.

- The key broker SHALL issue an attempt key only for an attempt sluice holds, registered and not lapsed or revoked: in exchange for the workload identity token of a CI job on the strong identity tier whose run identity passes the broker's claim policy (SLUICE-ARCH-BROKER, SLUICE-ARCH-WORKLOAD-IDENTITY) and matches the run identity registered for the attempt, or for a one-time ticket that is unused, unexpired and not revoked.
- The broker SHALL give the key to the attempt edge only; the key SHALL never reach the attempt VM.
- The broker SHALL issue at most one key per CI job, by its `executionId`, and per attempt: a second exchange for the same CI job SHALL return the key already issued, never a second key with a second budget.
- The key's budget SHALL be the attempt's budget, reserved when the attempt was registered or its ticket issued; no key SHALL exist without that reservation.
- An attempt key issued for a workload identity token SHALL expire at the earlier of the token's expiry and the registration's key lifetime, counted from the registration; one issued for a ticket SHALL expire when the ticket's key lifetime has passed since the exchange. Neither SHALL outlive the job's timeout. The key SHALL allow only the team's models and limits.
- A key past its time to live SHALL stop exactly as a revoked key does (SLUICE-REVOKE): every request with it is answered 401 `key_invalid`, and what it has not spent goes back to the team once its requests in flight settle.

#### Scenario: A verified job gets a key the VM never sees
- **Given** an attempt plow registered for a CI job on the strong identity tier, in an attempts repository of a team, running on the agent runner pool
- **When** the attempt edge exchanges the job's workload identity token with the key broker
- **Then** the broker gives the attempt edge an attempt key of that team, with the attempt's budget
- **And** the agent's requests reach the core with that key
- **And** no request, file or answer inside the VM holds the key

#### Scenario: A CI run from a fork gets no key
- **Given** a workload identity token whose run identity says it comes from a fork, as in a pull request CI run from a fork
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker refuses it and issues no key
- **And** every request the agent sends through the edge is answered 401 with the code `key_invalid`

#### Scenario: A job no attempt was registered for gets no key
- **Given** a CI job in an attempts repository, on the agent runner pool, whose `executionId` no registered attempt names
- **When** the attempt edge exchanges the job's workload identity token with the key broker
- **Then** the broker refuses it and issues no key
- **And** nothing is reserved

#### Scenario: A second exchange for the same job gets the same key
- **Given** a CI job whose workload identity token was exchanged for an attempt key
- **When** the attempt edge exchanges the same job's workload identity token again
- **Then** the broker returns the key already issued
- **And** the team's budget holds one reservation for the attempt, not two

#### Scenario: A key past its time to live stops
- **Given** an attempt key whose registration's key lifetime has passed
- **When** the agent sends a Messages request
- **Then** sluice answers 401 with the code `key_invalid`
- **And** once no request of the key is in flight, what it has not spent is back in the team's budget

### Requirement: Teams change only through the admin API
Requirement-ID: SLUICE-TEAMS
Operations: putTeam

A team is what a key belongs to: its money, its models and its limits. Only the admin API changes
it.

- sluice SHALL create or replace a team only through `putTeam` on the admin listener: its monthly budget, the models its keys may use, its limits (concurrency per key, tokens and requests per minute, the output-token cap and the most one attempt may be given), the reference to its provider key, and the attempts repositories (`attemptRepositories`), by stable id, whose CI jobs may get its keys.
- `putTeam` SHALL replace the whole team, so the same team sent twice leaves one team, unchanged.
- The provider key SHALL never pass through the admin API: `providerKeyRef` names a key the core already holds.
- An attempts repository SHALL belong to at most one team, so that a CI job's repository always names the team that pays: sluice SHALL refuse with 409 `repository_claimed` a team that names a repository another team already names.
- sluice SHALL take a team's attempts repositories only as plow names them here, and SHALL hold no code host credential and check no repository's settings itself ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)). plow names a repository here only while it passes plow's hardening check, and withdraws it, by putting the team again without it, when its scheduled sweep finds the check failing (PLOW-PORT-CI). From the withdrawal on, the key broker SHALL issue no key for a CI job of that repository (SLUICE-ARCH-WORKLOAD-IDENTITY).
- sluice SHALL refuse with 400 `request_refused` a team whose provider key reference names no key the core holds, or which names a model that has no price in sluice's price table, and with 503 `store_unavailable` when the budget store cannot be reached.
- A change SHALL apply to the next reservation of every key of the team. A key already issued SHALL keep its own budget; a model removed from the team SHALL be refused with 403 `model_not_allowed` from the key's next request on.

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

#### Scenario: A model taken away is refused at once
- **Given** an attempt key of `team-a`, which may use two models
- **When** plow puts `team-a` with only the first of them
- **And** the agent sends a Messages request that names the second
- **Then** sluice answers 403 with the code `model_not_allowed`

#### Scenario: A repository withdrawn from the team buys no more keys
- **Given** an attempt plow registered for a CI job in an attempts repository of `team-a`
- **When** plow puts `team-a` again without that repository
- **And** the attempt edge exchanges the job's workload identity token with the key broker
- **Then** the broker issues no key

#### Scenario: A team sluice cannot serve is refused
- **Given** <state>
- **When** plow puts the team
- **Then** sluice answers <status> with the code <code>
- **And** the team is as it was before

| state | status | code |
|---|---|---|
| a team whose provider key reference names no key the core holds | 400 | request_refused |
| a team that names a model with no price in the price table | 400 | request_refused |
| a team that names an attempts repository another team already names | 409 | repository_claimed |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: A one-time ticket stands in for a CI below the strong identity tier
Requirement-ID: SLUICE-TICKETS
Operations: createTicket

A CI below the strong identity tier issues no workload identity token that proves everything the
strong tier requires (SLUICE-ARCH-WORKLOAD-IDENTITY), the exact CI job, the commit of its CI
definition and a protected ref among them, or issues none at all. For its
attempts, plow asks sluice for a ticket and hands it to the attempt edge itself, never through the
CI's own variables or parameters. How it reaches the edge is OQ-34 in [FEAT-0's intent](../../intent.md).

- sluice SHALL issue, through `createTicket`, a ticket for one attempt of one team, with the attempt's budget and the key's lifetime, SHALL show it only in that answer, and SHALL store only its hash. The ticket registers the attempt: plow does not also call `registerAttempt` for it.
- Before the ticket exists, sluice SHALL reserve the attempt's whole budget from the team's monthly budget; when it cannot, it SHALL answer 422 `budget_exceeded` and issue nothing.
- An unused ticket SHALL lapse after the lifetime plow asks for: 300 seconds unless it asks otherwise, and never more than 900 (the default of OQ-21). A lapsed ticket's reservation SHALL go back to the team's budget.
- The key broker SHALL exchange a ticket for an attempt key once, and SHALL refuse a ticket that is used, expired or revoked.
- sluice SHALL issue one ticket per attempt: a second request for the same attempt SHALL be answered 409 `ticket_exists`, and a request for an attempt registered by its run identity 409 `attempt_exists`.
- sluice SHALL answer 404 `team_unknown` for a team it does not hold, 400 `request_refused` for a budget larger than the team's attempt budget, and 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: A ticket buys one key, once
- **Given** a ticket plow got for an attempt
- **When** the attempt edge exchanges the ticket with the key broker
- **Then** the broker gives the edge an attempt key with the ticket's budget
- **And** a second exchange of the same ticket is refused, and no second key exists

#### Scenario: An expired ticket buys nothing and gives its budget back
- **Given** a ticket whose lifetime has passed without an exchange
- **When** the attempt edge exchanges it with the key broker
- **Then** the broker refuses it and issues no key
- **And** the ticket's reservation is back in the team's monthly budget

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
| an attempt registered by its run identity | 409 | attempt_exists |
| a team whose monthly budget cannot cover the attempt's budget | 422 | budget_exceeded |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: The spend of one attempt can be read
Requirement-ID: SLUICE-ATTEMPT-SPEND
Operations: getAttemptSpend

sluice knows keys, not tasks: plow reads what each attempt spent and charges it itself, to the
budget it keeps for that attempt.

- sluice SHALL answer `getAttemptSpend` with the attempt's budget, its metered spend, what requests still in flight hold, its tokens by class (input, output, cache read, cache write), its request count, its state (`registered`, `ticketed`, `active`, `expired` or `revoked`) and when its registration, ticket or key lapses.
- sluice SHALL write spend when each request settles, so the answer is current.
- sluice SHALL mark the spend final only when the key can no longer spend and none of its requests is in flight.
- sluice SHALL answer 404 `attempt_unknown` for an attempt it has neither registered nor issued a ticket for, and 503 `store_unavailable` when the budget store cannot be reached, never a spend of zero.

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
| an attempt sluice neither registered nor issued a ticket for | 404 | attempt_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: An attempt key can be revoked
Requirement-ID: SLUICE-REVOKE
Operations: revokeAttemptKey

When a task stops or its job ends, its attempt stops spending at once.

- sluice SHALL revoke an attempt's key on `revokeAttemptKey`: from then on every request with it SHALL be answered 401 `key_invalid`, and a stream in flight SHALL be closed and charged what was metered (the default of OQ-20 in [FEAT-0's intent](../../intent.md)).
- sluice SHALL return what the key has not spent to the team's budget once its requests in flight settle.
- Revoking SHALL be idempotent, and SHALL work before a key exists: the attempt's registration or ticket becomes void, and no key is ever issued for the attempt.
- sluice SHALL answer 404 `attempt_unknown` for an attempt it has neither registered nor issued a ticket for, and 503 `store_unavailable` when the budget store cannot be reached, and the key then stays as it was.

#### Scenario: A revoked key stops at once
- **Given** an attempt key with a stream in flight
- **When** plow revokes the attempt's key
- **Then** sluice answers 204
- **And** the stream in flight is closed
- **And** the agent's next request is answered 401 with the code `key_invalid`

#### Scenario: Revoking before the key exists
- **Given** an attempt that is registered, or whose ticket has not been exchanged yet
- **When** plow revokes the attempt's key
- **Then** sluice answers 204
- **And** a later exchange for the attempt is refused, and no key is issued
- **And** the attempt's reservation is back in the team's budget

#### Scenario: Revoking twice
- **Given** an attempt whose key plow has revoked
- **When** plow revokes it again
- **Then** sluice answers 204 and nothing changes

#### Scenario: A revocation sluice cannot make
- **Given** <state>
- **When** plow revokes an attempt's key
- **Then** sluice answers <status> with the code <code>
- **And** plow can send the same revocation again

| state | status | code |
|---|---|---|
| an attempt sluice neither registered nor issued a ticket for | 404 | attempt_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |
