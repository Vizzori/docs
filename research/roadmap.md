# Roadmap

Date: 2026-12-22. One page: what we do, in what order, and where the details are. At the bottom are ideas for the future: we record them so they are not lost, but we do not take them into work. The owner decides.

New here: agent escalation (section 3) and the order of agents (section 2.1). The rest is gathered from the current notes. If the roadmap disagrees with a note, the note is right and we fix the roadmap. Done items are marked with a date in the plan.

Who does what when there are several developers is in the [Team roadmap](team-roadmap.md). It has the same stages, laid out in waves and roles.

## 1. Where we are now

- The review trial passed on 2026-12-21. Decided: a reviewer is needed. Review is a set of configurable reviewers ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)).
- Since 2026-12-22 CI and schedules only wake the trusted service. Light agents, reviewers among them, run in it in parallel. A heavy harness gets its own machine ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Machines, agents and tools plug in through a driver, an image and a harness adapter, and sluice stays narrow ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)).
- All wishes by stream are in one place: [Team roadmap](team-roadmap.md), section 11.
- Work is a flow: a file of steps that the decider runs. Flows that people draw from light agents come after the first page, those with machines with stage 3, scheduled ones with stage 5 ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md), [plan of the page](admin-plan.md), step 8).
- Every model call goes through sluice, review included. Provider keys live only in the gateway, and a person may have a personal key with its own limit. So the review service waits for the gateway gate ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)). Until then our reviewer runs only on a developer's computer, with a separate key that has a small limit.
- There is no new code. sluice is half done, and shepherd does not exist at all.
- Since 2026-12-27 the [plan for building the review](review-plan.md) is accepted, and FEAT-1 is rewritten for the basic review. The next step is the owner reading FEAT-1, then the first code: a command on a laptop. FEAT-0 is still to be rewritten ([Notes](README.md), "Next").

## 2. Plan

We ship the stages in order. We can stop after any of them, and what is done stays useful. The word **"Escalation"** in a row marks what is new from section 3.

