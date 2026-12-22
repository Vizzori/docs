# Where to start: review, then escalation, piece by piece

**What changed on 2026-12-21.** The order of stages and the fate of vizzori, sluice and plow were revised; see [Services we need](services-we-need.md). Where the documents disagree, the newer one is right.

**What changed on 2026-12-22.** The trial ran on 2026-12-21. Decided 2026-12-22: a reviewer is needed. Review is now a set of configurable reviewers: [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), with the design in [Reviewers](reviewers.md). This replaced the trial's decision table. The main places below are corrected; the rest about the trial stays here for history.

Date: 2026-12-20. This is a proposal, not a decision: the owner decides. No other project documents were changed.

**What was corrected.** This note used to say "the system does not need rebuilding". That was wrong: we only checked whether the architecture blocks the new order. Now we checked the architecture itself; the answer is in sections 1 and 4.

**Clarified 2026-12-20.** Three requirements; the plan is rewritten for them:
- a team's requirements may live anywhere; loam is optional. For review this is already decided: vizzori takes any text with its source named (CONTRACT-CONTEXT), and we narrowed it by mistake. For plow, [ADR 6](../architecture/adrs/0006-plow-works-without-loam.md) allows five sources; "plain files" must be added to them;
- the code host may be any: GitHub, GitLab, Bitbucket. This is already decided in [ADR 15](../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md), but only for plow;
- not every task needs to stop in the evening and continue in the morning. Some tasks run on a schedule, and some must not be interrupted. Our requirements have no recurring tasks at all.

**What it replaces.** In [What we need](what-we-need.md): the order from section 6 and all step numbers in the other sections. The list of needs and the list of problems in the documents stay in force.

**How it was made.** First, AI agents went through the code, review as people see it and escalation, then drew up a plan and criticized it. Then three designed the system from scratch without reading our decisions, three tried to refute ours, one walked a person through ten situations, two judged and cross-checked, and two more checked this text. The main points were verified against the files.

**Terms:**
- **PR**: pull request; GitLab calls it a merge request. **CI**: the system that builds and checks code.
- **Code host**: where the repository lives, for example GitHub, GitLab or Bitbucket. **Connection**: a small part that knows one host.
- **Ready-made reviewer**: someone else's review that we do not have to build, for example Claude's.
- **vizzori engine**: the part that finds bugs and verifies them with a model.
- **Publisher**: a small part of vizzori that we do not have yet. It writes findings to the PR. It has no model and cannot approve.
- **Call**: one question to one named person. Here the word "escalation" means only this. Since 2026-12-22 escalation also means moving to a stronger agent ([Roadmap](roadmap.md), section 3).
- **Case**: one record of a PR or a task. It holds people's words, questions, findings, runs and spend. It outlives the machine the agent worked on.
- **Run**: one attempt by an agent in one machine. A person, a schedule or an event starts it.
- **Schedule**: a file in the main branch. It says when to run what, who is responsible and how much may be spent.
- **Snapshot**: a copy of the agent's edits saved outside the machine, so work can continue from that point.

---

## 1. The answer

**The architecture fits halfway.**

- **Protection fits.** Keys live outside the agent machine, the machine is disposable, code is checked before it is pushed, rules come from the main branch, and the bot does not approve.
- **We keep building the review engine.** It finds bugs and verifies them itself. We fix its weak spots in pieces 2 and 3; only the trial will show its quality.
- **How the agent works in plow does not fit.** It gets everything once and returns the result once. It cannot be corrected along the way, its work cannot be watched, and "stop" closes the task for good. "Like Claude Code in the cloud" will not grow out of this.
- **Review starts too heavy.** The first finding needs a permanent service, a database and our own gateway to models. A command in CI is enough.
- **Five parts are missing:** the publisher, calling a person, a shared record of a PR and a task (the case), saving the agent's work once the machine is gone, and runs on a schedule.

**Rewriting everything is not needed, but there is a cost:**
- amend at least ten decisions (ADR 1, 2, 4, 6, 8, 9, 10, 12, 13, 15);
- rewrite the requirements for plow and part of vizzori's requirements;
- freeze sluice until piece 7.

Now this is cheapest: the plow core is still a stub. But about 15 thousand lines of tests and stand-in parts are already built around the old order, and some of them will go. We did not estimate how much work this is.

**The order stays, but a short trial must come first.** vizzori is almost written, but nobody has run it with a real model. A ready-made reviewer may turn out to be no worse.

**Only piece 1 is worth promising now.** It decides whether to start piece 2. After each piece we can stop, and what is done stays useful.

**There are no deadlines here: there is nothing to measure against yet.** After piece 1 we record how long it took and name a deadline only for piece 2. The same after each piece. If a piece takes twice its deadline, we stop and cut it smaller.

## 2. What people need and what stands in the way

The needs come from [our research](what-people-need-from-cloud-agents.md). It is about cloud agents, so applying it to review of ordinary PRs is our own transfer.

