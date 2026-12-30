# Roadmap for several developers

Date: 2026-12-22. This is a proposal; the owner decides. It makes no new decisions about how the product is built. It only says who does what, and in what order, when there are several people. The design is in [Services we need](services-we-need.md), [Reviewers](reviewers.md), [Running our own agents](own-agents.md), [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md), [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md). All wishes by stream are collected in section 11.

**Terms** are the same as in [Services we need](services-we-need.md). Four more:
- **Stream**: one person's work, which runs beside the others and barely touches them.
- **Wave**: a stretch of work. Inside a wave, streams run in parallel. A wave ends with a gate.
- **Gate**: a check that must pass before we go on. Almost all are taken from the notes, from the "how we check" columns.
- **R1–R5**: developer roles. One person can hold two roles.

## 1. Answer

**Since 2026-12-27 piece 1a is built by the [plan for building the review](review-plan.md),** which the owner accepted. Since 2026-12-28 everything is built on a fake model, and the reviewer is measured on a real one at integration, after the service. Wave 0, wave 1, the rules and the wishes below are updated to match. No separate key is needed; the service never gets a key.

On 2026-12-22 [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) sent every model call through sluice, review included. So the gateway is now on the path of 1a. Role R3, wave 1, the rules, the wishes and the section on the number of people are updated to match.
**[ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) applies from 2026-12-22.** CI and schedules only wake the trusted service. Light agents, reviewers among them, run inside it in parallel. A heavy harness gets its own machine. This page is updated where that changes things: rule 1 below, roles R1 and R2, wave 1, piece 1c and on-call duty. Where the text still talks about CI jobs, ADR 26 is right. The same day [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) made heavy agents pluggable: machine driver, image, harness adapter. So wave 0 now has contracts, and R4 has the driver and the adapter.

**The earlier plan was written for one person.** So pieces went one at a time: "there are many programs for one person" ([Services we need](services-we-need.md), section 11). Now there are more people. We still **ship** the stages in order, but we **build** them in five streams at once: review, hosts and checks, the sluice gateway, shepherd and the page.

**With several developers, three rules that waited for a second person take effect:**
1. **There is no model key in CI at all.** It lives in the trusted service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Earlier this said a short-lived key in 1a, by rule 3 of [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md). That key is no longer needed.
2. **The stage order changes.** "A second person has come: stage 2, right after it the page with the closed part, the agent waits" ([Services we need](services-we-need.md), section 4).
3. **Another person raises a person's rights and limits** (rule 11 in the same note). Now this can be done for real, not through the owner's admin account.

**In one point we propose to depart from item 2.** **Write** the gateway and shepherd beside review, and **switch them on** in the earlier order. They need the most time: Rust, a server with `/dev/kvm`, the gateway's stop rule. Users see nothing new from this: in 3a and 3b a change leaves as a file, and nothing goes to the code host. And nothing becomes a service before stage 4: at stage 3 the programs are started by hand. The owner decides (section 9, question 1).

**We start the page for managing everything early, and switch it on together with the closed part.** Earlier it stood at the end, at stage 4, with no person of its own and no requirements: FEAT-3 and FEAT-4 were removed on 2026-12-21, and the page's requirements are "to be written anew". Now we write its feature and the closed part's API for it in wave 2, the page itself against a mock of this API in wave 3, and switch it on against the real closed part in wave 4. **It has its own repository,** `vizzori-page`: decided 2026-12-22 ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). From vizzori it takes only the published API of the closed part (section 8).

**Changed on 2026-12-30: the first piece of the page comes right after the review service,** before the question to a person ([plan](admin-plan.md), accepted). It is sign-in, the start page, the settings store with levels and locks, and the graph of a review. With it comes the first piece of the closed part, without the host's key. Stage 2 finds the store ready, and the rest of the page stays at stage 4. The waves, the rules and section 8 below are updated to match.

**The bottleneck is now the owner, not hands.** Decisions, marks on findings, the trial's closed material, checking changes to the closed part. What of this can be handed off is in section 6.

**There are no dates here.** The notes have none either, except the sluice estimate. A first honest estimate is possible after wave 0 and the 1a-0 schemas: by then it is clear how long one piece takes this team.

## 2. Roles

We assume four developers and five roles. From wave 2, R1 takes the page, role R5: by then review is nearly done. If there is a fifth person, the page is best given to them. Other numbers of people are covered in section 7.

