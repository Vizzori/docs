# Running our own agents

Date: 2026-12-21. Decided: ready-made platforms do not fit, and we run agents ourselves. This note shows how to do that small and piece by piece. The overall picture is in [Services we need](services-we-need.md).

**Terms:**
- **Agent machine**: an isolated, disposable computer inside a server. The agent works there, and the project's code runs there.
- **shepherd**: our program, called the runner until 2026-12-23. It creates the agent machine, passes messages, saves the work and deletes the machine.
- **Gateway**: our program between the agent and the model. It inserts the key and counts money. This is sluice.
- **Closed part**: our program that holds the GitHub or GitLab key. It checks people's rights and pushes code.
- **Pass**: a one-time password for one run. It lets the run spend only what is left of the task's money, and only through the gateway. When a task continues, it gets a new pass, and the old one is closed for good.
- **Run**: one agent machine from creation to deletion. One task may have several.

## 1. Answer

**The old model is right in the main, so we build it.** The machine is disposable, it holds no keys, the only way to the model is through the gateway, and code is checked before it is pushed.

**One thing must change: the work must not die with the machine.** We copy the conversation and the files out all the time. Then the agent can be corrected along the way, stopped, continued tomorrow, and not lost in a crash.

**First we write two programs ourselves:**
- **shepherd**, from scratch. plow has not one line that creates a machine;
- **the gateway**, by continuing sluice. Half of it is already there.

The closed part and the page come later.

**We take ready-made:** the agent program (Claude Code first, others later) and the program that creates machines (Incus).

**Agents differ.** From stage 3 we describe our agents with the same profile as reviewers: task, tool, model alias, limits, mode. Reviewers are the first kind of such a profile ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [Reviewers](reviewers.md)). For an agent, the model alias leads to the gateway, not to a key.

**sluice is already back from the archive.** plow stays in the archive, and we no longer use its name (decided 2026-12-21, [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)): what is useful lies not in its code but in the requirements in this repository.

## 2. What is right in the old model and what we change

| Decided before | Now | Why |
|---|---|---|
| A disposable virtual machine with no keys ([ADR 8](../architecture/adrs/0008-attempt-in-disposable-vm.md)) | Stays, with changes: shepherd starts it, and we recommend allowing package install scripts | Someone else's text can steer the agent. There is nothing to steal inside except the code itself |
| Our own narrow gateway ([ADR 7](../architecture/adrs/0007-own-narrow-gateway.md)) | Stays | It holds the model key. The best-known ready-made one, LiteLLM, was released with malicious code twice in 2026 |
| Check first, then push ([ADR 9](../architecture/adrs/0009-validate-before-push.md)) | Stays, with two changes. No signature. A change to CI, tests or the dependency list is not rejected; a named person looks at it | One closed part checks and pushes, so there is no point in signing for itself |
| One program writes to the repository ([ADR 12](../architecture/adrs/0012-single-writer.md)) | Stays for the agent's code | The review program writes review findings |
| CI starts the agent machine ([ADR 8](../architecture/adrs/0008-attempt-in-disposable-vm.md), [ADR 15](../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)) | **Changes: our own shepherd** | CI has a time limit. On GitHub it is 6 hours on its own machines and 5 days on self-hosted ones. We would have to build messages to the agent and continuation ourselves anyway |
| Only model requests and the finished change leave the machine | **Changes: the work log and snapshots leave too** | Otherwise the work dies with the machine. The risk grows, so everything that leaves is treated as untrusted |
| "Stop" closes the task for good | **Changes to four commands** | Stop a run, pause a schedule, close a task, stop everything |
| Settings are pinned for the task's whole life ([ADR 13](../architecture/adrs/0013-read-from-base.md)) | **Changes: for one run** | A missing right is granted, and the work goes on |

Six plow requirements were needed only because the agent lived in someone else's CI. They answer the question "is this really the run we started". When we create the machine, the question goes away.

## 3. How one task goes

