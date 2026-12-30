# Services we need

Date: 2026-12-21. This is a proposal; the owner decides. None of our services has been deleted. The old Vizzori repository was deleted on 2026-12-21 to free the name, and plumb was renamed to vizzori. plow was archived on 2026-12-21. sluice was archived and brought back the same day. One line linking here was added to the earlier plan. Amended 2026-12-22: the trial passed, and review is now a set of reviewers ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [Reviewers](reviewers.md)).

**Question.** What of the planned work is really needed, if everything except loam may be deleted. This takes into account the [requirements](requirements-only.md), [our plan](start-with-review.md) and the [comparison of two architectures](two-architectures-compared.md).

**What changed the same day.** Decided: ready-made platforms do not fit, and we run agents ourselves. Running our own agents is now the main path; details in [Running our own agents](own-agents.md).

**Terms:**
- **PR**: a proposed code change; in GitLab it is a merge request. **Host**: GitHub, GitLab or Bitbucket. **CI**: automated builds and tests on the host.
- **Review program**: ours; CI starts it, it does its work and exits. **Reviewer**: one check inside the review program, with its own task, tool, model, limits and mode, for example "bugs" or "naming". A reviewer **in shadow mode** runs and records its result but writes nothing in the PR. **Sweep**: a run of the review program once an hour that looks for PRs without a result. **Service**: a program that is always on and needs watching.
- **Agent machine**: an isolated, disposable computer inside a server, where the agent works. **shepherd**: the program that creates and deletes such machines. **Gateway**: the program between the agent and the model; it hides the key and counts money.
- **API**: a way to control a program from another program. **ADR**: a recorded decision. **FEAT**: a folder that describes one large task. **Piece**: a number from the earlier plan.

## 1. Answer

**No service is needed now.** One review program of our own, with several reviewers, is enough. It also asks people questions.

**Later we write four more programs of our own:**
- **the gateway** and **shepherd**, to run agents;
- **the closed part**, which holds the GitHub or GitLab key, checks people and changes, and pushes code;
- **the page**, one place for everything.

Beside them, three ready-made ones: the Postgres database, Keycloak for sign-in, and Incus, which creates machines for agents. That makes seven to watch. If the company already has Keycloak, six. If we need our own package store, one more.

**sluice came back from the archive on 2026-12-21:** it is the gateway. **plow stays in the archive:** it cannot create a machine, and its requirements live here. vizzori stays our product, but inside it is almost all new. loam is not touched.

We take ready-made the one that looks for bugs, and the agent program itself. What checks with which model is set for each reviewer separately. Running, protection and money are ours.

**The cost.** Until there is a page, four requested things are missing: sign-in through Keycloak, one place, a list of agents' work on a feature, and settings that take effect at once.

**First step, no code.** Run `/code-review` in Claude Code on 5 to 10 existing PRs and mark what was worth fixing. If less than a third is useful, we do not build the review program and choose the plan again. Done 2026-12-21, without marks. Decided 2026-12-22: a reviewer is needed. The one-third rule holds under any count: later 38% were fixed, and 68% were correct. The numbers are in [Notes](README.md).

## 2. What stays and what goes

