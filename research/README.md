# Notes

Date: 2026-12-22. Here are research notes and proposals that we use to decide what to build. The owner decides.

**Current** notes are the ones we work from now. **Background** notes are research and earlier proposals. Some of their advice was later changed by the note [Services we need](services-we-need.md). Where notes disagree, the current one is right. **Partly outdated** means some advice changed; the row says where.

| Note | What it is | Date | Status |
|---|---|---|---|
| [Roadmap](roadmap.md) | What we do and in what order, on one page. Agent escalation: from a simple agent to a stronger one, then to a person. Ideas for the future at the bottom | 2026-12-22 | Current. Start here |
| [Parts: what each one runs on and what it is responsible for](parts.md) | Each part: what it runs on, what it is responsible for, what is required of it. The reviewer is worked through: comparison with other products, verification by confidence, replies in the PR and learning. The other parts are described, each with questions for the owner | 2026-12-22 | Current. No requirements for the other parts yet |
| [Services we need](services-we-need.md) | What we build and what we drop, 5 stages, security rules | 2026-12-21 | Current |
| [Reviewers a team configures](reviewers.md) | Review as a set of configurable reviewers: errors and names, the settings file, models, keys, stage 1 | 2026-12-22 | Current |
| [Plan for building the review](review-plan.md) | Piece 1a in seven small steps: a command on a laptop, measuring, verification, a message in the PR, a service. What waits, and what it changed in the other notes | 2026-12-23 | Current. Accepted by the owner on 2026-12-27 |
| [What a reviewer does, and what it leaves to the core](reviewer-contract.md) | A reviewer reviews with its prompt and skills, and names what was missing. The core decides what follows. Big changes are split, and every agent's work is shown. The steps | 2026-12-30 | Current. Fields and numbers are proposals |
| [The test platform](test-platform.md) | Component, load, chaos and end-to-end tests of our own products: fakes, an environment for one run, faults, and rules that must always hold | 2026-12-27 | Current. The main points are decided |
| [Running our own agents](own-agents.md) | How we run agents ourselves: shepherd, the sluice gateway, the agent machine, pieces 3a–3c | 2026-12-21 | Current |
| [The page of one pull request and its run](run-page.md) | What the page shows about one review: the graph of every agent that worked, its details, the way of a finding. Where the data comes from, what is not recorded yet, who may see it, questions for the owner | 2026-12-30 | Current. A proposal; the mock-up is drawn, who may open a run is settled together with the roles |
| [Agents and triggers](agents-and-triggers.md) | Two kinds of agent and what is set for each. How a new one is made and tried. What can start work, the questions every trigger answers, which events come first. The border between an agent, a harness and a trigger, what it asks of the core, open questions | 2026-12-30 | Current. A proposal; the mock-up is drawn |
| [Plan for building the core: the decider, its flows and its rules](core-plan.md) | The program that leads work through its steps: boundaries, the shape of a flow, the rules for what follows an answer, splitting a big change, the graph of all runs, four examples, the contract with shepherd, ten steps. It begins as step 5 of the review plan | 2026-12-30 | Accepted by the owner on 2026-12-30, with Postgres from the start. The requirements are in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md). Steps 1 and 2 are code, on a branch that is not merged |
| [Which projects we need and what to call them](projects-and-names.md) | Which repositories stay live, what goes into vizzori as folders, where the name Vizzori comes from | 2026-12-21 | Current |
| [Roadmap for several developers](team-roadmap.md) | Roles, parallel streams, waves with gates, what must not run in parallel, the page as a folder in vizzori or a repository of its own, questions for the owner | 2026-12-22 | Current. A proposal; the owner decides |
| [Review of 2026-12-30](review-2026-12-30.md) | What eleven reviews by agents found in the documents, in the code of the review and of the core, and in the mock-up of the page: what was changed at once, what was decided afterwards, what is fixed on branches and what is left | 2026-12-30 | Current. The open questions are decided. The wording is not accepted yet |
| [Where to start: review, then escalation, piece by piece](start-with-review.md) | A plan by pieces: review first, then a question to a person | 2026-12-20 | Partly outdated. What changed is in section 9 of [Services we need](services-we-need.md) |
| [Two architectures: what to take from each](two-architectures-compared.md) | A comparison of our plan and the clean-sheet architecture. 5 changes from it went into the current notes | 2026-12-21 | Background |
| [Architecture: code review, questions to people and an agent in the cloud](clean-sheet-architecture.md) | Written by a separate AI session that saw only the requirements | 2026-12-21 | Background |
| [Requirements: code review, questions to people and an agent in the cloud](requirements-only.md) | What people need and what is set from outside, without how to build it | 2026-12-20 | Background. The other notes rest on it |
| [What we need: the outcome of brainstorming and grooming](what-we-need.md) | The outcome of brainstorming: 8 required things and 5 steps. The order of the steps was replaced by the plan in Where to start | 2026-12-20 | Background |
| [What a person needs when cloud AI agents write code for them](what-people-need-from-cloud-agents.md) | Research of ready-made products and reviews: 10 needs | 2026-12-20 | Background |
| [What companies build in-house: cloud AI agents that write code](how-companies-build-cloud-agents.md) | Research: 40 in-house systems at companies and where they agree | 2026-12-20 | Background |

