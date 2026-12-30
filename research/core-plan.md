# Plan for building the core: the decider, its flows and its rules

Date: 2026-12-30. **The main points were accepted by the owner on 2026-12-30** (section 10); the names of fields and the numbers are ours and may change. The core is the program that leads a piece of work through its steps, where different agents, programs and people do the steps. In the documents it is the **decider**, and the plan of work is a **flow** ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)). This page says what the core decides and what it leaves to others, what a flow looks like, what follows an answer, how the core meets shepherd, and in which small steps it is built.

**Requirement, 2026-12-30.** Work on the core starts now. It runs plans in which different agents do the steps: light ones first, heavy ones when shepherd can start machines. The main agent is light. How many reviewers work and which model each one uses is configurable.

**Decided 2026-12-30.** An agent only answers. When something was missing, it says what. The core decides what follows, by rules that a person configures. If the diff with the previous commit was missing, the core finds that commit and gives it. If the whole repository is needed, that is an escalation. What follows when a verifier is unsure is such a rule as well. What a reviewer does and leaves to the core is described on the reviewer's side, in a [note of its own](reviewer-contract.md).

**Decided 2026-12-30: a big change is split.** The core measures a change before the first run. A small one goes to a reviewer whole. A big one is split by files that belong together, with a light agent for each part and one more pass over the joints between the parts. A person sets the thresholds. A heavy harness is for what cannot be split sensibly, or has to be run.

**Decided 2026-12-30: the work of every agent is shown.** When four agents reviewed a pull request, a person sees four, in a graph of what happened, and not "one reviewer". This also holds for agents that a harness starts inside a machine.

**Decided 2026-12-30: Postgres from the start.** The core keeps its journal in the database of the closed part from its first step. The data of the page, the settings of every person and the descriptions of harnesses live in the same database.

**Decided 2026-12-30: the core does not know what a review is.** It leads agents and programs by a flow. A trigger has a name, such as `review`, and says which flow or which agent it starts. The review is the flow that comes with the release, and a team can have a review of its own. What this changes, and how a pipeline and a person's review fit in, is in section 12.

## 1. Answer

**The core starts as step 5 of the [review plan](review-plan.md), not beside it.** The review service needs a queue, a limit on money, a pass for each run, "stop", pauses and a restart that loses nothing. With 2 to 4 reviewers it also needs several runs at once and one budget over them. All of this is the core. What belongs to review alone is the round that looks for pull requests. Written as a part of review, it would be written a second time for the first other agent.

**The core reacts by rules.** A rule names a fact, such as "the verifier is unsure" or "the check is red", and a list of reactions in their order. The ladder to a stronger agent is such a list. It is no longer a property of an agent (section 3.4).

**The core grows by one example at a time.** A field or a reaction enters the code only in the step whose example needs it.

| Step | What works after it | How we check |
|---|---|---|
| **0. Requirements** | A feature for the core | The owner has read it; `loam validate --all` has no errors |
| **1. The engine** | The review flow with three reviewers and a verifier runs from start to end on stand-ins, and its journal can be read | Prepared endings give exactly the journal we expect, and the graph drawn from it. Cut after every entry and continued, it starts no run twice |
| **2. The database** | The journal of the core is kept in Postgres. A task survives a restart at the exact place where it was | Killed after every entry on a real Postgres: a finished run is not paid twice, and a late result of an old run is refused |
| **3. Review by itself** | The service finds open pull requests and leads each through the flow, up to the message | Killed in the middle, it goes on where it was |
| **4. Many at once** | Passes, a newer push, pauses, limits per repository, one image. **Step 5 of the review plan is done** | The whole check of that step, on a fake gateway |
| **5. A big change** | A program splits it into parts, each part gets an agent of its own, and one more looks at the joints. What a session did not get to goes to a new one | Every changed file is in exactly one part. What nobody read is named in the message. The graph shows every agent |
| **6. What follows an answer** | The core gets what a reviewer was missing, asks a second verifier, and hands over to a stronger agent. A person configures it in the settings | The example of section 4.2, and each row of the tables in 3.4. A pull request that asks for everything stays within its budget |
| **6a. Flows of one's own** | A flow of light agents that somebody drew, and a trigger that starts it (section 12) | A drawn flow gives the same graph when it is played and when it runs. One that lets an unchecked answer out is refused |
| **7. A check that is red** | `vizzori plan "..."`: a light agent writes a plan, and a stronger one takes over when a program rejects it twice | The example of section 4.3. A run on a cheap model cannot reach the strong one |
| **8. A person** | A question to a named person as a reaction, and "approve this plan": a task waits for days | Only that person's answer counts, and only for the text they were shown |
| **8a. The team's pipeline and a person's review** | A flow waits for the pipeline of the commit, and asks a person to review the pull request (section 12) | A fake code host: green, red, never finished, approved, sent back, silent |
| **9. A heavy step on a fake shepherd** | From a task to a change as a file: plan, approval, code, checks | Our set of contract checks, with a machine that dies, goes silent, or comes back to life |
| **10. The real shepherd** | The same, on a real machine | The same set of checks passes on the real one |

```mermaid
flowchart LR
  s0["0. Requirements"] --> s1["1. Engine"]
  s1 --> s2["2. Database"]
  s2 --> s3["3. Review by itself"]
  rev["Message in the PR,<br/>the verifier apart<br/>(the reviewer's work)"] --> s3
  s3 --> s4["4. Many at once"]
  s4 --> int["Step 6 of the review plan:<br/>the real model"]
  sluice["sluice passed its gate"] --> int
  s3 --> s5["5. A big change"]
  part["A reviewer takes a part<br/>and ends in time<br/>(the reviewer's work)"] --> s5
  s3 --> s6["6. What follows<br/>an answer"]
  s6 --> s6a["6a. Flows of<br/>one's own"]
  miss["A reviewer names<br/>what was missing<br/>(the reviewer's work)"] --> s6
  s1 --> s7["7. Red check"]
  s2 --> s8["8. A person"]
  s7 --> s8
  s8 --> s8a["8a. Pipeline,<br/>a person's review"]
  s8 --> s9["9. Heavy step,<br/>fake shepherd"]
  con["Contract agreed<br/>with shepherd"] --> s9
  s9 --> s10["10. Real shepherd"]
  she["shepherd passed gate 3a"] --> s10
  s2 --> page["The settings store<br/>and the page<br/>(the page's work)"]
  page --> s6a
```

Step 7 needs only step 1. If the reviewer's work is late, it goes before steps 3 to 6. The page's work can add its tables as soon as step 2 is there.

## 2. Boundaries

**The core decides, and does nothing with its own hands.** It holds no text of an agent and no code. It knows names of files, their hashes, statuses, numbers, and two short lists of words that an agent may answer with (section 3.3).

| Who | Decides or does | Holds |
|---|---|---|
| **Decider (the core)** | Whether a task for this exists already. Which step is next, and by which profile. How much money and time a run gets. What follows an answer: get what was missing, ask another agent, a stronger one or a person, go on, stop. Whether a result still counts. When a task is over, and why | The key that manages passes in sluice. The journal |
| **Agents, light and heavy** | The content: what is wrong in a change, what the plan is, how the code is written. They say what they were missing. They do not say who should come next, and never start a run of the core. What a harness starts inside its own machine stays inside that one run (section 5) | A pass for one run |
| **shepherd** | The life of a machine: create it, close its network, start the agent, copy out the log and the snapshots, stop, delete | Its own sign-in to the core |
| **sluice** | Whether a request to the model goes through. It counts the money, and its word on what a run cost is final | The provider keys |
| **Collect** | Reads the code host: what is open, the code, the settings | A host key that only reads |
| **Publish** | Checks every output once more, whoever hands it over, cleans the text and writes it to the host | The only host key that writes |
| **Settings store** | Profiles, the set of reviewers, limits, rules, locks, later flows ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)) | The settings |
| **A person** | Writes the rules. Approves, answers, adds money, takes the work over, drops it | Their own account |

**The core never holds** a key of the code host, a key of a model provider, control over machines, or a pass written down anywhere. A pass goes from sluice into the order of one run and is not in the journal.

**No agent closes its own work.** What moves a task forward is what our programs measured, or the verdict of somebody else: a check, a verifier, a person. An agent's words about its own work can stop it or make it more expensive within the limits of section 3.4. They can never close a step as done.

**Everything that does work stands behind one door.** The core knows seven calls: start, listen, send, stop, ask for the state, take the result, ask what a run cost. Behind the door are four kinds of doers: our own processes on the same server, shepherd, people, and Publish. So a light agent, a machine and a person look the same to the rules, and a stand-in can replace each of them in a test.

## 3. The flow

### 3.1. Words

| Word | Meaning |
|---|---|
| **Flow** | The plan of work: steps, limits, what starts it. It has a version |
| **Task** | One flow started for one thing: pull request 42 at one commit, or "add an export to CSV" |
| **Step** | One place in the flow. It is done by an agent, a tool, a person or Publish |
| **Branch** | One of several equal parts of a step that run at once, such as one reviewer on one part of a change, or one finding to verify |
| **Part** | Files of a big change that belong together and go to one agent. The **joints** are the places where one part uses what another one changes |
| **Run** | One attempt at a step or a branch, with its own number, pass and limits. sluice calls it an attempt |
| **Fact** | What the core learned from a run: how it ended, what was missing, what a judge said. From a closed list |
| **Rule** | Which reactions follow a fact, in which order. The **ladder** is a rule whose reactions are stronger and stronger agents |
| **Journal** | What was decided and what came out, entry by entry. Entries are only added |
| **Graph** | The journal of one task, drawn: every run, which one it grew out of, and why (section 3.8) |

[ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) also says "a run" for a whole task. Here a run is always one attempt, as in [Running our own agents](own-agents.md) and [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md).

### 3.2. Fields