| What | Decision | Why | What instead |
|---|---|---|---|
| **loam** | Stays | Decided | |
| **docs**, this repository | Stays, but slims down | Of 178 requirements, 66 go: all of FEAT-2, 3 and 4, and 16 plow requirements. Of 61 vizzori requirements, about 16 will be useful | Later it can move into the vizzori repository: loam keeps its own documents in its own repository |
| **vizzori**, the name and the repository | Stays | It is our product: review, the question to a person, the page | |
| **vizzori**, the old bug-finding code | Proposed: freeze it and delete it after the trial; the owner decides (section 10, question 2). The trial passed 2026-12-21 | It was never run with a real model; 1000 to 1200 more lines with tests are needed before the first run. This is an estimate. The ready-made one was checked 2026-12-21 | The bugs reviewer: Claude Code with our task text, started by the review program. The second option: a plain request to the model |
| **vizzori**, the rest of the old code: the service, databases, learning, rule storage, the old path to the model | Proposed: remove it after the trial; the owner decides (section 10, question 2). The trial passed 2026-12-21 | It is 61% of the code. A program that does its work and exits does not need it | |
| **sluice** | Stays, back from the archive | It is our gateway. Half is ready, but no request reaches the model yet | For review, the model provider's limit is enough, one per review key |
| **plow** | Stays in the archive | Its core is a 116-line stub that cannot create a machine. Its tests check a work order that does not suit us | A new shepherd. Of 47 plow requirements we take 23, almost all with changes |
| **Tree of budgets** (FEAT-2) | Removed 2026-12-21 | No mandatory requirement asks for it | A limit per team per month |
| **Console** (FEAT-3, FEAT-4) | Removed 2026-12-21 in its current form | It controls plow, and plow will not exist | One page of our own |

We need no new repositories of our own: everything new goes into vizzori as folders. One exception was decided on 2026-12-22: the page has its own repository ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). Details, with names, are in [Projects and names](projects-and-names.md).

The old diagram has 35 parts: 26 programs and 9 stores. Counted the same way, the new one has 9 of our own: Collect, Think, Publish, the page, the closed part, the gateway, shepherd, the database and the snapshot folder.

## 3. Diagram