## Done on 2026-12-21

- plumb was renamed to vizzori. The old Vizzori repository was deleted to free the name. Details in [Projects and names](projects-and-names.md).
- plow is archived, and its name is not used again.
- sluice was brought back from the archive. It is the gateway for our agents from stage 3.
- Removed FEAT-2, FEAT-3, FEAT-4 and ADRs 16 and 17 in commit c18f80c. They can be read at version 0382362: [FEAT-2](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-2-spend-governance/intent.md), [FEAT-3](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-3-console/intent.md), [FEAT-4](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-4-one-place-to-manage-the-platform/intent.md), [ADR 16](https://github.com/Vizzori/docs/blob/0382362/architecture/adrs/0016-budget-tree.md), [ADR 17](https://github.com/Vizzori/docs/blob/0382362/architecture/adrs/0017-people-reach-models-through-sluice.md).
- Wrote [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md) in place of [ADR 1](../architecture/adrs/0001-five-repositories.md): everything new goes into vizzori as folders. A new repository is created only if the code host requires it or if the trust boundary cannot be held inside vizzori.
- Narrowed [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md): only sluice is in Rust, and new code is in TypeScript.
- Changed [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md): sluice stays a separate product, but review reaches the model without it.
- Rewrote this repository's [README](../README.md).

## Done and decided on 2026-12-22

- **The trial passed on 2026-12-21.** `/code-review` in Claude Code at the medium level, with the Opus 5.5 model, looked blind at 10 old PRs from the old closed Vizzori code. 7 of them had a bug that was fixed later. 3 more PRs were taken for comparison.
- **The trial in numbers.** 47 findings in total. An agent checked them against the code: 32 correct, 12 partly correct, 3 wrong. 18 of 47 were later fixed in the project's history (38%). Of the 7 known bugs it found 6, one of them partly. It missed a TypeScript type error.
- **No money was spent.** The trial ran on a Claude subscription.
- **The trial's materials are kept outside this repository.** The code is closed, so only numbers are here: no finding text and no file names.
- **Decided 2026-12-22: the reviewer is needed.** A person read the findings instead of marking them, so no marks were set. The one-third rule is met on any count: 38% were fixed later, and 68% were correct.
- **Decided 2026-12-22: agents are separate by default.** A reviewer checks one thing and may run on its own, stronger model. Another agent checks names against the team's ubiquitous language (DDD). All of them must be configurable.
- **The design is recorded** in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) and in the note [Reviewers](reviewers.md). We chose some of the defaults there without the owner, and the owner can change them. Which ones is in section 15 of [Reviewers](reviewers.md).
- **So FEAT-1 is not removed but rewritten** for stage 1, together with the set of reviewers.
- **Wrote the [Team roadmap](team-roadmap.md).** 5 streams, waves with gates, questions for the owner.
- **Decided 2026-12-22: escalation can also go to a stronger agent.** If a simple agent fails, a stronger one takes the task, and the last rung is a question to a person. Earlier the notes treated escalation only as a question to a person. The proposal and the questions for the owner are in [Roadmap](roadmap.md), section 3.
- **Requirement, 2026-12-22: the reviewer.** One agent or several, later a team's own agents. It reads the diff, the comments and the replies in the PR. By confidence it calls a mini agent on a stronger model to verify, and it may trigger an escalation. The comparison with our documents and other products is in [Parts](parts.md), section 1: 2 gaps, both of which were in the old FEAT-1. Decided after the comparison: replies in the PR and learning from replies are needed, and voting across passes is an option.
- **Direction, 2026-12-22.** There will be 2–4 developers besides the owner. An agent needs a plan before it starts, fixes to its own PR, and a way to take the work to one's own computer and back. Settings define what happens by default when a person does not answer. Vizzori is in essence a system for building agents, and architecturally there is no difference between agents. This is discussed before the work is split ([Parts](parts.md), section 2).
- **Decided 2026-12-22: CI and schedules are only triggers.** Light agents, reviewers among them, run in one trusted service and take requests in parallel, without a separate environment. A heavy harness gets a machine of its own for each run. Recorded in [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md). It changes ADR 24: there is no model key in CI any more, and the service runs from stage 1. The README, [Roadmap](roadmap.md), [Parts](parts.md) and [Team roadmap](team-roadmap.md) were corrected. The notes [Reviewers](reviewers.md), section 7, [Services we need](services-we-need.md) and [Where to start](start-with-review.md) still described three jobs in CI. Reviewers was corrected on 2026-12-27; the other two still do, and ADR 26 wins.
- **Decided 2026-12-22: heavy agents plug in.** A layer under the decider plugs in different machines with different agents and tools, and administers them. Recorded in [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md): machine driver, image, harness adapter, tools and network, rules as files. sluice stays narrow. Also decided the same day: Incus stays, but a company may plug in its own script that brings up a machine on its side, for example in VMware or plain KVM. Such a script is allowed after it passes the driver's set of checks. [Running our own agents](own-agents.md), sections 4 and 6, and [Parts](parts.md), sections 2.5 and 2.6, were corrected.
- **Decided 2026-12-22: work is a flow.** Needed: a builder with different flows, agents on a schedule, and a program of its own for each custom agent. Recorded in [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md): a flow is a file of steps, and the decider runs it. A step is an agent, a tool without a model, a person or a record. Patterns where code decides come first. An agent only asks for subtasks; the decider starts them. A custom agent's own program speaks our run contract and reaches the model only through sluice. From stage 4 the builder on the page writes the file through a PR. The word is "flow", not "stream": in the [Team roadmap](team-roadmap.md) a stream is one person's work.
- **Decided 2026-12-22: every model call goes through the gateway.** People may have a limit of their own, that is, a key of their own with a limit. Recorded in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md): provider keys live only in sluice, each with an owner and a monthly limit. A run holds only a pass, a person holds a personal key with its own limit, and review's key is kept apart from the agents' key. The cost: stage 1 waits for sluice's gate, and at stage 1 someone has to watch two programs and a database instead of one program.
- **All wishes, by stream, are gathered in one place:** [Team roadmap](team-roadmap.md), section 11. Our 6 new proposals are there too: a replay stand for any profile, more light agents, a trigger from the issue tracker, the question policy as a file, saving on the model, and "no exploit, no report". Wave 0 now writes the shared contracts and the machine contracts. A sketch of the question policy is in [Parts](parts.md), section 2.2.
- **Started the [Roadmap](roadmap.md).** One page: the stages in order, where the details are, and at the bottom ideas for the future that are not in the plan.
- **Decided 2026-12-22: the page has a repository of its own.** It is the third exception to [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md), recorded in [ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md). The default name is `vizzori-page`. The repository is created when work on the page's code starts.
- **Requirements, 2026-12-23.** A task from chat or a terminal runs on an agent machine, and the model's questions reach the person live ([Parts](parts.md), section 2.4). Tests come before code, and a pipeline with linters, tests and SonarQube runs before review ([Running our own agents](own-agents.md), section 3). Every agent learns from people's answers in PRs, for a team or a repository, but never lowers the security level or what the administrator set; one store holds settings, agents and skills ([Parts](parts.md), section 2.11).
- **Decided 2026-12-23: the program that runs agent machines is called shepherd,** not the runner ([Projects and names](projects-and-names.md), section 4).
- **Decided 2026-12-23: everything lives in the database.** Agents, skills and flows are built all the time, and anyone may make their own; they are not necessarily shared. Settings, locks, profiles, skills, flows and learned rules live in the closed part's database at four levels: company, team, repository and person. Recorded in [ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md). It amends ADRs 23, 24, 27 and 28: a team no longer needs a settings repository.

