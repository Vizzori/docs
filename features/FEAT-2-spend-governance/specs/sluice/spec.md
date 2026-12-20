---
owner: ybotok
---

# sluice

## Purpose

sluice holds a company's model spend as a tree of [budget pools](../../glossary/budget-pool.md):
one pool for the company, a pool for each division, which may nest, the team's monthly budget
under them, and inside each team two [lanes](../../glossary/lane.md), `people` and `agents`. Every
reservation sluice makes fits the key's own budget, its lane, its team and every pool above the
team, in one transaction, or it is refused with the level that could not cover it. An attempt, a
trusted caller and a person all spend from the same tree, through different lanes.

People reach sluice through a third edge, the [person edge](../../glossary/person-edge.md). A
person signs in with the company's identity provider and gets a [person key](../../glossary/person-key.md),
which spends their monthly [allowance](../../glossary/allowance.md), set by their
[role group](../../glossary/role-group.md), then their team's `people` lane and the pools above it.
A person never holds a provider key.

sluice's [ledger](../../glossary/ledger.md) reads what was spent and turns it into what people
steer by: each pool's spend against its limit with a [forecast](../../glossary/forecast.md) of the
month's end, [anomaly](../../glossary/anomaly.md) alerts, and a closed
[statement](../../glossary/statement.md) per pool and month, by cost center, for
[showback and chargeback](../../glossary/showback-and-chargeback.md). The ledger only reads money:
it never reserves, refuses or changes a limit, so an outage of it stops no request and lets none
through. No operation lists people ordered by spend.

## ADDED Requirements

### Requirement: Company and division pools form one tree
Requirement-ID: SLUICE-POOLS
Operations: putPool

A company caps what it spends in total and per division, whatever its teams are given.

- sluice SHALL create or replace a pool of the kind `company` or `division` only through `putPool` on the admin listener, with its monthly limit, its parent, the owners an alert goes to, and optionally a cost center and its alert thresholds. `putPool` SHALL replace the whole pool, so the same pool sent twice leaves one pool, unchanged.
- sluice SHALL hold exactly one pool of the kind `company`, which has no parent. A division's parent SHALL be the company or a division, and no pool SHALL lie more than eight levels below the company.
- Every pool's limit SHALL be in the currency of the company pool.
- A pool's limit MAY be lower than the sum of its children's limits. It SHALL still hold: a reservation that fits a child but not the pool is refused (SLUICE-POOL-RESERVE).
- A changed limit SHALL apply to the next reservation. A limit below what the pool has spent this month SHALL refuse every reservation through the pool until the month turns or the limit is raised.
- A pool's cost center, where it names none, SHALL be that of its nearest ancestor that names one.
- sluice SHALL delete no pool. A pool is closed by setting its limit to zero.
- sluice SHALL answer 400 `request_refused` for a second company pool, a division with no parent, a parent that would make a cycle, a pool deeper than eight levels, or a currency other than the company's; 404 `pool_unknown` for a parent it does not hold; and 503 `store_unavailable` when the budget store cannot be reached. A refused put SHALL leave the pool as it was.

#### Scenario: A division is placed under the company
- **Given** the company pool `acme` with a monthly limit of 100000 EUR
- **When** plow puts the division `payments` under `acme` with a monthly limit of 20000 EUR and one owner
- **Then** sluice answers 200 with the division as it now holds it
- **And** a read of `acme`'s spend lists `payments` among its children

#### Scenario: Sending the same pool twice changes nothing
- **Given** the division `payments` as plow last put it
- **When** plow puts the same division again
- **Then** sluice holds one division `payments`, unchanged

#### Scenario: Children may be given more than their parent
- **Given** the division `payments` with a monthly limit of 20000 EUR
- **When** plow puts two teams under it with monthly limits of 15000 EUR each
- **Then** sluice answers 200 to both
- **And** the two teams together can spend no more than 20000 EUR in the month

#### Scenario: A pool sluice cannot place
- **Given** <state>
- **When** plow puts the pool
- **Then** sluice answers <status> with the code <code>
- **And** the pool is as it was before

