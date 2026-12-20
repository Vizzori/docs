---
owner: ybotok
---

# plow

## Purpose

plow holds the levels of the budget tree that need the work: a profile's monthly budget, which caps
one kind of work in a team, the task budget and the per-attempt limit. sluice holds every level
above them ([the budget tree decision](../../../../architecture/adrs/0016-budget-tree.md)). The tree
itself is configuration: the company layer of plow's config names the pools, the role groups and
each team's place, and plow puts them to sluice, applying a raised limit only when somebody other
than its author approved it.

Because only plow knows how a task ended, plow also answers what the work cost: the
[cost of a task](../../glossary/cost-per-successful-task.md), every attempt included whatever its
outcome, and the cost per successful task of a team, a profile and a month, counted from what
sluice metered and never estimated.

## ADDED Requirements

### Requirement: The budget tree comes from the config, and a raised limit needs another person's approval
Requirement-ID: PLOW-BUDGET-TREE

The tree decides who may spend how much, so it changes only through a reviewed change of the
config, and nobody raises their own limit.

- The config's company layer SHALL hold the budget tree: the company pool and each division, with its parent, monthly limit, owners and cost center; for each team, its parent, the limits of its `people` and `agents` lanes, its identity provider groups, its owners, its cost center and its overflow per person; and each role group, with its allowance and its identity provider groups. Owners SHALL be named by their stable subject at the company's identity provider, never by a name or an email address.
- plow's config resolver SHALL put the tree to the gateway (SLUICE-POOLS, SLUICE-TEAMS, SLUICE-ROLE-GROUPS), parents before children, whenever the company layer changes at the protected head of the config repository, and again on every sweep, so that a put that failed is made again. Each put SHALL be recorded in the journal with its answer.
- A change that raises a limit (a pool's, a lane's, an allowance or an overflow) SHALL be put only when the merge that brought it, as the code host port reports it, carries an approval by an owner of the parent pool who did not author the change; for the company pool, by another owner of the company pool; and for a role group's allowance, which has no parent pool, by an owner of the company pool who did not author the change. Otherwise plow SHALL keep the gateway's current value for that limit, put the rest of the change, and alert the owners whose approval it needs. A lowered limit SHALL be put without approval.
- A team in the config that the gateway refuses (SLUICE-TEAMS) SHALL start no attempt until a put of it succeeds.

#### Scenario: A raise approved by the parent's owner is put
- **Given** a merged change of the config that raises the team `payments-core`'s monthly limit, approved by an owner of the division `payments` who did not author it
- **When** the config resolver reads the company layer at the new protected head
- **Then** plow puts the team to the gateway with the raised limit
- **And** the journal records the put and the gateway's answer

#### Scenario: A raise its author approved is held back
- **Given** a merged change of the config that raises a team's `agents` lane limit and lowers its `people` lane limit, approved only by its own author
- **When** the config resolver reads it
- **Then** plow puts the team with the lowered `people` lane limit and the old `agents` lane limit
- **And** plow alerts the owners of the team's parent pool that the raise was not applied

#### Scenario: A put that failed is made again
- **Given** a change of the company layer whose put the gateway answered with 503 `store_unavailable`
- **When** the next sweep runs and the gateway answers
- **Then** plow puts the tree again, parents before children
- **And** no attempt of a team the gateway does not hold has started in between

### Requirement: A profile's monthly budget caps one kind of work in a team
Requirement-ID: PLOW-PROFILE-BUDGET
Operations: createAttempt

A team runs several kinds of work, a profile for each, and one of them must not eat what the others
need.

- A profile MAY set a monthly budget, in the team's budget unit. Where it sets none, only the task budget, the team's daily ceiling and the gateway's tree limit the profile's spend.
- Before an attempt of a task of a profile with a monthly budget starts, plow SHALL check that budget against the sum of the spend already charged this month to the profile's tasks in the team, the full budgets of the profile's attempts and checks whose spend is not yet charged, and the new attempt's budget with its model patch check when it can leave a patch, and SHALL refuse with 422 `budget_exceeded` and waitingForPerson true when the sum is above it.
- Before a recheck of a task of such a profile starts (PLOW-RECHECK), plow SHALL make the same check with the recheck's model patch check in place of the new attempt's budget, and SHALL refuse the recheck as PLOW-RECHECK says for the team's daily ceiling.
- plow SHALL make that check in the transaction in which it checks the team's daily ceiling and records the attempt (PLOW-BUDGETS), so that parallel attempts cannot pass the profile's budget together.
- A profile's month SHALL turn with the gateway's month. Raising a profile's monthly budget SHALL be a change of the config, approved as PLOW-BUDGET-TREE says for a raised limit; `/plow budget +N` raises a task's budget, never a profile's.

#### Scenario: A profile's budget stops its own kind of work only
- **Given** a team whose profile `dependency-bumps` has a monthly budget of 200 with 195 charged this month, and whose profile `features` has room
- **When** the driver calls createAttempt for a task of `dependency-bumps` with an attempt budget of 10
- **Then** plow answers 422 with the code budget_exceeded and waitingForPerson true
- **And** a createAttempt for a task of `features` with an attempt budget of 10 is answered 201