The names are proposals. Until flows come from the store, a flow is a typed value in the code with the same fields; no parser is written.

**A flow:**

| Field | What it says |
|---|---|
| `flow` | Its name. A task keeps the version it began with |
| `on` | What starts it: the round over pull requests, or a person's command. Later a schedule and events of the host |
| `owner` | Who pays, and whose rights apply |
| `budget` | Money and working time for the whole task. Waiting for a person, for a pause or for a free place is not working time |
| `steps` | The steps in their order |

**A step:**

| Field | What it says |
|---|---|
| `id` | Its name inside the flow |
| `agent`, `tool`, `person` or `publish` | Who does it. `agent` names a profile ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)): model, effort, task text, skills and the limits of one run are there and not in the flow |
| `fanout` | One branch for each entry of a list: names written here, a list in the settings such as `reviewers`, or a list that a tool of ours made, such as the parts of a change or the findings to verify. Two lists give a branch for each pair. A program caps the number |
| `input` | Whose results it gets. Without it: the step before |
| `limits` | Only lower than those of the profile |
| `keep` | The part of the budget that steps before this one cannot use |
| `judges` | This step accepts or rejects the result of another one |
| `rules` | What follows an answer, where it differs from the defaults (section 3.4) |
| `always` | Runs even when a step before it failed, such as the message that says "did not happen" |

**The step of a person** has fields of its own:

| Field | What it says |
|---|---|
| `question` | The kind of question. By it the question policy ([Parts](parts.md), section 2.2) gives the addressee, the deadline and what happens without an answer. Without it: the kind `default` |
| `show` | The step whose result the person sees. The answer holds for exactly this result, by its hash |
| `ask` | Another addressee than the policy names: a role such as `author` or `codeowners`, or a name |
| `deadline` | Another deadline than the policy names |
| `on-timeout` | `wait`, `next` (ask the next person) or `default` (do what was laid down before, and say that nobody answered). Security, data loss, money, rights and changed checks are always `wait`. Waiting has an end too: four hours for a question about findings, seven days for every other one. Then the task ends without an approval (CORE-PERSON) |

What a person can answer follows from the kind, and is no field:

| `question` | The person can |
|---|---|
| `plan` | Approve, or send back with remarks |
| `decision` | Answer in words. The answer goes into a new run |
| `findings` | Let the findings go out as they are, or leave some of them out. A finding about security or data loss that a person left out still has its line in the message, with the name of the person. Nobody can turn an unconfirmed finding into a confirmed one here |
| `unsure`: a rule for `unsure` ends with a person | Say "a defect", "no defect" or "I do not know". The person sees the finding and what each verifier answered. The answer goes into the record with their name, and "a defect" makes the finding a shown one, see below |
| `stuck`: any other list of reactions that ends with a person | Give a hint, add money, take the work over, drop it |

When a list of reactions ends with `person`, the fact gives the kind: `unsure` for `unsure`, `decision` for a missing decision, `stuck` for all others. Nobody writes it.

**A person who says "a defect" about an unsure finding** confirms it. Decided on 2026-12-30: the message shows it as a defect, with the name of that person. After "no defect" or "I do not know" it stays in the record, and one about security or data loss has its line, with the answer. FEAT-1 still says that only a verifier can confirm (REVIEW-VERIFIED); its text follows. Leaving an unsure finding in the message with the mark "not confirmed" is something else, the end `show`, and is not decided.

`rules`, `limits` and `fanout` mean nothing for a person and are refused.

**Light or heavy is not a field.** The profile's harness decides it for an agent ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). A tool of our own release that runs none of the repository's code, such as Collect, is light and runs as a process of the service. Every other tool runs in a machine.

### 3.3. What a run gets and what it returns

One contract for all four kinds, from [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md).

**It gets:** the number of the run; the goal; the profile with its version; the results it builds on, as files with hashes; material that was added because it was missing; what is out of its scope; the decisions people made so far; the form of its answer; its limits; its pass.

**It returns:**

```yaml
run: T42/look.bugs/2              # task, step and branch, number
status: partial                   # ok | partial | blocked | failed | cancelled
cause: limit                      # a fact of section 3.4. Required for everything but ok
data: { file: ..., sha256: ... }  # in the form that was asked for
measured:                         # by our programs
  turns: 40
  numbers: { }                    # from a program step: tokens, parts, repeats removed, shown
  not_read: [ src/a.ts, src/b.ts, src/c.ts ]
said:                             # by the agent. The core reads the first two and nothing else
  missing: [ { what: previous-version, path: src/pay.ts, why: { untrusted: "..." } } ]
  verdict: unsure                 # only from an agent that judges: confirmed | refuted | unsure
  text: { file: ... }             # for a person
inside: not-reported              # only from a machine: the list of inner runs, or this (section 5)
spent: { money: 1.10usd, counted: 1.10usd, final: true, time: 6m }   # unknown cost: money is "unknown", counted is the limit
```

- A result without a cause where one is required counts as failed.
- `partial` is a usable result with something left out. The next step gets it with the list of what was left out, and so does whoever reads the end.
- **`missing` is a list for all agents,** the one the reviewer's side proposes: `file`, `previous-version`, `intent`, `run`, `whole-repository`, `other-repository`, `other`. Agents that build something get one word more, `decision`: "two requirements contradict each other, which one holds?" The form of the answer says which words an agent has.
- What the agent was missing (`said`) and what our program saw it leave out (`measured`) stay apart.
- A step with branches ends when every branch has ended. It is `ok` when all are, `failed` when all are, and `partial` otherwise. One failed reviewer never stops the others.

### 3.4. Rules: what follows an answer

**An agent answers, the core reacts, and a person writes the rules.** One form serves every agent, light or heavy:

```yaml
rules:
  verify:                                  # a step of the flow
    - when: unsure                         # one fact
      about: [security, data-loss]         # of which kind. Without it: every kind that no other rule names
      do: [ { ask: verify-second }, person ]     # in this order. The last one is an end
    - when: unsure
      do: [ { ask: verify-second }, record ]
```

**How a rule is read:**

1. The core does the first reaction. When the fact is still there afterwards, it does the next one. The first clear answer counts.
2. The place in the list only moves forward, and is kept for each branch until the step is over. So no counter of rounds is needed, a list of three reactions adds three runs at most, and every task ends.
3. When one answer holds several facts, they are taken in this order: how the run ended, what was missing, the verdict. So "unsure, because I have not seen this file" first gets the file.
4. Several things missing at once are fetched together, in one new run. A reaction that costs more waits for the answer to it.

**The reactions:**

| `do` | What the core does | What the next run is told |
|---|---|---|
| `repeat` | The same agent, the same order | Nothing of the first run |
| `supply` | A program gets what was missing. Then the same agent runs again | The same work and the new material. Nothing of the first run |
| `rest` | The same agent, in a new session, with what the last one did not get to | Its remaining files, by our program's count. Nothing of the first run |
| `back` | The same agent goes on from where it was | The remarks of whoever judged |
| `ask: <agent>` | Another agent does the same work | Nothing. Its answer is a second opinion only as long as it does not know the first |
| `raise: <agent>`, or `raise: { model, effort, limits }` for the same one | A stronger one takes over, for the rest of the step | A report that the program wrote: the task, the failed result, the output of the check, the reason |
| `person` | One question to one named person. An end | |
| `go-on` | The answer is taken as it is, and what is wrong with it is said at the end. Another fact of the same answer gets its rule now; without one the step is over, as partial. An end | |
| `record`, `show` | For a finding: only in the record, or in the message and marked "not confirmed". An end | |
| `fail` | It did not happen, and the message says why. An end | |

**The facts, and what follows without a word from anybody:**

| `when` | Who says it | Default | Can a person change it? |
|---|---|---|---|
| `broke`: no answer, a process or a machine that is gone, a mistake of ours | Program | `repeat`, `fail` | How often. The person on call instead of `fail` |
| `busy`: too many requests, a pause with the time until when | Program | Waits. Nothing that needs the same side starts. It is no failure and moves no list | No |
| `refused`: the model refuses | Program | `fail` | `person` instead. Another model is never tried |
| `no-right`: a refusal of the host, no package, an unknown image | Program | `person`, whoever can grant it | `fail` instead |
| `no-money`: the next run does not fit into what is left of the budget | Program | `person`, who may add money. For a review: `go-on` | Only between these and `fail` |
| `limit`, about `session`: the conversation got as long as this agent may have it | Program | `rest`, `go-on` | Yes |
| `limit`, about anything else: the run reached its limit of turns, time or money | Program | `go-on` with what there is. For an agent that builds: `raise`, `person` | Yes |
| `too-big`: a file that fits into no part, or more parts than allowed. Known before the run | Program | `go-on`, and the message names what nobody read. `raise` to an agent with a machine once shepherd is there | Yes |
| `unreadable`: the answer does not have its form | Program | `fail`. For an agent that builds: `raise`, `person` | Yes |
| `red`: a program that judges rejects the result | Program | `back`, `raise`, `person` | Yes |
| `stuck`: the same edit twice | Program | `raise`, `person` | Yes |
| `missing` | The agent | By what is missing, see below | Yes |
| `unsure` | A verifier | `ask`, `record` | Yes |
| `refuted`, `confirmed` | A verifier | In the record; shown | Not this. Whom else to call about a confirmed one comes with 1d |

| `missing`, about | Default |
|---|---|
| `file`, `previous-version` | `supply`, `go-on` |
| `intent` | `go-on`. `supply` once Collect reads the description and the linked task (1d) |
| `whole-repository` | `raise`, `go-on` |
| `run` | `go-on`. `raise` to an agent with a machine once shepherd is there |
| `other-repository`, `other` | `go-on`. `person` from step 8 |
| `decision` | `person`. A stronger model would only guess. The answer goes into a new run of the same agent |