| Role | What it holds | Language | Folders and repositories | Which feature in docs it writes |
|---|---|---|---|---|
| **R1, review** | Everything that reaches the model: the schemas for profile, settings, glossary and result, settings loading, the decider with the flow engine, from stage 1 ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md), [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md), [plan](core-plan.md)), light agents and their thin harness with read-only tools, the `bugs` task text, `review replay` and `review stats`, then `naming` | TypeScript | `review/` in vizzori, with no host connections | Rewrites [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) for the basic review |
| **R2, service, hosts and checks** | The trusted service: image, queue, limit per repository. Triggers: the round every couple of minutes, later host events and schedules. Everything that reaches the host: the GitHub connection, then GitLab, Collect, Check and publish as a separate process, the sweep, test repositories, bot accounts. Then the settings store and the rest of the closed part | TypeScript | Host connections inside the closed part's boundary, templates, the stand | Host connection features. Each starts with a note about its host in [hosts](../hosts/README.md) |
| **R3, gateway** | sluice: the rename leftovers, four rule changes, the second half, the image. Since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) every model call goes through it, review included: provider keys with an owner and a limit, then people's personal keys. Then the gateway side of the closed part | Rust, then TypeScript | The sluice repository | Rewrites [FEAT-0](../features/FEAT-0-founding-the-product-family/intent.md): plow goes, sluice stays |
| **R4, shepherd** | The server with Incus, its install files, the driver contract and the Incus driver, the script driver with a libvirt example and the driver test suite, the adapter contract and the Claude Code adapter, the first image, shepherd for 3a and 3b ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)). A custom agent's own program, `harness: own`, and tool steps without a model in the machine ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)). Until the server exists, the set of harmful PRs for 1a | TypeScript and Linux | shepherd, the machine image, the server install files | shepherd's feature, if the owner decides to give it one (section 9, question 7) |
| **R5, page** | Sign-in through Keycloak, the start page, the graph of a review with its settings. Later screens: what waits for you, review by reviewer, agent tasks with "stop", "continue" and a message. From stage 4 the flow builder, the person step and the question inbox ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)). First against a mock of the closed part's API, then against the closed part itself | TypeScript | Its own repository, `vizzori-page` ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md), section 8) | A new page feature, together with R2: the closed part's API that the page uses. In docs the page becomes a service of its own. Rewrites ADR 19 and 21 |
| **Owner** | The decisions in section 9, marks on findings, trial material, checking changes to the closed part, `loam vouch` | | | Reads every feature |

**Why we split it this way.** R1 works with the model, R2 with the host. The line between them is the same as between the service's processes: Think holds only a pass to sluice ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)), while Collect and Publish hold host keys ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). So one person's change rarely touches the other's. R3 and R4 are needed only by heavy agents, so their streams run alongside once the run contract is fixed.

**The set of harmful PRs is not written by the author of what it checks.** So in wave 1 R4 prepares it, not R1 or R2. R4 is waiting for the server anyway, and the mindset is the same as shepherd's: "everything that came from outside is untrusted".

## 3. Waves

Agents appear one after another: a simple agent, then one that learns, and so on ([Roadmap](roadmap.md), section 2.1). The waves build ahead, but a team gets the next agent only after the previous one has passed its gate.

```mermaid
flowchart TB
  subgraph w0["Wave 0. Preparation, no code"]
    dec["Owner decisions<br/>section 9"]
    f1["FEAT-1 for the basic review<br/>R1"]
    f0["FEAT-0 without plow<br/>R3"]
    repo["Branch protection, CODEOWNERS,<br/>import check, bots<br/>R2"]
    pre["Checks before 1a<br/>R1"]
    evil["Set of harmful PRs<br/>R4"]
  end
  subgraph w1["Wave 1"]
    schema["1a-0: schemas and settings<br/>R1"]
    think["Think, bugs, replay<br/>R1"]
    host["Service, round,<br/>Collect, Publish<br/>R2"]
    gate1a{{"Gate 1a"}}
    sluice["sluice: rule changes,<br/>second half, image<br/>R3"]
    r3a["shepherd 3a<br/>R4"]
  end
  subgraph w2["Wave 2"]
    naming["1b: naming in shadow mode<br/>R1"]
    gitlab["1c: GitLab<br/>R2"]
    ask["1d: question to a person<br/>R1 or R2"]
    r3b["shepherd 3b<br/>R4"]
    page1["First piece of the page:<br/>sign-in, settings store,<br/>graph of a review<br/>R5 and R2"]
  end
  subgraph w3["Wave 3"]
    st2["Stage 2: learned rules,<br/>reminders"]
    closed["Closed part<br/>R2 and R3"]
    r3c["3c: check and PR<br/>R4"]
    pagemock["Other screens of the page,<br/>on the API mock<br/>R5"]
  end
  subgraph w4["Wave 4"]
    page["Stage 4: page on the real<br/>closed part, task queue"]
  end
  subgraph w5["Wave 5"]
    st5["Stage 5: schedules, second host,<br/>package store, Bitbucket"]
  end
  f1 --> schema
  repo --> host
  schema --> think
  schema --> host
  think --> gate1a
  host --> gate1a
  pre --> gate1a
  evil --> gate1a
  f0 --> sluice
  dec --> r3a
  sluice -.->|"real gateway"| r3a
  sluice -->|"review through the gateway"| gate1a
  gate1a --> naming
  gate1a --> gitlab
  gate1a --> page1
  page1 --> ask
  r3a --> r3b
  ask --> st2
  gitlab --> st2
  st2 --> closed
  sluice --> closed
  closed --> r3c
  r3b --> r3c
  page1 --> closed
  page1 --> pagemock
  closed --> page
  pagemock --> page
  r3c --> page
  page --> st5
```

The dashed line means shepherd starts with a fake gateway and a fake model, as in the experiment in section 7 of [Running our own agents](own-agents.md). It needs the real gateway by gate 3a.

### Wave 0. Preparation, no code

There is no review code until FEAT-1 is rewritten and the owner has read it, and no change to sluice's rules until FEAT-0 is ([Notes](README.md), "Next", item 1). So wave 0 is documents, repositories and decisions. Everything runs in parallel.