A larger diagram with a stage switch is on [a separate page](https://claude.ai/artifact/Qa7MbvY88wV2WRiSWXNAPp).

```mermaid
flowchart LR
  people(["People"])
  host["Code host<br/>GitHub, GitLab, Bitbucket"]
  subgraph ci["Review program, three CI jobs"]
    collect["Collect<br/>read-only key"]
    think["Think<br/>reviewers: bugs, naming<br/>model key"]
    publish["Publish<br/>key for comments"]
  end
  sweep["Hourly sweep, until stage 4<br/>PRs without a result, reminders"]
  req["Team requirements<br/>files, a ticket or nothing"]
  gloss["Team glossary<br/>any markdown"]
  model["Model providers<br/>hold the outer limit"]
  subgraph srv["Our server, the keys for agents live here"]
    page["Page, stage 4<br/>no keys"]
    kc["Keycloak, stage 4"]
    closed["Closed part, stage 3<br/>host key"]
    db[("Postgres, stage 3")]
    gate["sluice gateway, stage 3<br/>model key"]
    packs["Package store, stage 5<br/>passwords to private stores"]
  end
  subgraph work["Agent server, Incus runs here. None of these keys"]
    shepherd["shepherd, stage 3"]
    vm["Agent machine, stage 3<br/>one per run, holds a pass"]
  end
  people --> host
  people --> page
  host --> collect --> think --> publish --> host
  sweep <--> host
  req --> collect
  gloss --> collect
  think <--> model
  page --> closed
  page --> kc
  closed --> kc
  closed <--> db
  gate <--> db
  closed <-->|"code and PRs, questions, settings"| host
  closed <-->|"pass, spend, stop"| gate
  shepherd <-->|"takes tasks, hands in snapshots"| closed
  shepherd <-->|"messages, work log"| vm
  vm -->|"the only way to the model"| gate
  gate <-->|"requests with the key"| model
  vm --> packs
```

**Where the settings live.** At first the review rules are a file in the main branch. It says which reviewers run, on which models, with which limits, and where the glossary is. Right after the review service (since 2026-12-30, [plan](admin-plan.md)) they live in the settings store in the closed part's database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)); a team needs no settings repository. Once the page exists, settings are changed there, the closed part writes a new version, and the next review already sees it. It is visible who changed what, and the change can be reverted.

## 4. When each part appears

Stages are larger than the pieces of the plan; piece numbers are in brackets.

| Stage | Ours | Ready-made | What to watch |
|---|---|---|---|
| **1. Review** (1, 2 and 3) | The review program: Collect, Think, Publish. Reviewers: bugs first, then naming in shadow mode. Replies to objections. The hourly sweep | The host's CI, Claude Code, model providers | No services. Once a week, check that the sweep is alive |
| **2. Question to a person and another team** (4, 5) | The same review program. A record of who was asked, about what, by which day, and who is next. A guide: how to install it, what is stored, how to remove it | Host notifications | The same |
| **3. Our own agent** (6–8) | The gateway, shepherd and the closed part. Runs are started by hand | Claude Code as the agent, Incus, Postgres | While runs are started by hand, they need to be on only during tasks |
| **4. One place** (9) | The page. shepherd works on its own from a task queue. The sweep and reminders move here from CI | Keycloak | 7 programs: 4 of ours and 3 ready-made |
| **5. Schedules, a second host and a second team** | Schedules, each team's share of machines and money | Package store | 8 |

**Stage 3 comes in three pieces:** an isolated machine started by hand, then the work outlives the machine, then check and PR. What each one can do and how we check it is in [Running our own agents](own-agents.md).

**Order.**
- **Decided 2026-12-23: agents appear one after another.** A simple agent first (stage 1), then an agent that learns (stage 2), then an agent that does the work (stage 3), and so on ([Roadmap](roadmap.md), section 2.1). This replaces the earlier order for working alone, stage 1 then 3. A simple question to a person is still built at stage 1: one question, one addressee, a deadline. While the owner works alone, the addressee is the owner. Only the bugs reviewer can ask it, and only about security, data loss or breakage. Reminders and "who is next" come with stage 2. The page is needed when more than 10 PRs and tasks are open at once. The number is ours; correct it.
- **With a second person or another team:** the same order. The gateway and shepherd are built in parallel and switched on after stage 2 ([Team roadmap](team-roadmap.md), section 3).

**What the server can do and CI cannot:**
- show everything that waits for you in particular, and all agents' work on one feature, even across repositories;
- let people in with their company account;
- change settings at once, show who changed them, and roll them back;
- pass your message, "stop" and "continue" to the agent from a phone;
- pause the work of a person who left, and a schedule whose last 3 results nobody looked at. Looked means pressed "seen", answered, merged or closed. Simply opening is not recorded.

If shepherd does not answer, the page shows "unknown", not "working".

## 5. Rules without which this is unsafe

One AI defended the old design and looked for what we would lose. It found no case for keeping sluice and plow, but it demanded conditions. Another went through every case in the requirements and added its own.

**Review.** Since 2026-12-22 these seven rules are recorded in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), for each reviewer. The same day [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) changed rules 1–3: the three jobs became processes of the trusted service, CI only wakes it, and CI holds no model key.
1. **Three jobs with different keys.** Their definition and the review rules are read from the main branch, not from the PR. Otherwise the PR's author rewrites the job and takes the keys. The team's settings file, its notes for reviewers and the glossary are read the same way: from the main branch or from the settings repository. The reviewers themselves come with a pinned version of vizzori.
2. **The ready-made AI only reads the code folder.** It runs no commands and cannot write to the host. We do not pass it settings from the code under review. A normal Claude Code run picks them up. So the flags `--bare`, `--restricted` and `--setting-sources user` are needed; `--bare` alone is not enough. The flags are the same for each reviewer on Claude Code. The first check is a PR with malicious settings, for all reviewers.
3. **Anyone who can write to the repository can read every model key in CI.** While the owner works alone, a small money limit on each key is enough. Before the second person and the first agent, the keys go away: the provider gives short-lived access, and only to a run from the main branch. CI on the agent's branches runs without secrets.
4. **Our program remembers findings, not the AI.** Otherwise a security finding would simply vanish on the second run. A finding is recognized by its place and kind; the reviewer is only a label on it. So two reviewers do not show one finding twice. The record lies in the PR, with a copy in the run files. If the record was edited or erased, we write "did not happen".
5. **If review did not happen, it is visible, for each reviewer separately.** The PR carries a deadline: "no result by 14:30 means it did not happen". The hourly sweep looks for such PRs. The result always shows which files were read, which were not, and which requirements were compared. We take this from the run record, not from the AI's words.
6. **If a PR changes tests, CI, review rules, reviewer files or the glossary,** the program sets a "checks changed" label, and a person looks at the PR. At stage 1 a team may turn off the bugs reviewer. Then the PR message carries the line "bugs: off (team settings)". A ban on turning it off comes with the settings repository at stage 2. We chose this default; the owner may change it.
7. **The main branch is protected before the first connection.** The review program cannot approve or merge. From the AI's text it removes lines the host would execute, such as `/approve`, and anything that looks like a key.