1. **Page** (no keys). You signed in through Keycloak and wrote the task in your own words.
2. **Closed part** (host key). Checks who you are and what you may do in this repository. Records which version of the code we start from.
3. **Gateway** (model key). Sets aside money for the task and issues a pass for this run. If it does not answer, nothing starts.
4. **shepherd** (no host or model keys). Picks up the task itself, creates the machine, puts the code there, installs packages and closes the network.
5. **Agents in machines** (only a pass). First the test agent, then the code agent. Each has its own run and its own machine. They reach the model through the gateway and nowhere else. The order of steps is below.
6. **shepherd** passes your messages to the agent and hands out the work log and snapshots.
7. **Stop or crash.** First the gateway closes the pass. Then shepherd takes the last snapshot, if it has time, and deletes the machine. "Continue" is a new machine from the last snapshot.
8. **Pipeline without keys.** The code agent said "done", but we do not trust an agent's word. shepherd creates a second, clean machine without an agent and runs linters and all tests there, the approved tests and the mini environment included.
9. **Closed part** checks the change in a separate process without a key: secrets, outbound links, CI and test files, and whether the approved tests were touched. Then it checks the requester again: sign-in is not disabled, and the right to the repository is there. If all is well, it pushes the agent's branch, without a PR or with a draft PR, as configured. On this branch the team's CI runs what needs a server and a token, such as SonarQube, and the decider waits for its result. If the right is missing or cannot be checked, the task pauses, and we call the backup person.
10. **Review**, once the pipeline is green. The same reviewers the team configured for its own PRs.
11. **Publish.** The closed part opens the PR or removes its draft mark. A person merges.

We check the requester the same way before "continue" and before each scheduled run. A colleague continues someone else's task in their own name and with their own rights.

**Tests first, then code. Requirement, 2026-12-23.** Before, the agent wrote the code first and the tests after. Tests may be unit or semi-component tests. A team may also keep a separate test repository with integration tests across several services, load tests and chaos tests. A mini environment with mocks comes up for them. So what "done" means is agreed before the code, and a pipeline runs before review. What follows is a proposal; the owner decides.

1. **Plan.** A light agent in the service writes a plan and "how we prove it": which checks will show the task is done, and where they live. Unit and semi-component tests live in the code repository. Integration tests across several services, load tests and chaos tests live in the separate test repository. If the existing tests are enough, for example in a refactoring that does not change behavior, steps 3 and 4 are skipped.
2. **Approve.** A person approves the plan together with the list of checks.
3. **Tests before code.** A heavy test agent in its own machine writes the tests, in the test repository too if there is one. It brings up the mini environment with mocks in the same place. The new tests must fail now, and for the right reason: what the task asks for is missing, not the environment or a file. We check this from outside: in a clean machine on the old code, the new tests are red and the old ones are green.
4. **Approve the tests.** The tests are what "done" means. By default the person who approved the plan approves them too and sees the failure output. If the test agent changed or deleted existing tests, a named person also looks (rule 12). Without an answer we wait: this is a change to checks, and that is always `wait` ([Parts](parts.md), section 2.2). After approval the tests are pinned by a commit. For small, clear tasks a profile may turn this step off. The tests are pinned anyway, but the PR shows that nobody looked at them before the code.
5. **Code.** A heavy code agent writes code until the approved tests turn green in its machine. This is a different run and a different profile from the test agent: whoever writes the code does not write its own check. It may add its own unit tests next to the code. The pipeline takes the approved tests from the pinned commit, not from its machine. So it cannot weaken them, and if it changes them, the closed part hands that change to a named person.
6. **Pipeline.** Tools without a model: linters, all tests (unit, semi-component, and the suite from the test repository in the mini environment), SonarQube and anything else the team names. If it is red, back to code, at most two rounds. Then the escalation ladder, with a person as the last rung ([Roadmap](roadmap.md), section 3).
7. **Review** after a green pipeline. Findings go back to code, at most two rounds. After each change the pipeline runs again.
8. **Publish.** Check and publish opens the PR or removes its draft mark.