| What people need | How well confirmed | Where we cover it |
|---|---|---|
| Check the result quickly and honestly | Strongly | Pieces 1–3, tests in piece 6 |
| An honest state and a call at the right time | Strongly | Pieces 2 and 4 |
| Step in, stop, correct | Strongly | Piece 7 |
| Findings lead to edits in the same PR | Moderately | Pieces 3 and 8 |
| Lose nothing | Moderately | Piece 7 |
| Clear limits: who sees what, what it costs | Moderately | Pieces 5 and 9 |

**What stands in the way now:**

| What we found | Why it matters |
|---|---|
| No requirement says who brings a person's PR into vizzori and who writes findings back | Even if all four products are built, review will not appear in an ordinary PR |
| Of 178 requirements, about 36 directly let a person see or do something. 21 of them sit in the last two features | More than half of what a person will see is put off to the very end |
| Nine different things are called "escalation" or something similar. Some of them do not call a person and only spend more on the model | It is unclear what to build |
| In 10 of the 15 waiting reasons in plow, the addressee is "the team" | When everyone is called, it is easy for nobody to answer |
| Waiting, commands and the inbox are tied to a plow task | A person cannot be called about an ordinary PR |
| Across all five repositories 9 PRs are merged, with one live author | There is nobody yet to test escalation on |
| The smallest of these PRs adds 716 lines | Neither a person nor a machine will read such a PR properly |

## 3. Pieces

| # | Piece | What a person gets | Size |
|---|---|---|---|
| 1 | Trial and our own command | You check a branch before the PR and know whose findings deserve attention | medium |
| — | **Fork:** every reviewer is of little use; we do not build piece 2 and choose again | | |
| 2 | Review in the PR | The author sees a few findings or an honest "not checked" | large, in two steps |
| 3 | Review holds a conversation | You fixed or objected and got an answer | medium |
| 4 | Escalation | One person is asked about one thing when only they can decide | medium |
| — | **Fork:** no other team is named; we do not build piece 5 | | |
| 5 | A second team | Another team installs it on its own and knows its money limit | medium |
| 6 | A ready-made agent under our review | The first scheduled work and a list of what the ready-made agent lacks | small |
| — | **Fork:** the ready-made agent has everything it needs; we do not build plow | | |
| 7 | Our own agent, the narrowest | Hand over a task and leave, then take the result. Correct or stop it when you want | large |
| 8 | A PR without your hands | A ready draft PR and edits for findings | large |
| 9 | One place | Sign-in through Keycloak and a "waiting for you" list | large |

Small: almost no new code. Medium: one new part. Large: several parts at once; cut it again before building. plow is needed by pieces 7 and 8, and partly by piece 9.

Without a second live person, pieces 1–3 remain; without another team, pieces 1–4. Piece 6 can be done alone.

### Piece 1. Trial and our own command

**a) Today, with no building.** The [`/code-review`](https://code.claude.com/docs/en/code-review-local) command in Claude Code looks at your branch; it works with any plan, and the host does not matter. For review to arrive in the PR by itself, each host needs its own setup. GitHub: the `/install-github-app` command, admin rights and an API key. GitLab: GitLab Duo, CodeRabbit or a Claude job in CI, which is still beta. Bitbucket Cloud: CodeRabbit. Over 5–10 PRs, note whether you opened the review before merging and what you changed. If five PRs in a row are merged without a look, piece 2 shows findings in the terminal, before the PR is opened.

**b) Blind comparison.** Three reviewers look at the same old changes: vizzori, a ready-made one (`/code-review`: it exists on any host) and one plain request to the same model. About half of the changes come from loam, half from a repository without loam. We count the result for each repository separately. You put marks without knowing the author: "would fix", "right but minor", "wrong", "repeat".

- **Fix vizzori first.** It forces the model to answer through a tool, and Claude Opus 5.5 [answers such a request with error 400](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5#forced-tool-use-is-not-supported). Also raise the limit on answer length: the model's thinking counts toward it.
- **Run the engine directly, without the service, the database and sluice.** It needs a model, a code archive, ready rules and a list of earlier findings, empty for the trial. We need to write a `vizzori review` command and our own model connection; the code has a place for it. The command stays useful after the trial: it looks at your branch before a PR is opened. The money limit sits at the provider.
- **Build vizzori for Windows in CI.** There are no ready builds.
- **Turn off verification by a model from another provider.** vizzori has it on by default, and we will have a key for only one provider. Since 2026-12-22: another provider for a reviewer means a second review key with its own monthly limit and its own "think" job in CI.
- **Turn off the random deep check** for the trial. Now vizzori adds it to about 5 reviews in 100, and that spoils the count of money. A setting is enough.
- **First 5 changes**, to see that a review runs to the end. Then 12–15 in total, half of them large, as in real life.
- **Fairness.** Check each change in a copy without later commits, otherwise the reviewer will peek at the fixes. Bring all findings to one form, no more than three from each reviewer. Since 2026-12-22 each reviewer has such a limit of its own, plus one for the whole PR.
- **A separate run with requirements.** vizzori accepts any text and does not need loam: you name files or give the task text. All three reviewers get the same text; otherwise we compare who got the requirements, not quality.
- **Fix the requirement check first.** The program does not check that a requirement quote is real. Verification does not see the requirement that is broken. A large requirements file can break the whole review. If no requirements were given, the answer does not show it.
- **The requirement check itself is not what sets us apart.** [CodeRabbit](https://docs.coderabbit.ai/guides/linked-issues) already checks a PR against its linked issue; Qodo and Greptile describe something similar. What can be ours is different: the program checks the quote, and it is visible what was compared and what was not.

**Replaced by the decision of 2026-12-22.** The trial did not go as planned here: on 2026-12-21 only the ready-made `/code-review` was run, on 10 old PRs, without vizzori and without the plain request. Decided 2026-12-22: a reviewer is needed. We no longer pick one winner: the tool and the model are chosen for each reviewer ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)). The table and everything below it to the end of piece 1 stay for history.