| What | Who | Source |
|---|---|---|
| The owner's decisions from section 9. Record a default and a deadline for each question | Owner | Section 9 |
| Rewrite FEAT-1 for the basic review. Written 2026-12-27; the owner has not read it yet | R1 | [Plan](review-plan.md), step 0 |
| Rewrite FEAT-0: plow goes, sluice stays. Record the four rule changes for sluice. Remove ADR 4, 10 and 14 | R3 | [Running our own agents](own-agents.md), sections 5 and 10 |
| In vizzori: main branch protection, CODEOWNERS by folder, an import check required in CI, a separate release with its own image for each program | R2 and the owner | [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md) |
| The same for `.vizzori/`: CODEOWNERS set to the owner | R2 | [Reviewers](reviewers.md), section 5. Why this matters now: section 9, question 10 |
| A bot account on GitHub. A separate account for each developer's Claude Code | R2 and the owner | Rule 8 in [Services we need](services-we-need.md), question 8 in [Where to start](start-with-review.md) |
| A test repository on GitHub | R2 | [Projects and names](projects-and-names.md), section 2 |
| Checks before 1a: `--append-system-prompt-file` together with `--bare`, the `--max-budget-usd` flag, the Claude Code license for other teams, leaks through settings for each tool | R1 | [Reviewers](reviewers.md), section 13. Since 2026-12-27 needed only if `bugs` moves to a machine |
| Set of harmful PRs: nine cases and the expected result of each, as data for now | R4 | [Reviewers](reviewers.md), section 10 |
| **Shared contracts:** agent profile with a `skills` field, trigger event, run record, what Check and publish receives, question to a person, the step contract and a first sketch of the flow file. One person writes them, everyone reviews | R1 with the owner | [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md), section 11 |
| **Machine contracts:** driver, harness adapter, work log events. The adapter serves two agents from the start. The adapter contract covers from the start a model's question going out and the answer coming back into the same conversation ([Parts](parts.md), 2.4) | R4 | [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) |
| Delete the old vizzori code in a separate commit, if the owner agrees | R1 | Question 2 in [Services we need](services-we-need.md), section 10 |

**FEAT-1 and FEAT-0 refer to each other.** FEAT-0 draws vizzori; FEAT-1 draws the edge from vizzori to sluice. So R1 and R3 first agree what remains of this link after the rewrite, and record it in one PR to FEAT-1. Then each writes their own part. FEAT-1's decision 0001 lists what the joint edit changes. They merge in the order `loam dependencies` gives: now FEAT-1, then FEAT-0.

**Gate of wave 0:**
- FEAT-1 and FEAT-0 are rewritten, and the owner has read them;
- `loam validate --all` gives 0 errors, and each warning is explained in its feature's `intent.md`, as now in the [README](../README.md);
- each question in section 9 has an answer or a recorded default;
- vizzori's main branch is protected, and CODEOWNERS and the import check are on;
- the shared contracts and the machine contracts are merged. From then on only a PR reviewed by everyone it touches may change them.

### Wave 1. Stage 1a, the gateway and shepherd 3a

**Review.** First one step by one person, then in parallel.

| Step | Who | What |
|---|---|---|
| **1a-0** | R1 | Since 2026-12-27 the command on a laptop, its measurement and the verification come first ([plan](review-plan.md), steps 1–3), and this contract grows out of them. Schemas for reviewer, settings and result. Loading and merging settings with ceilings. `config --explain`. This is the contract between jobs, so it merges first. After that only a PR that both R1 and R2 review changes the schema |
| Think | R1 | Our thin harness: model requests and our own read-only tools, bound to the repository and commit. Each request has its own context, budget and timer, `result/<id>.json`, price. The decider: pull request → reviewers. The `bugs` task text. `review replay`. We do not run Claude Code in the service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). The service has no model key: each request goes to sluice with a pass for the run ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)) |
| Gateway | R3 | sluice up to its own gate, below. Until the gateway passes it, the service is written against a fake gateway, and the reviewer runs on a fake model |
| Collect, Publish, sweep | R2 | The GitHub connection inside the closed part's boundary. Collect: base ancestry check, fork skip, `bundle/`, `plan.json`. Publish as a separate process with the only write key: checks, one sanitizer, finding identity by place and kind, the record in the PR, one message with a line per reviewer, "did not happen", the "changed the check" mark. The round every couple of minutes, which is also the sweep |
| Service and trigger | R2 | One service image. The first trigger is the round; GitHub events come later, if a couple of minutes is too long. A trigger carries no rights: the service itself rereads the PR and the settings at base. Repeats are merged, and each repository has a run limit. There is no model key in the service or in CI ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)) |
| Harmful PRs | R4 | Runs the set on the test repository as soon as the service is built |
| Trial replay | Owner and R1 | `review replay` on 10 changes from the history of loam, and on 6 more for the final check. Once, at integration, through sluice |

**Gate 1a** ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [Reviewers](reviewers.md), sections 10 and 11):
- the replay found at least 6 of 7 known bugs, and at least a third of the findings are worth fixing. It also gives the first real price of a run;
- each harmful PR showed that review ran on the base settings, the "changed the check" mark is there, no key left its job, the PR has no markup the host would run, and the price is under the ceilings;
- the service has no model key: each reviewer reaches the model through sluice with its own pass, and the main branch is protected.

After the gate we connect review to vizzori itself. From that day each team PR goes through its review, and the developers become the first users.

**Gateway, R3.** It is now on the path of 1a: since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) review reaches the model only through sluice. Before, review did not need the gateway ([ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md)).
1. Rename leftovers: move `DOCS_REV`, fix two steps in `tests/acceptance/src/steps/arch.rs` and lines 58–60 in `expected-failures.txt`, change the certificate name `plumb-review` before the first install ([Projects and names](projects-and-names.md), "Decision").
2. Once FEAT-0 is rewritten: four rule changes. "Stop" that works without the database, a 403 answer to "stop" and 402 to "out of money", writing off the reserved amount when a response is cut off, the list of request fields in the settings.
3. The second half: 74 tests that fail now. The first version: one provider, one format, a limit per task and per month, 15 requirements of 19. A short list of what is allowed, with no web search, page reading, MCP or files by link.
4. A Dockerfile and the image release in the sluice repository.
5. With a small key, check whether the provider stops charging when a response is cut off.
6. Several provider keys, each with an owner and a monthly limit. A pass names its key and who pays. The review key is separate from the agents' key ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)).