| Step | What we get | Gate | Details |
|---|---|---|---|
| **0. Preparation, no code** | FEAT-1 for the basic review (written 2026-12-27), FEAT-0 without plow. Branch protection, CODEOWNERS, a bot, a test repository, checks before 1a, the set of harmful PRs | FEAT-1 and FEAT-0 are rewritten, and `loam validate --all` has no errors | [Team roadmap](team-roadmap.md), wave 0 |
| **1a. Review on GitHub** | In the seven steps of the [plan](review-plan.md): first the `bugs` reviewer as a light agent, a command on a laptop; then the trusted service with a round every couple of minutes. The service is the first piece of the core, which leads work through its steps and keeps its journal in Postgres ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md), [plan](core-plan.md)). All of it is built on a fake model, and the real one is connected at the last step. The first version of sluice: review reaches the model only through it. **Escalation:** the ladder is a rule of the core ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)) | sluice passed its gate. A replay of our light `bugs` found at least 6 of 7 known bugs, through sluice. At least a third of the findings are worth fixing. If not, `bugs` runs through Claude Code on a machine, and the machine moves into stage 1. Every harmful PR is stopped | [Plan](review-plan.md), [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md), [Reviewers](reviewers.md), sections 7, 10, 11 |
| **1b. Naming in shadow mode** | `naming`: a word list and a model pass | 20 marks, at least a third of them useful | [Reviewers](reviewers.md), section 6 |
| **1c. GitLab** | The GitLab connection and trigger. No settings repository is needed ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)) | The set of harmful PRs passed on GitLab | [Reviewers](reviewers.md), section 7 |
| **The first piece of the page** | Sign-in for everyone, a start page of one's own, and the graph of a review, where an administrator chooses how many agents review, their models, skills and limits. Behind it the settings store with three levels, locks and versions. Decided on 2026-12-30: it comes right after the review service and before 1d. 1b and 1c do not wait for it | An administrator changes a model on the page, and the next pull request is reviewed by it. A lower level cannot go past a lock. The database is restored from its copy, and the history is whole | [Plan](admin-plan.md), [FEAT-5](../features/FEAT-5-sign-in/intent.md), [FEAT-7](../features/FEAT-7-the-start-page/intent.md), [FEAT-8](../features/FEAT-8-the-settings-store/intent.md) |
| **1d. Question to a person** | **Escalation to a person:** a `bugs` finding about security, data loss or breaking calls one named person. The reviewer reads the description and the discussion of the PR and answers objections. Which piece of stage 1 this belongs to is not decided | The question reached the person the program named, not the model | [Services we need](services-we-need.md), section 4 |
| **2. Question to a person and another team** | Reminders, "who is next", instructions, and learned rules in the settings store, which is there by then ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)) | Another team installed review by itself, and two weeks later it is still on | [Team roadmap](team-roadmap.md), wave 3 |
| **3a. Closed machine, run by hand** | A change as a file, a work record, the price. **Escalation by hand** and a task set for replays | Five small tasks produced a change, and a harmful repository found nothing. The task set was replayed on several models | [Running our own agents](own-agents.md), section 8 |
| **3b. Work survives the machine** | Snapshots, "continue", a message to the agent. **Escalation:** a pass only for the rung's model, a handoff report | The machine was killed ten times, and each time no more than five minutes were lost | Same note |
| **3c. Check and PR** | Tests first: the test agent writes them before the code, and a person approves them. Then the code. The pipeline before review: linters and tests in a clean machine, SonarQube in the team's CI. A PR from the closed part. **Requirement, 2026-12-23:** tests before code, the pipeline before review. **Escalation on its own:** the closed part runs the ladder, and the last rung is a question to a person | Ten tasks became PRs. A change with a secret or with a changed CI stopped. A change to an approved test from the code agent went to the named person | [Running our own agents](own-agents.md), sections 3 and 8 |
| **4. One place** | The rest of the page, the task queue. **Escalation on the page:** the rungs, the reasons and the price of each | A five-hour task survived a server reboot | [Team roadmap](team-roadmap.md), section 8 |
| **5. Schedules, a second host, a second team** | Schedules, each team's share of machines and money, the package store | For two weeks a nightly task updated one PR instead of opening fourteen | [Running our own agents](own-agents.md), section 8 |

**Order.** Decided 2026-12-23: agents appear one after another, as in section 2.1. So stage 2 comes before stage 3 even while the owner works alone. This replaces the earlier order "stage 1, then 3" ([Services we need](services-we-need.md), section 4). The team roadmap proposes writing the gateway and shepherd beside review, and switching them on in this order. Since [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) the service runs from stage 1, and the gateway and the machine are needed only by heavy agents. So their streams do not get in review's way.

### 2.1. Agents one after another

Decided 2026-12-23: agents appear in order of what they can do. A simple agent comes first, then an agent that learns. The rest of the order is our proposal. Each next agent keeps everything the previous one can do. The stages in the table above stay; this is the same plan, read by agent. A team gets the next agent only after the previous one has passed its gate. The streams may build ahead: the gateway and shepherd are written from wave 1 ([Team roadmap](team-roadmap.md), section 3).

| Agent | What it adds | Stages | Waves |
|---|---|---|---|
| **1. Simple** | Reviews a PR and writes one message | 1a, 1b, 1c | 1, 2 |
| **2. Learns** | Talks with people in the PR and learns from their answers, for a team or a repository | 1d, 2 | 2, 3 |
| **3. Does the work** | Writes tests and then code in a machine, opens a PR, escalates by cause | 3a, 3b, 3c | Built from wave 1, on for teams after agent 2 |
| **4. Talks while it works** | A task from chat or a terminal; the model's questions reach the person live | The terminal for runs by hand from 3b, the chat for teams at stage 4 | 2, 4 |
| **5. Works with others** | Flows from the builder, schedules, everyone's own agents, skills and flows | 4, 5 | 4, 5 |

