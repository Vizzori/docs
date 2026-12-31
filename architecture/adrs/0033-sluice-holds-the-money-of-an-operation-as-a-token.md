# 33. sluice holds the money of an operation as a token

Status: accepted on 2026-12-31 by the owner. Amends [0029](0029-every-model-call-goes-through-sluice.md) (what sluice knows about a piece of work; where sources and keys are kept; when a team has providers of its own). The names, the calls, every number and everything under "Assumptions" and "Not decided" are proposals the owner can change
Date: 2026-12-31

## Context

By [0029](0029-every-model-call-goes-through-sluice.md) every model call goes through sluice, and a
run holds a pass with the run's limit. sluice knows runs, provider keys and people with a limit of
their own. It does not know the piece of work a run belongs to.

The money of that piece of work is kept by the core. It sets the whole money of a task aside from
the limit for a day, and the whole limit of a run aside from the money of the task, and it opens
each pass with exactly that limit (ARCH-CORE-MONEY in
[FEAT-6](../../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/arch.spec.md)).
So the limit of a review is held only as long as the core's own arithmetic is right. sluice's code
keeps providers and the files of their keys in a configuration file on the server.

Requirements of 2026-12-31:

- The limit an administrator sets for one operation, such as the review of a pull request, is
  enforced by the gateway.
- The administrator of the core and the administrator of the gateway may be different people.
- The system is built for a company with a complex structure: several providers and several teams.

## Decision

**The unit sluice protects is the operation.** An operation is one piece of work the core leads;
for a review it is the review of a pull request. The core asks sluice for a token for the operation
and names its limit, which comes from the settings the core's administrator made. A token is an
amount of money, a time to live and the models it opens. The models may be a pool, limited to what
the one who pays is allowed.

**sluice holds the money of the operation.** The core names the sum; sluice holds it and refuses
what would go past it. The core still decides what runs, in which order and when to stop
([0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md)).

**Sub-tokens.** The core can make sub-tokens from a token, one for each run of an agent. A
sub-token draws from the money of its token and can be closed by itself. A whole new run after an
agent failed gets a sub-token of its own, so the spend of the two is told apart.

**The month is reserved when the token is issued, and the rest comes back.** Issuing a token sets
its whole limit aside from the month of the provider key. When the core says the session is over,
sluice closes the token and returns what was not spent.

**Everything is in the database.** Sources with their addresses, keys and monthly limits live in
sluice's database, and no file on the server holds them. The configuration file with providers and
key files in sluice's code goes, and what it held moves into the database. Tokens and sub-tokens
are recorded there too, so that one can be revoked, for example when it leaked.

**Several providers and several teams.** Each team has providers and limits of its own. sluice
knows teams.

**An administrator changes the values on an admin page.** sluice has to have a proper admin page:
sources, keys, limits and tokens are changed there, and none of them by editing a file. The page
may live in vizzori, where an administrator with a role for it changes them
([0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) has the page
and the levels).

**Prices and models are fetched and kept.** sluice asks each provider, by its key, for its models
and prices and keeps what it learns. Every change raises an event and stays in history, so that
prices and models can be shown over time.

**Statistics are always collected:** which models were used and how much, how many prompts, how
long they ran, and the tokens by kind: input, output, cached and the rest.

**One life of a token, and adapters under it.** The life of a token is described first: issue,
sub-token, use, extension, end of session and return, expiry, revocation, and what a restart of
sluice does to each. A provider, be it Anthropic, Azure or another, is an adapter under that one
model.

## Assumptions

This is assumed, not decided, and has to be worked through:

- A sub-token takes the place of the pass of 0029, so a run holds a sub-token and no pass.

## Not decided

- How long a token lives, how it is extended, and what returns its money when the core never
  reports the end.
- How an operation maps to the task and to the limit for a day of FEAT-6, and whether a second
  session on the same pull request draws on the same limit.
- What sluice checks before each request inside a token.
- How sluice tells a change an administrator made from a call of the core.
- How a provider key is protected inside the database.
- Where prices come from for a provider whose API does not give them.
- Whether sluice's administrator sets a ceiling on what one token may ask.
- Where the admin page lives, and in which stage each of these parts is built.

## Consequences

- sluice knows operations and teams, which it did not before. The money of a task and the limit
  for a day of one pull request move out of the core's own count.
- These requirements say the opposite today and have to be changed; this record does not change
  them: CORE-BUDGET in the
  [requirements of FEAT-6](../../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/spec.md)
  and ARCH-CORE-MONEY in its
  [architecture requirements](../../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/arch.spec.md);
  COMPANY-MONTH and COMPANY-MODELS in the
  [requirements of FEAT-9](../../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/spec.md)
  and ARCH-COMPANY-MONEY in its
  [architecture requirements](../../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/arch.spec.md).
- Money is held while an operation runs. At any moment the month of a provider key holds the limit
  of every operation under way, so the month has to be sized for the operations that run at once,
  not for what they spend.
- The core has to report the end of every session. A report that is lost holds money until the
  token ends by itself.
- sluice's database and every copy of it hold provider keys.
- The configuration file with providers and key files in sluice's code goes, and an admin page has
  to be built in its place.
- Where 0029 describes limits that sluice keeps only for a provider key, a person and a run, or a
  team's own provider key from stage 5, this record wins. Whether the pass of 0029 stays is an
  assumption above.