**Where rules 1, 3 and 7 are not easy to meet.** On GitHub, branch protection in a private repository exists only on a paid plan. GitLab takes the job definition from the PR author's branch, so there it lives in a separate repository. On Bitbucket Cloud we found no way to take it from anywhere but the author's branch. The host order is: GitHub first, then GitLab, later Bitbucket with the same three jobs. Before Bitbucket we will check on a trial repository how Bitbucket Pipelines takes settings from the main branch. Review is not tied to one host.

**People:**

8. **Agents have their own account; create it before stage 1.** An answer counts only if the person asked gave it, that person has the right, and the answer was not edited. A security finding cannot be closed by an answer in the PR; it stays visible.
9. **The closed part checks a decision made on the page.** It checks by itself who signed in and what they may do. A compromised page can still act for whoever is signed in. So a confirmation by fingerprint, face or PIN is needed to close a security finding, raise a limit, allow a change to checks, push code where CI sees secrets, or change the rules, the test commands or who looks. The closed part shows the confirmation window, not the page. The page shows everything that came from an agent only as plain text.
10. **A person's "stop" always works,** even when the database or the host does not answer. First the gateway closes the pass, then shepherd deletes the machine.
11. **Nobody raises their own rights or limit;** another person does it. While the owner works alone, the owner does it from a separate administrator account. Administrator sign-in to the host, the server and Keycloak always needs a second factor.

**Agents:**

12. **The agent machine holds neither the host key nor the model key.** It holds only a pass for one run. The network is closed from outside the machine; only the gateway is open, and later our own package store.
13. **Everything that leaves the machine is untrusted.** We check it apart from the key, then push. A line such as `/merge` is scrubbed.
14. **Another agent writes the tests before the code, a person approves them, and we run them:** in a clean machine and in the team's CI. An agent's word "done" is not trusted. The order of steps, a requirement of 2026-12-23, is in [Running our own agents](own-agents.md), section 3.

The full list of twelve rules, and from which piece each is needed, is in [Running our own agents](own-agents.md).

## 6. Running our own agents

**The old model is right in the main.** A disposable machine, no keys inside, the only way to the model through the gateway, code checked before it is pushed. We change one thing: the work must not die with the machine.

| Part | What we do |
|---|---|
| **shepherd** | Written from scratch, in TypeScript, in the vizzori repository as a separate program |
| **Gateway** | We continue sluice in Rust. 1100–1800 lines left to write without tests; this is an estimate |
| **Agent machine** | A real virtual machine for each run, created by Incus. It needs a server that allows this |
| **Agent program** | Ready-made, Claude Code first. It lives inside the machine |

**Checked in practice,** without a real model: Claude Code works with a pass instead of a key. Killed in the middle of work, it continued in another folder. A message sent along the way reaches it. A real isolated machine has not been created yet.

Details, and the reasons for not taking ready-made platforms, are in [Running our own agents](own-agents.md).

## 7. What we take from the old code

Almost no code moves; the ideas do.

