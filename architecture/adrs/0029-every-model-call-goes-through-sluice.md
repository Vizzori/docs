# 29. Every model call goes through sluice; a person may hold a key of their own with its own limit

Status: accepted on 2026-12-22 for the owner's requirement (everything reaches the model through the gateway; people may have a limit of their own, that is a key of their own with a limit). Amends [0002](0002-sluice-is-its-own-product.md) (review reaches the provider without sluice), [0024](0024-review-is-a-set-of-configurable-reviewers.md) (key slots held by review) and [0026](0026-triggers-wake-one-trusted-service.md) (the light agents' model key lives in the service). Who pays for a run, the kinds of limits, when personal keys arrive and the stage order are proposals the owner can change; amended on 2026-12-27, when the owner accepted the [plan for building the review](../../research/review-plan.md) (until sluice passes its gate, a developer may measure the reviewer with a separate key); amended by [0033](0033-sluice-holds-the-money-of-an-operation-as-a-token.md) on 2026-12-31 (sluice holds the money of an operation as a token, a run can get a sub-token of it, sources and keys live in sluice's database, each team has providers of its own)
Date: 2026-12-22

## Context

On 2026-12-21 review was sent to the model provider directly, so that stage 1 would need one
program. sluice was left to our agents from stage 3
([0002](0002-sluice-is-its-own-product.md)). [0026](0026-triggers-wake-one-trusted-service.md)
kept the light agents' model key inside the trusted service, used only by its model client. It
called sending light agents through sluice, for one record of money, an idea for later. The README
postponed giving people their own model keys through sluice.

On 2026-12-22 the owner looked at the architecture map. The arrow from the model client straight to
the provider was unclear to them: everything should go through the gateway. They added that people
may have a limit of their own, that is a key of their own with a limit.

What sluice is today ([own agents](../../research/own-agents.md), section 5). About half of it is
written, and no request has reached a model through it yet. Its first version serves one provider,
one request format, one limit per task and one per month. A tree of budgets, keys for people and
reports wait. It counts money in Postgres. If it passes 3600 lines without tests, or Claude Code
cannot finish a whole task through it, LiteLLM at a pinned version replaces it.

## Decision

**Every call to a model goes through sluice.** That covers light agents in the trusted service,
reviewers among them; heavy agents in their machines; a custom agent's own program
([0028](0028-work-is-a-flow-the-decider-runs.md)); and later people's own tools. No program of
ours except sluice holds a provider key. The model client of 0026 holds no key any more: a light
agent's harness sends its request to sluice with a pass for its run, the same way a heavy agent
does.

**Three things that look like keys:**

| What | Where it lives | What it can do |
|---|---|---|
| A provider key | Only in sluice | The real key at Anthropic or another provider. It has an owner, the company, a team or a person, and a monthly limit at the provider |
| A personal key | With a person, in their own tools | Reach sluice, under the person's limit, paid by the provider key it names. It holds no provider key and is revoked at once |
| A pass | With one run, light or heavy | Reach sluice for that run only, under the run's limit. The closed part issues it, as before |

**Limits nest.** The provider's monthly limit on each provider key stays the hard ceiling, so a
mistake in sluice's counting cannot spend past it. Inside sluice there is a limit per provider key
per month, per person per month and per run. A request goes through only if every limit above it
has room. Before each request sluice reserves its largest possible price, as section 5 of
[own agents](../../research/own-agents.md) describes. A run whose money runs out gets 402, and the
person who started it is told.

**Review keeps a provider key of its own.** The rule of [0002](0002-sluice-is-its-own-product.md)
holds: agents cannot spend what review needs. Review's provider key and the agents' provider key
stay apart, each with its own limit at the provider. A pass names its key, so a run can spend only
from the key it was given.

**Who pays for a run.** The pass names the provider key and the person or team that pays. The run
record keeps both.

- A run woken by the code host, CI or a schedule is paid by the flow's owner, a team or the
  company. Review is paid from review's key.
- A run a person starts by hand, from the page or by a command, is paid from their personal limit
  if they have one, otherwise from their team's.
- A person's limit is never spent on a run that someone else started.

**People may hold a key of their own.** A person's own tools, such as Claude Code on their laptop
or an editor, reach the model through sluice with a personal key, under the person's limit. The
provider key never leaves sluice. sluice's short list of allowed request fields applies to people
too, so features that make the provider fetch an address by itself, such as web search, page
reading, MCP connections or files by link, do not work through a personal key.

**sluice issues passes only on the closed part's call.** At stage 1 the decider in the trusted
service is the first piece of the closed part, so it holds the key that manages sluice and opens a
pass for each reviewer's run. The process that runs a light agent holds only that pass. The service
then holds three keys: the read-only host key in collect, the sluice management key in the decider
and the only write key in check and publish. It holds no model key at all.

**sluice's first version grows.** Besides one provider, one request format, a limit per run and one
per month, it needs several provider keys, each with an owner and a monthly limit, and a pass that
names its key and its payer. Personal keys and limits per person come later; a team's share comes
at stage 5. Reports still wait.

**What does not change:**

- sluice does not know which agent calls it ([0027](0027-heavy-agents-plug-in.md)). It knows who
  pays, not which agent.
- Nothing that makes the provider fetch an address by itself goes through.
- A machine holds no key, only a pass. "Stop" answers 403 and closes the pass at once, even if the
  database does not answer.
- Agents never start agents; the decider does ([0026](0026-triggers-wake-one-trusted-service.md)).

**Defaults, chosen without asking the owner.** The owner can change each one:

- Review keeps its own provider key, the company's, apart from the agents' key.
- Until sluice passes its gate, a developer may run the reviewer and its replay on their own computer
  with a separate provider key. The key is used for nothing else and has a small monthly limit at the
  provider, 100 dollars. The service never gets a provider key: until sluice's gate it is written
  against a fake gateway. When sluice passes its gate the key is revoked, and the replay runs once
  more through sluice. Accepted by the owner on 2026-12-27; before that every request to a real
  model, the replay included, had to go through sluice. **Not used since 2026-12-28:** the owner
  moved every run with a real model to integration, which comes after sluice's gate, so no separate
  key is needed.
- sluice's gate gets a light-agent case: our own harness, holding a pass, finishes the review of a
  test pull request.
- Personal keys: from stage 3 the owner issues them by a command; from stage 4 a person gets their
  own on the page after signing in.
- sluice is not exposed to the internet. A personal key works only where the company's network
  reaches.
- A team may add a provider key of its own from stage 5, together with teams' shares. sluice stores
  it, and only that team's runs use it.

## Consequences

- The review service waits for sluice; the command on a laptop and its measurement do not. Before, sluice did not depend on review and was not on the path of
  stage 1. Now 1a goes live only after sluice's gate, and the person who writes sluice is on the
  path of stage 1.
- At stage 1 someone has to watch two programs and a database: the review service, sluice and the
  Postgres in which sluice counts money. Before, it was one program with no database. Review's own
  records still lie in the pull request and in run files.
- Review depends on sluice being up. If sluice is down, review waits, and the sweep runs
  the pull requests it missed. One more hop sits between review and the model; its cost in time is
  not measured.
- The stop rule of sluice now decides stage 1 as well. If it fires, LiteLLM at a pinned version
  takes sluice's place for review too.
- Money is counted in one place for every agent and every person. The ideas "light agents through
  sluice as well" and "people's own model keys through sluice" are decided by this record.
- The README, [0002](0002-sluice-is-its-own-product.md), [0024](0024-review-is-a-set-of-configurable-reviewers.md)
  and [0026](0026-triggers-wake-one-trusted-service.md) are amended. Where they describe a model key
  held by review or by the service, this record wins.