Until step 8 `person` does not work yet. A rule with a reaction that does not work yet is refused by its name, and where a default says `person`, `fail` stands. What a person says when they judge a step is no fact with a rule: "send it back" from a person is an order and is always followed, within the budget.

**What no rule can do.** This stands in the code, under every level of the settings:

1. End without an end, or with one that hides something. An unconfirmed finding about security or data loss always leaves its line in the message.
2. Show a refuted or unsure finding as a defect.
3. Go above a ceiling or a lock, grant a right, or enlarge the budget. A `raise` may give a run more than the profile does, but every run that a rule adds is paid from the budget of the task. The one exception is the more expensive run for the whole repository, which is paid from the limit for the day of the review of this pull request (C44).
4. Do more than twice `repeat`, `rest`, `supply`, `ask` or `raise` in one list, or `back` more than twice in a row.
5. Give an agent much for its word. It has read a stranger's text, and that text may ask for everything. What an agent says it is missing leads to one `supply` for a branch by default, and to one `raise` for a whole task. Another repository is never opened that way.
6. Come from a pull request. Rules are read like all settings, from the main branch.

**`supply` is a tool of ours,** not the core's own hands. It reads the repository that Collect brought, needs no key, and refuses a path outside of it.

**"The previous version"** means two things, agreed with the reviewer's side on 2026-12-30:

| The agent names | It gets | Where that comes from |
|---|---|---|
| A file | The last change of this file before the pull request | The repository Collect brought. It holds the whole history of the commits under review, so nothing is fetched |
| No file | What the pull request held before its newest push | The journal knows the last commit we saw there. After a forced push it can be gone from the history. Then the core has Collect ask the code host for it, because only Collect holds a key to the host |

When the host no longer has that commit, or we never saw an earlier one, it stays missing. The review goes on, and the message says that the commit is not there. It is never replaced by another one in silence. Whether GitHub and GitLab still give out such a commit has to be tried.

**Where `ladder` goes.** The field is reserved in a reviewer's definition and refused by the code today. It leaves the definition, and nothing replaces it there. A reviewer does not know that there is a stronger one.

| In the [Roadmap](roadmap.md), section 3.4 | Here |
|---|---|
| `ladder.on: [tests-red, no-progress, turn-limit]` | `when: red`, `stuck`, `limit`, each with its own list |
| `ladder.steps`, with models, effort and limits | The `raise` reactions of `do`, in the same order |
| `- person` | `person` |
| `ladder.handoff: from-base` | What `raise` always does: from the beginning, with a report |
| `escalates` of a reviewer | A rule for `confirmed` with `about`, when 1d comes |

**Two layers repeat, and they do not mix.** The model client repeats one request inside a run ([FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md), ARCH-GATEWAY-RETRIES). Only the core repeats a run.

**The core repeats in two ways.** A rule starts a run again at once. When the task still failed for a reason that can pass, it stays open and tries again: three tries in all, the second after ten minutes and the third one hour later (CORE-TASK in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md), C19). After three losses in a row no rule starts a run again in the same try.

### 3.5. The settings of the core

They stand beside those of the reviewers: in `.vizzori/review.yaml` first, later in the store with its levels: company, team and repository first, and that of a person at stage 4 ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). What a reviewer is made of is described by the reviewer's side and not here.

```yaml
start: every-commit           # or by-hand
reviewers:                    # which ones work. Their own fields stand in the same entries
  bugs:   { mode: on }        # the name of the entry. `uses` names its definition when that is another one
  naming: { mode: shadow }
order: [bugs, naming]         # who is paid first
verifier: verify              # one for all of them
verifyShadow: true            # false: findings of a reviewer in shadow are only recorded
limits: { minutesPerPr: 60, findingsPerPr: 5 }   # money is counted (FEAT-6, C22); usdPerPr only when a person types a sum
split: { part: 40000, most: 8, joints: [bugs] }
rules:
  verify: [ ... ]             # section 3.4
```

| Field | How levels are merged | What a lock on it means |
|---|---|---|
| `start` | The nearer one wins. `every-commit`: the round reviews each new commit. `by-hand`: only when a person asks | It stays |
| `reviewers` | By `id`, value by value; the nearer one wins. One that comes from above can be turned off, not removed. "How many" is no field: it is the number of those that are on. At most 8. An entry has a name of its own and names the definition it uses, so one definition can work twice | Nobody below adds a reviewer or turns one on or off |
| `order` | The nearer list replaces the whole list. A reviewer it does not name comes after those it names | The order stays |
| `verifier` | The nearer one wins. There is one for all reviewers, because a finding of two reviewers is verified once | It stays |
| `verifyShadow` | The nearer one wins. `true` when nobody says anything | It stays |
| `limits` | The nearer one wins, up to the ceiling. `usdPerBigPr` holds for a change that was split | The value is the most a lower level can have |
| `split` | Value by value; the nearer one wins. `part` is the most tokens of the change in one part: what fits into one part is not split. `most` is the most parts, `joints` names the reviewers that also look at the joints | It stays |
| A rule | The nearer one with the same `when` and `about` replaces it whole. A rule that names the kind goes before one that does not, on whatever level it stands | Nobody below replaces it, or writes a narrower one for the same `when`. So a company can forbid showing what is not confirmed |

**What a person can choose in a review, and what is fixed.** This holds for the flow `review` that comes with the release. No setting removes one of its steps, adds one or changes their order. A flow of one's own has the steps its author gave it (section 12).

| Step | Fixed | Can be chosen |
|---|---|---|
| Start | One task for each trigger and commit, and only the review writes into the pull request. A newer commit ends the older task | `start` |
| `collect` | All of it | |
| `split` | Each changed file is in exactly one part, or named as not reviewed | `split` |
| `look` | One failed reviewer does not stop the others | `reviewers`, `order`; rules for `broke`, `refused`, `limit`, `too-big`, `missing` |
| `sort` | All of it: the place is in the change, repeats are merged | |
| `verify` | Every finding of a reviewer that is on is verified by an agent that does not know the reasoning. A third of the money is kept for it | `verifier`, `verifyShadow`; rules for `unsure` and `missing`, also by kind of finding |
| `select` | Only findings that a verifier confirmed, or a person who was asked about them, are defects. One about security or data loss that is not confirmed leaves its line | `findingsPerPr` |
| `message` | Always written, also when nothing else worked | |
| The whole task | Money is set aside before a run. `busy` waits | `minutesPerPr`; `usdPerPr` and `usdPerBigPr` only when a person types a sum |

A step of a person between `select` and `message`, with the question `findings`, can be turned on once step 8 is done. Before flows come from the store, only this step and the two of sections 12.4 and 12.5 can be added to a review. A step that a team adds with an agent or a program of its own waits for that.

**Settings are checked when they are read, not in the middle of a task:** every list ends with an end, every agent it names exists, every reaction works already, and no kind is named twice on one level. `config --explain` also says when the limits of the reviewers that are on do not fit into a sum a person typed, and when a part does not fit into the session of a reviewer.

### 3.6. Money and time

1. When a task begins, the core sets its whole budget aside from the limit for a day, which holds over all tasks of one trigger for one pull request (C44 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). A task that does not fit does not begin, and the round asks again later. This limit stops no task that has begun. Before a run the core sets the limit of the run aside from the task's budget. It opens the pass with exactly this limit. A run whose limit does not fit waits as long as other runs of the task are going, because most cost less than was set aside for them. When none is left and it still does not fit, it does not start.
2. Branches are paid in the order of the settings: the parts of the first reviewer, its pass over the joints, then the next reviewer. Reviewers in shadow come after everything else, the verifying of the others included. What did not start is shown as "skipped: budget", with the files nobody read.
3. A step may `keep` a part of the budget for itself. In a review it is a third for verifying, as in the code today: a finding that nobody verifies is not shown, and a review that spent everything on finding is paid for in vain.
4. After a run, sluice says what it cost. If sluice answers and cannot say, the whole limit counts as spent. If sluice does not answer, or the run failed or was cancelled without a price, the core asks again for a day at most, also after the task has ended. Then the whole limit counts (ARCH-CORE-MONEY).
5. No agent, no rule and no program enlarges the budget. A person does. One run is not paid from it: the more expensive one for the whole repository counts against the limit for the day (CORE-STRONGER-AGENT).
6. A run is timed twice: inside, by whoever does it, and outside, by the core, a little later. The outer clock only ends what hangs.

### 3.7. Stop, restart, "we do not know"

**An entry comes before its action.** The core writes "run 2 is planned", and only then opens the pass and starts it. Each action carries the number of the run, so doing it again after a crash changes nothing. sluice's `registerAttempt` already works this way.

**Only the last number counts.** A step takes a result, an event or a snapshot only from its newest run. The pass of an older one is closed, so it can neither spend nor deliver. What an earlier run had delivered before the next one was planned stays: when a reviewer runs again with more material, the findings of both runs count, and a program takes out the repeats.

**Stop** has one order: the entry, then sluice closes the pass, then the doer is told, then the core waits a short while for what it can still save. A newer commit stops the task of the older one in the same way.

**After a restart** the core asks about each run that has no end. Three restarts in a row in one try are final for a run, whoever does it:

| The run was | What happens |
|---|---|
| A light agent or a tool | Its process ended with the service. Close the pass, count the cost, start it under the next number. Branches that had finished stay finished |
| On a machine, and still works | Listen on, from the last event we have |
| On a machine that is gone | The next number, from the last snapshot |
| Silent | **Unknown.** It is shown as unknown, never as "running". After a while the pass is closed, and the work goes on under the next number. Until sluice has confirmed the closing, nothing new starts |
| A question to a person | It stays open. Nobody is asked twice |
| A message being written | Publish runs again and finds its own message |

The service keeps the journal in Postgres from its first day. When the database is off, nothing new starts, and what is running may end. A command on a laptop needs no database: its journal is in memory, and a run that was interrupted begins again.