**Where the pipeline runs.** What needs no key and no external server runs in our second, clean machine without an agent, as before. What needs a server and a token, such as SonarQube, runs in the team's CI on the branch the closed part pushed. The decider waits for the CI result; it is a fact from outside (rule 7). Why not in the clean machine: the agent's code runs there, and it could steal the Sonar token. But the agent's code is close by in the team's CI too. So Sonar runs as a separate job that the agent's code does not start, and its token can only analyze one project. Otherwise CI on the agent's branches sees a secret, and under rule 11 a person presses "send" every time. Where Sonar needs a build of the project, it is harder to separate. This needs checking.

**A separate test repository** is a second repository in the machine, that is, the "several repositories" requirement ([Requirements](requirements-only.md), section 5, item 15). The closed part pushes the test agent's change there on its own branch with its own PR in that repository, linked to the code PR. A person merges it, preferably after the code PR: before it, the new tests are red. The closed part does not push the code agent's change in the test repository; it hands it to a named person.

**The mini environment** is containers with mocks inside the agent machine. The network is closed, so its images are baked into the machine image or come from the package store (stage 5). The machine needs a larger class. Tests that bring up Postgres in Docker themselves (section 6) are the same case.

**Load and chaos tests** are long. In a task we run only those the plan named. The rest run in a nightly scheduled flow, from stage 5.

**The owner decides:**
1. Is the "approve the tests" step on by default? Default: yes. A profile may turn it off for small, clear tasks.
2. Where do SonarQube and other checks with a token run? Default: in the team's CI, on the branch the closed part pushed.
3. How many rounds does the pipeline get? Default: two, then the ladder and a person.

## 4. shepherd

**Since 2026-12-22 shepherd is pluggable** ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)). It talks only to machine drivers. A machine is built from an image with any agent and tools, and a harness adapter inside the image translates our contract for the specific agent. Below is the first case: Incus and Claude Code. Where this text differs from ADR 27, ADR 27 is right.

**One run is one separate command.** It creates the machine, drives the agent and deletes the machine. At first you start it by hand. Later the queue starts it. So nothing from the first piece is thrown away later. And the queue can be updated while a long task goes on.

**shepherd only calls out.** Nothing can connect to it. So it can sit inside the company network, next to a private GitLab.

**We do not merge it with the closed part.** shepherd sits next to untrusted code and controls machines. If it is broken into, the attacker must not get the key to every repository. The repository and the language are shared; the programs are separate.

**Where the agent program lives.** Inside the machine. This way we can take a ready-made one instead of writing our own. There is one condition: nothing important lives only there.

**What we copy out:**
- the conversation and every step, at once;
- files with unpushed changes: every 5 minutes and before every stop;
- where to: the database and a separate git folder on our server. Not GitHub or GitLab: a push there starts CI before the check;
- a copy of the database and of this folder is kept on another disk. Otherwise one broken disk takes both the work and the snapshots.

**Untrusted stays untrusted.** A snapshot gives only one right: to be put into another isolated machine. In a test, a plain `git status` in a folder from the agent ran a command hidden there. So we take the snapshot as one git file (a bundle) into a clean place.

## 5. The gateway: sluice

**We continue what exists.** The code has never passed a request to a model, but half is ready: the list of developer commands, money per task, passes, revocation, the log. Tests for the second half are already written, 74 of them, and they do not pass yet.

**What is left to write is 1100–1800 lines by our estimate,** 2000–3100 with tests and a fake model. This is a comparison with similar code, not a measurement.

**First version:** one provider, one request format, one limit per task and one per month. Of 19 requirements, 15 are needed, some of them only in part. The tree of budgets, keys for people and reports wait. Since 2026-12-22 review also goes through the gateway, so the first version includes several provider keys, each with an owner and a monthly limit. People's personal keys arrive at stage 3 ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)).