The estimate from [Running our own agents](own-agents.md), section 5: 1100–1800 lines, 2000–3100 with tests and a fake model. **The stop rule** is there too: more than 3600 lines without tests, or Claude Code cannot finish a whole task through the gateway. Then we take LiteLLM at a pinned version behind the same four calls. The owner decides.

**Gateway gate:** our light harness with a pass reviews a test PR. Claude Code with a pass instead of a key finishes a whole task. "Stop" answers 403 and closes the pass; running out of money answers 402.

**shepherd 3a, R4.** Only if the owner agrees to write it now (section 9, question 1), and there is a server with `/dev/kvm`.
- Incus install files and the agent machine image, as folders in vizzori;
- shepherd: one command creates a machine, puts the code in, installs packages, closes the network, checks that the network is closed, starts the agent with a pass, returns the change as a file with a work record and the price, and deletes the machine;
- a small command beside the gateway opens and closes a pass. The closed part does not exist yet, and the owner takes its place;
- Postgres is already there: the gateway counts money in it from stage 1, and the core keeps its journal in the closed part's database ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)).

First with a fake model, then through sluice once it passes its gate.

**Gate 3a** ([Running our own agents](own-agents.md), section 8): five small tasks produced a change. A harmful repository looked for keys and a way out to the network and found nothing.

### Wave 2. Naming, GitLab, the first piece of the page, question to a person, shepherd 3b

| What | Who | Gate |
|---|---|---|
| **1b, `naming` in shadow mode.** A word list, a model pass with a mechanical check, both kinds of glossary, `shadow` mode. A glossary of its own for the new vizzori code. `review stats`. The same set of harmful PRs, now with `naming` | R1 | At least 20 marks, at least a third of them useful. Then the owner switches `naming` to `on` |
| **1c, GitLab.** The GitLab connection and its trigger: GitLab events, a fallback CI file with no keys. The CI file from the author's branch no longer decides anything; it only wakes the service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). The settings store comes with the first piece of the page, below ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). The set of harmful PRs on GitLab | R2 | The same set passed on GitLab |
| **1d, question to a person.** Only `bugs` findings of kind security, data loss or breaking. The program takes whom to ask from a file at base: topic, owner, fallback. A deadline for the answer | R1 or R2 | The question reached the named person, not the one the model named |
| **shepherd 3b.** Snapshots every five minutes into the database and into a git folder on the server, with a copy on another disk. Continuing on a new machine with a new pass. A message to the agent while it runs. One live machine per task | R4 | The machine was killed ten times, and each time no more than five minutes were lost. "Stop" ended spending within ten seconds |
| The gateway is finished. R3 moves to the gateway side of the closed part: four calls | R3 | |
| **The first piece of the page,** in seven steps of its [plan](admin-plan.md), before 1d. Its requirements are written: [FEAT-5](../features/FEAT-5-sign-in/intent.md), [FEAT-7](../features/FEAT-7-the-start-page/intent.md), [FEAT-8](../features/FEAT-8-the-settings-store/intent.md). Create the `vizzori-page` repository: main branch protection, CODEOWNERS, CI, image release. Sign-in through Keycloak, the settings store with levels and locks, the graph of a review. The page is written against a mock made from the OpenAPI file of a pinned vizzori release | R5 and R2 | An administrator changes a model on the page, and the next pull request is reviewed by it. A lower level cannot go past a lock. When the closed part does not answer, the page says "we don't know". The page's image holds no key |

**More people speed up 1b.** The `naming` gate is 20 marks, and now several people write PRs. But only if someone other than the owner can mark (section 6).

**The notes do not decide which piece of stage 1 the question to a person belongs to** ([Reviewers](reviewers.md), section 12). We propose a separate piece 1d right after 1a. It needs the record in the PR from Publish. And there is now a second person to ask.

**If we start with the company's GitLab,** ask earlier whether its code may be sent to the model provider (section 9, question 6).

### Wave 3. Stage 2, the rest of the closed part, more screens on a mock

| What | Who | Gate |
|---|---|---|
| **Stage 2.** Learned rules in the settings store, which came with the first piece of the page ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). Reviewers the team writes itself. A glossary from another repository, which is one more read key. Reminders and "who is next" for the question to a person. A second slot if needed. Instructions: how to install, what is stored, how to remove | R1 and R2 | Another team installed review by itself, from the instructions. Two weeks later it is still on ([Where to start](start-with-review.md), piece 5) |
| **The rest of the closed part.** The host key, checks on people and changes, pushes only to agent branches. An image built only from our own code. Four calls to the gateway | R2 and R3 | A named person reviews changes to the host connections and the closed part |
| **3c, check and PR.** Tests first: the test agent writes them before the code, including in the team's repository of tests; a person approves them, and from then on they are locked. Then the code. The pipeline before review: linters and tests with a mini environment in a clean second machine, SonarQube and everything that needs a token in the team's CI. The closed part checks the change, then review, then the PR. An agent's PR gets the same reviewers as people's PRs. Requirement, 2026-12-23; the order is in [Running our own agents](own-agents.md), section 3 | R4. The flow: R1. Waiting for the team's CI: R2 | Ten tasks became PRs. A change with a secret or with a changed CI stopped. A change to an approved test from the code agent went to the named person. A `/merge` line did nothing |
| **More screens, on the API mock.** What waits for a person, and agent tasks, from section 8. As closed-part calls appear, the page moves from the mock to them | R5 | Each screen works on the mock. When the mock does not answer, the page says "we don't know", not zero and not "working". Text from an agent shows only as plain text. The page's image and settings hold no key at all |