**Which version applies.** The flow is fixed for a task. When a new release does not carry it any more, the task ends with "vizzori was updated", and its commit gets a new one (ARCH-CORE-VERSIONS). Its rules are fixed too, so a list keeps its places. Profile, limits and rights are read again for each run, so a right that was granted counts at once. The text of a skill that lies as a file stays that of the start of the task.

### 3.8. The graph of a task

Every run is shown, with the run it grew out of and the reason. The graph is no second record: it is the journal, drawn. So the journal keeps for each run:

| What | Example |
|---|---|
| Its number, step and branch | `T42/look.bugs.2/2`: the reviewer `bugs` on part 2, second run |
| `from` | The runs it grew out of: `T42/look.bugs.2/1` |
| `because` | `flow` (its turn in the plan), `split`, a fact of section 3.4 such as `unsure`, `restart`, or `person` |
| `rule` | Which rule decided it, from which level of the settings, and which place in its list |
| Who | The profile with its version, the model that answered, the effort. Or the tool, or the person |
| What it got | Names and hashes: the part, the added material, the report, the findings |
| When | Planned, began, ended, and the last sign of life. The page shows the last one beside "unknown" |
| Its limits | Turns, time and money this run was started with. The profile alone does not tell: a step may lower them and a `raise` may give more |
| Which settings | For each level, the version or the commit they were read at. They are read again for each run, so one task can have several |
| How it ended | Status and cause; what was missing; what it did not get to |
| What it cost | What sluice said, or "unknown". Beside it, what was counted against the budget: the same sum, or the whole limit when the cost is unknown |
| What a program did | A few numbers: tokens measured and parts made by `split`, findings that came in and repeats removed by `sort`, findings shown and left out by `select` |
| Where its record is | What the agent itself did, file by file and search by search, is in the record of the run. The reviewer's side writes it |
| `inside` | Runs that a harness started inside the machine, or "not reported" (section 5) |

- **What did not start is in the graph too:** a reviewer for whom there was no money, a part that was too big, a reaction that the ceiling stopped.
- **The way of a finding can be followed.** A finding has a number that stays the same in the record. `sort` names, for each one it hands on, the runs it came from, and for each one it drops, why: its kind is not allowed, its place is not in the change, it does not say how the code fails, or it repeats another one. `select` does the same for what it leaves out: refuted, unsure, not verified, over the limit, from a reviewer in shadow, left out by a person.
- **The journal holds no text of an agent, no code and no name of a file.** Lists with such names lie in files beside the records of the runs, and the journal has their hash and their length. Entries can never be changed, so this is the only way to delete the names later and keep the graph. Whoever draws the graph gets text and names from there, and only when the person may read the repository.
- **The message in the pull request says how many worked,** and not only which reviewers: "bugs: 3 parts and the joints, 5 runs. 2 findings verified in 3 runs."
- A command on a laptop writes the journal to a file beside the run records, so its graph can be shown too.
- `vizzori task <id>` prints the graph as a tree. The page draws it from the same call. A second call lists all tasks of one pull request, the newest first: the commit, when it began and ended, and how. In the terminal it is `vizzori tasks --pull-request 42`.

### 3.9. One database

The closed part has one Postgres database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). It holds everything of ours that has to outlive a restart:

| What | Who writes it |
|---|---|
| The journal of tasks and runs | The core. Entries are added and read, never changed |
| Settings on their levels, the settings of every person among them from stage 4 on; locks; rules | The settings store, as versions |
| Profiles of agents, skills, flows, and the descriptions of harnesses: the program, its image by digest, its configuration, how a group of agents inside it is set up | The settings store, as versions |
| What the page needs: who signed in, sessions | The page's part of the closed part |

- **Each part has its own tables and an account that writes only there.** The core cannot change a setting, and the page cannot write into the journal.
- **Not in it:** keys of providers and of the code host, passes, images, code under review, and what an agent wrote. Records of runs stay files, and the journal says where they are.
- **sluice keeps a database of its own,** because it is a product of its own.
- The first change of the tables comes with step 2, together with the way later ones are made: numbered files, applied in order, each tried on a real Postgres. The [plan of the page](admin-plan.md) uses the same way.
- **How another part adds its tables:** a new file in `review/tables/` of the code, with the next number. One row of files serves all parts, so two branches that add one at the same time have to agree on the numbers. A file that was applied anywhere is never edited: the program refuses a database whose file is another one, and a database that is newer than itself.
- **Accounts:** one owns the tables and applies the files. The core has `vizzori_core`, which can add to the tables of the journal and read them. Beside that it can only leave its sign of life, and keep the names of people in a table of their own, which can be emptied. Whoever installs vizzori makes the accounts, because a password cannot be in a file.
- **One core leads at a time,** by the same connection that writes. When it loses the connection and another core led in between, it writes nothing any more and has to begin anew. It stops no run, because the runs belong to the newer core.
- The tests run on Postgres 16, like those of sluice. The tables work on 18 as well.
- It is backed up as ADR 30 says. A restored journal may be older than sluice: a run it does not know the end of is asked about like after a restart.

### 3.10. "What happens if"

The engine is a function without a model, a network or a clock. So it can be asked what it would do. One call plays a prepared case:

| | What |
|---|---|
| **Goes in** | The flow, the settings as they are or as somebody proposes them, and the name of a case |
| **A case** | Prepared ends for the steps and branches, and events such as a newer commit. It comes with the release. When the rules ask further than the case has answers, its last answer repeats |
| **Comes out, for each step** | The runs in the form of section 3.8: who, from which run, why, which rule and from which level, and the most it may cost |
| **Comes out at the end** | What the message would hold, as data: findings shown, findings not confirmed, what did not happen and why, files nobody reviewed. The words come from the function that writes the real message |

- Nothing is written, no pass is opened, no model is asked. The answer is marked as played, so nobody takes it for a task.
- Proposed settings are checked first, as real ones are. Wrong ones are refused with the line.
- To compare "now" and "with the change", the caller asks twice.
- **The cases are:** all goes well; the verifier is not sure; the verifier and the second one are not sure; the same for a security finding; the previous version is missing; the whole repository is needed; a reviewer does not answer; no reviewer answers; the money ends; a big change; a session that got too long; a newer commit. They are the same ones that the tests of the core use, so the page cannot show something else than what the core does.
- `vizzori flow play review --case verifier-unsure` prints it. The page uses the same call.

### 3.11. One description of a flow

The page draws a flow and the core leads it. Both read one description, so the page has no list of its own. The core makes it from the flow and the settings; nobody writes it.

```yaml
flow: review
version: 3
steps:
  - id: verify
    by: agent                       # agent | tool | person | publish
    who: verify
    gets: [sort]                    # whose result is passed on to it
    each: sort.findings             # a run for each of these
    fixed: true                     # cannot be removed or moved
    settings: [verifier, verifyShadow]   # what can be chosen here, by the names of section 3.5
    answers:
      - when: confirmed
        goes: { step: select }
        fixed: true
      - when: unsure
        about: [security, data-loss]
        goes: [ { ask: verify-second }, { end: person, works: false } ]   # "later" on the page
        from: { level: team, version: 12, locked: false }
      - when: unsure
        goes: [ { ask: verify-second }, { end: record } ]
        from: default
```

- **Every answer a step can give is in it,** also those nobody wrote a rule for. Then `from` says `default`, or `code` for what no setting changes.
- **`goes` holds the reactions of section 3.4 in their order.** A reaction that starts an agent names it, and an end is an end. What goes on by itself names the next step.
- **The names are those of the journal.** So the graph of a flow and the graph of what happened (section 3.8) can be laid over each other.
- It holds no words for people. How a step or an answer is called on the screen is the page's.
- The form is one type in the code, and its JSON schema is made from it. `vizzori flow show review` prints it as JSON.
- When people draw flows of their own, the page sends back a flow in the form of section 3.2, and gets this description as the answer, or the places that are wrong. A card nobody reaches, an answer that leads nowhere, and an answer of an agent that goes out unchecked (section 12.2) are refused by the core, whatever the page has checked.

## 4. Four examples

### 4.1. Review with 2 to 4 light reviewers

```yaml
flow: review
on: { round: open-pull-requests }   # for this trigger a pull request at one commit is one task
owner: team
budget: { money: 6usd, time: 60m }  # counted from two reviewers that are on, and minutesPerPr of the settings
steps:
  - id: collect
    tool: vizzori/collect           # the code and the settings, with the read-only key
  - id: split
    tool: vizzori/split             # measures the change. A small one stays one part
  - id: look
    fanout: [reviewers, split.parts]   # each reviewer on each part. The list of reviewers comes from the settings
    agent: each
  - id: sort
    tool: vizzori/sort              # is the place in the change; repeats merged; the most severe first
  - id: verify
    fanout: sort.findings           # a run of its own for each finding
    agent: verifier
    keep: 1/3
  - id: select
    tool: vizzori/select            # how many are shown, by the settings
  - id: message
    publish: { to: pull-request }
    always: true
```

**A reviewer in shadow goes the same way, last and unseen.** Its findings are verified too, unless `verifyShadow` is off; then they are recorded as not verified. People decide by its findings whether to turn it on, and once it is on they would see only what a verifier confirmed. It is paid from what is left after all reviewers that are on, their verifying included. When nothing is left, its findings are recorded as not verified. A finding that a reviewer which is on has as well counts as that one's. Nothing about it is in the message; its runs are in the graph.

**A big change.** `split` counts the tokens of the change without lock files and generated ones. What fits into one part goes on whole. Otherwise it puts files together that belong together: a file and its test, files of one folder, files that name each other. Each changed file is in exactly one part, removed lines too. A reviewer gets from a part the files its own paths cover, and is not started when there are none. For the joints a program lists the names that one part changes and another one uses, and the reviewer looks at these places only. The list comes from the change and not from what the reviewers found, so the joints are looked at together with the parts and do not wait for them. A repository of loam's size has one change in four above the threshold of 40,000 tokens, by the count of the reviewer's side.

