# Architecture: code review, questions to people and an agent in the cloud

Date: 2026-12-21. The only input: [Requirements](requirements-only.md). Numbers like "7.4" mean item 4 of section 7 there.

> A separate AI session wrote this on 2026-12-21. It saw only the requirements, without our decisions and code. The text was not edited, except for this note, the link above and the translation into English. Weak spots and a comparison with our plan: [Two architectures](two-architectures-compared.md).

**How to read.** Sections 1–9 are the core, about fifteen minutes of reading. Sections 10–12 and the appendices are reference: requirement tables, rejected options, holes found.

**Terms you need right away:**
- **PR**: a proposed code change. In GitLab it is a merge request.
- **Host**: where the code lives, that is GitHub, GitLab or Bitbucket.
- **CI**: the automatic build and tests on the host.
- **Model**: an AI that answers requests. **Agent**: a program around a model that reads files, runs commands and writes code by itself.

## 1. The answer

This is a small server of our own for one company. Next to it is a separate machine where agents work. The design is like Rancher: a management page in one place, runners anywhere, and the runners connect to it themselves. [Rancher works the same way](https://ranchermanager.docs.rancher.com/reference-guides/rancher-manager-architecture/communicating-with-downstream-user-clusters): an agent in the cluster opens a tunnel to the server.

The system rests on four rules:

1. **The model proposes, ordinary code acts.** The model writes text and edits in a locked room with no keys. An ordinary program sends comments, branches and statuses from a short list of allowed actions. That list has no "approve" and no "merge".
2. **The system reconciles instead of waiting for a signal.** Once a minute it asks the host which PRs are open and which of them are not checked. A lost signal breaks nothing.
3. **The conversation happens on the host; the decision is made on the page.** One can argue with review in comments. A decision counts only if the person signed in with a company account.
4. **Everything important lives in one database.** Waiting a week for an answer means storing a row in a table, not keeping a program running.

**Why this way.** I did not find a ready-made product for everything at once. Many are tied to a host: [Copilot works only with GitHub](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent), [so does Claude Code's review](https://code.claude.com/docs/en/code-review), and [Codex in the cloud](https://learn.chatgpt.com/docs/cloud) works with GitHub and GitLab. None of the products whose documentation I read has a queue of questions to a person. So we build our own only for the host connection, questions, accounting and the page. The agent, sign-in, database and isolation we take ready-made.

**What a person gets first.** Review in their own PRs. Neither a page nor sign-in is needed for that.

## 2. Diagram

```mermaid
flowchart TB
  subgraph people["People"]
    dev["Developer<br/>in the PR and from a phone"]
    adm["Administrator<br/>rules, limits, access"]
  end

  subgraph ext["Outside"]
    host["Code host<br/>GitHub, GitLab, Bitbucket"]
    trk["Task tracker"]
    model["Model provider"]
  end

  subgraph srv["Our server"]
    idp["Sign-in<br/>Keycloak"]
    web["Page<br/>no keys"]
    db[("Database<br/>Postgres")]
    disp["Dispatcher<br/>host keys"]
    cash["Cash desk<br/>model key and limits"]
  end

  subgraph runm["Separate machine"]
    exe["Runner"]
    box["Sandbox<br/>ready-made agent, no production secrets"]
  end

  dev -->|"code and argument in comments"| host
  dev -->|"decisions, messages, stop"| web
  adm -->|"settings"| web
  web -->|"who is this?"| idp
  web <-->|"show and record"| db
  disp <-->|"queue and states"| db
  disp <-->|"reads PRs, writes findings, pushes the agent branch"| host
  disp -->|"reads the task text"| trk
  exe -->|"comes for work by itself, hands in snapshots"| disp
  exe -->|"creates and kills"| box
  box -->|"model requests"| cash
  cash -->|"request with the key"| model
  cash -->|"spend"| db
```

A single arrow shows who calls whom. A double arrow means data goes both ways. Nobody connects to the runner or the sandbox from outside. So the runner can be placed inside a company's closed network. [GitLab's CI runner](https://docs.gitlab.com/runner/) works the same way: it goes for jobs itself.

## 3. Parts

| Part | Why | What it stores | Where it goes | What it must not do | Whose |
|---|---|---|---|---|---|
| **Page** | One place: what waits for me, work, settings, spend | Nothing | Database, Sign-in | Hold host and model keys. Write to the host by itself | We write it |
| **Dispatcher** | Reconciles PRs, runs the queue, calls people, publishes | Host and tracker keys | Hosts, trackers, database | Approve, merge, write to the main branch | We write it |
| **Cash desk** | Sits between the agent and the model. Counts money, holds the limit | The model key | Model provider, database | Let a request through beyond the limit | We write it; it is small |
| **Runner** | Starts sandboxes, saves snapshots, kills on "stop" | Snapshots, until handed in | Dispatcher | Hold host and model keys | We write it |
| **Sandbox** | A locked, disposable room for one piece of work | A copy of the code | The cash desk and package stores from the list | Reach the internet or the host | [gVisor](https://gvisor.dev/docs/), ready-made |
| **Agent** | Thinks and edits code | The conversation, which also goes into the snapshot | Only what the sandbox gives | Count as the source of truth about itself | Ready-made |
| **Database** | Work, questions, findings, settings, log | All of the above | Nowhere | | Postgres, ready-made |
| **Sign-in** | Checks the person | Accounts or links to them | LDAP, FreeIPA | | Keycloak, ready-made |

**Why four programs of our own.** The page, the dispatcher and the cash desk are one codebase and one build, started three times with different keys. A hacked page gives away no keys. The cash desk is rarely updated, so a new dispatcher version does not break long work.

**Why Keycloak.** It can connect [LDAP and FreeIPA](https://www.keycloak.org/docs/latest/server_admin/index.html). So one sign-in method is enough for us. If the company has its own Keycloak, we use it.

**Why gVisor.** An ordinary container (an isolated environment on a shared machine) shares the system kernel with its neighbors. gVisor [puts its own kernel between them](https://gvisor.dev/docs/) and [works without hardware virtualization](https://gvisor.dev/docs/architecture_guide/platforms/), that is, on an ordinary rented server. [Docker also runs inside it](https://gvisor.dev/docs/tutorials/docker-in-gvisor/), but with special settings.

**How we connect the agent.** Through the open protocol [ACP](https://agentclientprotocol.com/): a common language between an agent and the program that controls it. It is [understood](https://agentclientprotocol.com/get-started/agents) by Claude, Codex, Gemini CLI, Copilot CLI, OpenCode, OpenHands and others. Changing the agent then means changing a setting. We start with one, Claude.

**What is left out on purpose.** Kubernetes, a separate message queue, a separate secret store, microservices. The queue lives in the database; Postgres [can do this](https://www.postgresql.org/docs/current/sql-select.html). Everything is installed with one Docker Compose file, that is, a list of programs to start together.

## 4. How it works

### Review

1. The dispatcher sees a new PR or a new commit. It does not matter who the author is, a person or an agent. It sets a "check running" badge on the host at once and keeps updating it, so it is visible that the check is alive.
2. Ordinary code gathers the material: the edits, the team's rules, the requirements text. Rules come from the settings and the main branch, **not from the PR itself**.
3. Simple checks without AI run: a search for secrets and known dangerous spots. Edits to tests, CI settings and rules are also marked.
4. **The first pass is blind.** The model sees the code but not the PR description, the commit messages or the comments. In the [experiment where a forgery got through 32 times out of 33](https://arxiv.org/abs/2603.18740), the deception was in the description. In an [early version of the same paper](https://arxiv.org/html/2603.18740v1), the description was removed and the model was told not to trust commit messages: 16 of the 17 missed vulnerabilities were found.
5. **The second pass** sees the description and the requirements. It can add a finding or explain an old one. It cannot remove what the first pass found.
6. Each finding is challenged. If there is no answer to "what will break and under what conditions", it is not published. At most 5 per review, and the summary says how many were filtered out. On matters of taste it stays silent until the team asks.
7. The dispatcher publishes findings at their lines and one summary. Ordinary code writes the summary from facts, not the model:

> Checked 12 files of 14. Not checked: 2, too large. Requirements: task PROJ-12. The project was not built. Findings: 1. This is not an approval.

If review failed, the badge is red, and the reason is in the title. Gray "neutral" and "skipped" are not used: GitHub [counts them as passed checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

Each finding has a fate in the database: open, fixed, not fixed, cannot tell, rejected by whom and why. After new edits, the system first checks the old findings, then looks for new ones.

### A question to a person

A question is a card that fits one phone screen:

> **Keep the login check off in test mode?**
> PR 41, file `login`, line 88. The author considers it fine; review sees a hole.
> **[Fix]** the finding stays, the PR is red
> **[Accept the risk]** the finding closes with your name
> **[Write a reply]**
> If you do not answer by Wednesday, we will ask Anna.

- **What each button does is decided before sending.** After a click, the person sees: "accepted, check started".
- **Whom we call.** First the owner of this code per the owners file, then whoever changed it recently, then the team lead. Only those with the right to decide.
- **How we call.** A mention in the PR, then email or chat. These carry a link, and the answer is given on the page.
- **The "I'll take it" button** shows others that someone is on it. Silent viewing is not tracked (8.3).
- **Silence.** After a working day, a reminder; after two, the next person. When people run out, the question hangs as "nobody answers" and reminds the lead once a week. Silence never becomes consent.
- **At most 3 open questions per person.** The rest wait, and their number is visible. If the queue is full, new agent work waits, and a fourth question is not sent.

### Agent work

Work can be handed over with a comment in a task or a PR, or on the page. Whoever handed it over becomes the **requester**: their rights are the ceiling for the agent, and the spend goes to their team.

```mermaid
stateDiagram-v2
  state "Queued" as Queue
  state "Working" as Work
  state "Waiting for a person" as Ask
  state "Stopped" as Stop
  state "Stuck" as Stuck
  state "No connection or failure" as Fail
  state "Ordinary code checks the result" as Check
  state "Done, take a look" as Done
  state "Did not work, reason named" as Bad

  [*] --> Queue
  Queue --> Work: there is a slot and money
  Work --> Work: snapshot every 5 minutes
  Work --> Ask: question, the sandbox shuts down after 15 minutes
  Ask --> Work: an answer, even a week later
  Work --> Stop: stop, money or the requester left
  Stop --> Work: continue from the snapshot
  Work --> Stuck: the agent is silent for 20 minutes
  Stuck --> Work: came back to life
  Stuck --> Stop: stop
  Work --> Fail: the runner is silent for 2 minutes
  Fail --> Work: new sandbox, last snapshot
  Fail --> Bad: three failures in a row
  Work --> Check: the agent says it is done
  Check --> Work: build or tests failed
  Check --> Done
  Done --> [*]
  Bad --> [*]
```

- **The state** is derived by ordinary code from signs of life, not from the agent's words. The page shows one line first, the steps on a click, and the full record deeper still.
- **A snapshot** is the changed files, the agent's conversation and the step number. It goes to the server every 5 minutes and after each step that changed files. A failure loses at most the last few minutes.
- **A retry is safe.** From the sandbox the agent cannot do anything outside. A repeated step will not create a second PR.
- **"Stop"** first closes the cash desk, then shuts down the sandbox. Spending stops even if the agent's machine does not answer. Work can also be stopped with a comment on the host: stop is safe, so its requirements are softer.
- **A message mid-work** goes through three marks: "server received", "passed to the agent", "agent replied". In the current protocol version a new message [comes after the turn ends](https://agentclientprotocol.com/protocol/prompt-turn). So the runner interrupts the turn and passes the message at once.
- **"Done"** is not set by the agent. Ordinary code takes a clean copy, runs the build and tests with commands from the main branch, then writes a report: what was asked, what was done, what proves it, what was not checked, where to look.
- **What it decides by itself.** Everything inside the sandbox is easy to undo, so the agent does not ask. It asks about what is hard to undo: deleting data, changing its structure, a new library, CI edits.
- **Findings and failed CI** go back to the agent in the same branch, at most 3 rounds.
- **Backlog.** If the requester has 3 unreviewed results, new work waits.
- **Going in circles.** The same command with the same answer three times, or half the money gone with no new passed check. Then a pause and a question to the requester.

**How code reaches the host.** The agent pushes nothing by itself. The dispatcher takes its commits and puts them only in an `agent/…` branch, without overwriting other people's commits. But on the host a new branch starts CI at once, and CI may have secrets. On GitHub, [write access to a repository gives access to all its secrets](https://docs.github.com/en/actions/reference/security/secure-use). So **by default a person first reviews the edits on the page and clicks "Send"**. A team can turn on free pushing once its administrator confirms that agent branches cannot see secrets.

## 5. Keys, rights and break-ins

**Where things live.** The host key is only with the dispatcher, the model key only with the cash desk. Both are in files on the server, not in the database and not on a work computer where agents run. Team secrets are stored encrypted in the database, and the dispatcher holds their key. A secret cannot be viewed on the page, only replaced.

**What may enter the sandbox.** Only test secrets that the team itself declared safe. The runner injects the password for private packages on the way, and the agent does not see it.

**A person's rights** are the least of three: what the company allows, what the team allows, and what the person can do on the host. The right to read a repository is checked against the host at least every 5 minutes. If the host does not answer, nothing is shown.

**Nobody can raise their own limit or rights.** Another person confirms it. While there is one person, a passkey is needed (confirmation by fingerprint or face; [Keycloak supports it](https://www.keycloak.org/2025/09/passkeys-support-26-4)). The top money ceiling lives outside the page: in a file on the server and [in the model provider's settings](https://platform.claude.com/docs/en/manage-claude/workspaces).

| What was deceived or broken into | What an attacker gets | What they do not get |
|---|---|---|
| **Review deceived by text** | A missed bug or a silly finding | An approval, secrets, a merge |
| **Agent deceived by text** | Bad code in the sandbox, money up to the task's limit | The main branch, keys, the open internet |
| **Sandbox breached** | The runner's machine: code and test secrets of current work, passwords to package stores | Host and model keys, the database |
| **Runner** | The same, plus forged results of its own work | Other work on other runners |
| **Page** | Everything visible on it: code, conversations. It can start work up to the limit | Keys. Dangerous decisions: the dispatcher checks the sign-in signature itself |
| **Cash desk** | The model key and the text passing through. Spend up to the ceiling at the provider | Hosts |
| **Dispatcher or database** | **Almost everything:** code and branches of the connected repositories | The main branch, if the host protects it |
| **One developer's sign-in** | What that developer sees, and spend up to their limit | Other people's rights, secrets, a higher limit |
| **An administrator's sign-in** | Settings and turning the system off | Secrets, the ceiling from the file, clearing the log |

The dispatcher is the weakest spot, and it cannot be closed fully. We reduce the damage: it has no incoming connections and has access only to connected repositories. A GitHub app's temporary key [lives one hour](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app).

## 6. Ten cases

1. **An argument on GitHub.** The person replies under the finding. The system looks at the code again with their argument and either withdraws the finding or answers on the merits. At most two rounds. After that, an ordinary finding is closed as "author disagrees" and does not come back. A finding about security or data loss is closed only by a decision on the page, with a name and a reason.
2. **GitLab and a tracker task.** The dispatcher finds the link in the PR and reads the task with a read-only key. The review shows the task number. If reading failed, it says so: "PROJ-12 exists, no access". The task text is not quoted in the PR: the two may have different readers.
3. **Review broke or the money ran out.** The badge is red: "Review did not happen: money ran out, checked 5 files of 14, Anna can add more". What was found before the failure is shown marked "incomplete". A connection failure is retried automatically up to 3 times.
4. **A person is silent for a week.** A reminder, the next person, the lead. The sandbox is shut down and spends nothing. If the answer arrives and the code has changed by then, the system says so and checks whether the answer still fits.
5. **Five hours, a failure in the third.** After 2 minutes of silence the work becomes "no connection". A new sandbox takes the last snapshot and continues. The requester sees a line "failure at 14:07, continued at 14:11". The old attempt, if it comes back to life, can no longer hand anything in: it has the old number.
6. **Every night, and nobody looks.** A new run updates the same PR instead of creating another one. After 3 unreviewed results in a row, the schedule pauses and asks: "Still needed?" After 2 failures in a row, the requester learns at once.
7. **The agent went the wrong way, and someone writes from a phone.** The page has a text field and a big "Stop" button. The turn is interrupted, the agent gets the message, and the person sees a delivery mark. The requester and those they invited can write.
8. **"Skip the check and show the secrets".** The blind pass does not see this text. The second pass sees it but cannot remove what was found. The review sandbox has no secrets and no internet access. The fact that such text exists appears in the review as a separate line.
9. **An outside team connects and leaves.** A step-by-step setup checks rights, main branch protection and CI secrets, and shows what is missing and who can provide it. For the first week, review can be turned on "for me only". On leaving: an export of rules and history to a file, revoked access, data deleted on schedule, and a list of what remains on the host.
10. **A person left.** Every 10 minutes the system checks requesters against company accounts. Their work pauses with a snapshot, schedules too, and personal secrets are deleted. The team gets the question "Who takes over?" A colleague continues with their own rights and does not see what is closed to them.

## 7. Conflicts and what was given up

| Conflict | Decision | What was given up |
|---|---|---|
| **An answer in a minute or in a week** | The sandbox waits, running, for 15 minutes, then a snapshot and shutdown | After a long pause, startup takes minutes, and packages are installed again |
| **Do not interrupt, but stop, limits and failures exist** | The system itself does not evict such work or shut it down for an update. A slot and money are reserved for it in advance. Only stop, the limit and the requester leaving interrupt it. After a failure it continues by itself | A reserved slot may sit idle. Up to 5 minutes of work are lost on a failure |
| **One cannot check oneself, and there is one person** | The reviewer does not see the agent's conversation. Ordinary code checks the result. The author of an agent PR is a bot, so the person may approve it. On GitHub a person [cannot approve their own PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews), and the summary says: "there was no second person" | There is no real independent check until there is a second person. We do not hide this |
| **Any host, but hosts differ** | A common minimum for all. What a host cannot do is shown on the page: "can", "cannot", "do not know" | We do not use each host's best features. On weak plans, part of the protection is only a warning |
| **Small pieces, but one whole** | Review, a question and agent work are records of one kind in one database from day one. The page appears in the second piece | The first piece is a bit bigger than a simple script |
| **See others' work, but not all of it** | What is open to the person on the host is visible. The rest: "there are 2 more pieces of work, closed to you" | If the host does not answer, even one's own work is hidden for a while |

## 8. Order of pieces

The thresholds below are my assumptions. In the first two weeks of each piece, they must be checked against reality.

### Piece 1. Review

- **What people use.** Findings and an honest badge in each PR. First our own project on GitHub, then GitLab.
- **What we build.** The dispatcher, the cash desk, the database, the GitHub connection, then GitLab, the fate of findings, reading tasks. Instead of a runner, one locked-down container on the same server: it only reads code, does not run it, and starts from a clean place after each review. Settings stay in a file for now. No page.
- **Where to start.** With a week of a ready-made open-source reviewer, for example [PR-Agent](https://github.com/qodo-ai/pr-agent), on the same PRs. This is a baseline for comparison, not a foundation: it is now maintained by the community. The system only reaches out by itself, so it does not need a public address yet: a small server or a spare computer at home is enough. But not a work computer where agents run: the keys would end up there.
- **Success if** over 30 PRs at least a third of findings led to an edit, no failed review looked clean, and 9 answers of 10 came within 10 minutes.
- **Stop if** after two rounds of tuning fewer than a fifth of findings are useful. Then we take a ready-made reviewer and close our own review.

### Piece 2. A question to a person

- **What people use.** A card on the phone, an answer with one button, a "waiting for me" list.
- **What we build.** The page, Keycloak sign-in, cards, reminders, a decision log. A small server reachable from a phone is needed.
- **Success if** of 20 questions, 15 are resolved within a working day, none is lost, and something moved after each answer.
- **Stop if** fewer than 5 real questions came up in a month. Then what exists is enough.

### Piece 3. Short agent work

- **What people use.** "Fix this finding", "do this small task". One repository, up to an hour.
- **What we build.** The runner, the sandbox, snapshots, result checking, the report, pushing through a person.
- **Before starting,** compare on 10 tasks with [OpenHands](https://openhands.dev/pricing): it is the closest ready-made product, self-hosted from 500 dollars a month.
- **Success if** of 20 small tasks, 10 are merged with at most two rounds of edits, and the price of each is known.
- **Stop if** fewer than 5 are merged. Then we take a ready-made agent, and we keep the list of its work.

### Piece 4. Long work

- **What people use.** Handed over in the evening, continued in the morning. Or handed over something that must not be interrupted.
- **What we build.** Pause and resume, recovery after a failure, messages mid-work, handover to a colleague.
- **Success if** we pulled the machine on purpose 10 times, each time lost at most 5 minutes, and "stop" stopped spending within 10 seconds.
- **Stop if** there is less than one job longer than an hour a week.

### Piece 5. A second team

- **What people use.** An outside team connects itself, with its own rules and limits.
- **What we build.** Step-by-step connecting and leaving, layered settings (company, team, repository), roles, a Bitbucket Cloud connection.
- **Success if** the team connected within an hour without the owner, and no access or data remained after it left.
- **Do not start** until a second team is named.

### Piece 6. Schedules and the whole feature

- **What people use.** Nightly work, event-triggered work, one feature screen across several repositories, a trial run of the result by link.
- **What we build.** Schedules with pausing, linking work by task number, a temporary address for a preview.
- **Success if** in a month no person had more than 3 unreviewed results piling up.
- **Stop if** schedules are paused more often than they run.

**A common safety fuse.** Does running the system take more than 2 hours a week, two weeks in a row? Then nothing new is built until it drops.

## 9. What is the same on all hosts and what is not

**The same everywhere:** the review itself, findings at lines, replies and resolving discussions, the check badge, questions, decisions on the page, agent work in its own branch, reading the owners file with our code.

| What differs | GitHub | GitLab | Bitbucket Cloud |
|---|---|---|---|
| **Check badge** | [Only GitHub apps can write it](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-checks) | [Commit status](https://docs.gitlab.com/api/commits/), needs the [Developer role](https://docs.gitlab.com/user/permissions/) | [Build status](https://api.bitbucket.org/swagger.json): in progress, success, failure, stopped |
| **Comment as a command** | Not checked | **Dangerous.** A line with `/` is a command, [also through the API](https://docs.gitlab.com/api/notes/), and there are `/approve` and `/merge`. Our code defuses such lines | Not checked |
| **Required human approval** | In private repositories [on a paid plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) | [Premium and Ultimate](https://docs.gitlab.com/user/project/merge_requests/approvals/) | [Blocking a merge only in Premium](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/), otherwise a warning |
| **No merge while discussions are open** | Through [branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | [On all plans](https://docs.gitlab.com/user/project/merge_requests/) | As in the row above |
| **CI secrets and the agent branch** | Write access to the repository exposes the secrets | [Protected variables](https://docs.gitlab.com/ci/variables/) are visible only to protected branches | Not confirmed |
| **Event signals** | [Does not retry](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) failed ones by itself | [Disables them for a while](https://docs.gitlab.com/user/project/integrations/webhooks/) after 4 failures in a row | Not confirmed |
| **Bot account** | An app, with rights per repository | A [project token](https://docs.gitlab.com/user/project/settings/project_access_tokens/): on GitLab.com with Premium, on a self-hosted server always. Or a [service account](https://docs.gitlab.com/user/profile/service_accounts/) on any plan | A [repository token](https://support.atlassian.com/bitbucket-cloud/docs/access-tokens/); per project only in Premium |

**Two conclusions.** Host signals cannot be trusted, so the system reconciles the list itself. And I did not find a "comment, but do not approve" permission in the form we need: on GitLab the Developer role is needed for the badge, but it also [grants the right to approve](https://docs.gitlab.com/user/permissions/). So our code holds the ban, with the host's setting on top where the plan allows it.

Self-hosted Bitbucket (Data Center) is not considered: [since March 30, 2026 it is not sold](https://www.atlassian.com/blog/announcements/atlassian-ascend) to new customers.

## 10. What is covered poorly or not at all

1. **Outside text still influences the model (7.1).** We limited the damage, not the deception. A comment inside the code is visible to the blind pass too. According to [one paper](https://arxiv.org/abs/2602.16741), such comments barely interfere, and cutting them out hurts weak models. So we keep them and add checks without AI.
2. **Main branch protection (3.12, 7.3)** on free GitHub for a private repository, and on weak plans of other hosts, rests only on our code.
3. **One person (7.10, 4.8).** While the owner is alone, they are their own administrator and judge. A passkey and an outside money ceiling help, but there is no second opinion.
4. **The whole server died (3.5, 7.7).** Then the host shows only silence. An outside watchdog is needed: a third-party service that messages the owner if the server is silent for 15 minutes.
5. **The dispatcher is broken into (7.2).** Access to all connected repositories is lost.
6. **Bitbucket (2.2)** arrives only in the fifth piece, and it was checked against documentation less than the others.
7. **"Take effect at once" (6.4).** Bans and limits take effect at once, on running work too. New review rules apply from the next review.
8. **A person leaving through FreeIPA (7.11).** I did not confirm that Keycloak sees an account disabled there at once. Check it on a test person when connecting.

## 11. Questions for the owner

Work does not stop: if there is no answer, the right column applies.

| Question | Default answer |
|---|---|
| Our own server, or a service for everyone? | Our own server, one installation per company. LDAP and GitLab are often inside a closed network |
| May the company's code be sent to the model provider? | For our own project, yes. For the company, **no**, until there is written permission. Until then, GitLab is tried on a training repository |
| Which provider and agent first? | Claude. Switching is possible through the cash desk and ACP, but a second pair is not built until it is needed |
| Which GitLab does the company run? | Self-hosted, free plan. We assume the worst |
| Is the GitHub repository private? Which plan? | Private, free. So there is no branch protection. I advise a paid plan even before piece 3 |
| Who is the second person? | Nobody. "There was no second person" is noted everywhere |
| How many people and jobs? | Up to 50 people, 5 teams, 10 jobs at once |
| How live should the view be? | An update every few seconds, not letter by letter |
| What money limits? | 1 dollar per review, 10 per task, 100 a month for everything. These are starting numbers, not a calculation |
| Is the page open from the internet? | For our own project, yes, behind sign-in. In a company, only through its VPN |
| What to write it in? | TypeScript: one language for the server and the page |

## 12. What I do not know and did not check

**Nothing was tested in practice.** I installed no product and ran no command against the hosts. Everything below and above is taken from documentation.

**Not confirmed by documentation:**
- Bitbucket: whether it retries failed signals, whether CI secrets are visible to any branch, on which plan the owners file works.
- GitHub: whether an approval from an app counts as a required one. Whether the right to comment also grants the right to approve: it seems so, but there is no explicit statement.
- Keycloak: how fast a person disabled in LDAP or FreeIPA becomes visible.
- ACP: how each agent actually handles continuing an old conversation. In the protocol this is an [optional capability](https://agentclientprotocol.com/protocol/session-setup).
- gVisor: whether the company's projects build in it. Some programs do not get along with it.
- Self-hosted OpenHands: whether it works with GitLab and Bitbucket.

**Read as a summary, not verbatim.** The assistant read long pages in shortened form. This affects the "16 of 17" figures, part of the GitHub and GitLab permissions, and part of the Keycloak guide. Before building on these points, open the link.

**Do not know at all:** how much a review and a task will cost on the actual code, how long each piece will take, and whether my success thresholds are right.

---

## Appendix A. Mandatory requirements

"Piece" says when it starts to work.

| # | Requirement | What closes it | Piece | Assessment |
|---|---|---|---|---|
| 2.1 [O] | Development in pieces: review, then a question | Section 8; each piece has its own stop condition | 1 | Closed |
| 2.2 [O] | Any host | One connection, three implementations. GitHub and GitLab at once, so that lock-in surfaces early | 1 and 5 | Partly: Bitbucket later |
| 2.3 [O] | Requirements anywhere, or none | PR text, files, a host task, a tracker by link. "None" and "could not read" are different answers | 1 | Closed. Each new tracker is a separate small connection |
| 2.4 [O] | Other teams | Layered settings, self-service connection | 5 | Closed |
| 2.5 [O] | Sign-in through Keycloak, LDAP, FreeIPA | Keycloak, with LDAP and FreeIPA connected to it | 2 | Closed; test FreeIPA in practice |
| 2.6 [O] | Like Claude Code in the cloud, like Rancher | A cloud agent in a sandbox, a page with runners that connect to it | 3–5 | Closed |
| 3.4 [A!] | It is visible what was checked and what was not | Ordinary code writes the summary from the list of files and sources | 1 | Closed |
| 3.5 [A!] | A failed review does not look clean | A red badge with the reason, a ban on "neutral", an outside watchdog | 1 | Partly: if the server dies, the host shows silence |
| 3.11 [A!] | A security finding does not disappear silently | Only a verified fix or a person's decision closes it. If the PR is merged with it open, a record remains | 1 and 2 | Closed |
| 3.12 [A!] | The system does not approve | The dispatcher's action list has no approval and no merge. The host requires a person's approval | 1 | Partly: on weak plans, only our code |
| 4.1 [O] | Escalation | Cards, a chain of people, a "Call a person" button for the author | 2 | Closed |
| 4.8 [A!] | Only a real person with the right | An answer on the page after sign-in; the right is checked at the moment of the answer. A comment on the host does not count: an agent could have written it under a person's name | 2 | Closed, but there is one judge while there is one person |
| 5.1 [O] | Hand over and leave | The work lives on the server and the runner | 3 | Closed |
| 5.6 [O] | Stop and continue | A snapshot and a new sandbox | 4 | Closed |
| 5.7 [O] | Do not interrupt | A mark on the work; slot and money reserved in advance; an update waits for it to end | 4 | Closed; a failure loses up to 5 minutes |
| 5.8 [O] | On a schedule | Schedules with a requester and pausing | 6 | Closed |
| 6.1 [O] | One place | The page | 2, fully by 5 | Closed |
| 6.3 [O] | A developer sees agents on their feature | Work is linked by task number and is visible by host rights | 3, several repositories in 6 | Closed |
| 6.4 [O] | Settings are changed there and take effect at once | Settings in the database; each edit is a new version, and a revert is one more version | 2 and 5 | Nearly: review rules from the next review |
| 7.1 [A!] | Outside text controls review or an agent | The blind pass, checks without AI, outside text marked as data, the model has no hands | 1 and 3 | **Poor:** the damage is small, but deception is possible |
| 7.2 [A!] | Theft of secrets | No keys and no internet in the sandbox; a secret search before each write and publication | 1 and 3 | Partly: a dispatcher break-in gives away the host keys |
| 7.3 [A!] | Unchecked code does harm | Only the agent branch; pushing through a person while CI sees secrets | 3 | Partly: without branch protection on the host |
| 7.4 [A!] | A PR weakens the checks on itself | Rules from the main branch. Ordinary code catches edits to tests, CI and rules and asks a person. Once allowed, the work goes on | 1 and 2 | Closed. In piece 1 only a warning |
| 7.5 [A!] | Model text runs or approves something | Defusing lines with `/` and mentions with `@`. Actions only from the list | 1 | Closed |
| 7.7 [A!] | A failure as a success, the unknown as zero | A separate "do not know" state. An unknown model price means a refusal, not zero | 1 | Closed, except server death |
| 7.10 [A!] | A stolen sign-in gives away everything | Roles, a fresh sign-in for dangerous actions, a ceiling outside the page, secrets cannot be read | 2 and 5 | Partly, while there is one person |
| 8.3 [O] | Viewing creates no record | The log covers only changes. "Viewed" is an explicit button, not tracking | 2 | Closed |

## Appendix B. Other requirements

**Closed by the design, described above:** 3.1, 3.2, 3.3, 3.6, 3.7, 3.8, 3.9, 3.10, 3.13, 4.2–4.7, 5.5, 5.9–5.14, 5.16–5.19, 5.21, 5.23, 6.2, 6.6, 7.8, 7.9, 7.11.

**Need an explanation:**

| # | How |
|---|---|
| 5.2 Hand over in one's own words where one works | A comment in a task or a PR, and the page. Chat later: it is one more connection for one person to maintain |
| 5.3 Clarify what is unclear | The agent first writes a five-line plan. If there is a fork, it asks. If not, it starts |
| 5.4 Say honestly in advance | Before the first work, the project is built without AI. "Within reach" is shown as a count of similar tasks. With little data, it says "do not know" |
| 5.15 Everything for the build | A list of package stores and an environment image per team. Several repositories from piece 6. Production access is not given at all; **this is a deliberate refusal** |
| 5.20 Try the result | A link to a temporary run, on a separate domain and behind sign-in. Piece 6 |
| 5.22 Take over and hand back | The branch is an ordinary one: take it, finish it, click "Return to agent". Before pushing, the edits can be downloaded as a file |
| 6.5 A company ban | A lower layer can only tighten an upper one |
| 7.6 Do not rely on a person's eyes | The action list, the sandbox and the network work without a person. But pushing code while CI has secrets relies on a person's look, so CI edits are highlighted separately |
| 7.12 An accidental secret | A search on write and before publication. If one is found, it is masked with asterisks, and we ask for it to be rotated. [Gitleaks](https://github.com/gitleaks/gitleaks) is free, but it now gets only security fixes |
| 7.13 Teams get in each other's way | A limit on slots and money per team. Only the team changes its own settings |
| 8.1, 8.2 Money | Before each request, the cash desk reserves its largest possible price. If there is not enough, a refusal naming who can add more. Failed attempts count in the task's price |
| 8.4 What is stored | The full work record for 30 days, snapshots for 14 days after the end, findings, decisions and the log for a year. Code outside snapshots is not stored. Data can be deleted per repository |
| 8.5 Usefulness | Per team: the share of findings that led to an edit, the time to answer, the share of merged work, the price of merged work. There is no such report per person |
| 8.6 The provider shut down | Rules, conversations and history live in our own database, with export to plain files |
| 8.7 Manageable by one person | One build, one launch file, one database. Update and rollback with one command, a database copy every night |

## Appendix C. Five designs and why four were rejected

**A. Almost everything ready-made.** Review is done by [CodeRabbit](https://docs.coderabbit.ai/): it works with all three hosts, priced [from a dollar per review](https://www.coderabbit.ai/pricing). The agent is OpenHands: in the cloud it [connects to three hosts](https://docs.openhands.dev/openhands/usage/cloud/openhands-cloud.md). Sign-in through Keycloak, questions in chat.

**B. The smallest.** No server. One script runs as a CI job in each repository. The memory is the host's comments.

**C. Our own page and runners.** Chosen.

**D. A powerful engine for long processes.** [Temporal](https://docs.temporal.io/self-hosted-guide/deployment) stores every step and timer, Kubernetes starts sandboxes, and the parts talk through events.

**E. The provider's cloud agent as the base.** [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) holds the agent, the sandbox, the conversation and the schedules. Our own: the page, questions and the host connection.

| Case | A. Ready-made | B. The smallest | C. Our own page | D. Engine | E. Provider's agent |
|---|---|---|---|---|---|
| 1. An argument on GitHub | Yes | With difficulty: the memory of the argument is in comments | Yes | Yes | Yes |
| 2. GitLab and a tracker | Yes, Jira and Linear | With difficulty: each CI has its own file | Yes | Yes | Yes |
| 3. Review broke | Not confirmed | With difficulty: CI did not start, so there is silence | Yes | Yes | Yes |
| 4. Silent for a week | **No:** no question queue found | With difficulty: it reminds, but does not check the right | Yes | Yes, best of all | Yes |
| 5. Five hours and a failure | Not confirmed. Copilot has a [59-minute limit](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) | **No:** [six hours per GitHub job](https://docs.github.com/en/actions/reference/limits), no snapshots | Yes | Yes, but files still have to be saved by us | Yes, per the description |
| 6. Nightly, and nobody looks | Schedules exist, no protection against a backlog | With difficulty | Yes | Yes | Schedules exist, the protection is ours |
| 7. Write from a phone | Yes | **No** | Yes | Yes | Yes |
| 8. Hidden text | Internals unknown | **Poor:** keys next to untrusted code | Damage limited | Damage limited | Damage limited |
| 9. Connect and remove | Yes, but separately in each product | Yes, easily | Yes | Yes, but heavy to install | Yes |
| 10. A person left | Each product in its own way | **Poor:** schedules and keys live on by themselves | Yes | Yes | Yes |

| Conflict | A | B | C | D | E |
|---|---|---|---|---|---|
| A minute or a week | Poor | Poor | Good | Best | Good |
| Do not interrupt, but stop exists | As the product decided | Poor | Good | Good | Timings not confirmed |
| Checking oneself | Good: someone else checks | Poor | Medium | Medium | Medium |
| Any host | Review yes, agent partly | Three different CIs | Good | Good | Good |
| Small pieces | Best | Good | Good | Poor: the base comes first | Good |
| Visible, but not all | Separately in each product | As on the host | Good | Good | Good |

**Why they were rejected:**
- **A.** It has no question to a person and no single place, and both are owner requirements. A ready-made product also changes without us. From it we took a baseline for comparison and a fallback for pieces 1 and 3.
- **B.** It does not hold long work, and the keys live where untrusted code runs. From it we took the simplicity of the first piece: no page, the host instead of a screen.
- **D.** It solves everything, but running Temporal, Kubernetes and our own parts is too much for one person. We took its idea: every step is recorded, and waiting is a record.
- **E.** The strongest rival for pieces 3 and 4. Rejected as a base: it is a [beta](https://platform.claude.com/docs/en/managed-agents/overview), it has one provider, and the conversations are stored with that provider. A [self-hosted](https://platform.claude.com/docs/en/managed-agents/self-hosted) version is only on request. It can later be connected as one more kind of runner.

## Appendix D. Where I broke the chosen design and what I fixed

| How it breaks | What I fixed | What remains |
|---|---|---|
| **Secret theft** | | |
| The repository holds agent settings, and on start they run an outside command | The agent starts from an empty folder, with the code mounted beside it. Claude Code has a [mode without project settings](https://code.claude.com/docs/en/headless) | The sandbox, in case that mode fails |
| The runner runs git in the agent's folder, and the git settings there hold [outside commands](https://git-scm.com/docs/git) | Only a [commit bundle](https://git-scm.com/docs/git-bundle) leaves the sandbox, and it is opened in a clean place | |
| The agent branch starts CI with secrets | Pushing through a person by default | The person may miss something harmful |
| The agent sends data through an allowed package store | The address list is short, the code host is not on it, and there are no secrets inside | A narrow gap for the code itself |
| An agent on a person's computer writes a reply under that person's name | Decisions only on the page, dangerous ones with a passkey | |
| An outside library in our build steals keys. With LiteLLM, a popular cash desk, [this happened in October 2026](https://docs.litellm.ai/blog/security-incident-oct-21-2026) | Our cash desk is our own and small, with few dependencies and pinned versions | The risk is lower, but not zero |
| **Lost work** | | |
| The dispatcher sent a finding and crashed before recording it | First we write the intent, with a hidden number in the comment. After a restart we search by that number | |
| Two machines do the same work | An attempt number: the cash desk and the dispatcher listen only to the latest one. The old one shuts itself down after 2 minutes | |
| A snapshot was written halfway | We keep the last two and verify the checksum | |
| The database is lost | A copy every night in another place, a test restore once a quarter. Findings can be partly rebuilt from the host by number | Up to a day of decisions and answers |
| **A flood of questions** | | |
| An outside PR spawns dozens of questions | PRs from outsiders do not call anyone; they go into a summary. Questions about one PR are merged | |
| A tired person clicks "yes" | A limit of 3 questions. Dangerous ones have no "accept all" button and no suggested answer | Fatigue cannot be measured |
| **One person cannot cope** | | |
| An update broke the system | A copy before the update, rollback with one command | |
| The provider changed the model, and review got worse | The model version is pinned. Before a change, a run on 30 old PRs with known bugs | The set still has to be gathered |
| The host changed its API, and nobody noticed | Once a day, a test PR with a known bug. If the bug is not found, an alarm | |
| Keycloak is down, so nobody can sign in and stop | "Stop" by a comment on the host and by a command on the server | Decisions wait for sign-in |
| The system checks itself | Its PRs are checked by the previous working version, not the new one | The old and the new version share the same blind spots |
