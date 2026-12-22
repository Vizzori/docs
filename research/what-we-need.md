# What we need: the outcome of brainstorming and grooming

Date: 2026-12-20. This is a proposal, not a decision: the owner decides. The project documents were not changed.

**How it was made.** Five AI agents thought separately in the roles of a developer, a team lead who reviews, a security engineer, an architect and a product skeptic. They produced 56 ideas, which were merged into 31 items. Then four other agents went through this list: the first argued with the shared view, the second checked it against our documents, the third against the research, and the fourth set the order. The basis is two studies: [what people need](what-people-need-from-cloud-agents.md) and [what companies build in-house](how-companies-build-cloud-agents.md).

**Terms:**
- **Run**: one job of an agent on one machine (in the plow documents this is an attempt).
- **PR**: pull request. **CI**: the system that builds and checks code.
- **Agent log**: which commands the agent ran and which files it changed, without its conversation with the model.
- **Note**: what the agent tried and where it stopped.
- **Protected file**: a file the agent may not change: CI settings, dependency lists, existing tests.

---

## 1. The answer

We need **the conversation about a task and the work done to live long, while the agent machine stays disposable**. A person hands over a task, leaves, comes back, corrects or stops it, and nothing is lost.

The question was: rebuild the documents around a long session with the agent, or add only a live view of the steps. Our answer is neither:
- **A view alone is not enough.** A person will see the agent going the wrong way, but the only button closes the task for good. A live view will come, but last, at step 5.
- **A long-lived machine of our own is not needed.** It breaks the core of our design: the agent machine has no keys and no right to write to the repository, and it disappears after the work. Ready-made products do such sessions better.
- **We do not rewrite the documents; we cut them into five steps** (section 6). We fix only what the next step needs.

**A caveat.** This gives "hand over and leave", not the full "like Claude Code in the cloud". By our estimate, you will get an answer in words within seconds, and the agent will get to work in a minute or two. Details are in section 4.

## 2. Eight required things

| # | What a person gets | What our documents say now | Where to start |
|---|---|---|---|
| 1 | **The task remembers.** The next run continues what was done and knows everything people said | Every run starts from the original commit. The agent sees PR comments, but of the answers given by command, only the last one | Pass on the last patch, the note and all of people's words. Keep the choice "start from scratch" |
| 2 | **Two different "stop"s.** Stop a run and keep the work, or close the task | `/plow stop` closes the task for good, and the machine takes up room until the run ends by itself | "Stop and continue with my words" |
| 3 | **Facts at the top of the PR.** A program collects them, not the agent: tests on the old and new code, what nobody checked | The PR description is the agent's words. Tests are not run on the old code | Run tests on the old and new code. Later, also before the agent works: it shows whether the project builds before money is spent |
| 4 | **An honest status line.** Working, waiting for you, being checked; whether your message got through | There is a queue, spend and whom we wait for. There is no last sign of life and no "being checked" state | The time of the last model call next to the spend |
| 5 | **Ordinary work is not an attack** | An agent that writes code added a test to an existing file: the run is cut off, and the security officer is called | Refuse, record and continue. Later, allow adding tests. Raise an alarm if the agent tries to reach the network, someone else uses its access, or the patch holds a secret |
| 6 | **A secret does not get inside, and outsiders do not read** | A person's answer is not checked for secrets. Who can open the raw run output in CI is not stated | Check messages and offer at once where to put the secret. Close reading to those without access to the repository |
| 7 | **Findings in the PR lead to one round of edits** in the same PR | The `/plow fix` command exists, but the round of edits itself is deliberately postponed and not described | One command collects all open findings. Do not overwrite people's commits |
| 8 | **A ready PR shows as "waiting for you"**, saying who exactly is awaited | The inbox holds only stuck tasks, not ready PRs | A list, oldest first |