**Four rules in the old requirements need fixing:**
1. **"Stop" works at once, even if the database does not answer.** Today, without the database, the gateway does not accept "stop": a response in progress is not cut off, and the pass comes back to life with the database. It should work like this: the gateway cuts the response at once and closes the pass in memory. The closed part does not wait for the database or the host either. It repeats "stop" until the gateway records it. If the page or sign-in is down, "stop" is a command on the server.
2. **If a response is cut off midway, we charge everything set aside for that one request.** Before each request the gateway sets aside its largest possible price from the task's money. The rest of the money stays, and the task can continue. If there is not enough for the next request, we say so.
3. **"Stop" answers 403, "money ran out" answers 402.** These are refusal codes; the requirements now say 401 and 422. In the experiment, after 403 and 402 Claude Code stopped within 0.1 seconds, and after 401 it kept trying for 3 more minutes.
4. **The list of allowed request fields lives in the settings.** A new version of Claude Code adds fields, and a hard-coded list would break it.

**One old rule must stay.** The gateway lets through only what is on a short list. Everything that makes the model provider fetch an address by itself is forbidden: search, page reading, MCP connections, files by link. Otherwise code from the machine would carry data out through the provider, and the closed network would not see it.

**The language stays Rust, but only here.** Rewriting the control part together with its tests costs more: 3500–5600 lines by estimate. Everything else is in TypeScript. The cost: two languages for one person, and Rust is built in Docker or CI.

**When to stop.** Either of two is enough. More than 3600 lines written without tests. Or Claude Code cannot finish a whole task through the gateway. Then we take LiteLLM at a pinned version. The rule comes from ADR 7; the number is ours. The gateway can be replaced because the closed part talks to it with only four calls: register a run, issue a pass, get the spend, close.

**The choice is close, not obvious.** LiteLLM now also sets money aside in advance. Two arguments favor our own gateway: its releases were used to steal exactly keys, and we did not find that it cuts off a response already in progress.

## 6. The agent machine

**Incus is the built-in driver, not the only one** ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)). A company may plug in its own script that brings up a machine on its side: VMware, plain KVM, Proxmox, a cloud. A script is accepted after the driver's check suite. As the first example we write a script for KVM through libvirt.