| state | status | code |
|---|---|---|
| a second pool of the kind company | 400 | request_refused |
| a division whose parent is its own child | 400 | request_refused |
| a division nine levels below the company | 400 | request_refused |
| a division whose limit is in another currency than the company's | 400 | request_refused |
| a division whose parent sluice does not hold | 404 | pool_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: Every reservation fits every pool on its path
Requirement-ID: SLUICE-POOL-RESERVE
Operations: createMessage, createResponse, createChatCompletion, registerAttempt

A team's monthly budget is one level of the tree, not the only one.

- Every reservation sluice makes from a team's monthly budget SHALL also be made, in the same transaction, from the team's lane and from every pool above the team: an attempt's registration and a trusted caller key from the `agents` lane, a request of a person key from the person's allowance and the `people` lane (SLUICE-PERSON-SPEND).
- A lane with no limit of its own SHALL be limited only by its team.
- When any of them cannot cover the reservation, sluice SHALL refuse it with 422 `budget_exceeded`, reserve nothing anywhere on the path, and name in the refusal the level that could not cover it (`key`, `allowance`, `lane`, `team`, `division` or `company`) and, for a pool, its id; where several cannot, the one lowest in the tree. The refusal SHALL be final, as every `budget_exceeded` is.
- A reservation through a held pool SHALL be refused with 422 `pool_held`, naming the held pool (SLUICE-HOLD).
- Settling a request SHALL release what was reserved and charge what was metered on every pool of the same path, so that each pool's spend is the sum of what was charged through it.
- When a team is placed under another parent, the next reservation SHALL take the new path. What the team spent before SHALL stay with the pools it was charged through.

#### Scenario: A division's limit stops a team that still has budget
- **Given** a division with 5 EUR left this month, and under it a team with 500 EUR left
- **When** an agent of the team sends a Messages request whose reservation is 8 EUR
- **Then** sluice answers 422 with the code `budget_exceeded`, the level `division` and the division's id
- **And** nothing is reserved in the team, the division or the company
- **And** the provider receives nothing

#### Scenario: The people lane and the agents lane are apart
- **Given** a team whose `people` lane is spent for the month and whose `agents` lane has budget left
- **When** plow registers an attempt of the team
- **Then** sluice reserves the attempt's budget from the `agents` lane, the team and every pool above it
- **And** a request of a person key of the same team is answered 422 with the level `lane`

#### Scenario: Two teams cannot pass their division together
- **Given** a division with 10 EUR left, and two teams under it with budget left
- **When** a request of each team, each with a reservation of 8 EUR, reaches sluice at the same moment
- **Then** one is reserved and sent
- **And** the other is answered 422 with the code `budget_exceeded` and the level `division`

#### Scenario: Spend stays where it was charged when a team moves
- **Given** a team that spent 300 EUR this month under the division `payments`
- **When** plow puts the team under the division `platform`
- **Then** `payments` still shows the 300 EUR as spent this month
- **And** the team's next reservation is made from `platform` and the pools above it

### Requirement: A person can hold a pool, and a held pool spends nothing new
Requirement-ID: SLUICE-HOLD
Operations: holdPool, releasePool

When something spends money it should not, a person needs one brake that stops it now, below or
above the team.

- sluice SHALL hold a pool or a lane through `holdPool` on the admin listener, with the reason and who asked, and SHALL release it through `releasePool`.
- While a pool is held, sluice SHALL refuse every new reservation through it or any pool below it with 422 `pool_held`: requests, registrations and caller keys alike. A request already in flight SHALL settle as before, and an attempt already registered SHALL keep its reservation.
- Token counting and the model list SHALL stay open under a hold, as under a spent budget.
- Holding and releasing SHALL be idempotent, and each SHALL raise an alert of the kind `hold` to the pool's owners (SLUICE-ALERTS).
- sluice SHALL never hold a pool by itself: an anomaly raises an alert and holds nothing (SLUICE-ANOMALIES).
- sluice SHALL answer 404 `pool_unknown` for a pool it does not hold, and 503 `store_unavailable` when the budget store cannot be reached, and the pool then stays as it was.