**Agent 1. Simple: the `bugs` reviewer.**
- **Can.** Reads the diff with read-only tools, asks the model through sluice and writes one message in the PR through check and publish. Many run at once in the trusted service. `naming` joins in shadow mode in 1b, GitLab in 1c.
- **Cannot yet.** Remember anything between PRs, answer people, call a person, write code.
- **Built.** R1: the light harness, the profile schema with a place for `skills`, `bugs`, `review replay`. R2: the service, the round every couple of minutes, check and publish, then GitLab. R3: sluice up to its gate.
- **Gate.** As 1a in the table: sluice passed its gate, the replay found at least 6 of 7 known bugs, at least a third of the findings are worth fixing, and every harmful PR was stopped.

**Agent 2. Learns: the reviewer that listens to people.**
- **Can.** Answers objections and questions in the PR. Calls one named person about a finding on security, data loss or breaking (1d). Collects marks and replies and proposes learned rules: names, style, "this is how we do it here", false alarms. Reads settings at three levels, company, team and repository, with locks. Takes skills from its profile. Another team installs it by itself and adds its own reviewers.
- **Cannot yet.** Write code or run commands. Lower the security level or anything the administrator set: such an edit is rejected before a person sees it.
- **Built.** R1: replies in the PR, marks, the learning loop (a proposal a person approves, shadow mode, a replay), skills for light agents. R2: learned rules in the settings store ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)), the question to a person with reminders and "who is next". R5: the page of what waits for a person.
- **Gate.** A learned rule passed shadow mode and the replay, a person merged it, and the findings changed as expected. An edit that touched a lock was rejected. Another team installed review by itself, and two weeks later it is still on.
- **Details.** [Parts](parts.md), sections 1.4 D and 2.11.

**Agent 3. Does the work: a heavy agent in a machine.**
- **Can.** Takes a task and writes a plan with "how we will prove it"; a person approves it. The test agent writes the tests first, and a person approves them. Then the code agent writes the code, the pipeline runs in a clean machine, review follows, and the PR goes through check and publish. It uses the learned rules and skills of its team and repository. Its work survives the machine. When a step fails, the program picks the path by cause: a stronger rung, a person, whoever gives rights, or a repeat (section 3).
- **Cannot yet.** Decide by itself that the work is done, hold a key or push by itself. Take a task from chat: tasks are started by hand or by the closed part.
- **Built.** R4: shepherd, the Incus driver, the image, the Claude Code adapter with a contract for two harnesses, the pipeline machine. R3: a pass per run and per rung, personal keys. R2 and R3: the closed part (rights, "stop", confirmation, a PR from the agent's branches). R1: profiles for the plan, test and code agents, the ladder in the decider.
- **Gate.** The gates of 3a, 3b and 3c in the table. After 3c the agent also learns from review comments on its own PRs, under the same rules and gate as agent 2.
- **Details.** [Running our own agents](own-agents.md), sections 3 and 8; section 3 here.

**Agent 4. Talks while it works: a task from chat.**
- **Can.** A person writes "take a task from repository X" in the vizzori chat or in a terminal, and a machine with a harness comes up. The model's question reaches the person where they started, and the answer goes back into the same conversation, also after the machine was replaced from a snapshot. A person can write to the agent in the middle of work and take the work to their own computer and back.
- **Cannot yet.** Forward permission prompts from inside the machine; whether it should is an open question.
- **Built.** R4: "question out, answer in" in the adapter, written into the contract in wave 0. R2: the question policy and the route to the person. R5: the chat and the inbox of questions on the page.
- **Gate (proposed).** A question from Claude Code reached the person who started the task, in the terminal and on the page, and the answer continued the same conversation after a snapshot.
- **Details.** [Parts](parts.md), section 2.4.

**Agent 5. Works with others: flows and a team's own agents.**
- **Can.** Flows drawn on the page are there since the first pieces of the page, those with machines since stage 3. At stage 5 flows run on a schedule, for example a nightly penetration tester or nightly load and chaos tests. Anyone makes their own agents, skills and flows, for themselves or for a team, and combines skills in profiles; a custom program speaks our run contract, `harness: own`. An orchestrator with workers comes only when the replay stand shows it beats a fixed flow.
- **Built.** R1: the flow engine and the replay stand for any profile. R5: the builder. R2: schedules. R4: `harness: own` and a second adapter. Each team's share of machines and money at stage 5.
- **Gate.** As stage 5 in the table: for two weeks a nightly task updated one PR instead of opening fourteen.
- **Details.** [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md).

**Learning grows with the agents.** Agent 2 learns from replies to its findings. Agent 3 also learns from review comments on its own PRs. Agent 5 lets a team write its own skills. All of them read the same store, and the administrator's locks stay above every level ([Parts](parts.md), section 2.11).

## 3. Agent escalation

**Requirement, 2026-12-22.** If a simple agent fails, a stronger one takes the task. Earlier, "escalation" in the notes meant only a question to a person ([Requirements](requirements-only.md), section 4; [Where to start](start-with-review.md), "Terms"). Now escalation has two kinds: to a stronger agent and to a person. The last rung of the ladder is a question to a person.

**Decided 2026-12-30:** the ladder is a rule of the core and no property of an agent, and a person configures it ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)). Its form, and what became of the fields in section 3.4, is in the [plan for building the core](core-plan.md), section 3.4.

