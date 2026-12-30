# What a reviewer does, and what it leaves to the core

Date: 2026-12-30. **The boundary, the splitting of big changes and the order of the steps are decided; the names of fields and all numbers are proposals.** The core's side is in the [plan for building the core](core-plan.md); what a reviewer is made of is in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) and [Reviewers](reviewers.md).

**Decided 2026-12-30.** A reviewer reviews, with its system prompt and its skills, and does nothing else. When what it got is not enough, it says that something is missing and names it. The core decides what happens then. If the diff against the previous commit is missing, the core finds that commit and gives back what was asked for. If the whole repository is needed, that is an escalation.

**Decided 2026-12-30: a big change is split.** Each part goes to a light agent of its own, and one more pass looks at the joints between the parts. A heavy harness on a machine is for what cannot be split sensibly or has to be run.

**Decided 2026-12-30: the work of every agent is shown.** When four agents reviewed a pull request, a person sees four, in a graph of what happened, and not "one reviewer".

**Requirement, 2026-12-30.** An agent is light. How many reviewers work (2, 3 or 4) and which model each one uses is configurable, later on a web page by an administrator.

## 1. Answer

```mermaid
flowchart LR
  core["Core"] -->|"change, and material<br/>that was asked for"| r["Reviewer<br/>prompt + skills + model"]
  r -->|"findings"| core
  r -->|"missing: what, where, why"| core
  core -->|"a program can get it"| git["Git: previous commit,<br/>a file"]
  git --> core
  core -->|"it needs more than that"| up["Escalation"]
```

**A reviewer is made of:** its task (the system prompt), skills, a model with an effort level, the kinds of finding it may report, the paths it covers, and the limits of one run.

**It gets** the change or a part of it, and material the core adds. **It returns** two lists:

```yaml
findings:
  - { path: src/pay.ts, from_line: 40, to_line: 44, kind: correctness, problem: ..., failure: ..., confidence: low }
missing:
  - what: previous-version          # from a closed list, so that a program can act on it
    path: src/pay.ts                # when it is about a file
    why: "The rounding was changed here before. I cannot tell whether this brings the old error back."
```

An empty `missing` means that the reviewer had enough. Findings count whether or not something is missing.

## 2. What can be missing

| `what` | Means |
|---|---|
| `file` | A file, or lines of it, that it did not get to read |
| `previous-version` | With a path: the last change of this file before the pull request. Without one: what the pull request held before its newest push |
| `intent` | What the change is meant to do: its description, the task, a requirement |
| `run` | Something has to be run to know, such as a test |
| `whole-repository` | Reading piece by piece is not enough |
| `other-repository` | The answer lies in another repository |
| `other` | None of these. Only a person can act on it |

- **The reviewer names the need and never the way.** It does not ask for a stronger model, a machine or a person. The form of its answer has no place for that.
- **It is the word of an agent** that has read a stranger's text. The program checks the form and the path. The core puts its limits on top, so that a pull request cannot talk the review into an expensive step.
- **The message shows the first five.** The record keeps all of them.
- A word that is not in the list, or a path that cannot belong to the repository, turns the entry into `other`. So a program never acts on it.
- What our program measures itself stays apart from it: which changed files were not read, and which limit was reached.

**When the core has what was missing,** it starts the same reviewer again, with the same change and the new material. The reviewer needs no memory of the first run.

For the last change of a file nothing has to be fetched: the review already brings the whole history of the commits it reads into a repository of its own. What the pull request held before its newest push can be gone from that history, after a forced push. Then the core asks the code host for that commit, or says that it is not there.

## 3. A big change

The window of the models, a million tokens, is not what ends first. With a change of 100,000 tokens the two dollars a reviewer has for reading are gone after about 27 answers of Opus, by our own estimate. And the longer a session grows, the worse a model remembers its [details](https://platform.claude.com/docs/en/build-with-claude/context-windows).

**How big changes are.** 248 changes on the main branch of loam, without lock files, at three characters for a token:

| Half | 75% | 90% | More than 100,000 tokens | The biggest |
|---|---|---|---|---|
| up to 14,000 | up to 40,000 | up to 73,000 | 15 of 248 | about 670,000 |

**What the reviewer brings for it:**
- **A part.** It gets the diff of the files of its part, and the names of all others. It can still open any file with its tools.
- **A limit for its session,** besides turns, time and money. When it is reached, the reviewer ends with the findings it has.
- **What it did not get to.** Our program measures which files of its part were not read. The core can give them to a new session. Nothing is shortened or retold inside a session.

**The pass over the joints** is a run of the same reviewer. In place of a part it gets a list of names and places: what one part changes, and where another part uses it. It opens the code there itself.

**What the core brings:** it measures the change before the first run, splits it, starts the pass over the joints, and decides what goes to a machine. The thresholds are settings.

Splitting is not cheaper. By the same estimate three or four parts cost $2.6 to $3.4 together, where one pass costs $1.9. Each part gets more attention, and the parts can run at the same time.

**A gap that was closed.** Of a change of more than 300,000 characters the reviewer is shown only the first files. It reads the rest of the diff with a tool of its own, in parts, removed lines too (ARCH-NO-EXECUTION of [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md)). So nothing is out of reach, but one agent still has to read all of it. Parts are for that.

## 4. What the page needs

For the graph, the record of a run says what this one agent did: its part, the added material, its skills, every file and search it asked for, its answer, and why it ended. For each file it says whether the file belongs to the change. Each finding has a number that stays the same in the record, so that the journal can point to it. Why it was started, and by which run before it, is in the journal of the core. The page itself is drawn in the common mock-up.

## 5. What leaves the reviewer

| What | Where it is today | Where it goes |
|---|---|---|
| Asking a second agent about each finding | Inside the reviewer's run | The core starts the verifier. It is an agent of its own with the same contract: it gets one finding and the change, and returns a verdict and `missing` |
| What to do when the verifier is unsure | Nothing happens | The core. "Unsure" now says what was missing |
| Splitting a big change, and the pass over the joints | Not written | The core. Closed paths hold for every part and for the joints |
| Several reviewers, their order, the money for the pull request | For a local branch the command runs all that are on, one after another. For a pull request a person names one | The core |
| Merging the findings of several reviewers, and how many are shown | One reviewer only | A program that the core calls |
| The ladder to a stronger agent | A reserved field in the definition | The core. A reviewer does not know that there is one |

**Until the core exists,** the command `vizzori review` keeps the fixed order it has: review, verify, show. What was missing stands in the message and in the record, and nobody acts on it.

## 6. Skills

A skill is a text with a name for one kind of work, such as "our migrations" ([Parts](parts.md), section 2.11). For a light agent it is added to the prompt.

- A definition names its skills. One skill can serve several reviewers.
- Where settings have levels, the nearer list of skills takes the place of the whole list above it, unless that one is locked.
- They come with the release or from the repository, `.vizzori/skills/<name>.md`, read before every start from the same commit of the main branch as the settings, and never from the branch of the pull request under review. A start is the start of a task: every run of it gets the same text. So a pull request cannot change the skill that reviews it. One that changes the file of a skill carries the mark "changed the check". Later they come from the store ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)).
- They take the place of the notes file `instructions` in [Reviewers](reviewers.md), with the same limit of 4 KB each.
- When the file is missing there, is longer than 4 KB or is not text, the reviewer that names it does not work. The others do, and the message names the skill (R62 in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md)).
- A skill cannot change the kinds of finding, the form of the answer, the tools or the limits.
- The record names each skill and its hash.