#### Scenario: A held lane stops new spending at once
- **Given** a team's `agents` lane with budget left and one attempt key with a stream in flight
- **When** plow holds the lane with the reason "runaway retries"
- **Then** the stream in flight settles as before
- **And** the attempt's next request is answered 422 with the code `pool_held`
- **And** a new registration of an attempt of the team is answered 422 with the code `pool_held`

#### Scenario: A released pool spends again
- **Given** a held division
- **When** plow releases it
- **And** a team under it sends a request it has budget for
- **Then** sluice reserves the request and sends it to the provider

### Requirement: Role groups set people's monthly allowances
Requirement-ID: SLUICE-ROLE-GROUPS
Operations: putRoleGroup

People with the same kind of work get the same allowance, set once for the whole company.

- sluice SHALL create or replace a role group only through `putRoleGroup` on the admin listener, with its monthly allowance, in the company's currency, and the identity provider groups whose members belong to it. The same role group sent twice SHALL leave one, unchanged.
- A person who belongs to the groups of more than one role group SHALL get the role group with the smallest allowance.
- A changed allowance SHALL apply to the next reservation of every person of the role group.
- sluice SHALL answer 400 `request_refused` for an allowance in another currency than the company's or a role group with no group, and 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: A person in two role groups gets the smaller allowance
- **Given** the role group `engineer` with an allowance of 300 EUR and the role group `contractor` with 100 EUR
- **When** a person who belongs to the groups of both signs in
- **Then** the person key's allowance for the month is 100 EUR

#### Scenario: A role group sluice cannot hold
- **Given** <state>
- **When** plow puts the role group
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| an allowance in another currency than the company's | 400 | request_refused |
| a role group that names no identity provider group | 400 | request_refused |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: A person signs in for a short-lived person key
Requirement-ID: SLUICE-PERSON-KEYS
Operations: createPersonKey, revokePersonKeys

A person's tool needs a key to send model requests, and that key must be the person's, bounded,
and never a provider key.

- sluice SHALL issue a person key through `createPersonKey` on the person edge, in exchange for an OpenID Connect (OIDC) ID token of the one issuer the deployment names. The key broker SHALL check the token's signature against that issuer's published keys, that its audience is sluice, that it has not expired and that it was issued no more than five minutes before, and SHALL answer any other token with 401 `sign_in_invalid`.
- The broker SHALL map the token's groups to one team, by the identity provider groups each team names (SLUICE-TEAMS), and to one role group (SLUICE-ROLE-GROUPS). A person whose groups map to no team or no role group SHALL be answered 403 `person_unmapped`. A person whose groups map to more than one team SHALL name the team in the request; with none named, sluice SHALL answer 400 `request_refused`, and with a team not among theirs, 403 `person_unmapped`.
- A person key SHALL live 12 hours unless the deployment sets a shorter or longer lifetime, and never more than 24 hours. sluice SHALL show it only in the answer, store only its hash, and log only the person's subject.
- A person SHALL hold at most three live person keys; a fourth SHALL revoke the oldest.
- A person key SHALL work only at the person edge, and only with the team's models and limits.
- sluice SHALL revoke every person key of a person through `revokePersonKeys` on the admin listener: from then on each is answered 401 `key_invalid`, and a stream in flight is closed and charged what was metered.
- sluice SHALL issue no key, and SHALL answer 503 `store_unavailable` when the budget store cannot be reached and 503 `sign_in_unavailable` when the identity provider's signing keys cannot be fetched (SLUICE-ARCH-BROKER).

#### Scenario: A person signs in and gets a key of their team
- **Given** a person in the identity provider group that the team `payments-core` names, and in the group of the role group `engineer`
- **When** the person's tool sends a fresh ID token to `createPersonKey`
- **Then** sluice answers 201 with a person key of `payments-core`, its expiry 12 hours later and the person's allowance for the month
- **And** the budget store holds only the key's hash

