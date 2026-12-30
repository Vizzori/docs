# Agents and triggers

Date: 2026-12-30. **A proposal; questions 26, 27, 29, 32 and 34 are open, and 28 and 33 are decided** (section 8). It describes the pages of the agents, of a new agent, and of the triggers that start work. Each has a screen in [the common mock-up](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn), a private artifact in Russian with invented data. Every price, count and daily limit there is invented too.

**Requirement, 2026-12-30.** There are two kinds of agent: a simple one that analyses something, and a complex one with a harness of its own. Work starts by a trigger, and there are many kinds of trigger: a pull request, a comment in it, a schedule and others.

**Requirement, 2026-12-30.** vizzori does not know what a review is, or what writing code is. It is a system for setting up agents and harnesses. A person makes a trigger, gives it a name such as "Review", and says which harness it starts.

## 1. The answer in short

- **Three pages, each with one question.** An agent: what it is and what it may spend. A harness: who works with whom, and what follows an answer. A trigger: when, where, by whose rights, for whose money, and what it starts.
- **A trigger is a thing of its own,** with a name, an owner and versions. One harness may be started by several triggers. So the start is no longer a field inside the flow (section 6).
- **Every trigger answers the same questions,** whatever the event is (section 4).
- **First: new commits in a pull request, a command in a comment, a button or the command line, a schedule.** None of the four needs an address open to the outside, and all four are useful with simple agents alone.
- **Text written by people is data.** A comment can only pick a trigger from a list. It cannot tell an agent what to do.

**Words.** On the pages a harness is the graph of who works together. A program that leads one agent on a machine, such as Claude Code or OpenCode, is called a program there. In [the plan of the core](core-plan.md) and in [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) the graph is a flow, and the program is a harness.

## 2. Two kinds of agent

One question decides the kind: **does it have to change files or run something?** No gives a simple agent, yes gives an agent with a machine of its own. Any ready-made program gets a machine even when it only reads ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)): the program decides what it runs, and vizzori does not.

| | Simple | With a machine of its own |
|---|---|---|
| Can | Open a file, search, list files: one repository at one commit | Change files, run commands and tests, lead a group of agents inside |
| Cannot | Change anything, run anything, reach the network | Write to the code host by itself, see a key, reach a place that is not on the company's list |
| Task, skills, model, effort | Yes | Yes |
| What it reads | Four reading tools, one of them for the diff in parts, or only what it was given. Which files. A closed path stays closed for every tool | The repository on its machine. How closed paths hold there is settled together with shepherd |
| What it answers with | Findings, a verdict, a list, or text. For findings: which kinds | A report, a patch, or a draft pull request that vizzori opens after the checks |
| Program | None, it is our own loop | Claude Code, OpenCode, or a program of the team, with its version |
| Inside | Nobody | Its own agents and their models, how many at once, a configuration of its own, and whether it reports them |
| Machine | None | Image by digest, size, network, models it may use, what happens when the machine dies |
| How it checks itself | Another agent checks its answer | Tests, linter, build. The core does not believe "done" and runs the checks again on a clean machine |
| Limits of one run | Money, minutes, answers of the model, size of the session | Money and minutes for the whole machine, with everyone inside |

**For both kinds:** an owner, a level, versions with a reason, locks of the company, where it works, a copy as a start, and a try. A try calls the model and costs money, and the page says so before it starts.

**No field takes a key or a password.** A machine gets a pass for one run and nothing else. If the configuration of a program looks like it holds a key, the page refuses to save it. This check only helps: the real protection is that the machine has no use for a key.

**Whether a program reports its inner agents is said on the page.** If it does not, the page of the run says so too, and never shows "one agent". Whether each program can report them still has to be tried.

### Making a new agent

One page, from the task to the first try. Three things are asked, and everything else has a value already.

1. **The task,** in the person's own words. A ready example only fills the empty page. It is not a setting and is not kept, so it cannot say one thing while the task says another. The name and the skills are beside it. "What the model will see" shows the whole text: what the person wrote, and what vizzori adds around it.
2. **Does it have to change files or run something?** The answer opens only the fields of that kind. The program, the machine and the network are folded.
3. **A try** on an old pull request. An agent with a machine gets a merged one whose build was red and then green: it starts from the last red commit, and its work is compared with what the person did then.