Everything below is a proposal; the owner decides.

### 3.1. Five moves

| Move | What changes | When it helps |
|---|---|---|
| A stronger model | Haiku → Sonnet → Opus | Only a smarter model can handle the task |
| More effort | The same model, effort low → medium → xhigh | The model is smart enough but thought too little |
| An advisor | A cheap model does the work and, at a hard spot, asks a strong one within the same request | There are few hard spots. For now among the ideas, section 4 |
| A wider view, a heavier harness | A request → a light agent reads the repository → a heavy agent runs tests on its machine | Context was short, or the result must be checked by running it. plow's levels 0–2 worked this way ([review level](../features/FEAT-0-founding-the-product-family/glossary/review-level.md)). Since [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) the move from a light agent to a heavy one is a rung of the ladder between the strong model and a person |
| A person | One question to one named person | A decision, data or a right is missing |

### 3.2. Cause first, then rung

A stronger model helps in only one case of four:

| Why it failed | How it shows | Where to go |
|---|---|---|
| Not smart enough | Tests are red after N rounds of edits; the same edit twice; it hit the turn limit | A stronger model or more effort |
| Missing decision or data | The task is unclear, requirements conflict, a choice is needed | Straight to a person |
| Missing rights or environment | No package, access or secret | Straight to whoever grants rights |
| Infrastructure broke | The machine went down, the gateway is silent | Retry the same rung. On a second failure in a row, go to the on-call person, as in the old plow |

### 3.3. Rules

1. **The program decides, by facts.** The agent's word ("stuck", "need a decision") can only raise the rung or call a person. It cannot close the task. In the old plow, too, a "not sure" flag from vizzori could only raise the review level.
2. **Start on a cheap rung only where "done" is checked from outside.** The ladder does not see a silent failure: the agent says "done", the tests are green, but the wrong thing was done. It is caught by tests that another agent wrote before the code and a person approved, by a pipeline with tests from the main branch, by the named person on changes to tests and CI, and by reviewers ([Running our own agents](own-agents.md), section 3 and section 9, rules 7, 10 and 12). If there are no tests for what we change, for example when the test step is off, we start on a strong rung.
3. **The rung changes between runs, not inside a request.** The gateway does not switch between models ([ADR 7](../architecture/adrs/0007-own-narrow-gateway.md)), and that stays. Settings are already pinned per run, not per task ([Running our own agents](own-agents.md), section 2). So a new run can go on a different rung.
4. **A pass allows only its own rung's model.** The agent itself names the model in each request. In the old sluice requirements a key allows all of a team's models (SLUICE-MODEL-LIST in the [sluice requirements](../features/FEAT-0-founding-the-product-family/specs/sluice/spec.md)). Then an agent on a cheap rung would go to Opus by itself. We fix this together with FEAT-0.
5. **Hand over facts, not the conversation.** By default the next rung starts from base and gets a report the program built: the task, the diff of the failed attempt for reference, the output of the failed tests, and why it was stopped. The agent's own retelling goes with the label "agent's words". All of this came out of the machine, so it is untrusted. A profile setting can make the next rung start from the snapshot files instead. We will not continue the same conversation on another model: the new model most likely cannot read the previous model's reasoning, and its first request reads the whole conversation without cache, because the cache is tied to the model.
6. **The task budget pays.** Before a rung we check whether there is money for it. If not, we go to a person: "money ran out, so-and-so can add more". The limit does not raise itself, and the number of rungs is capped. A cheap rung has a small limit, so that it fails fast.
7. **Each rung goes into the work record:** model, effort, price, reason for the raise. If more than half of a profile's tasks get raised, the owner changes the starting rung. Nothing switches by itself, as with reviewers.