#### Scenario: A sign-in sluice does not take
- **Given** <token>
- **When** the person's tool sends it to `createPersonKey`
- **Then** sluice answers <status> with the code <code>
- **And** no key is issued

| token | status | code |
|---|---|---|
| an ID token of another issuer | 401 | sign_in_invalid |
| an ID token for another audience | 401 | sign_in_invalid |
| an ID token issued ten minutes ago | 401 | sign_in_invalid |
| an ID token of a person in no team's group | 403 | person_unmapped |
| an ID token of a person in two teams' groups, with no team named | 400 | request_refused |

#### Scenario: A person who leaves loses their keys at once
- **Given** a person with two live person keys, one of them with a stream in flight
- **When** plow revokes the person's keys
- **Then** the stream in flight is closed and charged what was metered
- **And** the next request with either key is answered 401 with the code `key_invalid`

### Requirement: A person spends their allowance, then their lane only where the team allows it
Requirement-ID: SLUICE-PERSON-SPEND
Operations: createMessage, createResponse, createChatCompletion, getMySpend

A person's spend is bounded by what their role group gives them, and is kept apart from what the
team's agents may spend.

- Every request of a person key SHALL reserve from the person's allowance for the month, the team's `people` lane, the team and every pool above it (SLUICE-POOL-RESERVE).
- When the allowance cannot cover a request, sluice SHALL refuse it with 422 `budget_exceeded` and the level `allowance`, unless the team lets its people draw on the `people` lane (`peopleOverflow`). Then the request SHALL reserve the rest from the lane, up to the team's overflow per person for the month, and sluice SHALL record that part as overflow.
- A person's allowance SHALL turn with the month, as a team's budget does; nothing unspent SHALL carry over.
- sluice SHALL answer `getMySpend` on the person edge, with the person's own key, with their allowance, spent, held, overflow used and left, and the forecast for the month's end (SLUICE-FORECAST), and SHALL answer 401 `key_invalid` for any other key.

#### Scenario: A spent allowance is final when the team allows no overflow
- **Given** a person whose allowance has 1 EUR left, in a team that allows no overflow
- **When** the person's tool sends a request whose reservation is 3 EUR
- **Then** sluice answers 422 with the code `budget_exceeded` and the level `allowance`
- **And** the provider receives nothing

#### Scenario: Overflow draws on the lane and is recorded
- **Given** a person whose allowance has 1 EUR left, in a team that allows 50 EUR of overflow per person
- **When** the person's tool sends a request that is settled at 3 EUR
- **Then** 1 EUR is charged to the allowance and 2 EUR to the person's overflow
- **And** the team's `people` lane shows 3 EUR more spent, 2 EUR of it as overflow

#### Scenario: A person reads their own spend
- **Given** a person with a live person key who spent 40 EUR of a 100 EUR allowance
- **When** the person's tool calls `getMySpend` with that key
- **Then** sluice answers 200 with the allowance 100 EUR, spent 40 EUR and the month's end

### Requirement: Each pool's spend can be read against its limit
Requirement-ID: SLUICE-POOL-SPEND
Operations: getPoolSpend

Whoever owns a pool needs to see where it stands, and where each pool below it stands, during the
month.

- sluice SHALL answer `getPoolSpend` for a pool, a team or a lane with its limit, what it has spent this month, what reservations still hold, what is left, each threshold crossed this month, the forecast of the month's end (SLUICE-FORECAST), and for each child the same figures without the child's own children.
- The answer SHALL say when the ledger last completed its run, so that a reader can tell a figure that is not current.
- sluice SHALL answer 404 `pool_unknown` for a pool it does not hold, and 503 `store_unavailable` when the budget store cannot be reached, never a spend of zero.

#### Scenario: A division sees its teams
- **Given** a division with two teams that spent 300 EUR and 500 EUR this month
- **When** plow reads the division's spend
- **Then** the answer shows the division spent 800 EUR, and each team with its own spend, limit and what is left