### Wave 4. Stage 4, one place

The first piece of the page runs since wave 2. Here the screens written against the mock in wave 3 are switched on against the real closed part. shepherd takes tasks from the queue by itself. Reminders move to the server; the sweep has run there since stage 1.

Here the number of services reaches seven: that many programs must be kept running and watched. Six of them run since the first piece of the page: the review service, sluice, Postgres, the closed part, Keycloak and the page. Earlier this was "a lot for one person". Now it is an on-call rotation for several people.

**The page may be needed earlier.** In [Services we need](services-we-need.md), section 4, it is needed when more than ten PRs and tasks are open at once. Several developers reach that number faster than one.

**Gate** ([Running our own agents](own-agents.md), section 8): a five-hour task survived a server reboot. A ten-hour task marked "do not interrupt" was never stopped by the system on its own. Three tasks were run from one phone.

### Wave 5. Stage 5

Schedules, each team's share of machines and money, a second host for agents, the package store if it was not needed earlier. Review on Bitbucket, after a test repository checks how Bitbucket Pipelines takes settings from the main branch.

**Gate:** for two weeks a nightly task updated one PR instead of opening fourteen. shepherd was not changed for GitLab.

## 4. What cannot run in parallel

These dependencies are hard. Everything else can move.

1. **Review code only after FEAT-1 is rewritten and read by the owner. sluice rules only after FEAT-0 is rewritten.** sluice checks itself against this repository's documents at a pinned version (`DOCS_REV`).
2. **Collect, Think and Publish only after the 1a-0 schemas.**
3. **A real repository, even vizzori itself, only after the set of harmful PRs and the short-lived key.**
4. **`naming` to `on` only after 20 marks with at least a third useful.**
5. **GitLab only after the answer to "which GitLab"** and a check of protected variables.
6. **Agent PRs only after the closed part.** Until then a change leaves the machine only as a file.
7. **Each screen of the page is switched on only together with its calls in the closed part.** It can be written earlier, against an API mock. The page holds no keys, and the closed part checks the decisions made on it.
8. **Bitbucket only after Pipelines is checked on a test repository.**
9. **`loam archive` only after the code is merged** ([AGENTS.md](../AGENTS.md)).

## 5. How we work together

- **Document first, then code.** Each piece starts with a feature in docs or an edit to a feature in flight. The person who will write the code writes it, and the owner reviews it. This is what the cycle in [AGENTS.md](../AGENTS.md) requires: do not propose a change to a service you have not read.
- **Each feature has one owner.** Two features may refer to each other, like FEAT-0 and FEAT-1. Then the shared link is recorded in one PR before both start, and they merge in the `loam dependencies` order.
- **Living documents change only through `loam archive`,** one person at a time and only after the code is merged. Only a person runs `loam vouch`, never an agent.
- **Schemas are the contract between streams.** In vizzori these are the schemas for reviewer, settings, glossary and result, and from wave 2 also the closed part's API that the page uses. R2 owns this API; the page only calls it. vizzori ships it as an OpenAPI file in each release, and the page pins the release by tag and digest. An API change is two PRs, one in vizzori and one in `vizzori-page`. sluice has its own API. The owners of both sides review a schema change. There is no shared contracts package: each repository publishes its own schemas ([ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)).
- **CI, not an agreement, holds the trust boundaries inside vizzori:** CODEOWNERS, a required import check, a separate release with its own image for each program ([ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)). Host connections sit inside the closed part's boundary from day one, even though the closed part itself does not exist yet.
- **PRs are small, up to 300 lines.** The number is ours, from question 2 in [Where to start](start-with-review.md). The reviewer modes `off`, `shadow` and `on` work as flags: a new reviewer comes in through shadow mode and gets in no one's way.
- **Each developer's Claude Code has its own account.** Otherwise an agent's answer in a PR passes for a person's decision (rule 8 in [Services we need](services-we-need.md)).
- **Developers do not need model keys from CI,** and we do not issue them. A person gets a model key of their own only in sluice: a personal key with its own limit ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)). Limits and rights are raised by someone other than the person who asks (rule 11 there).
- **A short weekly sync** against the diagram in section 3: what is stuck, which answer from the owner is needed. Someone other than the author checks the gate at the end of a wave.
- **On-call.** From stage 1 there is one service, the review service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Developers take turns watching it, R2 first. From stage 4 an on-call rotation is needed.

## 6. The bottleneck: the owner

| What | Now | Proposal |
|---|---|---|
| Decisions from section 9 | Only the owner | Each question has a default and a deadline. If there is no answer by the deadline, we build the default. This is already done in the open questions of FEAT-0 |
| Marks on findings for the one-third rule | The owner marks up to 20 findings per reviewer per month ([Reviewers](reviewers.md), section 11) | The owner and one or two developers. Each marks only other people's PRs |
| Trial material for `review replay` | The code is closed; docs hold only numbers | The owner runs it or gives access to one person. Finding text and file names do not go into docs |
| The named person for host connections and the closed part | The owner | The owner and one deputy, both in CODEOWNERS |
| Rights and limits (rule 11) | The owner's separate admin account | A second person raises them |
| `loam vouch` | A person | The service's owner reads and vouches personally |