**One real virtual machine per run, created by [Incus](https://linuxcontainers.org/incus/).** It is free and open source. We compared nine ways. Tests that bring up Postgres in Docker themselves decided it. In a full machine this should work as on an ordinary computer. In a lightweight one (gVisor), going by the documentation, such tests would fail.

**What is needed.** A Linux server that allows virtual machines. This is easy to check: it has the file `/dev/kvm`. Many cheap cloud servers do not allow them, Hetzner Cloud for example. A server with 32 GB of memory fits 2 or 3 tasks at once; this is a rough guess.

**On Windows**, for development, the same Incus inside WSL2 may work. The needed parts of the system are there but not turned on. Ubuntu and Incus still have to be installed. There is room for one agent machine, maybe two. Restarting WSL stops Docker. We have not run this.

**The network is closed from outside the machine.** Only the gateway is open and, if needed, the package store. Before each task the machine itself tries to reach the internet, the code host and the server. If anything answers, the task does not start.

**Packages:**
- at first we install them before the agent starts, from a short list of stores, and then close the network. A gap remains here: a malicious package can send the code to an open store during install. Private projects need their own store at once;
- later we need our own package store, Nexus for example. It serves packages but does not accept them. It will be needed once there are private packages or the agent needs new libraries along the way. It is one more program to watch.

**What the agent cannot do:** read websites, open a PR itself, run tests that call outside services. Mocks in the mini environment stand in for outside services in tests (section 3).

## 7. What the experiment showed

Claude Code 2.1.353 on a local computer, with a fake model. No money was spent, and no personal sign-in was used. A new folder stood in for the machine.

| What we tried | What happened |
|---|---|
| Working with a pass instead of a key | Works. The gateway sees the pass and can replace it with the key |
| Kill the agent and continue in a new folder with a new pass | Works. Two items are needed: the conversation file and the code folder. The folder path is best kept the same |
| Message the agent along the way | Arrives after the current command. "Received" and "agent read it" are visible. A long build means a long wait |
| Soft "stop" | Under 0.05 seconds, and then it can continue |
| The gateway refused | Depends on the refusal code, see section 5 |
| The gateway accepted a request and stays silent | Looks like a hang. shepherd needs its own timer |
| Settings from someone else's repository | With `--bare` alone, the pass went to someone else's address. With `--setting-sources user` it did not |
| Kill only the agent, not the machine | On Windows its command kept running. So we delete the whole machine |

**What the experiment did not show:** whether a real model continues the work sensibly, what happens with a long conversation, and how it all behaves in a real isolated machine on Linux. This is the first thing we check next. We repeat the experiment with settings from someone else's repository for each tool a reviewer may run on.

## 8. Pieces

Each is useful on its own. Stage numbers are as in the [overall document](services-we-need.md).

| Piece | What you can already do | How we check it |
|---|---|---|
| **3a. Isolated machine, started by hand** | You start a task by hand and get the finished change as a file, a record of the work and the price. You push it yourself | 5 small tasks produced a change. A malicious repository looked for keys and a way out to the network and found nothing |
| **3b. The work outlives the machine** | Stop in the evening, continue in the morning, message the agent along the way | The machine was killed 10 times, and each time no more than 5 minutes were lost. "Stop" ended spending within 10 seconds |
| **3c. Check and PR** | From task to PR. Tests first, approved by a person, then code. We run the pipeline before review, not the agent | 10 tasks became PRs. A change with a secret or with modified CI stopped. A change to an approved test by the code agent went to a named person. The line `/merge` did nothing |
| **4. One place** | Assign a task, close the laptop, leave. Follow and answer from a phone. The system does not stop a task marked "do not interrupt" on its own | A 5-hour task survived a server reboot. The system never stopped a 10-hour marked task on its own. 3 tasks were run from one phone |
| **5. Schedules, a second host and a second team** | Nightly tasks, the company's GitLab, each team's own share of machines | For 2 weeks a nightly task updated one PR instead of opening 14. shepherd was not changed for GitLab |

**"Do not interrupt"** means: not for another task, not for an update, and not because the pass expired. Only a person's "stop" and the money limit apply. After a crash the task resumes on its own from the last snapshot.

**While there is no closed part (3a and 3b),** the owner and a small command next to the gateway stand in for it. The owner downloads the code with their own key and hands it over as a file. The command opens and closes the pass and accepts snapshots. shepherd gets only the code and the pass; it cannot control the gateway. Postgres is needed already in 3a: the gateway counts money in it. In 3c there is no page yet: the owner is known by their sign-in to the server, and "send" is a command.

**Order.** Review stays first, and a simple question to a person second. The agent needs it too: without it nobody decides under rule 12. Review does not get in the way of piece 3a, but piece 3c needs it: otherwise only the owner looks at the agent's PRs.

## 9. We do not start without these

**From piece 3a:**
1. The machine holds no model key and no host key. It holds only a pass for one run.
2. The network is closed from outside the machine, and we check that before the task.
3. A new machine for each run; machine control is not visible from inside.
4. Money and time limits sit outside. If we cannot count, we refuse.
5. "Stop" first closes the gateway, then deletes the machine.
6. Everything that leaves the machine is untrusted.
7. "Done", "failed" and "unknown" are decided outside, not from the agent's words.

**From piece 3b:**

8. A task has only one live machine. If an old one comes back to life, it can neither spend nor hand in work: its pass is closed, and a snapshot with an old run number is not accepted.

**From piece 3c:**

9. Only the closed part holds the host key. It pushes code only to the agent's branches; it does not approve or merge.
10. Rules and test commands are taken from the main branch. New tests are taken from the commit a person approved, not from the code agent's machine (section 3).
11. We push ourselves only if CI on the agent's branches sees no secrets. Otherwise a person presses "send" and confirms it with a fingerprint, face or PIN.
12. If CI, tests, rules or the dependency list changed, a named person looks. The test agent's new tests are approved at their own step. The code agent may add its own tests next to the code; review looks at them like the code itself. It cannot change approved or existing tests without a named person.

**Who holds which key:**

| Program | What it holds |
|---|---|
| Review program | Since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) no model key, only a pass into sluice per run. Review has its own provider key, but it lives in the gateway, with its own monthly limit. Otherwise agents would spend everything and review would stall |
| Gateway | All provider keys: the review key, the agents' key, later the teams' keys. People's personal keys with their limits ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)) |
| Closed part | The host key and the key that manages the gateway. Writes only to the agent's branches and to its own settings database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)) |
| shepherd | Only its own sign-in to the closed part |
| Package store | Passwords to private stores. So it does not sit on the agent server |
| Agent machine | Only a pass for one run |