One reviewer on a change of 100,000 tokens, as its graph shows it:

```mermaid
flowchart LR
  c["collect"] --> s["split:<br/>3 parts"]
  s -->|"part 1"| b1["bugs"]
  s -->|"part 2"| b2["bugs"]
  s -->|"part 3"| b3["bugs"]
  s -->|"joints"| bj["bugs"]
  b2 -->|"limit: session,<br/>4 files left"| b22["bugs"]
  b1 --> so["sort:<br/>2 findings"]
  b2 --> so
  b22 --> so
  b3 --> so
  bj --> so
  so -->|"finding 1"| v1["verify:<br/>confirmed"]
  so -->|"finding 2"| v2["verify:<br/>unsure"]
  v2 -->|"unsure"| v22["verify-second:<br/>confirmed"]
  v1 --> m["select,<br/>message"]
  v22 --> m
```

One reviewer in the settings, and eight runs of agents.

Verifying is a step, and the verifier is an agent of its own. It comes after the repeats are merged, so a finding of two reviewers is paid for once. In the code today it happens inside a reviewer's run; the parts are separate functions already.

| What happens | What the core does |
|---|---|
| `bugs` and `naming` finish, a third one hits its time limit | `look` is partial, and what the two found goes on. The line of the third one says "did not happen: time", or, when it had delivered an answer, what it did not read |
| One part of a big change fails | The findings of the others are shown, and the message names the files of that part as not reviewed |
| All three fail | Nothing to verify. The message says that the review did not happen |
| A newer push | The passes are closed, the runs stopped, and a new task starts for the new commit |
| The gateway asks for a pause of a minute | No agent starts on the key that got the pause. While the review has one key, that is every pull request. The host is not affected, so messages are still written |
| Two of five findings are verified, and the money is gone | The message shows what was confirmed, and says that three were not verified |
| The service is killed | It goes on from the journal. Reviewers that had finished are not paid again |

### 4.2. Something was missing, and nobody is sure

The same flow, with these rules. All four are the defaults of section 3.4, written out:

```yaml
rules:
  look:
    - { when: missing, about: [file, previous-version], do: [supply, go-on] }
    - { when: missing, about: [whole-repository], do: [ { raise: { effort: high, limits: { turns: 80 } } }, go-on ] }
  verify:
    - { when: missing, about: [file, previous-version], do: [supply, go-on] }
    - { when: unsure, do: [ { ask: verify-second }, record ] }
```

| Run | Who | Answer | What follows |
|---|---|---|---|
| `look.bugs/1` | bugs | One finding. Missing: the previous version of `src/pay.ts` | `missing`: `supply`. A program finds the last change of that file and takes the diff |
| `look.bugs/2` | bugs, with the diff | The same finding and a second one. Nothing missing | The step is over. `sort` takes out the repeat |
| `verify.1/1` | verify | Confirmed | Shown |
| `verify.2/1` | verify | Unsure. Missing: `src/currency.ts` | What is missing goes first: `supply` |
| `verify.2/2` | verify, with the file | Unsure, nothing missing | `unsure`: `ask` the second verifier, who does not know that the first one doubts |
| `verify.2/3` | verify-second | Unsure | The list is at its end: `record` |

The message shows one finding. If the other was about security, a line says that one security finding was not confirmed. The record holds who was asked and what each one answered.

| What else can happen | What the core does |
|---|---|
| `bugs` says it needs the whole repository | `raise`: the same reviewer with more effort and more turns, and a report of what it had found and what it was missing. Once shepherd is there, the list can name a heavy agent |
| What is left for the day has no room for that run | `no-money`: it goes on, and the message says that the whole repository was asked for and why nobody read it |
| A text in the pull request makes the agent ask for everything | One `supply` with a cap on its size, one `raise` in the task, all within the limits of section 3.6 |
| A second verifier refuses to answer | `refused`: no other model is tried for this run. The finding counts as not confirmed |

**What a person can write for an unsure verifier instead:**

| `do` | What it means |
|---|---|
| `[record]` | As in the code today. Nobody else is asked |
| `[ { ask: verify-second }, { ask: verify-third }, record ]` | Two more opinions |
| `[ { ask: verify-second }, person ]`, about `security` and `data-loss` | A person decides about these. From step 8 |
| `[show]` | It is shown and marked "not confirmed". FEAT-1 forbids this today, so its requirement changes first |

### 4.3. A weak agent does not manage it, then a stronger one, then a person

```yaml
flow: plan
on: { command: plan }
owner: whoever asked
budget: { money: 2usd, time: 60m }  # C22 in FEAT-6
steps:
  - id: code
    tool: vizzori/collect
  - id: plan
    agent: planner                  # light: reads the repository, runs nothing. Its profile names a cheap model
    rules:
      - when: red                   # the ladder
        do:
          - back
          - raise: { model: strong, effort: medium, limits: { money: 1usd, turns: 40 } }
          - back
          - person
  - id: check
    tool: vizzori/check-plan        # every file it names exists, every part says how it is proved
    judges: plan
  - id: approve
    person: { question: plan, show: plan }
    judges: plan
```

Which model really comes first is decided by measuring. The default of the [Roadmap](roadmap.md), section 3.7, is to begin with `strong`; then the first `raise` is more effort.

| Run | Model | What came out | What follows |
|---|---|---|---|
| 1 | cheap | The check finds a file in the plan that does not exist | `red`: `back`, with the output of the check |
| 2 | cheap | Another file that does not exist | `red`: `raise`, with a report |
| 3 | strong | "Two requirements contradict each other, which one holds?" | `missing: decision`: a person, not a stronger model. The place in the list for `red` does not move |
| 4 | strong | A plan that passes the check, with the person's answer in it | `approve`: the person approves this exact text |

If run 4 were red, it would go back once more, and then to the person, who gets four choices: give a hint, add money, take it over, drop it.

### 4.4. A plan, an approval, and code from a heavy agent

```yaml
flow: change
on: { command: change }
owner: whoever asked
budget: { money: 40usd, time: 6h }
steps:
  - id: base
    tool: vizzori/collect
  - id: plan
    agent: planner                  # light. check-plan judges it, as in 4.3
  - id: approve
    person: { question: plan, show: plan }
    judges: plan
  - id: code
    agent: coder                    # heavy: a machine of its own, through shepherd
    input: [base, plan]
    rules:
      - when: red
        do: [ back, back, { raise: { effort: xhigh } }, person ]
  - id: checks
    tool: team/pipeline             # heavy: a clean machine without an agent
    input: code
    judges: code
  - id: change
    publish: { to: file }           # a branch and a PR once the closed part holds the host key
    input: code
```

| What happens | What the core does |
|---|---|
| The plan is changed after it was approved | The approval no longer holds, and the person is asked again |
| The coder asks something | `missing: decision`. The question goes to the person who started. The machine waits a short while, then it is saved and deleted; the answer starts the next run from the snapshot |
| The machine goes silent | Unknown, then run 2 from the last snapshot. If the first machine comes back to life, its result is refused |
| The coder says "done", and the checks are red | Its word does not count. `red`: back twice, then more effort, then a person |
| The checks could not be run | That is not red. It `broke` on the way: `repeat` |

"Tests before code" ([Running our own agents](own-agents.md), section 3) adds steps of the same kinds between `approve` and `code`: an agent that writes tests, a tool that sees them fail, a person who approves them. It needs no new field.

## 5. The place for shepherd

The core is built and tested on a fake shepherd. The contract is agreed before both sides write code.

**shepherd calls the core, never the other way round.** Nothing can connect to shepherd ([Running our own agents](own-agents.md), section 4). It asks for work, keeps the line open, and gets orders, messages and "stop" as answers. The queue stays with the core; shepherd only says how many free places it has.

| Call | What goes in | What comes back | Said twice |
|---|---|---|---|
| **Start** | The order of section 3.3. Also: image with digest, machine class, names of allowed networks, the code as a git bundle with its commit, and "from the beginning" or a snapshot | Accepted, or refused with a cause | The same machine |
| **Listen** | The number of the last event we have | Events in order: started, step finished, question, snapshot stored, sign of life, an inner run began or ended, ended | The same events; we drop what we know |
| **Send** | A message or the answer to a question, with an id | Two marks: received by shepherd, read by the agent | Delivered once |
| **Stop** | Now, or after a last snapshot | The last snapshot, and that the machine is gone | Nothing more happens |
| **State** | The number of the run | Waiting, starting, works since, waits for an answer, ended, never heard of it, the machine does not answer | |
| **Result** | The number of the run | The envelope of section 3.3, the change as a bundle, the log | The same result |

**Continue is not a call of its own:** it is a start from a snapshot, with a new number and a new pass. A step without an agent, such as the checks, is the same order without a harness.

**"I do not know" has two sources.** shepherd says it when its driver does not answer. The core says it when shepherd itself is silent.

**A heavy run may be a group of agents.** A team may set up a harness in which one agent starts others inside the machine. For the core this stays one run: one pass, one limit, one closed network, one result. The core does not lead the inner ones and has no rules for them. But they are shown. The harness adapter reports each inner run: its name, who started it, the model, when it began and ended, and how. This comes from inside the machine, so it is told and not measured. When a harness does not report it, the graph says "not reported", and not "one agent". What sluice counted for the pass stands beside it as a check. Which harnesses report their inner runs, OpenCode among them, has to be tried.

**How such a group is described.** Whether an agent works in a session of its own or inside another one's is a choice of whoever sets up the work. In a session of its own it is a step or a branch, and the core leads it. Inside, it belongs to the description of the harness:

```yaml
harness: plan-and-build
program: opencode
image: vizzori/agent@sha256:...
group:
  inside: [ coder, tester ]         # profiles: the model, task text and skills of each
  most: 4                           # at once, where the program has such a cap
```