**Write down the decision rule before the trial.** The numbers are ours; correct them now, not later. "Better" means: at least five more "would fix" marks, and no more "wrong" marks. Read from top to bottom and take the first row that fits:

| What came out | What we do |
|---|---|
| No reviewer's "would fix" got a third of the marks | We do not start piece 2 |
| The plain request is no worse than vizzori and better than the ready-made one | We take the plain request |
| vizzori is better than the ready-made one, and the plain request is worse than vizzori | We take vizzori |
| vizzori is better than the ready-made one only in the run with requirements, and in the repository without loam too | We take the ready-made one and keep this requirement check from vizzori |
| Everything else | A draw; we take the ready-made one |

**Why a draw goes to the ready-made one.** vizzori's code is already written, and it is a pity to drop it. But at equal quality a person is better served by something nobody has to install and fix themselves.

**If the ready-made one wins:**
- We freeze bug finding in vizzori. We keep verification: the dispute rests on it. vizzori has about 12 thousand lines of code in total.
- On GitHub the ready-made one writes to the PR by itself, so piece 2 shrinks to an honest status line. On GitLab and Bitbucket it still has to be run in CI and its result published, so we build the CI jobs and the connection anyway.
- We build our own where ready-made tools fall short: the dispute (piece 3), a question to one person (piece 4), a money limit per team (piece 5). Anthropic's cloud review partly handles the dispute: it reads replies. But only on GitHub and on paid team plans.
- Until piece 3 the PR author gets nothing from us that is better than the ready-made review.

**Enough when:** the changes are marked and the table picks one answer.

### Piece 2. Review in the PR

**What it looks like.** You open a PR and see: "Review in progress, started at 14:02". Then the same line changes:

> Done: 2 findings. Read 12 of 14 files, not read: `a.lock`, `b.svg`. There is a database migration. People have not looked yet. This is not an approval.

After a new push: "Checked up to commit `abc123`; new edits not looked at." Next to it is how to check again on this host: by a command in a comment, by a button or by a new push.

**Where it runs.** Since 2026-12-22 it is different: in the trusted service, which CI, schedules and host events only wake ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Below is the earlier option; we fix it together with FEAT-1. In the repository's own CI, without our server and without a database. There are three jobs:
- the first collects: it reads the PR and the comments and puts them in a file;
- the second thinks: it has a model key but no rights on the PR, not even to read;
- the third writes: it may comment but has no model. On GitHub and Bitbucket Cloud the job's own token is enough. On GitLab the [job token](https://docs.gitlab.com/ci/jobs/ci_job_token/) can only read comments; a separate one is needed, and it must be hidden as carefully as the model key.

Memory of past findings lives in the PR itself. It is fragile: anyone who can write to the repository can change it. For a start, that is tolerable. We keep it as a short visible line: on Bitbucket Data Center a hidden marker would become visible.

**What depends on the host.** The command, the result file, the rules, the case and the message texts are the same everywhere. For each host we write a connection and a short CI file. The first message needs three actions: read the PR, read the comments, write or update our own comment. Pieces 2–4 need four more: a finding on a line, a reply to it, the author's rights, a list of open PRs. "Approve" and "merge" are not on the list.

**Order.** GitHub first: the project is here. GitLab second, right after the first message and before findings on lines: a line and a token work differently there, and an error in the shared form is cheaper to find early. Bitbucket we check against the documentation; we write its connection when a live team uses it. The step is done when the same trial passed on GitHub and on GitLab. If there is no trial project on GitLab, we say so: "done on GitHub, not checked on GitLab".

