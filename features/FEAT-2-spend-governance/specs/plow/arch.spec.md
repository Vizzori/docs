---
owner: ybotok
---

# plow — architecture

## Purpose

plow's share of spend governance sits in two parts of its sealed core that exist already. The
config resolver turns the company layer of the config into the gateway's budget tree, and applies a
raised limit only with another person's approval. The core reads what the gateway metered and
joins it with the journal's record of how each task ended. Neither estimates money, and neither
writes the gateway's tables: every change of the tree goes through the gateway's admin API, as
every change of a team did before ([decision 16](../../../../architecture/adrs/0016-budget-tree.md)).

## ADDED Requirements

### Requirement: Every cost plow reports comes from what the gateway metered
Requirement-ID: PLOW-ARCH-SPEND-FROM-METER

A cost figure that is estimated, or that shows zero for "unknown", misleads exactly the people who
decide by it.

- The core SHALL compute a task's cost and a cost report only from the spend it charged from the gateway's final attempt spend (SLUICE-ATTEMPT-SPEND) and from the gateway's statements (SLUICE-STATEMENTS), and SHALL estimate no figure, from tokens, prices or anything else.
- A figure the core cannot compute SHALL be absent from the answer, with its reason, never zero.
- The core SHALL read a statement of a closed month again rather than keep a copy that could differ from it.
- No person's identity SHALL be a dimension of a cost report: the journal's requester and answerer of a task SHALL not be read for one.

Covers: plow, svc_plow.core, developer -> plow, budgetOwner -> plow

#### Scenario: A gateway that cannot be read gives no figure, not a zero
- **Given** a gateway whose admin listener does not answer
- **When** a person calls getCostReport for a team and a closed month
- **Then** the report gives the direct figures from the journal and no fully loaded figure, with its reason
- **And** no figure in the report is zero for want of an answer

#### Scenario: A report holds no person
- **Given** a month in which one person asked for most of a team's tasks
- **When** a person calls getCostReport for the team and that month
- **Then** no part of the answer names a person

## MODIFIED Requirements

### Requirement: plow sees the gateway only through a thin adapter: teams, the budget tree, attempts, tickets, spend, revoke
Requirement-ID: PLOW-ARCH-GATEWAY-ADAPTER

The model gateway can change without changing the core. See
[the own narrow gateway decision](../../../../architecture/adrs/0007-own-narrow-gateway.md).

- plow SHALL reach the model gateway's admin side only through one thin adapter, with five calls for attempts and teams: create or update a team; register an attempt, which reserves its key budget before its CI run starts; issue an attempt ticket for an attempt plow registered, which reserves nothing (SLUICE-TICKETS); read an attempt's spend; and revoke an attempt key.
- The adapter SHALL have the calls of the budget tree beside them: put a company or division pool and a role group; hold and release a pool; read a pool's spend, its alerts, a month's statement and one person's spend; and revoke a person's keys.
- The gateway SHALL reserve an attempt's full key budget when plow registers the attempt, and SHALL issue the key only for the attempt ticket plow got for it, shown through the attempt edge; no reservation, no key. The core SHALL hand the ticket only to the run it started for that attempt, once the run proved itself (PLOW-RUN-PROOF), and SHALL keep only the ticket's hash.
- The config resolver SHALL create and update each team on the gateway, with its budget, its place in the budget tree, its lanes, models and limits, from the config, and SHALL put the company and division pools and the role groups (PLOW-BUDGET-TREE). The config resolver SHALL be the only part of plow that changes the gateway's tree, and the core the only part that holds or releases a pool.
- The gateway SHALL know no CI. sluice holds no code host credential, verifies no CI token and shares no code with plow ([the dependency decision](../../../../architecture/adrs/0014-dependency-direction.md)), so every check of an attempt's run and of its attempts repository is plow's own. The core SHALL run the hardening check of the attempts repository again before it gets a ticket for an attempt there. The scheduled sweep SHALL run it again too, and when it fails, a setting the adapter cannot read counting as failed, the core SHALL revoke that repository's open attempts on the gateway (PLOW-PORT-CI).
- The core SHALL revoke an attempt's key when the attempt's job ends or its task stops, and SHALL then read the attempt's spend from the gateway.
- The LiteLLM pilot bridge and sluice SHALL be two implementations of that adapter, and the same contract tests of the five calls for attempts and teams SHALL run against both. The bridge has no budget tree: through it the calls of the tree SHALL answer that the gateway cannot serve them, and plow SHALL then refuse every operation that needs the tree, as it does for a capability an adapter lacks, and SHALL start no attempt for a team whose place in the tree the config names.
- plow's core SHALL hold no provider key.

Covers: plow -> sluice, svc_plow.config

#### Scenario: Stopping a task revokes its key
- **Given** an attempt that is running
- **When** a person comments `/plow stop` on the task
- **Then** plow revokes the attempt key on the gateway
- **And** the gateway refuses the attempt's next model request

#### Scenario: A ticket shown past the attempt edge buys no key
- **Given** an attempt plow registered with the gateway, and the ticket the core handed that attempt's run
- **When** somebody sends that ticket to the gateway from anywhere but the attempt edge
- **Then** the gateway issues no key for it
- **And** the attempt's VM still gets its model requests served through the attempt edge, with the reserved budget

#### Scenario: Both gateway adapters pass the same contract tests
- **Given** the gateway adapter for the LiteLLM bridge and the gateway adapter for sluice
- **When** plow's gateway-adapter contract tests of the five calls for attempts and teams run against each
- **Then** both pass the same tests

#### Scenario: A team's limits come from the config
- **Given** a team whose config sets its monthly budget, its place in the tree, its lanes, its models and its limits
- **When** the config resolver applies the config
- **Then** the gateway holds a team with exactly that parent, those lanes, models and limits

#### Scenario: Through the bridge, a tree in the config starts nothing
- **Given** plow on the LiteLLM pilot bridge, and a config whose company layer names divisions
- **When** the driver calls createAttempt for a task of a team the config places under a division
- **Then** plow answers 409 with the code precondition_failed
- **And** no attempt is recorded