#### Scenario: A spend sluice cannot give
- **Given** <state>
- **When** plow reads a pool's spend
- **Then** sluice answers <status> with the code <code>

| state | status | code |
|---|---|---|
| a pool sluice does not hold | 404 | pool_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |

### Requirement: The month's end is forecast from the same weekdays of the last four weeks
Requirement-ID: SLUICE-FORECAST
Operations: getPoolSpend, getMySpend

A limit that will run out on the 23rd should be known on the 10th.

- The ledger SHALL forecast, at least every hour, the spend of each pool, team, lane and person allowance at the month's end, as what is spent, plus what reservations hold, plus for each day left in the month the rate of that day's weekday; for today, only the part of the day still left.
- A weekday's rate SHALL be the mean settled spend on that weekday over the last 28 complete days. With at least 7 and fewer than 28 complete days of history, every weekday's rate SHALL be the mean daily spend of the days there are. With fewer than 7, sluice SHALL give no forecast and SHALL say why (`insufficient_history`), never a forecast of zero.
- Days SHALL turn in the time zone in which the month turns (SLUICE-BUDGET-REFUSAL).
- With the forecast, sluice SHALL give the first day on which the forecast reaches the limit, if any.
- When a forecast first reaches a forecast threshold of the pool, 100 percent of its limit unless the pool sets others, sluice SHALL raise one alert of the kind `forecast` for that pool, threshold and month (SLUICE-ALERTS).

#### Scenario: The weekday rates make the forecast
- **Given** a team with 28 complete days of history that spent 100 EUR on each weekday and nothing at weekends, and 1200 EUR spent so far this month, nothing held
- **When** the ledger forecasts the team on a Saturday with eight weekdays and the rest of that weekend left in the month
- **Then** the forecast is 2000 EUR

#### Scenario: A short history gives no forecast rather than zero
- **Given** a team created four days ago
- **When** plow reads the team's spend
- **Then** the answer carries no forecast and the reason `insufficient_history`

#### Scenario: A forecast over the limit is alerted once
- **Given** a team with a monthly limit of 1500 EUR and the default forecast threshold
- **When** the ledger's forecast for the team first reaches 1500 EUR, and again an hour later
- **Then** one alert of the kind `forecast` is raised for the team and the month
- **And** it names the day the forecast reaches the limit

### Requirement: An hour of spend far above its own history raises an anomaly alert
Requirement-ID: SLUICE-ANOMALIES
Operations: listAlerts

A runaway loop or a leaked person key shows first as an hour unlike the same hour on other days.

- At every hour the ledger SHALL check the hour just ended for each pool, team, lane and person allowance: its baseline is the median of its settled spend in the same clock hour on each of the previous 28 days, a day with no spend counting as zero, and its spread is the median absolute deviation of those 28 values.
- The hour SHALL be anomalous when its spend is above both the baseline plus six spreads and the floor, which is 0.5 percent of the monthly limit of the pool, lane or allowance, or for a lane with no limit of its own, of its team's. With fewer than 7 days of history the hour SHALL be anomalous when its spend is above 5 percent of that monthly limit.
- For each anomalous hour sluice SHALL raise one alert of the kind `anomaly` with the hour, its spend, the baseline, the spread and the three keys that spent most in it (SLUICE-ALERTS). An alert of a pool above a team SHALL name a person key only by its person's role group, never by the person. For a person allowance the alert SHALL go to the person and to the owners of their team's pool, and to nobody else.
- An anomaly SHALL change no limit, hold no pool and refuse no request: the budgets are the only gate. A person may hold the pool (SLUICE-HOLD).

#### Scenario: A burst far above the usual hour is alerted
- **Given** a team's `agents` lane with a monthly limit of 3000 EUR that spent between 4 and 6 EUR in the hour from 14:00 on each of the last 28 days
- **When** it spends 60 EUR between 14:00 and 15:00 today
- **Then** sluice raises an alert of the kind `anomaly` for the lane and that hour, with its spend, baseline and spread
- **And** the lane is not held and its next request is reserved as before