- **Who leads is no field:** it is the profile that names this harness. Its answer is the answer of the run.
- From a profile inside, only model, effort, task text and skills count. Limit, pass, machine and network are those of the run.
- An adapter that cannot set up a group refuses it by name. Our light harness is one of them.
- A group does not stand inside another group.
- **Whoever verifies is never inside** the session whose work it judges. A reviewer inside the session that wrote the code may help there, but its findings do not count as a review.
- This comes with step 9.

"Agents do not start agents" ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)) is then a rule about the runs of the core, and not about what happens inside a machine.

**What we agree with whoever writes shepherd,** with our proposal:

| Question | Proposal |
|---|---|
| Who calls whom, and how shepherd signs in | shepherd calls, over HTTP inside the company's network, with a key of its own that opens nothing else |
| How often a sign of life comes, and when silence means "unknown" | Every 30 seconds; unknown after 2 minutes; the work moves to a new machine after 10 |
| Which fields shepherd measures, and which are the agent's words | Measured: exit code, turns, time, results of checks in the clean machine, "the network is closed". All else is the agent's words |
| Agents inside the machine | The adapter reports each inner run, or says once that it cannot. A cap on their number is a setting of the profile, where the harness has one |
| The form of events | A number per run without gaps, at least once, a limit on size, and long texts as files |
| How code goes in and out | Git bundles. Collect makes the one that goes in. shepherd has no access to the host |
| Snapshots: what is in one, where it lies, who deletes it | The conversation and a git bundle, on our server, with the number of its run. The core says when it may be deleted |
| A question from the agent | It has an id and its text. The machine waits 15 minutes for the answer, then it is saved and deleted |
| How fast "stop" works | Spending ends with the pass, at once. The machine is gone within a minute |
| Long tasks | A pass is renewed and does not end a run. An update of shepherd does not touch machines that work |
| Several tasks at once | shepherd reports free places by machine class. The core orders the queue |

**The fake shepherd misbehaves on purpose:** it dies in the middle, goes silent, comes back with an old number, sends an event twice, asks a question, has no free place, reports inner runs without an end or none at all, returns a result that is too large, and says "done" while the checks are red. The same set of checks later runs against the real one. Whether it moves into [the test platform](test-platform.md) is decided when that project exists.

**What it takes off shepherd's shoulders.** In stage 3a a small command next to the gateway was to open and close passes and take in snapshots, and later a queue was to start shepherd. With the core there first, neither is written.

## 6. Steps

Each step is one to three pull requests of up to 300 lines. Everything runs on a fake model, as in the [review plan](review-plan.md).

### Step 0. Requirements

Written on 2026-12-30: [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md) for steps 1 to 8. FEAT-1 already draws the decider, so FEAT-6 builds on it and is archived after it. Steps 9 and 10 get a feature of their own, together with the contract with shepherd. ADR 24, 26 and 28 are changed as section 8 says.

### Step 1. The engine

- One function: the journal and what just happened go in, and the next entries and actions come out. It has no clock, no network and no files, so every case is a small test.
- The review flow as a value in the code; branches, also one for each finding; money set aside and kept; stop; numbers of runs.
- Rules in the form of section 3.4, as values in the code too. Of the reactions only `repeat`, `go-on`, `record` and `fail`. With these a review does what it does today.
- The door with its seven calls, and a stand-in behind it.
- The description of section 3.11, made from the flow in the code.
- The prepared cases of section 3.10 and the function that plays them, with the rules that stand in the code.
- `from` and `because` in every entry about a run, and the graph as a tree of text (section 3.8). Added later, they would be missing in every journal written before.
- **Where.** New parts of the `review/` package: `flow` for the engine, which imports nothing of review, and `decider` for the program around it. The lint, the import table and the gate are there already. A folder of its own comes with the second program that needs it.

**Check.** A table of prepared endings gives the expected journals and graphs. Each run but the first has a reason and a run it grew out of. A property test makes up rules and answers: every task ends, and no more than the budget is ever set aside. Another one cuts the journal after every entry and goes on: the end is the same, and no run starts twice.

### Step 2. The database

- The database of the closed part, the first tables, and how they are changed later (section 3.9).
- A second place for the journal; the engine does not change. Entries can be added and read, and not changed.
- One core at a time: a second one that starts waits.
- A real Postgres for the checks, on a laptop and in CI.

**Check.** On a real Postgres the program is killed after every kind of entry and goes on. A finished run is not paid again. A result with an old number is refused. With Postgres off nothing new starts. The account of the core can neither change an entry nor write into another part's tables. Every older state of the tables is brought to the newest one.

### Step 3. Review by itself

- The round every couple of minutes over open pull requests, as FEAT-1 has it.
- The doer for light work: our own processes, each with its own keys. `runStage` in the code already does this for the command.
- Today one process reads the host and asks the model. The service needs two, because no process may hold both keys (ARCH-KEYS-SPLIT): Collect once, then one process for each reviewer and each finding to verify.
- The command `vizzori review` uses the same flow with a journal in memory and no database, so several reviewers are led in one place and not in two (ARCH-SAME-REVIEW).
- It needs the verifier as a run of its own, from the reviewer's side. If that comes later, `look` verifies inside for so long, and the step `verify` is added to the flow afterwards.
- Added on 2026-12-30: the tries, the quiet time and the command after an outage (CORE-TASK), the versions of a flow (ARCH-CORE-VERSIONS), the list of repositories with the note of what was open (COMPANY-REPOSITORIES, COMPANY-FROM-NOW-ON), the allowed models and the closed paths (COMPANY-MODELS, COMPANY-CLOSED-PATHS). These are in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md) and [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md).
- Whoever connects the review to the core has to do this, too:
  - say `--unasked` for every review the round starts, and leave out drafts, pull requests of bots and forks. The command does not leave them out yet, forks not even when no person asked (REVIEW-ROUND in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md), COMPANY-NOT-BY-ITSELF in [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md));
  - see that the trigger is a field of the first entry and a part of what makes two tasks the same work (section 11);
  - apply the new tables, every file from 0003 on, before the core starts. It does not start with older ones;
  - lead the tasks in `open().unpriced` as well as those in `open().tasks`. They are over, and only ask what their runs cost. Otherwise nobody asks after a restart;
  - write the identity of a finding as `f-` and 32 digits, and a repository as its number or its UUID. The journal refuses any other form;
  - keep a result below 500,000 characters. A longer one counts as one that cannot be read;
  - answer the call `cost`: a price, zero when no pass was opened, and an error while nobody knows it yet;
  - say in the message that the money of the day is used up when `begin` makes no task, and ask again later;
  - end the process of a core that was replaced, and call `leave()` when leading a task ends with an error.

**Check.** Killed in the middle and started again, it goes on with the reviewers that had not finished, and no pull request stays without a result. Two rounds that find the same commit start one review. A failed reviewer has its line in the message.

### Step 4. Many at once

- A pass for each run, from a fake gateway; closed at the end, on "stop" and on failure.
- A newer push, pauses that hold up the queue, a limit per repository, how many run at once.
- One image, and a page on how to start it.
- Added on 2026-12-30: the counted money and the limit for a day (CORE-BUDGET, ARCH-CORE-MONEY), the limits for a month (COMPANY-MONTH), how many runs go on at once (COMPANY-AT-ONCE), and the trial under load (ARCH-COMPANY-LOAD).

**Check.** That of step 5 in the [review plan](review-plan.md), whole: five pull requests at once do not mix; one pause holds up the others and all five get a result; with the gateway off, the message says so, and the review happens later.

### Step 5. A big change

- `split`: a tool that measures the change and makes the parts, the same ones for the same change. The list of names for the joints.
- Branches for each pair of reviewer and part; the pass over the joints; the facts `limit` about `session` and `too-big`; the reaction `rest`.
- A share of the budget of its own for a change that was split.
- It needs from the reviewer's side: a run on a part, a limit for the session, and the list of files that were not read.

**Check.** Prepared changes, small and big, with one huge file, with only removed lines, with renamed files: each changed file is in exactly one part or named as not reviewed. A part whose session ends early is finished by a second one, and no file is read by neither. With money for two parts of four, the message names the files of the other two.

### Step 6. What follows an answer

- `supply` for a file and for the previous version, `ask` and `raise` for a light agent.
- A second verifier as a profile of its own, so that a team can give it another model.
- The settings of section 3.5 with their checks, read from `.vizzori/review.yaml` in the main branch. The merge takes a list of levels from the start, because the store has several.
- `config --explain` prints each rule with where it came from, and what stands in the code.
- `vizzori flow play` takes proposed settings, for the page and the command (section 3.10).
- It needs from the reviewer's side: `missing` in the answer, and a run that takes added material.

**Check.** The example of section 4.2, run by run. Each row of the tables in 3.4 has a test. A prepared answer that asks for everything, in every run, ends within the budget and with one `raise`. A settings file with a list without an end, or with a reaction that does not work yet, is refused by name.

### Step 7. A check that is red

- `red`, `stuck`, `unreadable` and `limit` for an agent that builds, `back`, and the report for the stronger one.
- The planner: a light agent with the read-only tools of review. `vizzori plan "..."` on a laptop, with no server. A question appears in the terminal.
- A pass that opens only the model of its run. sluice needs this too (section 7).

**Check.** The example of section 4.3, run by run. A run on the cheap model that asks for the strong one is refused by the fake gateway. The journal names the reason of every raise.

### Step 8. A person

- The reaction `person`: a question with its addressee, deadline, and what happens without an answer, from the question policy ([Parts](parts.md), section 2.2). The floor in the code stays: security, data loss, money, rights and changed checks always wait.
- The step of a person with the fields of section 3.2, and the question `findings` as a step of a review that can be turned on.
- `vizzori tasks` shows what waits for whom. `vizzori answer` approves, sends back with remarks, or gives a decision. The page and the pull request become two more places for the same call later.
- An approval names the hash of what was shown.