#### Scenario: Two attempts at once cannot pass a profile's budget together
- **Given** a profile 10 below its monthly budget
- **When** two drivers call createAttempt at the same moment for two tasks of the profile, each for an attempt with a budget of 8
- **Then** one call is answered 201 and the other 422 with the code budget_exceeded

### Requirement: A task's cost counts every attempt, failed ones included
Requirement-ID: PLOW-TASK-COST
Operations: getTaskCost

What a task cost is everything spent on it, not only on the attempt that worked.

- plow SHALL answer `getTaskCost` with each attempt of the task, oldest first, of every kind and whatever its outcome (a patch that was refused, a run that failed, an attempt stopped for no progress or for its budget, a deep review): its id, kind, state, key budget, the spend charged to it, and whether that spend is final (SLUICE-ATTEMPT-SPEND).
- The answer SHALL give the task's totals: charged, held by attempts whose spend is not yet charged, by attempt kind, and the number of attempts; and SHALL say the total is final only when every attempt's spend is.
- plow SHALL take every figure from the spend the gateway metered and plow charged, and SHALL never estimate one. An attempt whose spend plow could not read SHALL show as not final, never as zero.
- Reading SHALL change nothing and SHALL add nothing to the journal (PLOW-STEPS-CLI). plow SHALL refuse with 401 identity_invalid a call with no valid token, 403 not_permitted a caller who cannot read the task's repository, and 404 not_found an unknown task.

#### Scenario: Failed attempts are in the task's cost
- **Given** a task with a plan attempt charged 2, a code attempt charged 5 whose patch was refused, and a code attempt charged 4 whose patch was applied
- **When** a person calls getTaskCost for the task
- **Then** plow answers 200 with the three attempts and a charged total of 11
- **And** the total is final

#### Scenario: A spend not yet read is not a zero
- **Given** a task with one finished attempt whose spend the gateway has not reported as final
- **When** a person calls getTaskCost for the task
- **Then** the attempt shows as not final, with its key budget held
- **And** the total is not final

### Requirement: Cost per successful task, by team, profile and month
Requirement-ID: PLOW-COST-REPORT
Operations: getCostReport

The figure a company steers agent work by is the price of a result, failures included (see the
[decision on showing spend by outcome](../../../../architecture/adrs/0018-spend-shown-by-outcome.md)).

- plow SHALL answer `getCostReport` for a team, or for a profile of a team, and a month, counting the tasks that ended in that month: done or stopped (PLOW-TASK-STATES).
- A task SHALL count as successful when it is done and, by the end of its settle window, seven days after it became done unless the config sets another window, it has not left done for a reconcile mismatch or a failed metrics gate. A task that leaves done within its window SHALL count as not successful, in the month it ended. A task whose window has not ended yet SHALL count as settling, and the report SHALL be final only when no task of it is settling and every attempt's spend of its tasks is final.
- The report SHALL give: the tasks ended, successful, not successful and settling; the direct cost, the sum of every attempt of every task ended in the month, whatever its outcome and whenever it ran (PLOW-TASK-COST); the direct cost per successful task, the direct cost divided by the successful tasks; the attempts per successful task; and, from the gateway's statement of the month (SLUICE-STATEMENTS), the team's `agents` lane spend and the fully loaded cost per successful task, that spend divided by the successful tasks, which also carries the reviews and model patch checks no attempt pays for.
- With no successful task, the report SHALL give no cost per successful task and SHALL say why, never zero or an infinite value. Where the gateway's statement cannot be read, the report SHALL give no fully loaded figure and SHALL say why.
- The report SHALL group by team and profile only, never by the person who asked for a task or who answered one, and SHALL list no person.
- Reading SHALL change nothing and SHALL add nothing to the journal (PLOW-STEPS-CLI). plow SHALL refuse with 401 identity_invalid a call with no valid token and 403 not_permitted a caller who may read none of the team's repositories.

#### Scenario: Failures raise the cost of a success
- **Given** a team's profile with four tasks that ended in November: two done and settled with direct costs of 10 and 14, one stopped with 9 and one done that a failed metrics gate sent to wait for a person within its window with 7
- **When** a person calls getCostReport for the profile and November
- **Then** plow answers 200 with 4 tasks ended, 2 successful and 2 not successful
- **And** a direct cost of 40 and a direct cost per successful task of 20

#### Scenario: A fully loaded figure from the statement
- **Given** a team with 2 successful tasks in November and a closed statement in which the team's `agents` lane spent 60
- **When** a person calls getCostReport for the team and November
- **Then** the fully loaded cost per successful task is 30

#### Scenario: No success gives no cost per success
- **Given** a profile whose only task that ended in November was stopped
- **When** a person calls getCostReport for the profile and November
- **Then** the report gives no cost per successful task, with the reason no_success

#### Scenario: A month still settling is not final
- **Given** a task that became done on November 28, in a team whose settle window is seven days
- **When** a person calls getCostReport for the team and November on December 2
- **Then** the task counts as settling and the report is not final