#### Scenario: An alert above the team names no person
- **Given** a division whose hour is anomalous, and a person key among the three keys that spent most in it
- **When** sluice raises the alert of the kind `anomaly` for the division
- **Then** the alert names that key by its person's role group
- **And** it does not carry the person's subject

#### Scenario: A small burst under the floor is not an anomaly
- **Given** a team's `agents` lane with a monthly limit of 3000 EUR that spent nothing in the hour from 03:00 on each of the last 28 days
- **When** it spends 10 EUR between 03:00 and 04:00 today
- **Then** sluice raises no anomaly alert, because 10 EUR is below the floor of 15 EUR

### Requirement: Alerts are recorded first, then delivered
Requirement-ID: SLUICE-ALERTS
Operations: listAlerts

An alert nobody received is worth nothing, and an alert that blocks spending is worse than none.

- sluice SHALL record every alert, of the kinds `threshold`, `forecast`, `anomaly` and `hold`, before it delivers it, with its id, kind, pool or person, time, figures and addressees: the pool's owners, or for a person allowance the person and their team's owners.
- When a pool's spend this month first reaches a threshold of its limit, 50, 80 and 100 percent unless the pool sets others, sluice SHALL raise one alert of the kind `threshold` for that pool, threshold and month.
- sluice SHALL answer `listAlerts` with the alerts of a pool and the pools below it, newest first, filtered by kind and time when asked.
- Where the deployment names an alert receiver, the ledger SHALL send each alert to it, signed with a key the deployment sets, and SHALL send it again until the receiver accepts it or 24 hours have passed. The alert's id SHALL make a repeated delivery recognisable.
- An alert that cannot be delivered SHALL change no spending decision.

#### Scenario: A threshold crossed twice is alerted once
- **Given** a team with a monthly limit of 1000 EUR that has spent 790 EUR this month
- **When** a request is settled that brings its spend to 810 EUR, and another to 850 EUR
- **Then** one alert of the kind `threshold` for 80 percent is raised for the team and the month

#### Scenario: An alert receiver that is down stops nothing
- **Given** an alert receiver that does not answer
- **When** a team crosses its 100 percent threshold
- **Then** the alert is in the record that `listAlerts` returns
- **And** the ledger sends it again until the receiver accepts it or 24 hours have passed
- **And** sluice reserves and refuses requests as it would with the receiver up

### Requirement: A month is closed into a statement that never changes
Requirement-ID: SLUICE-STATEMENTS
Operations: getStatement

What a team spent in a month has to be one figure, the same next year as today, which finance can
book to the team's cost center.

- Once a month has turned and every reservation made before the turn is settled or swept, the ledger SHALL close the month's statement: for each pool, team and lane, its limit and its spend by lane, by key kind (`attempt`, `caller`, `person`), by model and by token class, the overflow of the `people` lane, and the cost center the pool names or inherits.
- People SHALL appear in a statement only as totals per role group: how many people spent and how much. A statement SHALL carry no row per person.
- The spend of the team lines of a closed statement SHALL add up to the cost of the month's request log rows.
- A closed statement SHALL never change. A correction found later, such as a difference with a provider's bill, SHALL be written as an adjustment line in the statement of the month that is still open, naming the month it corrects. A difference with a provider's bill SHALL stay on the company pool, and no team is charged for it (OQ-11).
- sluice SHALL answer `getStatement` for a month and a pool with the statement of that pool and the pools below it, as JavaScript Object Notation (JSON) or as comma-separated values (CSV) by cost center, as the request asks. For the month that is still open, the answer SHALL be a provisional statement marked as not closed.
- sluice SHALL answer 404 `statement_unknown` for a month before its first record, and 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: A closed month adds up to its request log
- **Given** a month that has turned, with every reservation of it settled
- **When** the ledger closes the month's statement
- **Then** the sum of the team lines equals the sum of the cost of the month's request log rows
- **And** the statement is marked closed