**How well the research confirms this:**
- **Strongly:** the need itself in items 1, 2, 3, 4, 7 and 8, and in item 6, read access.
- **Moderately:** that all of people's words are needed, not just the last ones.
- **Weaker:** that a patch and a note are enough instead of full memory. Most others keep the whole conversation and the files.
- **Also weaker:** item 5 and checking messages for secrets. The case for item 5: at Cloudflare, AI reviewers in [57–76% of sessions](https://blog.cloudflare.com/obsessive-inference-optimization/) (2026-10-19) try something forbidden and are simply refused.

## 3. The rest

### Useful

- **A first answer in seconds, without a machine** (step 3). A separate model reads the patch, the agent log and the plan and answers: "understood", "unclear", or the question itself. Meanwhile the run is being prepared. It must cite a line of code or honestly say "I don't know".
- **Start with one sentence** (step 3). Now an issue from a template or a spec is needed. For a start, a free-form issue is enough.
- **A question right in the message** (step 3), with a recommended answer; handy from a phone.
- **Take the work over** with one command (step 3).
- **Fewer questions** (step 4). The agent decides by itself what is easy to undo and writes a list. It always asks about data, public interfaces, money and security. The list alone cannot be relied on: agents [do not name all](https://openai.com/index/human-oversight-of-ai-research/) of their important decisions (2026-12-18).
- **A limit on unread PRs** (step 4), but only for tasks that started by themselves, for example after a spec was merged. Do not stop a person.
- **One attempt to fix itself** after a simple refusal, before calling a person (step 4).
- **A live feed of steps** (step 5). It is forbidden now: until a run ends, only model requests leave the machine. This decision will have to be revisited (OQ-11 in FEAT-3, OQ-15 in FEAT-0). The feed cannot be taken from sluice: it [records only the bill](../features/FEAT-0-founding-the-product-family/specs/sluice/arch.spec.md), not the content, and model keys sit next to it.

**The roles missed two needs.** The agent that checked against the research found them; both are strongly confirmed. How to cover them has not been discussed yet, and they are not in the steps of section 6. Decide before step 3:
- **An environment where the project builds:** private packages, several repositories, a safe way to give a secret.
- **A check for "is it already done"** before a run and before calling a person. At Google [126,310 ready fixes were never seen by anyone](https://arxiv.org/abs/2610.07289): the developer had already moved on (2026-10-05).

### Later

- Try the result in a running version.
- Warn that two PRs change the same files.
- Hand a task to a colleague.
- Counters: how many PRs wait, how many days the oldest has waited, how many were reverted.
- A "stop everyone" button for the security officer.
- Merging very small changes without a person, by firm rules. At first plow only records what it would have merged.
- A message to the agent right while it works.

### Not doing

- Our own session with a terminal and a desktop.
- A machine that waits hours for a person, or sleeps and wakes up.
- A live view as a security measure: people do not catch attacks this way ([section 6 of the research](what-people-need-from-cloud-agents.md#6-live-view)).
- Approval of every agent action.
- Our own chatbot and our own phone app.
- AI that approves PRs by itself.

## 4. The main dispute: does this look like Claude Code in the cloud

The five agreed with each other, and one more agent was tasked with refuting them. It found the order right, and the words "like Claude Code in the cloud" **half right**. Work is not lost, but the steps are not visible live, and a word cannot be put into running work.

**How long to wait.** Between a person's sentence and the agent's first action it counted 13 steps and up to two CI runs. The estimate is 1 to 7 minutes. Part of this we added ourselves:
- a comment waits for a scheduled check if plow does not run as a permanent service;
- then the team's CI starts again only to ask for an agent run;
- dependencies are installed from scratch every time.

If this is removed, and clean machines and CI servers are kept ready, 25–95 seconds remain. This is an estimate too, but it **can be checked before building, without an agent**: make 30 empty runs each on GitHub and GitLab.

**What all five missed.** Between "the machine disappears at once" and "the machine lives for days" there is a middle. Many keep the machine for a short time after an answer: LiteLLM for [5 minutes](https://docs.litellm.ai/blog/internal-devin-two-days) (2026-10-03), Sber for [about 15](https://gitverse.ru/docs/ai/gigacode-on-gitverse/agent-sessions), JetBrains for [75](https://www.jetbrains.com/help/air/tasks.html.md).

| Path | What a person feels | What it costs |
|---|---|---|
| 1. An answer without a machine | Words within seconds | Little. We pay the model for each answer. A permanent plow service is needed so that comments arrive at once |
| 2. A fast run: no extra CI, dependencies and clean machines ready in advance | The agent gets to work in about a minute | Little. The same service is needed, plus a change to PLOW-COMMANDS: now it always requires an extra run. Idle machines cost money |
| 3. "Together" mode: the machine waits up to 10 minutes after an answer | Almost a conversation | Breaks two rules: "waiting costs nothing" and "nothing is passed into a running machine". At first only where CI itself confirms which run contacted us: GitHub, GitLab, CircleCI |
| 4. Another product's ready session, with our check and money limit | A full conversation right now | We depend on someone else's product |

**Proposal.** We take the first two paths at step 3. Whether "together" mode is needed will be shown by a number: **what share of a person's next messages arrives within the first 10 minutes after the agent stopped**. It can be counted now, from 30 existing cloud sessions:
- half or more: "together" mode, ours or someone else's, is needed already at step 3;
- less than a quarter: not needed yet;
- in between: the first two paths are enough, and we count again after the first outside team.

The thresholds are our opinion, not outside data. And one person is weak evidence, even if it is the owner.

## 5. How the other disputes ended

| Dispute | Decision | Why |
|---|---|---|
| Limit unread PRs? | Yes, at step 4, and only for tasks that started by themselves | Every example found limits robots; none stops a person |
| What to store and for how long? | The patch, the agent log, the note and people's words: until the task ends and 30 days more. Do not store the agent's conversation with the model | What piles up becomes a target for theft by itself. A task with no open PR and not a single word for 30 days is closed, otherwise nothing is ever deleted |
| Does a finding start edits by itself or on command? | A person writes `/plow fix`. Auto-start can be turned on in settings; then no more than two rounds in a row | Others do it both ways, and findings are often written in parts |
| May someone who corrected the agent approve the result? | For now only record who said what. Decide the rule together with automatic merge | While there is no automatic merge, the git hosting rules decide |
| Rewrite the documents or cut them first? | Cut first. Write detailed requirements only for the next step | Now sign-in through Keycloak sits after almost all 178 requirements. After cutting, only after those that steps 1–4 need |
| What to build first: facts for the PR or the agent's work? | Facts | We already have PRs from agents, so the benefit is immediate. The agent's work cannot be finished yet (section 7) |

## 6. Order

Each step is useful on its own. The steps also include the "useful" items from section 3: each item there carries a step number.

| Step | What a person can do | What is in it | What is not there yet | Enough when |
|---|---|---|---|---|
| **1. Facts on any PR** | Open a PR from a person or any agent and see at once what was checked | Item 3 in a simple form: tests on the old and new code in the PR's own CI | Protection against forgery: the PR's code can fool such tests. A model, an agent, bans | Ten PRs from agents with no wrong facts, and you read the facts before the code |
| **2. One agent, one money limit** | Run a ready-made agent and know the most it will spend | Model requests go through sluice: the agent does not see the key, and spend stops at the limit. The last sign of life | A closed machine, keys for people, a budget tree, forecasts | A run stopped at the limit; for two weeks the totals match the bill |
| **3. Hand over, stop, correct, continue** | Give a task, answer, change one's mind and get a patch. The person opens the PR | A closed machine, a permanent plow service, a fast run, a first answer without a machine. Items 1, 2, 4, 6, and the refusal without an alarm from item 5 | A bot that pushes, and a page: the state shows in a comment on the task | Ten tasks, five of them with a second run; the delay is measured; one more developer besides you came back |
| **4. A PR without my hands** | Get a checked draft PR and edits for findings | Items 7 and 8 (for now plow sends the list to the team chat). Tests where the agent cannot reach them. The right to add tests | Automatic merge, a second git hosting, vizzori review: the PR says so | Ten tasks merged by people, nothing copied by hand |
| **5. One place** | Sign in with a corporate account, find one's feature, manage teams | Keycloak, then LDAP and FreeIPA; the feature page; the live feed; limits and roles | Reports for finance, a budget tree, forecasts | A developer found their feature alone; an admin connected another team without us |

**Why conversation comes before the bot.** At step 3 a person opens the PR. So a bot with the right to write to the repository, and all the protection around it, is not needed yet, and the delay can be measured cheaply.

**Two forks after step 3:**
- **Do people usually wait longer than three minutes and give up because of it?** Then "together" mode or someone else's session is needed before step 4, even if the share from section 4 is small. Three minutes is our guess.
- **Step 3 is tried by a named team, not ours.** If that team does not use it, steps 4 and 5 are not built in this form. Keep the facts and the money limit, and take a ready-made product for the conversation.

**Where earlier requirements land:**

| Requirement | When it appears | What is needed first |
|---|---|---|
| Like Claude Code in the cloud | Step 3, halfway (section 4) | A money limit |
| See agents work on a feature | Step 3 per task, step 5 as a page | Work that is not lost |
| Keycloak, LDAP, FreeIPA | The start of step 5: Keycloak first. The decision is recorded but not yet approved (ADR 21) | A page to sign in to |
| One place, like Rancher | Step 5 | Something to manage: runs and a second team |

**What happens to the features:**
- **A new small feature** is needed first: the checks for step 1 and the connection to the first git hosting. Describe reading tasks before step 3.
- **FEAT-0** (the foundation) is cut by steps and fixed.
- **FEAT-1** (vizzori review) waits; it is not in the five steps. But now no task counts as done without vizzori review; this rule will have to change.
- **FEAT-2** (company budgets) waits too. This must be written plainly: some checks on issuing a key in sluice are postponed until it, and such a key is needed already at step 2.
- **FEAT-3** (the console): the first third (inbox, answers, agent work, the feature page) moves into step 5.
- **FEAT-4** (managing from one place) stays, except the rule about a task's old config (section 7). Sign-in and the check that a repository is ready for agents go together with the first page.

## 7. What stands in the way in our documents

The roles named 20 gaps: 14 were confirmed in the files, 6 partly. New ones turned up along the way. Below are the ten main ones. The common problem: how a task starts waiting for a person is well described, but after the person answers, the task often cannot go on.

| What is wrong | Where |
|---|---|
| **plow cannot take a single real task.** Checks without a model, reading tasks and the git hosting connection are postponed to features that do not exist yet. The inner part of plow can be started | [FEAT-0, Scope](../features/FEAT-0-founding-the-product-family/intent.md) |
| **Permission does not help.** The agent lacked access, an admin granted it, but the task keeps the old config for good and hits the same wall again | PLOW-INTAKE and PLOW-WAITING in [spec.md](../features/FEAT-0-founding-the-product-family/specs/plow/spec.md), PLOW-CONFIG-APPLY in [FEAT-4](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-4-one-place-to-manage-the-platform/specs/plow/spec.md) |
| **A protected file is a dead end.** A person must make the change, but the same check rejects their patch | PLOW-WAITING, PLOW-PROVIDE, PLOW-ARCH-PROTECTED-PATHS |
| **One event, two rules.** Editing a protected file is both an attack and ordinary waiting | PLOW-ATTEMPT-STATES versus PLOW-VALIDATE |
| **A secret is shown.** A patch rejected for a secret is visible, secret included, to everyone with read access | PLOW-CONSOLE-ATTEMPT-WORK in [FEAT-3](https://github.com/Vizzori/docs/blob/0382362/features/FEAT-3-console/specs/plow/spec.md) |
| **The agent fixes blind.** That edits go on top of the earlier ones is proposed in OQ-56 but not put into the requirements. The agent does not get the list of tests that failed in our check | PLOW-ATTEMPT, OQ-56 |
| **The run limit does not tell a person from an agent.** After the third run each next one must be allowed, even if a person just clarified the task. A person's word should restart the count, while the money limit stays hard | PLOW-NO-PROGRESS |
| **We promise to update dependencies but always refuse.** Dependency files are protected | [FEAT-0, Why](../features/FEAT-0-founding-the-product-family/intent.md) versus PLOW-ARCH-PROTECTED-PATHS |
| **vizzori's findings do not reach the agent.** The round of edits for them is deliberately left out of FEAT-0 | FEAT-0, Scope; PLOW-REVIEW |
| **A one-person team without tests will not finish a task.** Someone else must record the verification. This was decided on purpose, but the consequence is worth revisiting | PLOW-VERIFY, OQ-54 |

Not everything needs fixing at once: fix each gap before the step it blocks. The promise about dependencies is better removed now.

## 8. What only the owner decides

In parentheses is what we propose if there is no answer.

1. **Who comes first:** the one who hands over a task and leaves, or the one who works alongside the agent? *(The one who hands over and leaves. If the second, "together" mode is needed at once, without the number from section 4.)*
2. **May the documents be cut into five steps?** Managing the platform, the first requirement on the list, becomes the fifth. vizzori review and company budgets come even later. *(Yes. Along the way two recorded decisions will have to change: the ban on the live feed and the rule "a task is not done without vizzori review". Each separately, and with the owner's consent.)*
3. **Which git hosting comes first?** *(GitHub with Actions: our repositories are there. If the first company lives on GitLab, this changes every step.)*
4. **Which first team besides us, and by what date?** *(Until the end of step 3, we ourselves. If there is no team after that, steps 4 and 5 are not built. Only the owner can name the date.)*
5. **May the agent's work be kept for 30 days after a task ends?** Now plow has no copy of its own: the work is visible while CI keeps it. *(Yes; the period can be changed in settings. A lawyer should see it. plow's own records of who did what are not deleted even now.)*

## 9. How far to trust this

- **The agreement of five is not proof.** It is the same model, with one brief and one study. The four checkers are the same model too, but tasked with finding mistakes.
- **All times are estimates.** plow has no code yet. The delay can be measured in advance (section 4).
- **The research confirms problems better than cures.** Nobody has properly measured whether a PR limit or facts from a program improve the result.
- **17 times the roles read more into the sources than is there.** The check found this. The main case: in 58% of Copilot PRs [nobody wrote to the agent](https://arxiv.org/abs/2610.32313) (2026-10-23), but only messages in the PR were counted there. How often people want to step in during work is unknown.
- **Our product has not been offered to other companies yet.** Whether they need a self-hosted install is weakly or moderately confirmed: large companies build their own, and there is no data on small teams.
- **"We do not have this"** means "not found by searching and reading the relevant requirements".