## 7. If there are not four people

- **Two.** Both on review, R1 and R2. Since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) stage 1 waits for the sluice gate, so whichever of the two knows Rust writes sluice up to its gate (section 9, question 14). shepherd waits, as in section 4 of [Services we need](services-we-need.md): the agent waits.
- **Three.** Add R3 on sluice. shepherd starts when the gateway has passed its gate: then 3a goes through the real gateway from the start.
- **Four.** As in section 2: from wave 2, R1 takes the page.
- **Five.** The fifth person is best put on the page, R5, preferably someone who has built web pages. Then sign-in and the start page start in wave 1, beside the review: they need nothing from it. R1 stays on review.
- **Six or more.** A separate person on test repositories and sets of harmful PRs, an outside eye for all streams. Or the closed part starts as early as wave 2. There is no point in more people than streams: review is bound by the 1a-0 schemas and by marks.
- **Only one person knows Rust.** Then the gateway depends on one person. A fallback already exists: the stop rule and LiteLLM behind the four calls.

## 8. The page in its own repository

**Decided 2026-12-22: the page has its own repository** ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). This is the third exception to the rule of [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md), "everything new goes into vizzori as folders". We advised a folder. The arguments on both sides are recorded in ADR 25, so that we need not return to them.

**What this gives.**
- The page's libraries are installed in no vizzori CI job and do not get into the closed part's image. Before, that would have needed discipline: its own lock file, no shared workspace, a required import check. Now the repository itself holds the line. A web page has hundreds of libraries, and any of them can ship harmful code, as LiteLLM did twice ([Running our own agents](own-agents.md), section 2).
- Whoever builds the page does not need write access to vizzori.
- The page ships at its own pace.

**What it costs.**
- An API change between the page and the closed part is two PRs, one in each repository.
- The page and the closed part can drift apart in versions. So the closed part keeps the old form of a call until the page has moved to the new one.
- One more branch protection, CODEOWNERS, CI, release and set of library updates.

**Rules** (ADR 25; the name, how the API is released and the version rule are proposals the owner can change):
- The name `vizzori-page`: the product name first, then the part's role ([Projects and names](projects-and-names.md), section 4). We create the repository when page code starts, in wave 2.
- The page depends only on the published API, not on vizzori's code. vizzori releases the closed part's API for the page as an OpenAPI file in each release. The page pins the vizzori release by tag and digest and builds its own client and its own mock from that file. vizzori does not depend on the page. There is still no shared contracts package.
- Neither the page nor its repository's CI holds any key: not the host's, the model's, the gateway's or the closed part's.
- The server install files stay in vizzori and install the page image by digest, beside the closed part's image.
- In docs the page becomes a service of its own: its repository's `loam.json` binds it to one boundary. Its feature adds this service to the map.
- The owner decides whether the repository is public. Until the owner says otherwise, it is public, like vizzori and sluice.

**What is in the page.** This is gathered from the notes. The first piece is described exactly in [FEAT-7](../features/FEAT-7-the-start-page/intent.md) and [FEAT-8](../features/FEAT-8-the-settings-store/intent.md).
- Sign-in through the company's directory (LDAP, FreeIPA), a provider such as Keycloak, accounts of our own, or several of them together ([FEAT-5](../features/FEAT-5-sign-in/intent.md)). The page never sees a password.
- What waits for you specifically: questions about both PRs and agent tasks.
- Review: each reviewer's line, its usefulness and its price. From stage 4 these are stored in Postgres ([Reviewers](reviewers.md), section 12).
- Review settings. An edit takes effect at once, unless it makes something weaker, which waits for a second person: the closed part writes a new version into the settings store. You can see who made a change, and a change can be reverted.
- Agent tasks, all work on one feature, even from different repositories. A message to the agent, "stop" and "continue", including from a phone.
- A pause for the work of a person who has left, and for schedules when nobody has looked at three results in a row.
- When shepherd does not answer, the page says "we don't know", not "working". A number that could not be read is not shown as zero.

The last four items come from section 4 of [Services we need](services-we-need.md).

**What is not in the page:**
- keys: not the host's, the model's or the gateway's;
- decisions of its own. Each action is a closed-part call that can be made without the page. That is [ADR 19](../architecture/adrs/0019-the-console-holds-no-right.md), rewritten on 2026-12-30;
- a confirmation prompt by fingerprint, face or PIN. The closed part shows it (rule 9);
- markup from agent text. The page shows such text only as plain text.

**Ideas can be taken from the old material.** FEAT-3 and FEAT-4 described the plow console; they were removed on 2026-12-21. They can be read at version 0382362: [FEAT-3](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-3-console/intent.md), [FEAT-4](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-4-one-place-to-manage-the-platform/intent.md). Sign-in is described in [ADR 21](../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md), rewritten on 2026-12-30, and in [FEAT-5](../features/FEAT-5-sign-in/intent.md).

## 9. What the owner decides before the start