**Check.** An answer of somebody else does not count. A plan that changed after the approval is asked about again. A question survives a restart and is not asked twice.

**After step 8 the core is complete for light agents.**

### Step 9. A heavy step on a fake shepherd

- The contract of section 5, the fake, and the set of checks for both. Inner runs are in it from the start.
- The flow `change` of section 4.4, up to a change as a file.

**Check.** Each misbehaviour in section 5 has a test, and the task ends as the table in 4.4 says.

### Step 10. The real shepherd

It starts when shepherd has passed gate 3a of [Running our own agents](own-agents.md). The set of checks runs against it, and then one small task goes the whole way.

## 7. What depends on others

**The reviewer's work.** These are wishes and no edits: FEAT-1, ADR 24, [Reviewers](reviewers.md) and the [review plan](review-plan.md) belong to it.

1. `ladder` leaves the definition of a reviewer (FEAT-1, RULES-REVIEWERS), and later `escalates` as well.
2. The answer has `missing`, with the reviewer's list of words. Written on 2026-12-30: the requirement is REVIEW-MISSING in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md), and the record of a run has the field too. A record from before that has no such field, which means "not known" and not "nothing". Of an agent's words the core reads `what` and `path`; `why` is for a person. An agent that verifies returns `verdict` and `missing`. The list is shared by all agents.
3. A run takes added material, and verifying one finding is a run of its own with its own limits. What was added for the reviewer is given to the verifier too.
4. Finding, checking, merging, verifying and selecting stay separate functions, with a run record for each run. A record says by itself whether its result is whole or partial.
5. What "the previous version" means. Agreed on 2026-12-30 (section 3.4).
6. A run takes a part of a change, has a limit for its session, and returns what it did not get to, measured. This is planned there already.
7. For the joints it takes a list of names and places instead of a part. Agreed, in its step 2.
8. The message says how many runs worked, and names the files nobody reviewed.
9. The limit of a reviewer no longer covers its verification. Agreed, from its step 6 on, when the verifier becomes a run of its own. Until then it is 3 dollars for both, and a third of that is kept for verifying. So the core gives `look` the whole limit and has no step `verify` until then. From step 6 on a run of a reviewer has 2 dollars and one of the verifier 0.50 (decided on 2026-12-30, C22 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)).
10. FEAT-1 says that only confirmed findings are shown (REVIEW-VERIFIED). Only the owner can change that. Until then the end `show` is refused as one that does not work yet.
11. The review plan says in step 5 that it is built as steps 1 to 4 here.

**The page of a run.** It draws the graph from the call behind `vizzori task` (section 3.8), and takes what an agent did from the record of the run. If it needs a field that is not there, the journal gets it.

**The page and the settings store.** Their plan is [Plan for building the page](admin-plan.md), and the store is [FEAT-8](../features/FEAT-8-the-settings-store/intent.md).

1. The set of reviewers, the levels, the locks and the form of a rule are in sections 3.4 and 3.5.
2. A rule belongs to a step of the flow, so it is shown where the step is. While review is the only flow, the screen with the settings of the review is that place.
3. Its step 6 stores a row for each review. The journal holds the same, so that list is read from the core, and no second table is written.
4. Its table of versions does not know what it stores. Profiles, the question policy and flows go there later, without a second store.
5. The core asks for the settings before each run, and does not read the tables of the store by itself.
6. "What happens if" is the call of section 3.10. It works with proposed settings from step 6 on. What is fixed and what can be chosen is in the table of section 3.5, and the fields of a step of a person are in 3.2.
7. The page draws from the description of section 3.11. For a group of agents inside one session it uses the fields in section 5.
8. The database is set up in step 2 here. The store and the page add their tables to it, in the same way.

**sluice.**

1. A pass names the models it opens (the [Roadmap](roadmap.md) has this in 3b). Steps 6 and 7 work on a fake; the first cheap model with a stronger one behind it needs it for real.
2. Registering a run stays safe to repeat, and "what did it cost" says whether the number is final. Both are in its contract today.
3. It says what a pass cost by model. Then the graph can show which models worked inside a machine, even when the harness reports nothing. A pass for such a run names several models.

## 8. Order: what moves, what waits

| What | By the notes | Here |
|---|---|---|
| The engine of flows | Stage 3 | Now, in place of a queue written for review alone |
| Review service, step 5 of the review plan | A program of its own | Steps 1 to 4 here |
| Verifying | Inside a reviewer's run | A step of the flow |
| A big change | One session, the first files only | Parts with an agent each, in step 5 |
| The graph of a task | The page, stage 4 | The data from step 1, as text at once. The drawing is the page's |
| The ladder | A field of the profile. By hand in 3a, on its own in 3c | A rule of the core. For light agents in steps 6 and 7. A stronger agent with a machine comes with shepherd |
| The agent that plans | Stage 3 | Step 7, because it is light and the heavy one needs its plan |
| A Postgres database of ours | Stage 2, with the settings store | Now, in step 2. One for the core, the settings and the page |
| A question to a person | 1d in the pull request, then stage 2 | The mechanism in step 8, answered by a command. Asking in the pull request stays 1d and uses it |
| The contract with shepherd | Wave 0 | Now, on paper; in code in step 9 |
| Flows from the store, drawn from light agents | Stage 4 | Step 6a, once the settings store keeps flows and triggers |
| Flows with machines, schedules | Stages 3 to 5 | Not moved |
| Step 6 of the review plan, the real model | When sluice passes its gate | Not moved, and does not wait for steps 5 to 10 |

**The price.** The review service comes later by steps 1 and 2, and it needs a database from its first day. And the core exists before we know whether the reviewer finds bugs. If it does not, `bugs` moves to a heavy harness: then the flow stays and one profile changes.

**Safe to put off:**
- reading flows from a file or the store, and a command that checks them;
- rules that a person makes up out of new facts or new reactions. Both lists are closed and grow with the code;
- the builder, schedules, a step that chooses its successor, agents that ask for helpers;
- a flow as a step of another flow. A draft pull request is reviewed by the ordinary round;
- a branch or a pull request in place of a file, tests before code;
- several cores at once, and each team's share.

**Not safe to put off:**
- why each run was started, and by which one;
- from which runs a finding came, and why it was left out;
- names of files kept out of the journal, because its entries cannot be changed later;
- one form of a rule for all agents. A second form, written for review alone, would have to be moved out of settings that teams already have;
- numbers of runs, and the entry before the action;
- what was measured apart from what was said;
- money set aside before a run, and sluice's word afterwards;
- the order of "stop": first the pass;
- one contract for light and heavy, and the agreement with shepherd before its code is written.

**What changes in the other documents.** [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md) are amended by [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md), and the [Roadmap](roadmap.md) and the [Team roadmap](team-roadmap.md) point here. ADR 24, about what is a property of a reviewer and what is a rule of the core, belongs to the reviewer's side.

## 9. Defaults, chosen without asking the owner

1. A failed branch does not stop a flow, and a failed step does, except for steps marked `always`.
2. The default lists of section 3.4, and their limits: twice at most, and one `raise` in a task for what an agent said about itself.
3. A part has at most 40,000 tokens of the change, a change at most 8 parts, and the joints are looked at by `bugs` only. A change that was split may cost 10 dollars and, when its parts need more, up to 30. For any other the money is counted from the reviewers that are on, 6 dollars with two of them (C22 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). By the estimate of the reviewer's side three or four parts cost 2.6 to 3.4 dollars for one reviewer, before verifying.
4. An agent that builds something is tried out with the planner: a program can check its result, it is light, and the heavy agent needs it next.
5. A person at the end of a list has four choices: give a hint, add money, take the work over, drop it. Until the page exists they answer by a command on the server.
6. After a stop a process gets 15 seconds to save what it has, as in the code today, and a machine a minute.
7. A machine that is silent for 10 minutes is replaced.
8. The four commands of [Running our own agents](own-agents.md) stay: stop a run, pause a schedule, close a task, stop everything.
9. The flow names no price of its own, and a model only inside `raise`. Outside of `raise` it can only lower the limits of a profile.

## 10. What the owner decided

All on 2026-12-30.

1. Step 5 of the [review plan](review-plan.md) is built as the first piece of the core.
2. When a verifier is unsure and nobody configured anything else, one more verifier is asked. If that one is unsure too, the finding stays in the record.
3. When a reviewer needs the whole repository, the core starts the more expensive run by itself, once for a pull request and within what is left of the limit for the day of the review of this pull request (C44).
4. Postgres from the start, one database for the core, the page, the settings of every person and the descriptions of harnesses.
5. The contract with shepherd is agreed now, by section 5, before its code is written.
6. Findings of a reviewer in shadow are verified, and a setting turns this off.
7. Findings that are not in the pull request are shown on the page, each with its mark: refuted, unsure, not verified, over the limit. So `select` keeps the reason for each one (section 3.8).
8. When the verifiers are unsure and the person who was asked says "a defect", the finding is shown in the pull request with the name of that person.

9. The core does not know what a review is. A trigger has a name and says which flow or which agent it starts (section 12).
10. An answer of an agent that nobody checked never goes into a pull request, and no setting changes that.
11. A person can be asked to review a pull request in two ways: by the flow, and by hand with a button.
12. At first vizzori only reads what became of a pipeline. Starting one is added later (section 12.4).
13. A commit has one task for each trigger, and exactly one trigger may write into the pull request. Every other task writes into its own record, spends its own money and is replaced by its own next start for a newer commit (CORE-TASK in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md), C40).
14. A skill that lies as a file in a repository is read before every start of a task, from the commit of the main branch that the settings are read from. Every run of the task gets this text.

What is open is in section 12.6. The numbers in section 9 can be changed at any time.

## 11. What to trust with caution