- **vizzori knows no skill by itself.** A skill is a text of the team: written on this page, or a file in one of its repositories, such as a glossary or a `SKILL.md`. Later a rule learned from answers in pull requests becomes a third source, once a person has approved it ([Parts](parts.md), section 2.11). A file is read before every start, from the same commit of the main branch that the settings are read from, and never from the branch of the pull request under review. A start is the start of a task, and all its runs get the same text. The list says of each skill who wrote it or where it lies, and its text can be read before it is added. A new installation has none, and an agent works without them. A skill written here belongs to its author until it is shared.
- **The pull requests come from the code host an administrator connected,** old ones too. The page shows the last ones and finds any other by its name, number or link. A person sees only those they may open at the host. How a person is matched with their login there is question 12 of the plan of the administrator's page.
- **A finding of a kind that was not chosen is thrown away, and the try says so.** One button allows that kind.
- **How much it may think and spend is one choice of three:** quick, usual, thorough. It sets the model, the effort, the money and the minutes together. Whoever wants can set each of them.
- **Every answer of a try is marked right or wrong.** For a wrong one the page offers a sentence to add to the task, and the person tries again. The tries stay in a list, so it is seen whether the agent got better.
- **It can be turned on only after a try of exactly this version.** It can be saved turned off at any time.
- **Then the page asks where it will work:** in a harness, best in shadow mode first, or alone by a trigger. A new agent starts nothing by itself.
- **It belongs to the person who made it.** To give it to the team, an owner of the team has to agree.

## 3. The border with a harness and with the settings of a review

| Setting | Where |
|---|---|
| Task, skills, model, effort, tools, kinds of finding, files | Agent |
| Program, machine, network, agents inside | Agent |
| Limits of one run | Agent. A harness may only lower them |
| On or off everywhere | Agent |
| In shadow mode, or its answer counts | Harness. One agent may be in shadow mode in one harness and count in another |
| Who comes after whom, what follows an answer, when a person is asked | Harness |
| Money for the whole task | Harness |
| Event, repositories, conditions, how often, whose rights, who pays | Trigger |

A change of an agent works from the next run, in every harness that has it. A run under way ends by the version it began with. This holds only if question 26 is answered as advised.

**A single agent may be started without a harness.** A harness never writes an answer that nobody checked into a pull request (decided on 2026-12-30). By our default the same holds here: a simple agent started alone answers into the record, and its owner reads it there. Whoever wants an answer in the pull request takes a harness.

## 4. What every trigger says

| Question | What can be chosen | What is fixed |
|---|---|---|
| **Where** | All repositories of the team except some, or a list. Target branch | Only repositories that are on the list of the installation ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md), COMPANY-REPOSITORIES), and nothing that was open before one was added |
| **Only if** | Not a draft, files, label, author: anyone, only members, anyone but bots | Drafts and pull requests of bots are left out until a setting turns them on, and only where the installation allows it (COMPANY-NOT-BY-ITSELF). A pull request from a fork starts nothing by itself. A person can start the work by hand (REVIEW-ROUND) |
| **One task for what** | | By the trigger and what is worked on. For a pull request that is one task for each trigger and commit. Exactly one trigger may write into the pull request, and whoever asks for its work finds the same task. Every other one writes into a record of its own. Otherwise one task of the tracker, one press, one date of a schedule |
| **What if the last one still runs** | Stop it and start again, wait, or skip | Not asked for new commits: a newer commit always ends the task of the older one that answers in the pull request. A task that writes only to the record is replaced by the next start of its own trigger for a newer commit, and by nothing else. A start for the same commit finds it. When a person started it by hand and does not start it again, it goes on to its end, and its page says that the commit is no longer the last one. Not asked either when a person starts work on a pull request: the task that is under way is found |
| **Who may start it** | | By the event. A comment counts only from a person with write access |
| **Whose rights apply** | | The owner of the trigger. If a person started it, only what both of them may do |
| **Who pays** | | The team of the trigger. If a person started it, their own limit if they have one, otherwise the team ([Parts](parts.md), section 2.6). What writes only to the record has a limit for a day of its own (CORE-BUDGET), so a person's own agent cannot take from the money of the review for a day. It counts in the month of its team and of the installation like all other work (COMPANY-MONTH), so a team that lets people start agents of their own sets a limit for them |
| **How often at most** | Runs in a day. The page multiplies them by the limit of one run and shows the most a day can cost | The limit on runs of a repository stays above it ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)), and so do the numbers for runs at once (COMPANY-AT-ONCE) |

**A trigger and what it starts must fit.** An event gives a pull request, a text of a task, or nothing. A harness says what it needs. A schedule gives nothing, so a harness that needs a pull request cannot be chosen for it, and the page says why.

**"Would it start?"** The page takes recent events and says for each one yes or no, and why. It starts nothing and costs nothing.

**"Once more" is a new task on purpose.** It is started by a button on a run or by a command, after the first one has ended, and it names the task it repeats and who asked.

**Two triggers for one pull request.** Only one of them answers in it: the one whose list names the repository, before the one for all repositories. The page says so on both, and "would it start?" names the other one. Two equally wide triggers cannot both be on. A trigger that writes only to the record does not count here.

## 5. Triggers