## Decided on 2026-12-27

- **The [plan for building the review](review-plan.md) is accepted.** It first measured our own reviewer on old PRs and only then built the service around it; the next section changed that. What changed in the other notes:
  - a separate key for a developer's computer until sluice passes its gate, not used since 2026-12-28; the service never gets a key ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md));
  - every finding is verified by a second agent, and confidence is only recorded ([Parts](parts.md), section 1.4 B);
  - the description and the discussion of a PR are read together with replies, in 1d ([Parts](parts.md), section 1.4 A);
  - the first trigger is a round every couple of minutes, and host events come later ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)).
- **[FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) is rewritten for the basic review only.** The 22 requirements that wait for features of their own are listed in it. The owner has not read it yet.
- **Needed, 2026-12-27: an independent test platform** for component, load, chaos and end-to-end tests. **Decided the same day: it is a project of its own,** recorded in [ADR 31](../architecture/adrs/0031-the-test-platform-is-a-project-of-its-own.md). The rest is in [The test platform](test-platform.md).

## Decided on 2026-12-28

- **A real model is used only at integration.** It answers differently each time, so it cannot test our code. Everything before that is built and tested on a fake model, and the [plan](review-plan.md) measures the reviewer in step 6, after the service.

## Decided and done on 2026-12-30