## 7. Steps

Each step is one or two pull requests of up to 300 lines, with tests written first. For the [test platform](test-platform.md), the list of checks is agreed before the checks are written.

| Step | What works after it | How we check |
|---|---|---|
| **1. "This is missing"** | A reviewer names what it lacked. The message and the record show it | Prepared answers: with and without `missing`, an unknown `what`, a path outside the repository, text that tries to give a command |
| **2. A part, and a limit for the session** | A reviewer reviews some of the changed files, or the places in a list, and stops in time | A change in two parts: each file is shown in exactly one of them, removed lines too. At the limit the findings stay, and the files not read are named |
| **3. What each agent did** | The record holds every file and search an agent asked for, a number for each finding, and why the agent ended | A prepared conversation gives exactly this list. Read again, the record gives the same numbers |
| **4. More material** | The same reviewer runs again with material added to the change | The prepared model sees the added diff, marked as data. Without material nothing changes |
| **5. Skills** | A definition names skills, and the reviewer gets them | A skill that is missing, too long or not text stops the reviewer that names it, and no other one, and the message names the skill. One proposed in the pull request itself is not used, and sets the mark "changed the check" |
| **6. The verifier apart** | One finding can be verified in a run of its own, with its own limits. The limit of a reviewer then covers only its own work, and the core keeps money for verifying | The command gives the same result as before |
| **7. Any reviewer, any model** | A definition is found by its id. Sonnet 5.6 and Haiku 5.5 can be chosen | Haiku costs more above 100,000 tokens: a request just below and just above |

Each step changes the requirements of section 8 that belong to it, before its code. After step 7 the core has everything it needs to lead several reviewers. Its own first steps do not wait for this.

## 8. What changes in the other documents

Only the first row is written so far, and the four reading tools of the fifth.

| Where | What changes |
|---|---|
| FEAT-1, REVIEW-MISSING, new | A reviewer names what was missing, and the message says it |
| FEAT-1, REVIEW-LIMITS and ARCH-RUN-RECORD | A limit for the session. The record says what the agent did |
| FEAT-1, RULES-REVIEWERS | `skills` works. `ladder` leaves the definition |
| FEAT-1, REVIEW-VERIFIED | The verifier may run apart, with its own limits. Only confirmed findings are shown, as now |
| FEAT-1, ARCH-NO-EXECUTION | A definition says whether its agent has the four reading tools |
| ADR 24 | The boundary at the top of this page |
| [Reviewers](reviewers.md) | `instructions` becomes a skill; `verify` leaves the definition, and later `escalates`: whom to call is a rule of the core |

## 9. Does a light reviewer read files by itself

Yes, within the limit of its session. It has four tools that only read: open a file, read a part of the diff, search, list files. They read one commit and run nothing. Most defects show next to code the change does not touch, and when each file goes through the core, the change is sent and paid again for each round.

A definition can say that its agent has no tools. Then a run is one request, and the agent asks the core for every file. `naming` can work that way.

## 10. What to trust with caution

- No real model has reviewed anything with this code yet. We do not know how often a model says that something is missing, or whether it notices.
- Whether a split change is reviewed better than a whole one is not measured. Defects between the parts are the weak place of splitting.
- The sizes were measured in one repository, by the length of the text. The costs are calculated and no bill.
- A reviewer that does not notice says nothing. Only what the program measures helps there.
- The provider's pages say that Sonnet 5.6 and Haiku 5.5 take an effort level. We have not checked that they accept our requests unchanged.
- Prices were read on 2026-12-30 from the [provider's page](https://platform.claude.com/docs/en/about-claude/pricing).