### 3.4. Profile sketch

The `escalates` field on a reviewer means "may call a person". To avoid confusion, we call the ladder `ladder`. The field names are a proposal. Since 2026-12-30 the profile has no place for it: the ladder is a rule of the core (above). The sketch stays as the first proposal; its form today is in the [plan for building the core](core-plan.md), section 3.4.

```yaml
ladder:
  on: [tests-red, no-progress, turn-limit]   # facts the program sees, never the agent's word
  handoff: from-base                         # from-base | from-snapshot
  steps:
    # - { model: cheap, effort: high, limits: { usdPerRun: 0.50, turns: 30 } }  # only if the replay shows it finishes tasks
    - { model: strong, effort: medium }
    - { model: strong, effort: xhigh }
    - person
```

### 3.5. When a cheap rung pays off

Anthropic prices per 1M tokens, input and output, from the Claude API reference as of 2026-11-03. Check them before calculating:
- Opus 5.5: $4 and $20;
- Sonnet 5.5: $2 and $10;
- Haiku 5.5: $0.10 and $0.50, and for a request longer than 100K tokens $0.50 and $2.50.

An agent's context quickly grows past 100K. So in agent work Haiku is about 8 times cheaper than Opus, not 40.

Starting on a cheap rung pays off if the price of a cheap run is less than the share of tasks the cheap rung actually finished, times the price of a strong run. With an 8-fold difference, 12% of tasks is enough. But silent failures and people's time are not in this formula, and a failed cheap run usually goes all the way to its limit.

Anthropic's documentation advises measuring the strong model at lower effort before building a ladder of different models: one model is also one cache. We compare the price of a finished task, not of one request.

### 3.6. By piece

- **1a.** The profile has no `ladder`: it is a rule of the core. Review itself does not need the ladder yet: `bugs` is on Opus already.
- **3a.** The owner runs the ladder by hand: a restart on a different rung, with the reason in the work record. We replay a set of 10–20 of our own tasks on Haiku, Sonnet and Opus with effort low and medium. We count the share of finished tasks and the price of a finished task, and choose the rungs by these numbers. We check how Claude Code takes effort per run.
- **3b.** A pass for the rung's model; this is a change to sluice. A handoff report. The stop reason in the work record: smarts, decision, rights or infrastructure.
- **3c.** The closed part runs the ladder. The last rung is a question to a person, the same way as in review.
- **4.** The page shows the rungs, the reasons and the price. Statistics by profile.

### 3.7. What the owner decides

1. **The ladder's goal: save money or finish hard tasks?** Default: start with `strong`; the ladder is more effort, then a person. We add a cheap rung only if the replay in 3a shows that it finishes tasks.
2. **Handoff: from base with a report, or from a snapshot?** Default: from base with a report.
3. **Which failure is more common: the agent going in circles, or saying "done" wrongly?** No default. The answer shows what matters more: the ladder or catching silent failures.
4. **Should stage 3 come before stage 2, since agent escalation is one of the main problems?** Default: the order stays ([Services we need](services-we-need.md), section 4).

## 4. Ideas for the future

This is what is not in the plan. We record it so that it is not lost and does not get dragged into current work. An idea moves into the plan only when the owner names its piece and gate. A new idea is a new row here, not an edit to the plan.