- **The core is built now, as step 5 of the [plan for building the review](review-plan.md).** Its plan is the [plan for building the core](core-plan.md). The family's decision is [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md), and the requirements are in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md).
- **An agent only answers and names what it was missing. The core reacts, by rules a person configures.** The ladder to a stronger agent is such a rule, and no property of an agent.
- **A big change is split between light agents,** with one more look at the joints, **and the work of every agent is shown in a graph.**
- **Postgres from the start:** one database for the core, the page, the settings and the descriptions of harnesses.
- **The core does not know what a review is.** A trigger has a name and says which flow or which agent it starts. **An answer of an agent that nobody checked never goes into a pull request,** and no setting changes that. **A person can be asked to review a pull request in two ways,** by the flow and by hand. These three are in section 10 of the core plan, and in no ADR yet.
- **The page of a run:** findings that are not in the pull request are shown in the person's cabinet, and texts are kept 90 days after the pull request is closed, as a setting ([The page of one pull request and its run](run-page.md)).
- **Eleven reviews by agents looked at all of this the same day.** What they found and what was changed at once is in the [Review of 2026-12-30](review-2026-12-30.md).
- **What the review left open.** Decided on 2026-12-30. The wording is not accepted yet. Every number is a default that a person can change. In [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md), C19 to C32:
  - a review that failed for a reason that can pass is tried again, after ten minutes and after one hour more. A person can ask for a commit again, and one command asks for all that failed in an outage;
  - a release carries the flow before its own while tasks of it are under way;
  - the money of a task is counted from the reviewers that are on, 6 dollars with two, a big change gets what its parts need, up to 30, and a pull request has one more limit for a day;
  - a commit waits three quiet minutes before its review starts;
  - everything that waits has an end, and silence approves nothing;
  - one definition of a reviewer can work twice, on two models;
  - names of people are kept outside the journal, and a core that was replaced stops no run.
- In [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md), R27 to R37:
  - a new comment only for a new finding of the highest severity or for a result after a message without one, and a first line that says an AI wrote the message;
  - the answer "not a defect", from accounts that may write to the repository, and a label that skips a review;
  - a wrong value in the settings does not stop the review. A mistake that could open a closed path does;
  - other base branches by a list of patterns;
  - closed paths are set for the installation, a repository can only add some, and they hold for the tools and for all that the core hands to an agent;
  - keys are masked before a request;
  - more files count as "the check", and a second team needs a bigger measurement of the reviewer.
- In [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md), "A company turns the review on for its teams": which repositories are reviewed, which models are allowed, who pays, who may make a review weaker, and for which load it is built.

## Next

1. **Before the stage 1 code.** Rewrite FEAT-0: plow leaves it, sluice stays. ADRs 4, 10 and 14 go with it. One rule of ADR 14 remains in [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md): loam and sluice depend on nothing, vizzori may take either of them and needs neither, and there is no shared contracts package. FEAT-1 is rewritten; the owner reads it. Then one joint edit takes `submitReview` and `getReview` out of both features. The code of the review starts with step 1 of the [plan](review-plan.md) and does not wait for FEAT-0.
2. **The rest by stage.** The other ADRs, 3 to 15, 18, 19, 21 and 22, still describe the old design. Each is fixed when its stage comes. Each obligation in [obligations.yaml](../architecture/obligations.yaml) is rewritten together with the ADR it points to.
3. **Review's security rules** from section 5 of [Services we need](services-we-need.md) are now recorded in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), for each reviewer. We chose the place, and the owner can change it.
4. **The old vizzori code** (section 10, question 2 in [Services we need](services-we-need.md)). Deleted before step 1 of the [plan](review-plan.md), in a separate commit. The owner is asked once more right before it.