**First check which event starts it.** Each host has its own, but the requirement is one: even with a merge conflict, a person sees an honest line. GitLab runs even with a conflict. Bitbucket Cloud [stops](https://support.atlassian.com/bitbucket-cloud/docs/pipeline-start-conditions/); a substitute has not been checked. On GitHub the usual `pull_request` run [stays silent on a merge conflict](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), and then there is not even an honest line. The `pull_request_target` event fires even on a conflict, but it has access to secrets. So in it we only read the PR's code and never run it. In public repositories GitHub [blocks it by default](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target); there it must be allowed separately.

**Step one, one message in the PR:**
- a build of the command from piece 1 that CI downloads. [ADR 1](../architecture/adrs/0001-five-repositories.md) already promises a one-off command, but it was postponed, and now there is only a permanent service with a database;
- the publisher and connections to GitHub and GitLab;
- cleaning the model's text before publishing: on GitLab a line beginning with `/` is a command, and `/approve` is among them;
- one message that is updated, and five different states: in progress, findings, no findings, failed, skipped. Since 2026-12-22 it has a line for each reviewer: what it did, how much it found, what it cost or why it failed;
- up to three findings inside it, each of 2 to 4 sentences: what will break and with what data. This answers the main complaint about such reviews, noise. Since 2026-12-22 each reviewer has its own limit, plus one for the whole PR: 5 findings by default;
- one check automatically, further ones on request. This answers the second complaint, a new round of findings after every push;
- a switch per PR and per repository. Since 2026-12-22 also per reviewer. A reviewer that is off shows as a line, for example "bugs: off (team settings)";
- review rules as a file in the main branch. Now they are entered into vizzori's database through its API. Since 2026-12-22 this file lists the reviewers and their settings;
- default money and time limits, and a list of unread files. Since 2026-12-22 the limits are set per reviewer and for the whole PR.

**Step two, findings on lines of code:**
- recognizing an earlier finding by place and kind, and a permanent number. Now the number depends on the wording, so the same bug in other words looks new;
- the findings themselves under the lines, so that each one can be answered.

**Not doing:** chat, one-click fixes, risk scores, confidence percentages, green checkmarks, PRs from forks.

**Enough when:** for ten PRs in a row you read the review before merging, and in at least three you changed code because of it.
**Stop if:** fewer than a third of the findings are useful, or you turned it off yourself. Since 2026-12-22 this rule applies to each reviewer separately: if fewer than a third are useful out of at least 20 marks, you move that reviewer to shadow mode or turn it off. The other reviewers keep working.

A second live person is best brought in already here.

### Piece 3. Review holds a conversation

**What it looks like.** You fixed something, asked for another check, and under the finding appeared: "Fixed, here is the line" or "Not yet: this path remains". You objected: "this is already checked in another file". vizzori read that file and answered "withdrawn", "I stand by it, here is why" or "not sure". The answer does not come instantly but when CI has run.

**Doing:**
- checking fixes: it is in the documents but not in the code;
- a scheduled sweep: it reads new edits and replies where CI does not start from a comment. If there is nothing new, we do not run the model and spend no money;
- reading people's replies from the PR. Only the service with a database can accept them; for a one-off command this has to be rewritten;
- other files for verification: now the model sees only the file with the finding, while in CI the whole repository is at hand;
- a third outcome of a dispute, "not sure". Now vizzori can only say "withdrawn" and "stands", and when in doubt it withdraws. For security and data loss this is dangerous. Both the requirements and the code need a fix.

**Enough when:** in five PRs with a second round, or over a month, whichever comes first, every earlier finding got an answer and none of the rejected ones came back.
**Stop if:** "fixed" turned out false for a serious bug. Then we show only "not yet" and "don't know".

### Piece 4. Escalation

**The ladder:**

| Rung | What happened | Whom we disturb |
|---|---|---|
| 0 | No findings, or the review failed | Nobody; one honest line |
| 1 | There is a finding | The PR author |
| 2 | The author disagrees; vizzori verifies | Nobody |
| 3 | A serious dispute remains | **One named person, not the author** |
| 4 | That person is silent for three working days | A backup or a manager |

**What it looks like:**

> Ivan, we need your answer on PR 123. vizzori thinks the change will drop a column that the old version still reads. The author disagrees: "the old version is gone". We verified and are not sure. Not looked at: other repositories. Who is right?

Ivan answers "the author is right", "vizzori is right" or "not for me, ask Olya".

**When we call.** The program checks every condition: the author answered "disagree", vizzori verified and did not withdraw, and the finding is from a short list (security, data loss, breaking what works). We do not look at the model's confidence percentage. For now the model decides which kind a finding is, so in the first weeks this has to be checked by hand. Since 2026-12-22 only the `bugs` reviewer may call. Findings of the `naming` reviewer never call anyone.

**Rules:**
- The program takes whom to call from a file in the main branch: a topic, its owner, a backup. The model does not choose the addressee, otherwise someone else's text could ping anyone.
- One call per PR. A daily limit per person works only within one repository for now; a shared one comes with the service. One reminder after a working day. "Ask Olya" passes on the same call.
- Silence never means "yes". A call does not block merging, but the PR shows: "Question to Ivan open for two days, no answer". If the backup is silent too, the question stays open, and nobody else is called.
- Our own failure (the model went down, the money ran out) is no concern of the code owner. Whoever watches vizzori must learn of it, otherwise one outage wakes everyone. The host may itself write to whoever triggered the run, but most often that is the PR author. So such a notice has to be built.
- For risky files, first turn on what the host itself can do: CODEOWNERS and a review request. On GitLab these are only on paid tiers, so our "topic, owner, backup" file stays the basis.
- In the first version the publisher does not compose advice: vizzori's answer has no such field. We show both sides as they are.

**Decide the form of the case before starting** (section 4). The call is stored inside the case: whom we call and who the backup is, why, what was asked, what was not checked, deadlines, the answer, how it ended.

**Where it lives.** For now in the PR itself; CI on a schedule sends reminders. Such a job may be late or go missing, so we count the deadline from the record in the case, not from the number of runs. If this gets in the way, the first permanent service with one database appears here.

**Start only when a second live person is named.** Until then a line "the dispute is not resolved, it is yours to decide" is enough.
**Enough when:** after 10 calls or two months, whichever comes first, at least half changed the code or the decision. A bare "ok" does not count. Alongside we count misses: reverts for which nobody was called.
**Stop if:** fewer than a third are useful. If there are fewer than five calls in two months, there is little to call about: we keep the line in the PR.

### Piece 5. A second team

**What it looks like.** The lead of another team sets everything up from a page, without us: a CI file, a key, a rules file. When the money runs out, the PR says: "Review did not run: the team's budget is used up; Anna can raise it. The code is not checked".

**Doing:**
- a monthly limit per team at the model provider itself. Our own gateway is not needed for this;
- protecting the key. An ordinary repository secret can be read by anyone who can write to that repository. The main way: short-lived access without a stored key; CI on all three hosts has it. Give it only to a run on the main branch: without a branch check, anyone who writes to the repository gets it. The fallback: a secret that only a protected branch sees. On GitHub in private repositories this is on paid plans, on Bitbucket Cloud only on Premium, and on GitLab it is a protected variable. An ordinary PR run gets neither, so we run on the main branch and only read the PR's code. Until pieces 4 and 6, while one person works on it, an ordinary run is enough. Check both ways on a trial repository. If a second person or someone else's agent comes before another team, we close the key before they come, that is, before pieces 4 and 6;
- the pages "what we store and how much" and "how to remove it".

**A permanent service** with one database is set up for a reason, not in advance. The reasons: a shared list across all PRs, exact reminders, one limit across many repositories, an instant answer where CI does not see comments. Piece 7 requires the service.

**Enough when:** the team turned review on without our help, hit the limit once, continued, and two weeks later review is still on.
**Stop if:** the team could not set it up on its own, or turned it off within two weeks.

### Pieces 6–9

They are described roughly on purpose; each must be reviewed before it starts. The numbers are ours.

- **6. A ready-made agent under our review.** We give ten real tasks to a ready-made cloud agent, at least three of them on a schedule or an event, and one longer than an hour. We start with a nightly report: the agent looks at failed builds and writes one report without changing code. A money and time limit per run is required. We choose the agent per host: Claude Code in the cloud [opens PRs only on GitHub](https://code.claude.com/docs/en/claude-code-on-the-web). GitLab has agents inside GitLab itself, some only on Premium and Ultimate, plus Devin, Cursor and Codex (beta). We count the result separately for GitHub and GitLab. Our parts check, call a person and add a fact: the new test fails on the old code and passes on the new. The outcome is a list of "what was missing". **If it is empty, we do not build plow.** The case, the calls and the review stay anyway. Before the first task: CI on the agent's branches runs without secrets or waits for your click, because it runs the agent's code. If the ready-made agent falls short, we first try the middle: [the agent runs at Anthropic, and the commands on your machine](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes). This is still beta, and the conversation is stored with them.
- **7. The narrowest plow, on the new way of working** (section 4). A task, a money and time limit, a visible work log, a patch in hand. By default a task runs to the end by itself, but it can be corrected, stopped and continued. If the machine is gone, a new one continues from the snapshot once, by itself. The schedule is a file in the main branch. A separate program creates and shuts down the machine, so "stop" does not wait for a command to finish. At first the page opens only from the owner's computer; sign-in through Keycloak is needed before the second person. Before that, three features that do not exist yet must be written: the code host connection, the CI connection and the vizzori library. We take the host where the team works. *Enough:* ten tasks handed over by other people, seven patches applied. *Stop:* people do not hand over a second time.
- **8. A PR without your hands.** The plow bot opens a draft PR by itself and edits it for findings. Scheduled runs do too, but with no more than one open PR per schedule. *Enough:* ten tasks merged without copying anything by hand. *Stop:* drafts pile up unread.
- **9. One place.** Sign-in through Keycloak, then LDAP and FreeIPA through it. At the top, "waiting for you": questions on both PRs and tasks. *Enough:* a person found on their own what is waiting for them. Schedules are there too: the last outcome, the next run, the spend. *Stop:* the host's notifications are enough for people.

### Where earlier requirements land

| Requirement | When | What moved |
|---|---|---|
| Review, then escalation | Pieces 2–4 | Unchanged, but a trial comes before them |
| Like Claude Code in the cloud | Piece 6 with someone else's agent, piece 7 with our own | Later, but now possible: plow's earlier way of working did not allow it |
| See agents work on a feature | Piece 7 per task, piece 9 as a page | Moved together with plow |
| Keycloak, LDAP, FreeIPA, one place | Piece 9 | Stayed at the end. A small trial, sign-in and one "waiting for you" list, can be done as soon as the service exists |
| Facts from the program (former step 1) | Simple ones in piece 2, tests in piece 6 | Split |
| A money limit (former step 2) | Per review in piece 2, per team in piece 5 | Split |

## 4. What to change in the architecture

### Three paths

| Path | What it gives | What it costs |
|---|---|---|
| Keep it and add what is missing | Almost everything written stays | The agent still cannot be stopped, corrected and continued. The first finding waits for a service, a database and a gateway |
| **Keep the protection, change how the agent works. Recommended** | Review right away, without a server. An agent you can work with | Rewrite the requirements for plow, part of vizzori's requirements and at least ten decisions |
| Assemble from ready-made parts | The least code of our own | No one place and no one log. Almost no product of our own remains. Kept as a fallback after pieces 1 and 6 |

### The core stays

- the agent machine holds no keys and is disposable ([ADR 8](../architecture/adrs/0008-attempt-in-disposable-vm.md));
- check first, then push code ([9](../architecture/adrs/0009-validate-before-push.md));
- the rules a change is judged by come from the main branch ([13](../architecture/adrs/0013-read-from-base.md));
- one separate program pushes code to the repository ([12](../architecture/adrs/0012-single-writer.md));
- the plow bot does not approve ([5](../architecture/adrs/0005-merge-is-configurable.md));
- the plow core is separated from the rest ([3](../architecture/adrs/0003-plow-core-sealed.md));
- people sign in through Keycloak, with LDAP and FreeIPA behind it ([21](../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md)).

The first four points were tested against the ten situations of a person: they did not have to be weakened.

**But four decisions change in their details.** A new exit from the machine appears (8), dependency files open up (9), not only the plow bot can write comments (12), and settings are pinned per run, not per whole task (13). The first two add risk.

### Does not fit: how the agent works in plow

| Wanted | What is written now | What is needed |
|---|---|---|
| Correct it along the way | A run gets everything once, before it starts. Your words reach only the next run (PLOW-ATTEMPT) | A message reaches the agent while it works |
| See what it does | Only model requests and the finished patch with a report leave the machine (ADR 8) | Events and snapshots of edits along the way. We treat them as untrusted data and check them |
| Not lose the work when the machine is gone: it vanished, its time ran out or a person stopped it | `/plow stop` closes the task for good. A new run starts from the original code | A task runs to the end by itself. If the machine is gone, a new one continues from the last snapshot. "Stop" and "close" are different commands |
| Run on a schedule or an event | By default plow does not take a task from files on a schedule. If start on merge is on, it takes a change once (PLOW-INTAKE). "Nothing to do" has no end. Logs of other builds are not given to the agent (PLOW-ATTEMPT) | A schedule file in the main branch, a case of its own for each run, the outcomes "report" and "nothing new" |
| Grant a missing right and continue | Settings are pinned to the task for its whole life (ADR 13) | Pin them to one run |
| A fast answer | The core waits until CI or a schedule calls it. Check and push run as separate CI runs ([ADR 4](../architecture/adrs/0004-driver-sets-step-order.md)) | A permanent service with its own queue. It is already described, but as optional |

**There is one cause: the work dies with the machine.** The machine must stay disposable, but the work must not. Companies from [our research](how-companies-build-cloud-agents.md) say the same, and the cloud agents of [Anthropic](https://www.anthropic.com/engineering/managed-agents) and [Coder](https://coder.com/docs/coder-agents/architecture) are built this way. Two of these problems are already named in [What we need](what-we-need.md), but as separate fixes.

**Three kinds of work.** The difference is in two fields: who started it (a person, a schedule, an event) and whether it may be interrupted.
- **To the end, the usual case.** We never interrupt work ourselves: not in the evening, not because of a new commit. A person may correct it, stop it and continue it whenever they want.
- **Do not interrupt.** A person sets this in the task or in the schedule file. Then there is no ordinary "stop", only the emergency one.
- **On a schedule or an event.** Each run is new and uses fresh code. If the previous run is still going, is waiting for a person or its PR is not closed, the new one is skipped, and we write why. A report does not hold back new runs: we append to the same report. Skipped runs are not caught up. After three failures in a row the schedule pauses and writes to the person responsible. The number three is ours. Of the events, a failed build comes first.

Money and time limits always apply. Nobody can promise that the machine will not vanish, so we take snapshots for every task.

**Whose schedule.** The requester is whoever merged the schedule file into the main branch; their approval of the PR does not count. The person responsible and a backup are named in the file: CI on different hosts answers "who started it" differently.

**Four commands instead of one:** stop a run, pause a schedule, close a task, stop everything.

**The two-exit rule of ADR 8 will have to change.** A new exit is a new risk; checking snapshots must be thought through separately.

### We add the case

Now the records are split: vizzori has its own about a change, and plow its own about a task. A question to a person is a field inside a plow task, so there is nobody to ask about an ordinary PR. One form is needed, in which a PR and a task are two kinds of case. A scheduled run has a case of its own that records the schedule name, the mode, the person responsible and the outcome.

**Decide the form before piece 4.** Nothing has to be built for this; a description of the fields is enough. From piece 4 real calls follow this form, and changing it later means changing them too.

**People's words are stored next to the plow log, not in it.** By requirement the log can be neither edited nor cleaned, and under the current scheme a person's answer goes right into it. Then it cannot be deleted.

### We make it lighter

| Decision | Now | Becomes | By piece |
|---|---|---|---|
| [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md), the path to the model | vizzori reaches the model only through sluice | No key where someone else's code or an agent's commands run. vizzori runs no one else's code, so it may hold its own key with a limit | 1 |
| vizzori's form | A permanent service with a database | First a command on a developer's computer, then the same command in CI, a service later and for a reason | 1 |
| ADR 12, a single writer | Even comments are written only by the plow bot | The publisher writes comments in all PRs. The plow bot only pushes a branch and opens a PR | 2 |
| Review rules | Only through vizzori's API, into the database | A file in the main branch. It holds the reviewers and their settings | 2 |
| [ADR 10](../architecture/adrs/0010-version-set.md), the version set | All four products are checked together | Allow a set without plow and sluice | 5 |
| PLOW-WAITING, whom we call | "The team" in 10 cases of 15 | Always one person and one backup | 7 |
| ADR 9, closed files | Dependency files are closed to the agent, though FEAT-0 promises to update them | They may be changed, but a named person looks | 7 |

**The first row overturns what is already accepted.** In FEAT-1 these are the answers Q18 (sluice is the only path to the model) and Q23 (the vizzori command in CI holds no key). There is also the promise "no key in CI" in [ADR 1](../architecture/adrs/0001-five-repositories.md) and the README. The open question Q24 allows our own connection, but only in a later feature.

**What else is affected:**
- the full ban from ADR 12 is repeated in `architecture/obligations.yaml`, ADR 15, ADR 19, FEAT-0 and FEAT-3;
- in vizzori, CONTRACT-REVIEW-RESULT, RULES-REGISTERED-ONLY, ARCH-FINDING-IDENTITY and DIALOG-REVERIFY change. Since 2026-12-22 a finding is recognized by place and kind, and the reviewer is only its label;
- everything written there about sluice changes too: MODEL-CHOICE (since 2026-12-22 each reviewer has its own model), ARCH-SINGLE-EGRESS, ARCH-GATEWAY-RETRIES, ARCH-LIMITS-AT-GATEWAY, REVIEW-FAIL-LOUD;
- some of vizzori's tests will go too.

### Not known yet

- **Our own sluice gateway or a ready-made one.** Only the management part is ready; it does not pass requests to models yet. We propose to freeze it and decide before piece 7: it is not needed until then. None of the three who designed from scratch chose a gateway of our own.
- **Where the agent program lives:** inside the disposable machine, as now, or outside, with only commands and files in the machine. A short experiment decides: kill the machine mid-work and continue.
- **One repository for vizzori, sluice and plow, or three.** One of the agents that checked advises merging them. We do not rush: nothing changes for people, and ADR 2 keeps sluice apart for security.

### Postponed

- FEAT-2 almost entirely: the budget tree and keys for people. Two limits are enough, per run and per team per month. Piece 7 will also need a monthly limit per kind of work (PLOW-PROFILE-BUDGET); schedules need it. Then fix the promise "people have no keys either" in ADR 1 and the README;
- reading the formats of loam, OpenSpec, Spec Kit, Kiro and trackers. First plain files and text, then what a live team asks for. ADR 6 has no "plain files" source; it must be added;
- connections to Bitbucket, Azure DevOps, Gitea and other hosts;
- waiting for a free machine, deep review by an agent in a machine, hands-free merge and the check after it;
- checking nearby code apart from a PR: it is written in vizzori, we just do not ask for it;
- teaching vizzori from rejections: it is partly written, but a one-off command has nowhere to keep it.

## 5. How to cut the documents

**Commit what exists first.** The branch has 22 uncommitted changes, and FEAT-4 and the research folder are not in git yet. Cutting on top of that is risky.

**Rule:** cut one feature at a time, right before its piece. The trial may cancel part of the work.

| Archive order | Feature | What is in it |
|---|---|---|
| 1 | FEAT-1 | vizzori with its own model connection and the `vizzori review` command. What is missing in the code is either built or moved to later: checking fixes, reviewing only new edits, comparing settings, comparing findings by meaning |
| 2 | New: "review in the PR" | Running in CI, the publisher, connections to GitHub and GitLab |
| 3 | New: "conversation in the PR" | Checking fixes, people's replies, the "not sure" outcome |
| 4 | New: "the case and calling a person" | The case form, choosing a person, deadlines |
| 5 | New: "a second team" | A limit per team, key protection, a version set without plow and sluice |
| 6 | FEAT-0, rewritten | After piece 6, if plow is needed at all. Together with it, the code host and CI connections, schedules and the vizzori library. sluice goes here too, if we decide to build it |
| 7 | Parts of FEAT-3 and FEAT-4 | Sign-in and "waiting for you" as one feature, without budgets. Both are now written as "after FEAT-2"; that must be removed |

**Checked on a copy.** Right now FEAT-1 does not archive cleanly alone: sluice appears on the map, and its documents do not exist yet. If on the diagram vizzori reaches the model provider by itself, FEAT-1 archives alone and without errors, both on your loam version and on a fresh build. **Review no longer waits for plow or sluice.**

This is a check of the mechanics. The requirement texts about sluice in FEAT-1 still have to be rewritten, and we did not run the rest of the order in the table.

## 6. What only the owner decides

**Now:**
1. **Do you agree that nobody starts the plow core on the current requirements?** The agent's work must outlive the machine. We rewrite the requirements after piece 6, if plow is needed at all. The cost: some finished tests will go, and the new exit from the machine will need protection. If the answer is "no", work will be lost together with the machine, and running an agent on a schedule or correcting it along the way will be impossible. We recommend yes.

**Before piece 1:**

2. **Will you run work through PRs in at least one repository, better two?** And make them smaller, up to about 300 lines (the limit is ours). Without this, piece 2 cannot start. We recommend yes.
3. **Do you agree with the trial's decision table?** The main point in it: a draw goes to the ready-made one. We recommend yes. **Closed 2026-12-22.** The table was replaced by a decision: a reviewer is needed, and the tool and the model are chosen for each reviewer.
4. **Do you allow vizzori to reach the model without sluice, and not only in the trial?** Then sluice is frozen, and before piece 7 we decide whether to build it or take a ready-made one. The cost: a key appears in CI, though the opposite is promised now. We recommend yes.
5. **What money limit for the trial?** You set up the key and the limit. We have no prices of our own; others' prices per review: about a dollar at Cloudflare, 15 to 25 at Anthropic. The first five changes are about 30 runs. We recommend 100 dollars for everything, the ready-made reviewer included. If it runs out sooner, we stop and show the price of one run. **Closed 2026-12-22.** The trial ran on an existing subscription; no extra money was spent. Review in CI still needs an API key. The first runs with a key will set the per-run limits.
6. **Are you ready to mark the findings yourself?** That is up to 270 short marks over several sittings. There is nobody else to do it. A repository without loam is also needed, where requirements live in issues or plain files. If it is a company project, first find out whether its code may be sent to the model provider. If not, take an open one.

**Before piece 2:**

7. **Do you agree that the publisher writes findings in all PRs, and the plow bot only pushes a branch and opens a PR?** Then findings have one author, and its words cannot be confused with the agent's. On GitHub and Bitbucket Cloud, CI rights are enough for a start. On GitLab a separate token is needed: a project token or a service account. The publisher itself holds the ban on approving; no host has such a ban in full. In new personal repositories GitHub [does not allow CI jobs to approve PRs by default](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository). In an organization it depends on the organization's setting, which must be checked. We recommend yes.
8. **Under whose name does a developer's Claude Code write to PRs?** If under the developer's own, vizzori will take its answer for that person's decision. We recommend a separate account.

**Also before piece 2, unnumbered so as not to break references.** Which GitLab is in use: GitLab.com or a self-managed server, which version and tier? Can an empty trial project be had there? Without one we honestly write "not checked on GitLab".

**Before pieces 4 and 5:**

9. **Who is the second live person, and which is the first other team?** With no second person, we do not start piece 4. With no team, we do not build piece 5. We recommend agreeing to both rules.

**Know now, answer after piece 6:**

10. **If the ready-made agent has everything it needs, do you agree not to build plow?** Pieces 7 and 8 then drop away, and the agent will be someone else's. Sign-in through Keycloak and the "waiting for you" list for PRs stay. The answer may differ for GitHub and GitLab: the ready-made agents there differ. We recommend yes.

## 7. How far to trust this

**Checked against files, documentation or a run:** everything in the table about how the agent works in plow; there is no link between an ordinary PR and vizzori; a finding's number depends on the wording; in a dispute vizzori judges by one file and withdraws when in doubt; sluice does not pass requests to models; the vizzori engine is not tied to sluice or to the database; Opus 5.5 refuses forced tool use; FEAT-1 archives alone if its diagram has no sluice.

**Weak spots:**
- **The new way of agent work is better only on paper.** Nobody has run it.
- **The agreement of the from-scratch designs does not prove everything.** "Stop and continue" and "a question to one person" were in the task itself. That work outlives the machine they could have read in our research. On their own they came to two conclusions: the first review runs in CI without a server, and our own gateway is not needed. Two of them saw the topics of our documents. All of them are AI of one family and may make the same mistakes.
- **The plan is about people, but there is one person so far.** You write the product, judge the review and answer the calls.
- **The trial will show only a large difference.** On 15 changes, close reviewers cannot be told apart; hence the rule about a draw.
- **We have not proved the value of escalation.** We found no data that calling the code owner reduces failures.
- **All thresholds and numbers in "enough" and "stop" are ours**, not from research.

**Not checked:**
- vizzori's quality on a real model;
- that vizzori will work as a one-off command: the code suggests so, but it has not been run;
- how much rewriting the plow requirements costs and what share of its tests will go;
- GitHub: a run through `pull_request_target` and key protection on a live repository, secrets in PRs from forks, the request limit, binding a comment to a line. This is not in [hosts/github.md](../hosts/github.md) either; add it before piece 2;
- GitLab: nothing was run. Check the token for comments, a run on a protected branch when a PR is opened, binding to a line, and what it does with an unknown command such as `/vizzori`;
- Bitbucket: only from the documentation; we did not find a run from a comment in it;
- schedules and a machine dying mid-work: only on paper;
- what real teams will say: AI agents played their roles;
- the "36 of 178" count was done by one agent; it may be off by 5–8 requirements.

**Noticed along the way:** the [README](../README.md) still says vizzori has "only requirements, no code". That is no longer so.