**First version** means the first page of triggers. **Next** and **later** are drawn in the choice with a label and cannot be turned on. The last column names what matters most for this event; the rules of section 7 hold for all of them.

| Event | One task for | When | What to watch |
|---|---|---|---|
| **Pull request:** opened, new commits, or a draft marked as ready | One commit | **First** | Many commits in a row give one task, for the last one, after a quiet time of three minutes |
| Label set | One label on one commit | Later | Who may set labels |
| vizzori asked for a review | One request on one commit | Later | It needs an account of vizzori at the code host |
| Merged | One merged pull request | Next | It is closed already, so a fix is a new draft |
| Conflict with the main branch | One pull request until the conflict is gone | Later | The agent pushes only into its own pull request |
| **Comment:** a command | One comment. A task under way for the same commit is found, not started again | **First** | The command picks a trigger, the rest is data. An edited comment does not start it again |
| A reply to one of our findings | One reply | Next | One answer to a finding, then people decide |
| Remarks of a person on a pull request of an agent | All remarks of one review | Later | Its own new commit does not start it again |
| **Time:** a schedule | One date of the schedule | **First**, see question 29 | An owner who still has rights, a missed night, one pull request instead of a new one each night |
| Once at a date | One date | Later | The same |
| **By hand:** a button or the command line | One press. For a pull request, its commit | **First** | Pressed twice, it starts once |
| **Task in the tracker:** label set | One task of the tracker | Next | The text of the task is written by strangers |
| Assigned to vizzori, or a comment there | One task, one comment | Later | A person of the tracker must be matched with a person here |
| **Checks:** red in a pull request | One commit | Next | The output of a build is data as well. A build may fall by itself |
| Main branch turned red | One breakage until it is green | Later | Many commits may be guilty |
| A test environment is ready | One deployment | Later | The agent reaches only this environment |
| **Repository:** push to a branch, new tag | The last commit, one tag | Later | Its own push does not start it |
| **Safety:** new vulnerability in a package | One vulnerability in one repository | Later | Many at once become a queue |
| A secret found in the code | One secret | Later | The agent sees the place, never the secret |
| **Operation:** an alert or an error collector | One alert until it is closed | Later | Nothing is changed without a person |
| **Another trigger** ended with a certain result | One result | Later | Depth, see section 7 |
| **Another system:** a signed call | One call. A repeat with the same number does not count | Later | It needs an address open to the outside |
| A message in a chat | One message | Later | The person must be known to vizzori |

**What changed in the list while it was checked.** "Ready after a draft" is not an event of its own: it belongs to new commits together with the condition "not a draft". "Once more" is a button on [the page of a run](run-page.md) and not a trigger.

**Why these four first**

1. **No open address.** Pull requests and comments are found by the round every couple of minutes that [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) already has. The clock and a person are inside. An event of the code host only makes it faster later.
2. **No machine.** Each of them is useful with simple agents.
3. **Between them they need every answer of section 4:** replace or skip, a person's rights or the owner's, a missed start. The next events mostly add a source.

**Where this differs from the [roadmap](roadmap.md)**

| Event | Roadmap | Here |
|---|---|---|
| Schedule | Stage 5 | In the first version, but only for what changes no code. Pull requests made at night stay at stage 5, with its gate: one pull request updated for two weeks instead of fourteen opened |
| Label on a task | Stage 3, with the plan agent | The same: next |

## 6. What this asks of others

**Of the core.** The names are proposals.

1. **A trigger is stored apart from the flow.** Today `on` is a field of the flow, and one flow has one start. If this is accepted, [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) and section 3.2 of the plan of the core change.

```yaml
trigger: payments-review
owner: platform                          # who pays, whose rights apply
starts: { flow: review-with-tests }      # or { agent: pentest }
on:
  event: pull-request.commits
  repositories: [billing-api]            # or all, with except: [...]
  base: any
  only-if: { draft: false, paths: [], label: none, author: any }
per-day: 60                              # no if-running: a newer commit always replaces
---
trigger: nightly-pentest
owner: security
starts: { agent: pentest }
on: { event: schedule, days: every-day, at: "02:00", zone: Europe/Warsaw, missed: skip, repositories: [billing-api] }
if-running: skip                         # replace, wait or skip
per-day: 1
```