#### Scenario: A correction goes into the open month
- **Given** the closed statement of November, and a difference of 12 EUR with the provider's November bill for one team, recorded in December
- **When** finance reads November's statement again
- **Then** it is unchanged
- **And** December's statement holds an adjustment line of 12 EUR for the company pool that names November
- **And** no line of that team carries the difference

#### Scenario: The export carries cost centers
- **Given** a division with the cost center `CC-410` and two teams that name none
- **When** plow asks for the closed statement of the division as CSV
- **Then** every line of the two teams carries the cost center `CC-410`

### Requirement: Nobody is ranked by spend
Requirement-ID: SLUICE-NO-RANKING
Operations: getPersonSpend

A ranking by consumption rewards consumption (see the
[decision on showing spend by outcome](../../../../architecture/adrs/0018-spend-shown-by-outcome.md)).

- sluice SHALL offer no operation that lists people, or that orders people, teams or keys by spend, apart from the three keys an anomaly alert names.
- sluice SHALL answer `getPersonSpend` only for one person, named by their subject: the allowance, spent, held, overflow, the spend by day and by model this month, and the forecast. Who may see it is for the admin client to decide; in the family, plow shows it only to the person and to the owners of their team's pool.
- sluice SHALL answer 404 `person_unknown` for a person who has never signed in, and 503 `store_unavailable` when the budget store cannot be reached.

#### Scenario: One person's spend is read by their subject
- **Given** a person who signed in and spent 40 EUR this month
- **When** plow reads that person's spend by their subject
- **Then** sluice answers 200 with the person's allowance, spent and spend by day

#### Scenario: A person sluice has never seen
- **Given** a subject that never signed in
- **When** plow reads that person's spend
- **Then** sluice answers 404 with the code `person_unknown`

## MODIFIED Requirements

### Requirement: Teams change only through the admin API
Requirement-ID: SLUICE-TEAMS
Operations: putTeam

A team is what a key belongs to: its money, its place in the budget tree, its models and its
limits. Only the admin API changes it.

- sluice SHALL create or replace a team only through `putTeam` on the admin listener: its monthly budget, its parent pool (the company or a division, SLUICE-POOLS), the limits of its `people` and `agents` lanes where it sets them, the identity provider groups whose members belong to it, the owners an alert goes to, optionally a cost center and how much each person may draw on the `people` lane beyond their allowance in a month (`peopleOverflow`, none unless set), the models its keys may use, its limits (concurrency per key, tokens and requests per minute, the output-token cap and the most one attempt may be given), and the reference to its provider key.
- `putTeam` SHALL replace the whole team, so the same team sent twice leaves one team, unchanged.
- The provider key SHALL never pass through the admin API: `providerKeyRef` names a key the core already holds.
- sluice SHALL refuse with 400 `request_refused` a team whose provider key reference names no key the core holds, which names a model that has no price in sluice's price table, whose budget is in another currency than the company's, or that would lie more than eight levels below the company; with 404 `pool_unknown` a team whose parent sluice does not hold; and with 503 `store_unavailable` when the budget store cannot be reached.
- A change SHALL apply to the next reservation of every key of the team. A key already issued SHALL keep its own budget; a model removed from the team SHALL be refused with 403 `model_not_allowed` from the key's next request on.

#### Scenario: A team is created and can be read back
- **Given** no team called `team-a`, and the division `payments`
- **When** plow puts the team `team-a` under `payments` with a monthly budget, a limit for each lane, two models, its limits and a provider key reference the core holds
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

#### Scenario: A team sluice cannot serve is refused
- **Given** <state>
- **When** plow puts the team
- **Then** sluice answers <status> with the code <code>
- **And** the team is as it was before

| state | status | code |
|---|---|---|
| a team whose provider key reference names no key the core holds | 400 | request_refused |
| a team that names a model with no price in the price table | 400 | request_refused |
| a team whose budget is in another currency than the company's | 400 | request_refused |
| a team whose parent sluice does not hold | 404 | pool_unknown |
| a budget store that cannot be reached | 503 | store_unavailable |