| Idea | Source | When to return |
|---|---|---|
| **Anthropic's advisor.** A cheap agent asks a strong model within the same request. Opus 5.5's advice comes encrypted and cannot be recorded. sluice must let this tool through and count its price. Whether it works through Claude Code is unchecked | Section 3 | After the task replay in 3a |
| **A ladder in review.** The model chosen by PR traits: paths, size, migration. Or a cheap reviewer with `verify: strong`. A cheap reviewer that found nothing cannot be told apart from "there are no bugs", so a ladder by failure does not work here | Section 3 | When the cost of review becomes noticeable |
| **The rung in advance.** Estimate a task's difficulty before the run and take the right rung at once. Hard signals from the old vizzori: a migration, a public contract, a new dependency between modules | DEPTH-CONFIDENCE in the [old FEAT-1](https://github.com/Vizzori/docs/blob/fcdc3f6/features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md), [Requirements](requirements-only.md), section 5 | After the 3c statistics |
| **Split the task** if no rung managed it | Section 3 | After the 3c statistics |
| **Reviewer answers to questions in a PR,** not only to objections, like a chat. **Needed (2026-12-22)** | [Parts](parts.md), section 1.4 D | Proposed 1d. The owner names the piece and gate |
| **A `requirements` reviewer:** checks against requirements where the team has named them | [Reviewers](reviewers.md), section 9 | After 1b |
| **An audit of an area or of the whole project,** for example at night | AUDIT-REQUEST and AUDIT-ON-ESCALATION in the [old FEAT-1](https://github.com/Vizzori/docs/blob/fcdc3f6/features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md) | After stage 5 |
| **Rules learned from marks and disputes.** **Needed (2026-12-22)** | The [rule-learning flow](https://github.com/Vizzori/docs/blob/fcdc3f6/features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/usecases/rule-learning.likec4) in the old FEAT-1, [Parts](parts.md), section 1.4 D | Proposed stage 2, once there are many marks. The owner names the piece and gate |
| **Learning for every agent, and skills.** Every agent learns from people's answers in PRs, for a team or a repository: names, style, "how we do it here". It never lowers the security level or what the administrator set. One store holds settings, locks, agents, skills and what was learned; a profile combines skills. **Needed (2026-12-23)** | [Parts](parts.md), section 2.11 | The `skills` field in wave 0, the reviewer at stage 2, other agents from stage 3. The owner names the piece and gate |
| **Voting between model passes in verification,** `verify: vote`. Option (2026-12-22) | [Parts](parts.md), section 1.4 E | Once there is a replay on history |
| **A glossary with a strict structure:** YAML, bounded contexts | [Reviewers](reviewers.md), section 16 | If `naming` leaves shadow mode |
| **A budget tree** | FEAT-2, removed 2026-12-21, [version 0382362](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-2-spend-governance/intent.md) | When there are several teams |
| **A heavy check of a finding.** A light reviewer found a bug, and a heavy agent on a machine writes and runs a test that shows it. For security findings the rule "no exploit, no report", as Shannon does | [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) | Once there is a machine, after 3a |
| **Flows where an agent decides:** an orchestrator with workers, and a hierarchy. The agent only asks for subtasks; the decider checks them against the step's limits and starts them itself | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) | When the replay stand measures them |
| **Conversation handoff, group chat, a shared workspace.** Not planned: they are the most expensive, and it is hardest to prove the work is finished | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) | Not assigned |
| **A scheduled penetration tester:** reconnaissance, specialists in parallel, consolidation, proof by exploit, a closed report. **May be needed (2026-12-22)** | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) | By hand from stage 3, on a schedule from stage 5 |
| **plannotator code on the page** for the person step. The license allows it; for now we take only the idea | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) | When we write the person step, stage 4 |
| **A replay stand for any profile.** `review replay` for all agents: each profile has its own set of cases, and a new version is switched on only if it beats the current one. Proposed at once | [Team roadmap](team-roadmap.md), section 11 | Wave 1, together with `review replay` |
| **More light agents:** reading a red CI from its log, a draft PR description | Same place | After 1a |
| **A trigger from the issue tracker:** an issue with a label starts the plan agent, then the code agent | Same place | Stage 3, together with the plan agent |
| **The question policy as a file:** each kind of question has a recipient, a deadline and what to do without an answer. Proposed at once | [Parts](parts.md), section 2.2 | Contract in wave 0, file at stage 2 |
| **Saving on the model:** prompt caching for requests to one model on one PR, batch processing for the nightly audit | [Team roadmap](team-roadmap.md), section 11 | When the cost of review becomes noticeable |
| **A script machine driver.** A company names its own script, and it brings up a machine on the company's side: VMware, plain KVM, Proxmox, a cloud. Admitted after the driver test suite, `vizzori driver test`. The first example is for KVM through libvirt. **Needed, optional (2026-12-22)** | [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) | The contract and the example after 3a. The VMware example when a team with VMware comes |
| **Shannon as a separate image,** as a penetration-test agent against a test stand. Its code is AGPL, and we do not take it into our parts | [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) | After the second adapter and a license check |
| **Personal keys for people.** Decided: a personal sluice key with its own limit, and the provider key never leaves the gateway. A team may bring its own provider key | [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) | By a command the owner runs from stage 3, on the page from stage 4, the team's key from stage 5 |
| **A second model provider and other formats in sluice** | [Running our own agents](own-agents.md), section 5 | When a provider other than Anthropic is needed |
| **Agents other than Claude Code.** A second harness adapter: Pi through the same Anthropic API, Codex with a second provider in sluice, or OpenCode. Whether OpenCode can go through sluice is unchecked. We write the adapter contract for two agents from the start. A custom agent's own program can speak the contract itself, `harness: own` ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)) | [Running our own agents](own-agents.md), section 1, [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) | After 3c |
| **A task from chat, the agent's questions live.** A person writes "take a task from the repository" in the vizzori chat or in a terminal, and a machine with a harness comes up, like Claude Code or Copilot in the cloud. A model's question from the harness goes to the person where they started, and the answer goes into the same conversation. **Needed, the end goal (2026-12-23)** | [Parts](parts.md), section 2.4 | The adapter contract in wave 0, the terminal from 3b, the chat on the page from stage 4 |
| **An agent's plan before work starts,** with questions if the task is unclear. **Needed (2026-12-22)** | [Parts](parts.md), section 2.4 | Piece not chosen, stage 3 |
| **The agent fixes its own PR** from review findings and a red CI. **Needed (2026-12-22)** | [Parts](parts.md), section 2.4 | Piece not chosen, after 3c |
| **Take an agent's work over yourself** and hand it back. **Needed (2026-12-22)** | [Parts](parts.md), section 2.4 | Piece not chosen, after 3b |
| **A check "isn't this already done"** before a run and before a question to a person | [What we need](what-we-need.md), section 3 | Before stage 3: the note says so |
| **A build environment:** private packages, several repositories, a safe way to give a secret | [What we need](what-we-need.md), section 3 | Before 3c. The package store covers private packages |
| **Load and chaos tests as a nightly flow.** Within a task we run only those the plan named. The rest run at night on a schedule, in a mini environment with mocks from the team's repository of tests | [Running our own agents](own-agents.md), section 3 | Stage 5, together with schedules |
| **Warn that two PRs change the same files** | [What we need](what-we-need.md), section 3, "Later" | Not assigned |
| **Try the result in a running version** | Same place | Not assigned |
| **Counters:** how many PRs wait, how many days the oldest has waited, how many were rolled back | Same place | Stage 4, on the page |
| **Merging very small changes without a person** by firm rules. At first we only record what we would have merged | Same place | Not assigned |

## 5. What to trust with caution

- The escalation rules are ours and untested in practice. No agent task has gone through the ladder yet.
- 12% is arithmetic at an equal number of tokens, not a measurement. A weaker model may take more turns.
- The prices are from the reference as of 2026-11-03.
- We have not checked how Claude Code continues a conversation on another model, or whether it accepts an advisor.
- The stage order and the gates are taken from the notes. Many of their numbers are ours.