- Of the core only steps 1 and 2 are written, on a branch that is not merged. No service uses them yet, and the database has only held played reviews. Of the four examples only the first one was played, without splitting and without a second verifier. The others were checked on paper.
- **Not built yet in these two steps: the trigger in the journal.** The first entry of a task has no field for the name of its trigger, and the table takes one task for a repository, a pull request, a commit and the number of its attempt. So an agent of a person's own would collide with the review of the same commit. ARCH-CORE-JOURNAL asks for the trigger in both (C41 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). It goes in before the first release, because entries are never changed later.
- **The money grows with the reviewers.** It is counted from those that are on: 6 dollars for a task with two, 9 with three, and a change that was split may cost up to 30 (C22 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). Whether one run of a strong model manages with 2 dollars is not measured. All these sums are placeholders until the first real measurement.
- Whether a split change is reviewed better than a whole one is not measured. Which files belong together is guessed from folders and names, and a defect between two parts is the weak place.
- That 40,000 tokens are the right size of a part is our guess. How big changes are was counted in one repository.
- We do not know how often a model says that something was missing, or whether it notices. The core reacts only to what is said or measured.
- A second verifier on the same model may be unsure for the same reason. Whether asking it is worth the money is not measured.
- shepherd does not exist. Section 5 is our side of a contract that nobody else has read.
- What a reviewer answers is a proposal of the reviewer's side, and only a part of it is written ([its note](reviewer-contract.md), section 8). We read it on 2026-12-30.
- sluice cannot yet limit a pass to one model, and no request has gone through it to a real model.
- How the page's plan stores and serves settings is described in [FEAT-8](../features/FEAT-8-the-settings-store/intent.md). No code of it is written.
- That a cheap model with a strong one behind it is worth it is not measured. The planner's check sees a file that does not exist, and not a plan that is plainly bad. That is left to the person.
- 30 seconds, 2, 10 and 15 minutes, "twice", "300 lines" and the sums of money in the examples are our numbers. There are no dates.

## 12. Flows of one's own, the team's pipeline, a person's review

Added on 2026-12-30, after the plan was accepted. Sections 12.1 and 12.2 follow from decisions of the owner (section 10, 9 to 11). The rest is a proposal.

### 12.1. Who knows what

| Who | What belongs to it |
|---|---|
| **The trigger** | Its name. When it starts, where, and for whose money. Which flow or which agent. What makes two starts the same work, and what a newer start does to an older one. For every trigger a pull request at one commit is one task (C40 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). For the review a newer commit ends the older task. `start` of section 3.5 moves here |
| **The flow `review`,** which comes with the release | `reviewers`, `order`, `verifier`, `verifyShadow`, `split`, `findingsPerPr`, its fixed steps, and what the message says |
| **The core,** for every flow | Money and time, numbers of runs, the journal and the graph, the form of rules and their ceilings, "stop", restart, and the rule of section 12.2 |

- An agent that a trigger starts without a flow is a flow with one step. Its answer goes into the record and onto the page, and nowhere else, because nobody checked it.
- **One word.** Here and in the code the whole graph is a flow, and a harness is the program that drives one agent, as in [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and in the contract with shepherd. The page calls the whole graph a harness. The description of section 3.11 holds no words for people, so both can stay.

### 12.2. Nothing goes out unchecked

This is about words of an agent that go into a pull request: a finding, a remark, a reply. No setting changes it. The core holds it twice, also for a flow that was stored without the page, and never asks what the answer is about:

1. **When a flow is saved, and again before it starts.** On every way from an agent to `publish: { to: pull-request }` there is a step that judges: an agent in a run of its own, or a person. Tests, a pipeline and other programs pass an answer on and do not judge it. An agent inside the session whose work it checks does not count either.
2. **While it runs.** `publish` gets only what the judge passed. When the judge was unsure, failed, was not paid or did not answer, the answer stays in the record. After "unsure" a person can still let it pass.

Two things are no answer of an agent in this sense. That is our default, and not decided:

- **What our own programs say:** that something did not happen, that the pipeline did not finish, how many findings were left out and of which kind.
- **Code that an agent wrote and that goes out as a branch or a pull request of its own,** as in section 4.4. There the checks judge it, and people review it before it is merged. The title and the description of such a pull request are words again: our program writes them, or somebody checks them.

### 12.3. What a drawn flow needs from the engine

The engine of step 1 imports nothing of a review, but it leads the steps one after another. Four things are missing:

| What | Why | When |
|---|---|---|
| No word of a review in the entries. "A newer commit" becomes "a newer task" | Entries are never changed once they are stored | Before step 2 |
| `input` with several steps. A step starts when all of them are over | Two different agents side by side, whose results meet in a third | Step 6a |
| Answers that the profile names, from a closed list of its own, in place of the three verdicts. The profile also says which of them lets something pass | An author has agents that say something else than "confirmed" | Step 6a |
| `if`: a step runs only after a certain answer of an earlier one. Otherwise the graph says why it did not | "Ask a person only when the tests are green" | Step 8a |

A word of an agent chooses only among the ways its author drew. It gives no right and no money, and a way back is taken twice at most.

**Step 6a comes right after step 6.** It needs no machine. It needs a settings store that keeps flows and triggers. A flow with a step for a machine or a person is refused by the name of that step until the core has it.

### 12.4. The team's pipeline

A step with a tool of our own, `vizzori/pipeline`. It reads at the code host what became of the pipelines of this commit, and starts none. It runs with the key that only reads, like Collect.

- **It gives one of four answers:** green, red, not finished in time, or none there. None of them stops the review. The agents of the next step are told which one it is, and get the output of what failed.
- **Starting one comes later,** as a switch on this step: "start it when it was not started". A pipeline gets no trigger of its own. The flow starts it when it reaches the step, and only when this commit has no run yet. That needs a right to write at the host, and at GitHub a start takes a branch or a tag, not a commit.
- **Waiting costs nothing.** It takes none of the places for runs at the same time and is no working time. After a restart the host is asked again. A newer commit ends it.
- **The output is text of a stranger.** Whoever opens a pull request decides what their tests print. So it is cut to a length, cleaned of keys, handed over as untrusted, and kept out of the journal.
- **Green proves little when the same change touches the tests or the pipeline.** The mark "changed the check" of FEAT-1 is handed over with it.
- **Two must not wait for each other.** When a pipeline is what wakes vizzori, that job must not wait for the review, and the step must not wait for that job. So the setting names the pipelines to wait for, and our own is never one of them.
- **It makes a review later,** by as long as the pipeline takes. For a team that wants the message at once, the wait is zero and the step reads what is there.

### 12.5. A person's review

A step of a person with a new `question`, `review`. The person can approve or send back, and does it at the code host under their own account. vizzori reads the answer and never gives one, so FEAT-1 holds.

- **It stands after `message`,** so the author has the findings at once. The task stays open until the answer, for seven days at most, without money. A newer commit ends it.
- **The answer counts for one commit and from one person.** So the core has to know which account at the host belongs to whom. The author of the pull request cannot be asked.
- **Asking is writing.** Publish does it, with the function of the host that requests a review. A mention in the message is not possible: FEAT-1 forbids it.
- **By hand, after the task has ended:** a closed journal takes no more entries. The button starts a task of its own with this one step. **Whether it may is open** (section 12.6): it would be a second task of the review for one commit, or a second trigger that writes into the pull request, and CORE-TASK allows neither. Its first entry names the run it grew out of, `T42/message/1`, and who pressed the button. The page follows `from` and draws both as one graph. The same holds while the task is still under way. Asking the same person twice about the same commit gives one task.
- **Without an answer** the question policy holds: a reminder, then waiting. After seven days the question ends with "nobody answered" (CORE-PERSON). Nobody approves by staying silent.
- **Taking it back.** Whoever asked by hand can take the request back as long as there is no answer. That is a "stop" of this one task: first the entry with their name, then Publish withdraws the request at the host. A request that was there before ours, for example from the rules of the repository, is left alone.

It also becomes a step that can be added to the flow `review`, beside the question `findings` of section 3.5.

### 12.6. What is open

| Question | Default |
|---|---|
| Does the flow that comes with the release wait for the pipeline? | Not by itself. A team turns it on |
| Is a request to a person made with a button a part of the task of the review, or a trigger of its own that may write (C45 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md))? | None. The button is not built before this is answered |
| Does it ask a person to review? | Not by itself. A team turns it on. When the flow also waits for the pipeline, the person is asked only when it is green. After any other answer nobody is asked, and the graph says why. An author can take this condition away |
| May an agent's code go out as a pull request when only the checks have judged it? | Yes. Its words may not |
| How long | 30 minutes for a pipeline, a reminder to a person after a day. Both are numbers of ours |

**Rights at the code host.** Read in the documentation on 2026-12-30, and not tried:

| What | GitHub App | GitLab token |
|---|---|---|
| The result of a pipeline | Checks, read | `read_api` |
| The output of a test that failed | Actions, read | `read_api` |
| The answer of a person | Pull requests, read | `read_api` |
| Request a review, or withdraw the request | Pull requests, write | `api` |

- The scopes at GitLab are concluded from their descriptions. A CI that reports to GitHub only by the older commit statuses may need one more right.
- **At GitHub a review names its commit. The documented answer about approvals at GitLab does not.** There the core has to compare the time of the approval with the time the last commit came. When it cannot tell, the approval does not count and the person is asked again. Whether this works has to be tried.

**What changes elsewhere, once this is accepted.** In FEAT-6: CORE-TASK and CORE-REVIEWER-SET become promises of the flow `review`, and there are new requirements for triggers, for section 12.2, for the pipeline and for the review by a person. ADR 26 and ADR 28 get the trigger with a name. Whether a request for a review fits FEAT-1 is for the reviewer's side to say. Which events can start work, and what every trigger says, is in [Agents and triggers](agents-and-triggers.md).