**Where to keep keys.** Two servers are better: a small one with the keys and a separate one for agents. While the owner works alone, one server is enough to start. But then an escape from an agent machine gives away everything on the server.

## 10. What this changes in older documents

| What | Decision |
|---|---|
| The **sluice** repository | Brought back from the archive on 2026-12-21 |
| The **plow** repository | Stays in the archive; its name is not used ([ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)). shepherd is new code in the vizzori repository, as a separate program |
| **FEAT-0** | Do not delete. Of 47 plow requirements we take 1 as is, change 22, 8 wait and 16 go. Of 19 sluice requirements, 15 are needed now and 4 wait |
| **FEAT-2**, the tree of budgets | Removed 2026-12-21. No mandatory requirement asks for it. If needed, we bring it back from git history |
| **FEAT-3, FEAT-4**, the console for plow | Removed 2026-12-21. We will write the requirements for one page from scratch |
| **ADR 7** | Stays; we were wrong to mark it for removal. It needs an amendment: it says every model request goes through the gateway, but review reaches the model without it |
| **ADR 2** | Changed 2026-12-21: sluice stays a separate product, but review reaches the model without it |
| **ADR 8, 9, 12, 13** | Stay, with the changes from section 2 |
| **ADR 4** | Goes: the team's CI no longer sets the order of steps; our program does |
| **ADR 20**, everything in Rust | Narrowed 2026-12-21: only the gateway is in Rust |

## 11. Why not ready-made platforms

The decision is made. Here are only the reasons, so that it is not reopened. Everything is per the documentation as of 2026-12-21.

| Platform | What does not fit |
|---|---|
| Claude Code in the cloud | Opens PRs only on GitHub. Schedules are tied to one person |
| Devin, Grok Build (formerly Cursor's agents) | The code sits with the vendor. Devin supports self-hosted GitLab only on an expensive plan |
| OpenHands | Pauses work after 12 hours, and this cannot be turned off. If the machine is gone, the files are gone |
| Coder Agents | No more than five agents at once, one host in the free version. We found no schedules. Documentation pages disagree on whether Bitbucket is supported |
| Roomote | No Keycloak sign-in in the free version, no money limit |
| Agents inside GitLab | GitLab only. Canceled work cannot be continued |

## 12. What we need from the owner and what to trust with caution

**Needed from the owner:**
1. Which Linux server can be used for agents, and whether it has `/dev/kvm`.
2. Which repository we take first. Preferably one where CI on new branches sees no secrets.
3. Whether company code may be sent to the model provider.

**Caution:**
- We have not created a single agent machine, and we have not built or run sluice. The experiment was only with the agent program.
- We do not know whether the provider stops charging when a response is cut off. Check this with a small key before promising anything about "stop".
- 5 minutes between snapshots, 10 seconds for "stop" and the number of tasks per server are our own numbers.
- Two reviewers checked this text, and their findings are in. Nobody reread it after the edits.
- The "tests before code" order and the split of the pipeline between the clean machine and the team's CI are our sketch for the requirement of 2026-12-23. No task has been run this way. The cost of the second agent and of the mini environment has not been estimated.
- We have not checked the Claude Code license for other teams inside our product.
- There will be more programs to watch: 7 instead of 4, and 8 with the package store. That is a lot for one person, so the pieces go one at a time.
