# 28. Work is a flow: a file of steps that the decider runs; a custom agent may bring its own program

Status: accepted on 2026-12-22 for the owner's requirement (a builder for different flows of agents, a scheduled agent such as a penetration tester, and a program of its own for each custom agent). Extends [0026](0026-triggers-wake-one-trusted-service.md) (what the decider runs) and [0027](0027-heavy-agents-plug-in.md) (what may run in a machine). The flow file's shape, its field names, the patterns chosen first and the defaults are proposals the owner can change; amended by [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) on 2026-12-23 (flows live in the closed part's database, anyone may make their own, and the builder saves a new version); amended by [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md) on 2026-12-30 (when the engine comes, what a step may say, and what "agents do not start agents" covers)
Date: 2026-12-22

## Context

The decider maps an event to agent profiles, sends each to the light service or to a machine, and
runs rechecks, the ladder and a question to a person
([0026](0026-triggers-wake-one-trusted-service.md)). That is one fixed shape of work: review. Heavy
agents plug in through a machine driver, an image and a harness adapter
([0027](0027-heavy-agents-plug-in.md)).

On 2026-12-22 the owner pointed at plannotator and said (translated): they want a builder of this
kind, where there can be different flows; that day they had made a lecture for their team on agent
orchestration. They may need to create a scheduled agent, such as a penetration tester like
Shannon, and each custom agent may have a program of its own, not just OpenCode.

The owner's lecture sorts nine multi-agent patterns by who decides what happens next. Code decides
in a pipeline, a fan-out and a generator with a verifier. An agent or a routing step decides with an
orchestrator and its workers, a router, hierarchical delegation and a handoff. Each agent decides in
a group chat and a shared workspace. The lecture also gives a contract for handing work to an agent
and three rules that keep a restarted process from doing the same work twice.

plannotator ([backnotprop/plannotator](https://github.com/backnotprop/plannotator)) is, from its
README, its sharing page and the README of its OpenCode plugin, read on 2026-12-22:

- a review surface for coding agents: when an agent proposes a plan or finishes work, a page opens in
  the browser where a person annotates it, approves it or asks for changes, and the remarks go back
  to the agent in a structured form; it also reviews diffs, and its "Inbox" collects agents'
  questions to a person;
- plugged into many agents, among them Claude Code through a hook on leaving plan mode, OpenCode
  through a plugin, and others through MCP; it starts a local server;
- shared by links: small plans in the link itself, larger ones encrypted and kept on the vendor's
  paste service for 7 days by default; per the OpenCode plugin's README it checks GitHub for updates
  on every load, with no setting to turn that off;
- under Apache-2.0 or MIT;
- not a builder: we saw no flows of several agents and no schedules.

We did not read its other pages, and we did not run it.

## Decision

**A flow is a file, and the decider runs it.** A flow names its trigger, its owner, its budget and
its steps. A step is one of four kinds:

- an agent: a profile, light or heavy by its harness, as in [0026](0026-triggers-wake-one-trusted-service.md);
- a tool: a program with no model, such as a scanner, the tests or a code-change recipe, run in a
  machine under the same rules as a heavy agent;
- a person: approve something shown, or answer a question;
- publish: hand the result to check and publish.

Flow files lie in the team's settings, read at base and changed only through a reviewed pull request
([0024](0024-review-is-a-set-of-configurable-reviewers.md)). Since [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) flows live in the closed
part's database at four levels, a person may make their own, and a run records the version it read. The organization sets the ceiling:
which profiles, images, networks, budgets and schedules a team may use
([0027](0027-heavy-agents-plug-in.md)). Review is the first flow: reviewers at once, a recheck,
then check and publish. At stage 1 it stays built into code; it moves into a file when flows from
files arrive.

**Who decides, by pattern:**

| Pattern | Who decides | In vizzori | When |
|---|---|---|---|
| Pipeline, fan-out, generator and verifier | Code | Steps in the file; the decider runs them in order, at once or in a loop with a limit | Review has this shape from stage 1; flows from files at stage 3 |
| Router | A step picks from a list written in the file | The decider checks that the pick is on the list. Low confidence takes the safe branch the file names | Stage 3 |
| Orchestrator and workers, hierarchical delegation | An agent | The agent only asks for subtasks. The decider checks each against the step's limits (which profiles, how many, how deep, money no more than the parent has left) and starts them itself | After the replay stand measures it |
| Handoff, group chat, shared workspace | Each agent | Not planned: the most expensive, and the hardest to prove finished | |

Agents still do not start agents ([0026](0026-triggers-wake-one-trusted-service.md)). This is about the
runs of the core ([0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md)).

**A scheduled penetration test, as an example.** The field names are proposals:

```yaml
flow: nightly-pentest
on: { schedule: "0 2 * * *" }        # only wakes, carries no right
owner: security-team                   # rights checked again before every run
budget: { money: 40usd, time: 3h }
steps:
  - id: recon
    agent: pentest-recon               # heavy, network: [preview]
  - id: hunt
    fanout: [injection, xss, ssrf, authz]
    agent: pentest-specialist
    input: recon
  - id: merge
    agent: dedupe                      # light, in the service
    input: hunt
  - id: prove
    agent: pentest-exploit             # no exploit, no report
    input: merge
  - id: report
    publish: { to: security, private: true }
```

An agent that plans and then asks for workers, with a person in between:

```yaml
  - id: plan
    agent: planner                     # light
  - id: approve
    person: { ask: author, show: plan, on-timeout: wait }
  - id: build
    agent: coder                       # heavy
    may-start: { agents: [coder], max: 4, depth: 1 }   # the decider starts them, not the agent
```

**Every step speaks one contract,** taken from the owner's lecture. What a step gets: an id, so a
repeat makes no second piece of work; the goal; the schema of its output; what is out of its scope;
the decisions already made; its limits in money and time; what it may use. What it returns: the same
id; a status of ok, partial, blocked or failed; the data; evidence for its claims; what it could not
find out; what it spent. A failure has the same shape, and an empty result with no reason counts as
an error. A stop reaches every call below it. The harness adapter of
[0027](0027-heavy-agents-plug-in.md) carries this contract into a machine.

**A flow survives a restart.** A run's steps, their statuses and budgets live in a journal outside
the model's context, in Postgres. The plan is written down before the first action, and each action
takes its idempotency key from that written plan, so a restart repeats nothing. A step is leased with
a number, and only the latest lease may write its result. Retries happen in one layer, the decider.
So flows from files arrive with stage 3, when Postgres does; stage 1 keeps no database
([0026](0026-triggers-wake-one-trusted-service.md)). The engine is ours, inside the decider. Since
[0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md) the engine and Postgres come at stage 1,
with review as the first flow in code; flows that people write still arrive with stage 3.

**A custom agent may bring its own program.** This extends [0027](0027-heavy-agents-plug-in.md):

- `harness: own` means the program inside the image speaks our run contract itself and needs no
  adapter. It still reaches a model only through sluice, at sluice's address with a pass for one
  run. A program that cannot be pointed at that address cannot run here, because the machine holds
  no key.
- A tool step runs a program with no model at all.
- OpenCode joins Pi and Codex as a candidate for the second adapter. Whether it can reach the model
  through sluice is not yet checked.

**A person's step looks like plannotator's idea, on our page.** The page shows a plan or a result;
the person annotates it, approves it or sends it back with remarks; the remarks go back to the agent
in the same run. Agents' questions gather in one inbox on the page. An approval holds only for the
exact content shown: if anything changed since, it no longer holds. What happens with no answer is
set by the question policy ([parts](../../research/parts.md), section 2.2). We take the idea, not
the program: we run no local server for it, send nothing to a third party's paste service and check
for no updates, and it could not run inside a closed machine anyway. Its license would allow reusing
its code in the page; that is decided later.

**The builder writes the file.** From stage 4 the page has a builder: choose a pattern, a trigger,
the steps, the person's steps and the limits; see an estimate of the cost; replay the flow on the
stand; and saving opens a pull request in the settings repository
([0025](0025-the-page-has-a-repository-of-its-own.md)). The builder keeps no state of its own.
Without it, a flow is written by hand and checked by a command, for example `vizzori flow check`.

**A scheduled flow has a named owner.** The closed part checks the owner's rights again before every
run. If the owner has lost them, the schedule pauses and the owner and the settings' code owners are
told. Findings about security are private by default: they go to a closed place, not a comment in a
public pull request.

**What does not change:**

- The flow file is read at base. A pull request cannot change the flow that judges it.
- A step's rights only narrow: they are the intersection of the flow owner's rights, the trigger's
  and what the step declares it needs.
- The output of every step goes through check and publish before it reaches the code host.
- A step that read text from outside stays untrusted, and so does anything summarized from it.
- A person approves exact arguments, not an intention.

**Defaults, chosen without asking the owner.** The owner can change each one:

- A flow is a file; the builder only writes it, through a pull request.
- The engine is ours, inside the decider, with its state in Postgres. It arrives with stage 3. Replaced by
  [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md): it arrives at stage 1.
- Patterns where code decides, and the router, come first. The orchestrator and hierarchy wait for
  the replay stand. Handoff, group chat and the shared workspace are not planned.
- `harness: own` and tool steps are allowed from the first heavy flow.
- From plannotator we take the idea of the person's step and the inbox, not its program.
- Findings about security are private.

## Consequences

- Wave 0 of the [team roadmap](../../research/team-roadmap.md) gets the step contract and a first
  sketch of the flow file, next to the profile and the run record.
- The decider's stream (R1) builds the flow engine and the patterns. The service's stream (R2) holds
  the flow rules in the settings, schedules and the check of the owner's rights. The runner's stream
  (R4) holds `harness: own` and tool steps in a machine. The page's stream (R5) holds the builder,
  the person's steps and the inbox.
- The nightly penetration test can run by hand from stage 3 and on a schedule from stage 5, when
  schedules arrive.
- The ladder of the [roadmap](../../research/roadmap.md), section 3, is a generator with a verifier
  plus escalation. It can become a flow once flows from files exist.
- The facts about plannotator come from three of its pages on 2026-12-22. The patterns, the
  contract and the durability rules come from the owner's lecture; the numbers in that lecture are
  from its sources, not measured by us.