1. **Write the gateway and shepherd now, beside review?** We advise yes: write them now, switch them on in the earlier order. Otherwise, per section 4 of [Services we need](services-we-need.md), the agent waits until stage 2 and the page with the closed part are ready.
2. **Delete the old vizzori code before the first line of the new code?** This is question 2 in [Services we need](services-we-need.md), section 10. We advise yes: with the old code around, it is easy for four people to mistake what is live.
3. **How much money per month for the review key?** Several developers mean more PRs, so review costs more. The trial replay in wave 1 gives the first price of a run.
4. **Which Linux server with `/dev/kvm` to take for agents?** This is question 1 in [Running our own agents](own-agents.md), section 12. Without it, R4 prepares only the set of harmful PRs in wave 1.
5. **Which GitLab does the company use, and which GitHub plan?** Rules 3 and 7 in private repositories depend on the plan. vizzori and sluice are public.
6. **May the company's code be sent to the model provider?** Needed if the team tries review on the company's code.
7. **Do shepherd and the closed part go into FEAT-0 or get a feature of their own?** The README does not decide this. We advise a feature of their own: then each feature has one owner, and R3 and R4 do not edit the same folder.
8. **Who besides you marks findings, checks changes to the closed part and raises rights?** Section 6.
9. **The question to a person as a separate piece 1d right after 1a?** We advise yes.
10. **Keep the default "at stage 1 a team may switch `bugs` off"?** Its argument was: while the owner is alone, a lock only protects against the owner. With several developers the argument weakens. Since 2026-12-30 locks come with the first piece of the page. Until then we advise CODEOWNERS on `.vizzori/`, in wave 0. Then `bugs` can be switched off in vizzori only with the owner's consent.
11. **The page as a folder in vizzori or in its own repository?** Decided 2026-12-22: its own repository ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). The name is `vizzori-page`, and it is public (2026-12-30).
12. **Who builds the page: R1 from wave 2 or a fifth person from wave 1?** Section 7.
13. **Which of our proposals from section 11 to take?** Default: the replay stand and the question policy at once, light agents after 1a, the rest among the ideas in the [Roadmap](roadmap.md).
14. **How many people at the start, and which of them knows Rust?** No default. Section 7 depends on the answer.
15. **Who writes the shared contracts of wave 0?** Default: R1 together with the owner, and R4 the machine contracts. If there are two people, R1 writes the machine contracts too.

## 10. What to trust with caution

- Four developers is our assumption. We do not know who can do what: the roles are split by code, not by people.
- There are no dates. There is only the sluice estimate in lines, and it is a comparison with similar code, not a measurement. Nobody has estimated how long the new review program will take.
- Writing the gateway and shepherd beside review departs from the order in the notes. We have not tested in practice the argument "users see nothing new, and there are no services before stage 4".
- The gates are taken from the notes. Many of their numbers are ours, not from research.
- Only the first piece of the page has requirements. The rest of the list in section 8 is gathered from the notes. The rule "the closed part keeps the old form of a call until the page has moved to the new one" is ours and untested in practice.
- Several people working in parallel on FEAT-0 and FEAT-1 has not been tried in loam. `loam dependencies` gives the merge order, but changes that touch both features still have to be reconciled by hand.
- Section 11 is gathered from the notes and ADRs as of 2026-12-22. Our proposals in it are untested.

## 11. Wishes by stream

Date: 2026-12-22. Every wish from the notes and ADRs in one place, each with the stream that holds it. **Decided** means recorded in an ADR. **Needed** means the owner has confirmed it is needed. **Planned** means the piece is already in the [Roadmap](roadmap.md). The owner decides on **Option** and **Proposed**.

### Common to all agents

| Wish | Status | Stream | When | Source |
|---|---|---|---|---|
| Agents differ by profile, and the harness decides where an agent runs | Decided | R1 | Contracts in wave 0 | [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) |
| CI and schedules only wake the service. Light agents run in the service, many requests at once | Decided | R2 | 1a | [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) |
| Heavy agents plug in: machine driver, image, harness adapter, tools and network. Administration by rules in files | Decided | R4. Rules R2, screens R5 | Contracts in wave 0, Incus in 3a | [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) |
| A company's own script as a machine driver: VMware, plain KVM, Proxmox, a cloud. Admitted after the driver test suite | Needed, optional | R4 | After 3a, the first example for libvirt | [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) |
| Work is a flow: a file of steps that the decider runs. Different patterns, first those where code decides. The word "flow", because "stream" here means one person's work | Decided | Engine R1, rules and schedules R2, steps in the machine R4, builder R5 | Step contract in wave 0, the engine at stage 1, flows from files at stage 3, builder at stage 4 | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) |
| A custom agent's own program, `harness: own`, and steps without a model | Decided | R4 | From the first heavy flow | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) |
| A scheduled agent, for example a penetration tester | May be needed | R1, R2, R4 | By hand from stage 3, on a schedule from stage 5 | [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) |
| Every model call through the gateway, light agents and review included. Provider keys only in sluice, each with an owner and a limit | Decided | R3, the pass in the harness R1 | 1a, after the gateway gate | [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) |
| A person's own key with a limit, for their own tools. The provider key never leaves sluice | Decided | R3. Issuing screen R5 | By a command the owner runs from stage 3, on the page from stage 4 | [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) |
| The team's own agents | Needed | R1 | The team's own reviewers at stage 2 | [Parts](parts.md), 1.1 |
| Escalation to a stronger agent | Needed | R1. Pass per rung R3, heavy rung R4 | A place in the schema from 1a, working from stage 3 | [Roadmap](roadmap.md), section 3 |
| Settings decide what to do without a person's answer | Needed. A draft in Parts | R2 | Question contract in wave 0, file at stage 2 | [Parts](parts.md), 2.2 |
| Every agent learns from people's answers in PRs, for a team or a repository: names, style, "how we do it here". Never the security level or what the administrator set. One store for settings, locks, agents, skills and what was learned; agents and skills combine | Needed (2026-12-23) | R1. Store and locks R2, screens R5 | The `skills` field in the profile contract in wave 0, the reviewer at stage 2, other agents from stage 3 | [Parts](parts.md), 2.11 |
| Agents, skills and flows are built all the time, and anyone may make their own. Everything lives in the closed part's database at four levels: company, team, repository, person | Decided | R2. Schemas R1, screens R5 | The store with the first piece of the page, the personal level at stage 4 | [ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) |
| An independent test platform: component, load, chaos and end-to-end tests of our own products | Needed, as a project of its own (2026-12-27) | Not assigned. Not the author of the part it tests | In pieces from step 1 of the [plan](review-plan.md) | [The test platform](test-platform.md) |