- **From the old vizzori code:** the task texts for the model, verification of each finding by a second request (now each reviewer has its own task text and verification), the rule "an unclear answer is a failure", and the line checks. Two mistakes we do not carry over: a finding's number depends on its words, and a withdrawn finding disappears without a trace.
- **From sluice:** everything. The control part passes its own tests, though we have not run them ourselves. Tests for the missing half are already written.
- **From plow:** the list of lines the host would execute, such as `/approve`, the list of queries to the host, and 23 requirements.
- **From this repository:** the notes on hosts in [hosts](../hosts/README.md).

**New code is in TypeScript, and the gateway stays in Rust.** loam is written in TypeScript, and the development computer has Node but not Rust. The cost: not one line of the old vizzori code moves as is, and CI needs Node. This narrows [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md).

## 8. How to remove things without losing anything

1. **Commit and push this repository.** 21 new files and edits to 17 more existed only on the local disk. Among them were FEAT-4, ADR 21 and 22, and the whole research folder. Done 2026-12-21: all of it was pushed to the main branch on GitHub, commit 49b31ad. FEAT-4 was removed later, commit c18f80c.
2. **sluice came back from the archive on 2026-12-21.** It had been archived the same day on our advice, before the decision to run agents ourselves. plow stays in the archive.
3. **In vizzori, start the new code beside the old.** Remove the old code in a separate commit once the ready-made review passes the trial, if the owner agrees (section 10, question 2). It stays in the history. The trial passed 2026-12-21; the owner decides.
4. **Documents in one change:** remove FEAT-2, 3, 4 and ADR 16, rewrite FEAT-0 and FEAT-1. FEAT-0 is no longer deleted. Done 2026-12-21 in commit c18f80c: FEAT-2, 3, 4, ADR 16 and also ADR 17 were removed. FEAT-0 and FEAT-1 still need rewriting. Earlier this item said one error would remain, because of a link in ADR 16. That was incomplete: ADR 17 linked to ADR 16, and ADR 21 to ADR 17. ADR 17 was removed, and ADR 21 now links to the old version of ADR 17 in git. loam reports 0 errors and 15 warnings.
5. **Decisions (ADR).** Staying with changes: 7, 11, 21. Changing: 1, 2, 3, 5, 6, 8, 9, 12, 13, 15, 18, 19, 20, 22. Going: 4, 10, 14, 16, 17. This is an estimate from the text of the decisions. The changes: [ADR 7](../architecture/adrs/0007-own-narrow-gateway.md) says every model request goes through the gateway, but review reaches the model without it; [ADR 11](../architecture/adrs/0011-fail-closed.md) has examples about plow; [ADR 21](../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md) relies on the removed ADR 17. Done 2026-12-21: in place of [ADR 1](../architecture/adrs/0001-five-repositories.md), "five repositories", we recorded [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md) on repositories: everything new goes into vizzori as folders. [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md) was narrowed, [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md) changed, 16 and 17 removed. ADR 4, 10 and 14 will be removed when FEAT-0 is rewritten. One rule of ADR 14 stayed in ADR 23: loam and sluice depend on nothing, vizzori may use either of them and needs neither, and there is no shared contracts package. The rules of section 5 were meant to go into a new ADR in place of ADR 1, but ADR 23 does not have them. On 2026-12-22 they were recorded in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), for each reviewer. We chose the place; the owner may change it.

## 9. Where we change our earlier advice

| Before | Now | Why |
|---|---|---|
| Fix vizzori and compare the three blind | Ready-made review first; do not fix vizzori | Deleting is allowed, and the fix would come before it is clear whether vizzori is needed |
| Write in Rust | TypeScript, with the gateway in Rust | We take almost none of the old code, except the gateway |
| First a trial of ready-made platforms, our own run as the fallback | Our own run at once | Decided: ready-made ones do not fit |
| sluice to the archive | Back from the archive | The gateway is needed before the first agent |
| Cut the documents one feature at a time | Remove FEAT-2, 3 and 4 at once | They are about budgets and the console, not about running agents |
| Our own page after our own agent | Right after the second person | A question to another person is hard to check without sign-in |