2. **What an event gives and what a flow takes:** `pull-request`, `task` or `nothing`. A pair that does not fit is refused when it is saved.
3. **The key of a task is its trigger and what is worked on.** For a pull request it is the trigger, the pull request and the commit, as [CORE-TASK](../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/spec.md) says. A round, a press and a comment for the same trigger find the same task. Without the trigger in it the agents of two people on one commit would be one task. Other events bring a key of their own.
4. **In the journal of a task:** the trigger and its version, the event, who started it, and the chain of triggers before it.
5. **A list of events that fitted and started nothing,** with the reason: another trigger answers, the limit of the day, paused, no rights. Such an event has no task, so it is in no journal. It gets one entry, not one in each round.
6. **A call that answers "would it start?"** by the real rules, without starting anything.
7. **One task for each trigger and commit, and exactly one that answers in the pull request.** Decided on 2026-12-30. The wording is not accepted yet. [CORE-TASK](../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/spec.md) says it. A person's own agent may look at a commit at the same time as the review. It writes into its own record, spends its own money, and is replaced by its own next start for a newer commit. How a request to a person made with a button fits in is open (question 34).

   [REVIEW-MESSAGE](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md) and [ARCH-ROUND](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/arch.spec.md) stay as they are.

**Of the page of harnesses.** The first card names its triggers and links to them, as it already does. On the card of an agent only what belongs to the harness is changed: shadow mode, and less money or time. The rest is shown with a link to the agent. A card kept for other harnesses becomes an agent in the list. All of this waits for question 26.

**Of the page of a run.** Its graph begins with the trigger: its name, and what happened.

## 7. Rules that no setting changes

1. **Text from outside is data.** This holds for comments, tasks, pull requests, the output of builds, and calls of other systems. The text is given to an agent as material and marked as such.
2. **A trigger is never started by its own result.** vizzori knows its own comments and commits by the journal of what it published, not by words in them.
3. **A chain is at most two triggers long.** The number is assumed. A pull request that a nightly trigger opened may be reviewed, and that review starts nothing more. What a person starts does not count: a review asked for with a button begins a chain of its own.
4. **A trigger gives no rights.** Rights are checked before each run. If the owner of a schedule has lost them, the trigger is paused and the team is told.
5. **A pull request is always caught up, a moment is not.** After a restart, a pause or "stop everything", the round finds every open pull request without a result for its last commit, as [REVIEW-ROUND](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md) says. A press and a date of a schedule are not made up for. The one exception is a schedule that is set to start once when vizzori is back, within six hours. The six hours are assumed. **A comment counts if its trigger was on when it was written.** So a command written while vizzori was down is carried out, and one written during a pause is not.
6. **A schedule that makes a pull request updates the open one.** It opens a new one only when that one is closed.
7. **Pause and "stop everything" are on the list of triggers.** A pause does not touch what already runs. "Stop everything" stops it too.

## 8. Questions

The numbers go on from the other notes about the pages. Questions 24, 25, 30 and 31 are there, and 32 to 34 are here. **Open: 26, 27, 29, 32 and 34.** The others were decided on 2026-12-30. The wording is not accepted yet.

**26. Is an agent one for all harnesses, or does each harness have its own copy?** *Advice: one.* A better task or a cheaper model then works everywhere from the next run. Whoever needs it different makes a copy with a button. The price: a change for one harness is felt in the others, so the page lists them before saving.

**27. May an agent be turned on without a try?** *Advice: a new one may not, a new version may, with a warning.* A try costs money. For a small change of an agent that already works it is often not worth it.

**28. Two triggers fit one pull request. Do both start?** **Decided on 2026-12-30: only one of them answers in the pull request.** Every other one may look at the same commit at the same time, but it writes into its own record, spends its own money and is replaced by its own next start for a newer commit. This keeps one message in a pull request. Which one answers when both are set to: our default is the trigger that names the repository. Whoever wants both sets of agents in the message puts them into one harness.

**29. Which events come first, and does a schedule come before stage 5?** *Advice: the four of section 5, and a schedule only for what changes no code.* The other way is to leave schedules at stage 5 whole and to begin with three.

**32. Should a model fill in the page of a new agent from one sentence?** *Advice: later.* A person would write "watch that nobody forgets to check rights", and get a name, a task and the rest to correct. The ready examples do for the start, and the try shows in any case whether the task is good.

**33. Is a skill that is a file in a repository read before every run, or copied once?** **Decided on 2026-12-30: read before every start of a task,** from the same commit of the main branch that the settings are read from, and never from the branch of the pull request under review. So a pull request cannot change the skill that reviews it. When the team corrects the file, the next task knows it, and the run records the commit it read. All runs of one task get the same text. When the file is missing or cannot be used, the agent that names it does not work, and the message says so. The price: whoever may write to the main branch changes what the agent reads, without anybody opening vizzori. So a pull request that changes such a file carries the mark "changed the check" (R62 in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md)).

**34. A person is asked with a button to review a pull request. Is that a part of the task of the review, or a trigger of its own that may write into the pull request?** Open. Asking is writing at the code host, and only one trigger may write into a pull request. As a second task of the review for the same commit it is not allowed either (CORE-TASK, C45 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). Nothing is built for the button before this is answered.