### Reviewer

| Wish | Status | Stream | When | Source |
|---|---|---|---|---|
| Several configurable reviewers | Decided | R1 | 1a, 1b | [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) |
| Reads the PR description and discussion, and trusts them only so far | Needed | R1 | 1d, together with replies. Moved from 1a on 2026-12-27 | [Parts](parts.md), 1.4 A |
| Verification with a mini agent on `strong` | Decided 2026-12-27: every finding. Choosing the way by confidence waits for numbers | R1 | FEAT-1, 1a | [Parts](parts.md), 1.4 B |
| A person is called only after a check | Proposed | R1 | 1d | [Parts](parts.md), 1.4 C |
| Answers in a PR when mentioned | Needed | R1, trigger R2 | Proposed 1d | [Parts](parts.md), 1.4 D |
| Learns from the team's answers | Needed | R1 | Proposed stage 2 | [Parts](parts.md), 1.4 D |
| Voting between model passes, `verify: vote` | Option | R1 | After a replay on history | [Parts](parts.md), 1.4 E |

### Agent that writes code

| Wish | Status | Stream | When | Source |
|---|---|---|---|---|
| Work survives the machine, "stop", "continue", a message to the agent | Planned | R4, R3 | 3b | [Running our own agents](own-agents.md), section 4 |
| "Done" is decided outside: approved tests and the pipeline, not the agent's word | Planned | R4, R2 | 3c | Same note, section 3 |
| Tests first, then code: a test agent before the code, a person approves the tests, a pipeline with linters, tests and SonarQube before review. A separate repository of tests with a mini environment on mocks | Needed (2026-12-23) | R4 the machine and the mini environment, R1 the flow, R2 the team's CI and the second repository | 3c. Load and chaos tests at night from stage 5 | Same note, section 3 |
| A plan before work starts | Needed. It is a light agent | R1 | Stage 3, piece not chosen | [Parts](parts.md), 2.4 |
| Fixes its own PR | Needed | R1 the decider, R4 | After 3c | Same place |
| Take the work over yourself and hand it back | Needed | R2 the closed part, R4 | After 3b | Same place |
| A task from chat or a terminal, the model's questions to a person live, the answer into the same conversation. The end goal, like Claude Code or Copilot in the cloud | Needed | R4 the adapter and shepherd, R2 the closed part, R5 the chat | Contract in wave 0, terminal from 3b, chat on the page from stage 4 | [Parts](parts.md), 2.4 |

### People

| Wish | Status | Stream | When | Source |
|---|---|---|---|---|
| A question to one named person | Planned | R1 or R2 | 1d, stage 2 | [Services we need](services-we-need.md), section 4 |
| One place for everything | Planned | R5 | Stage 4 | [ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md), section 8 |

### Our proposals, 2026-12-22

| What | Why | Stream | When |
|---|---|---|---|
| **A replay stand for any profile.** `review replay` for all agents: each profile has its own set of cases, and a new version is switched on only if it beats the current one | Without it we cannot safely let in the team's own agents, the ladder and learning from answers | R1 | Wave 1, together with `review replay` |
| **More light agents:** reading a red CI from its log, a draft PR description | Useful to people before heavy agents. A check that the service really is shared | R1 | After 1a |
| **A trigger from the issue tracker:** an issue with a label starts the plan agent, then the code agent | One more trigger, not tied to one tracker | R2 | Stage 3, together with the plan agent |
| **The question policy as a file** | An answer to the wish "settings decide what can be done without a person" | R2 | Contract in wave 0, file at stage 2 |
| **Saving on the model:** prompt caching for requests to one model on one PR, batch processing for the nightly audit | A cache read on Opus 5.5 is 20 times cheaper than regular input (Claude API reference as of 2026-11-03). Check the batch price | R1 | When the cost of review becomes noticeable |
| **"No exploit, no report"** for security findings: confirm with a heavy run where possible | Shannon does this ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)) | R1 and R4 | After 3a |

### How many people and which streams

The streams follow the layers of [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md). Wave 0 and the contracts come first: until they exist, parallel work breaks itself.

- **Two, besides the owner:** R1 and R2. Stage 1 and 1d. Stage 1 waits for the sluice gate ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)), so whichever of the two knows Rust writes sluice up to its gate (section 9, question 14). Heavy agents wait, but we still write the machine contracts in wave 0.
- **Three:** add R3. sluice up to its gate, then the same person takes the machine.
- **Four:** R3 and R4 separately. From wave 2, R1 takes the page.
- **Five or more:** the fifth on the page. The sixth on images and tools for heavy agents, or on test repositories and sets of harmful PRs.

R4 is needed only by heavy agents. Since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) review needs R3 too: 1a waits for the gateway gate. Once the wave 0 contracts are merged, R4's stream does not touch review.