**All five changes from the [comparison](two-architectures-compared.md) are in:**
- the blind pass: we write the AI's task text, so the first request does not see the PR description;
- the "checks changed" label: rule 6;
- the rules on people: rules 10 and 11, the list in section 4;
- the page earlier: section 4;
- polling the host as a fallback: if CI does not fit, a small program starts the review program in a loop. That is already a service.

## 10. What the owner decides

1. **sluice came back from the archive** by a decision of 2026-12-21. plow stays in the archive, and its name is no longer used: decided 2026-12-21, recorded in [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md). Questions 1, 4 and 10 of the earlier plan fell away.
2. **Freeze the old vizzori code for now, and delete it once the ready-made review passes the trial?** It is about 12,000 lines. Recommended: yes. The condition is met: the trial passed 2026-12-21, and on 2026-12-22 it was decided that a reviewer is needed. Whether to delete is the owner's decision.
3. **New code in TypeScript?** Decided 2026-12-21: yes; only sluice is in Rust ([ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md)).
4. **Keep the name plumb?** Decided 2026-12-21: the product is called Vizzori, and the plumb repository was renamed to vizzori. The word plumb was replaced in the documents the same day. Details are in [Projects and names](projects-and-names.md).
5. **Start the trial with no code of our own at all?** The ready-made review on GitHub can write to the PR by itself. That is enough for a trial. It is not enough for regular work: it does not promise to report a failure honestly, and it can lose a security finding. Recommended: yes, but only as a trial. **Decided 2026-12-22.** The trial passed on 2026-12-21 with no code of our own, on `/code-review` in Claude Code. On 2026-12-22 it was decided that a reviewer is needed, and that reviewers differ and are configurable: [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), with the design in [Reviewers](reviewers.md).

**Stage 1 still needs answers:**
- how much money per month for the review key. A Claude subscription does not fit runs from CI in this mode; an API key is needed, and each review is paid for. The first runs with the key will set the per-run limits: the trial ran on a subscription, and we have no price for one review;
- whether the owner agrees with the defaults we chose without asking. At stage 1, one Anthropic key. Opus 5.5 checks bugs: it is the only measured setup. Haiku 5.5 checks naming, in shadow mode. It starts writing to PRs once at least 20 of its findings are marked and at least a third of them are useful. The first naming trial runs in the new vizzori code with its glossary, once that code exists. At stage 1 a team may turn off `bugs`, and this shows in every PR (section 5, rule 6). Any of this can be changed;
- whether company code may be sent to the model provider;
- which GitLab the company runs, and which GitHub plan is in use. Rules 3 and 7 depend on the plan.

Questions 2, 8 and 9 of the earlier plan still wait for an answer. Questions 3 and 5, about the trial table and the money for it, were closed on 2026-12-22. Questions 6 and 7 will be rewritten: they are about the old trial and about plow.

**The agent also needs:** a Linux server that allows virtual machines, and a first repository where CI on new branches sees no secrets.

## 11. What to trust with caution

- We ran the agent program with a fake model, and `/code-review` on 10 earlier PRs (the trial of 2026-12-21). We have not run our own review program, sluice or an isolated machine.
- We have not checked whether the Claude Code license allows giving it to other teams inside our product. If not, the reviewer on Claude Code switches to a plain request to the model.
- Claude Code counts the per-run limit of a reviewer by itself and may exceed it slightly. Each reviewer has its own limit. The only hard limit is the monthly one at the provider, per key.
- On free GitHub the hourly sweep uses about a third of the monthly CI minutes per private repository. So there is one sweep for all of them. Free GitLab.com has even fewer minutes. The minutes of review itself grow with the number of reviewers.
- The sweep can run late or not at all. In a public repository GitHub turns it off after 60 days without activity. On GitLab, before stage 4, a person's answer is noticed only by the next sweep.
- The research and the debate were done by AIs of one family; they can make the same mistakes.
- We have not estimated how long the new review program will take to build.
- That is many programs for one person: 7 or 8. So the pieces go one at a time, and we can stop after any of them.
