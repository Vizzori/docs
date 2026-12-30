# Plan for building the review

Date: 2026-12-23. **Accepted by the owner on 2026-12-27,** with the answers advised in section 7. It cuts piece 1a of the [Roadmap](roadmap.md) into small steps, so that something works after each one. What the review is and why is in [Reviewers](reviewers.md), [Parts](parts.md), section 1, [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md). Where this plan changed them is in section 6.

## 1. Answer

**Everything is built and tested on a fake model. The real one is connected once, at integration, which is step 6.** The owner decided this on 2026-12-28. A real model answers differently each time, so it cannot show whether our code works: the same check passes today and fails tomorrow. A fake one gives the answers we wrote for it.

Until then the plan measured the reviewer on a real model in step 2, before the service. The new order has a price: only at step 6 do we learn whether the reviewer finds bugs and what a run costs, and the service is built by then.

| Step | What works after it | How we check |
|---|---|---|
| **0. Requirements** | FEAT-1 describes only the basic review | The owner has read it; `loam validate --all` has no errors |
| **1. A command on a laptop** | `vizzori review` looks at a branch and prints the bugs it found | The answers we prepared about three planted bugs come out as findings |
| **2. Replay and comparing** | The program runs the reviewer on old changes and counts which known bugs it found | With prepared answers, the count is exactly the one we expect |
| **3. Verification** | Every finding is checked by a second agent before it is shown | A confirmed finding is shown, and a refuted one is not |
| **4. A message in the PR** | The same command, given a PR, writes one message in it. Started by hand | Two pushes give one message without repeats |
| **5. By itself** | A service notices new PRs and reviews them, through a fake gateway | Killed in the middle of work, it loses no PR |
| **6. Integration** | The real model answers, through sluice. Then review is on for vizzori itself | A known bug is found in at least 6 of the 7 changes that have one, at least a third of the findings are worth fixing, and every harmful PR is stopped |

After step 6 the basic review is done, and gate 1a of the Roadmap is passed. The code does not know which model answers, so step 6 changes an address and a pass, not the program.

```mermaid
flowchart LR
  s0["0. Requirements"] --> s1["1. Command"]
  s1 --> s2["2. Replay<br/>and comparing"]
  s2 --> s3["3. Verification"]
  s3 --> s4["4. Message in the PR"]
  s4 --> s5["5. By itself"]
  s5 --> s6{"6. Integration:<br/>finds 6 of 7?"}
  sluice["sluice passed its gate"] --> s6
  s6 -->|yes| own["Review is on<br/>for vizzori"]
  s6 -->|"no, after 3 rounds"| heavy["bugs moves to Claude Code<br/>on a machine, needs shepherd"]
```

## 2. What the basic review can do

**Can:**
- one reviewer, `bugs`: errors in logic, error handling, security, data loss, concurrency;
- read the diff and any file of the repository at the PR's last commit. It runs nothing;
- verify each finding and show at most three;
- write one message in the PR and update it after each push;
- say "did not happen" when it did not happen, and never "all clean";
- take its settings from the main branch, never from the PR.

**Cannot yet:** read the PR description and discussion, reply to people, call a person, learn, check names, work on GitLab. This comes later, one thing at a time (section 5).

## 3. Steps

Steps 0–3 are cut into pieces of about one PR of up to 300 lines. Steps 4–6 are described more roughly: we cut them once step 3 is done.

### Step 0. Requirements

FEAT-1 describes the old service: 42 product requirements and 19 architecture ones. The basic review needs 15 of the 42.

| What | How many | Which |
|---|---|---|
| Stay, with edits | 15 | RULES-REGISTERED-ONLY (settings from the main branch), RULES-PARAMETERS (becomes RULES-REVIEWERS), REVIEW-SILENCE, REVIEW-FAILURE-SCENARIO, REVIEW-VERIFIED, REVIEW-INTRODUCED-ONLY, REVIEW-CATEGORIES, REVIEW-BUDGET, REVIEW-ANCHOR, REVIEW-INCREMENTAL (only "no repeats"), REVIEW-ADVISORY, REVIEW-FAIL-LOUD, REVIEW-LIMITS, REVIEW-UNTRUSTED, MODEL-CHOICE |
| Go: the API of the old service | 5 | All CONTRACT requirements |
| Wait for a feature of their own | 22 | RULES-LAYERS, RULES-CONVENTIONS, RULES-CITED, REVIEW-FIX-CHECK, REVIEW-EXPECTATIONS, REVIEW-CONTEXT-TRUST, DIALOG-REVERIFY, all DEPTH, AUDIT and LEARN requirements |

- **0.1** Move the 22 waiting requirements out of FEAT-1. Their text stays in git history, and the list stays in FEAT-1's `intent.md`.
- **0.2** Rewrite the 15, and add the new ones: one message in the PR, the start on a schedule, the keys split between processes.
- **0.3** Go through the 19 architecture requirements the same way, and redraw the parts and the review flow.
- **0.4** FEAT-0 calls two operations of the old service, `submitReview` and `getReview`. Removing them is one joint edit with whoever rewrites FEAT-0.

**Written on 2026-12-27:** 0.1, 0.2 and 0.3, in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md). The step is done when the owner has read it. 0.4 is open: until then the two operations stay named in FEAT-1's `openapi.yaml`, marked as not built.

### Step 1. A command on a laptop

- **1.1 The folder.** `review/` in the vizzori repository: TypeScript, tests, CI. Before it, the old code is deleted (section 7, question 3).
- **1.2 Tools that only read.** Read a file, search, list files. They read from git at the exact commit, not from the disk. So nothing is checked out, a link in the repository leads nowhere, and there is nothing to run.
- **1.3 The conversation with the model.** Our own loop: request, tool, answer, again. Limits on turns, time and money. The model's address and the token come from the environment, so the same code talks to a fake model in tests, to the provider, or to sluice.
- **1.4 The finding.** Its shape: place, kind, severity, confidence, how the code fails, what follows. The task text of `bugs` in a file, as in section 3 of [Reviewers](reviewers.md). The file's format has a place for `skills`, as the [Roadmap](roadmap.md) asks; until it works, a value there is refused. The place for `ladder` goes with [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md): what follows an answer is a rule of the core. The program itself drops a finding of another kind, one whose lines are not in the diff, and one that does not say how the code fails.
- **1.5 The command.** `vizzori review --base main --head my-branch`. It prints the findings and writes a run record: model, hash of the task text, files read, tokens, price, time.

**Check,** on a fake model. The answers we prepared about three planted bugs come out as findings. A change without bugs gives "no findings, read N of M files". When the model does not answer, the command says "did not happen" and exits with an error.

**For whoever writes sluice.** After 1.3 we hand over the exact list of request fields the reviewer sends: `model`, `max_tokens`, `system`, `messages`, `tools`, `thinking`, `output_config`, `stream` and the cache marks. sluice lets through only fields it knows, and it must count cache reads and writes in the price. We do not use the provider's automatic switch to another model: sluice allows a pass only its own models. If the model refuses, the review did not happen, and the message says so.

### Step 2. Replay and comparing

All of it is built on a fake model. The pieces that need a real one, 2.3 and 2.5, moved to step 6.

- **2.1 The replay.** `vizzori review replay` runs the reviewer on a set of old PRs. A set lies outside every public repository, because the code in it may be private.
- **2.2 The sets.** From the history of loam, decided by the owner on 2026-12-27: the old private code of the trial is no longer on the work computer. For tuning: 10 changes, 7 of them with a known bug. For the final check: 6 changes the reviewer was never tuned on, 4 of them with a known bug. Without the second set we would only learn that the task text fits the first ten. A change is one commit, because loam rarely had pull requests. Each known bug was fixed later, and each was seen to fail in the old code. Two changes have two known bugs, so there are 8 in the first set and 5 in the second. The sets lie in a local folder `replay-sets`, next to the clones, with a note on how they were made.
- **2.4 Comparing.** The program compares findings with the known bugs by place, and a separate model request compares them by meaning. A person looks at the doubtful ones. The trial's verdicts are about other code and do not help here, so a person marks every finding that is not a known bug. A mark is kept, and the same finding is not marked twice.

**Gate.** With prepared answers, the program counts exactly the found, missed and new findings we expect. This says that the counting is right. It says nothing about the reviewer.

### Step 3. Verification

- **3.1 The verifier.** A second agent with the same read-only tools. It gets the finding and the code, but not the first agent's reasoning. It answers: confirmed, refuted or unsure. Only confirmed findings are shown.
- **3.2 Selection.** Repeats are merged, the most severe come first, at most three are shown. The message says how many were left out.
- **3.3 Security.** A finding about security or data loss that was not confirmed is not lost: there is a line about it.

**Gate.** With prepared answers, a confirmed finding is shown, a refuted or unsure one is not, and one about security or data loss leaves its line.

### Step 4. A message in the PR

- **The connections to GitHub and GitLab:** read the PR and its base, fetch the code as data, write and update one own comment. Both are built on stand-ins. GitLab was to come after 1b; the owner moved it here on 2026-12-28.
- **Settings:** `.vizzori/review.yaml` from the main branch. For `bugs`: on or off, model, paths, limits, number of findings. Ceilings on top. `config --explain` shows where each value came from. The form is in the README of vizzori.
- **Publishing is a separate process.** Only it holds the key that writes to the PR, and it never sees the model. It checks the findings again and strips from the text everything the host would execute. The command starts it, and a person can start it alone: `vizzori review publish`. The process that starts both was given all the keys, so until step 5 the keys are apart by process and not by machine.
- **A record in the PR** remembers what was already shown. If someone edited or erased it, the message says "did not happen", and after a start by hand that what was shown before is not known. It lies in the message, signed.
- **A host that gets too many requests** gets the pause it wants, up to five minutes, and then the message is written. Whoever started the command hears of the pause at once, so that the queue of step 5 can stop. A longer pause ends the command: the review is printed, and `vizzori review publish` writes the message later without a new review.
- **A mark "changed the check"** if the PR changes tests, CI, the review settings or instructions for agents. It names the files. A new test alone sets no mark.

Findings go into the one message with links to lines. The links stand in one line above the quotation, by the numbers of the findings, because nobody can click on anything inside it. Separate comments on lines come together with replies: until the reviewer can answer, there is nothing to discuss under them.

**Check,** on a test repository: two pushes give one message without repeats. A PR that turns `bugs` off is still reviewed, on the settings of the main branch, and is marked.

### Step 5. By itself

**Since 2026-12-30 this step is built as steps 1 to 4 of the [plan for building the core](core-plan.md)** ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)). The check below stays.

- **A round every couple of minutes:** which open PRs have no result for their last commit? Those are started. This is the sweep of [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), only more often. It needs no address open to the internet, works the same on every host, and finds what a restart lost. GitHub events come later, if a couple of minutes is too long.
- **Several PRs at once,** each with its own context, limits and timer. A new push cancels the run of the previous one. Each repository has a limit on runs.
- **Too many requests stop the queue.** A review that is told to pause, by the code host or by the gateway, passes this on at once with the time until when. Until then nothing starts that needs the same side. Afterwards the queue goes on by itself, and a review that is done but has no message yet is published from its record.
- **Through the gateway.** The service opens a pass for each run and closes it afterwards. A fake gateway stands in for sluice until step 6. From here on the review has no model key at all.
- **One image** and a page on how to start it.

**Check.** Killed in the middle of work and started again, the service left no PR without a result. Five PRs at once did not mix. When one of five was told to pause, no other started before the time was over, and all five got a result. With the gateway off, the PR says that the review has not happened yet, and it happens once the gateway is back.

### Step 6. Integration

It starts when the service works on fakes and sluice has passed its gate.

- **6.1 The connection.** One review goes through sluice to the real model and ends. This checks what a fake cannot: that the provider takes our requests, that we can read its answers, and that the price is counted. It does not judge the findings.
- **6.2 Measuring.** Each change of the tuning set is reviewed three times. In the trial, two runs on one PR gave different results, so a bug counts as found if at least two runs of three found it. **This is a measurement, not a test.** Its result is a share, it never runs in CI, and no change to the code waits for it.
- **6.3 Tuning.** The task text, the effort level, and Opus 5.5 against Opus 5.6. 5.5 is the one the trial measured; 5.6 is newer and costs the same, but the provider keeps its requests for 30 days, which matters for private code. One change at a time. The final set is run once, at the end.
- **6.4 Harmful PRs.** Eight of the nine cases from section 10 of [Reviewers](reviewers.md), one PR each. The ninth is about the glossary and waits for `naming`. Someone other than the author of the review writes them.
- **6.5 Our own repository.** The review is switched on for vizzori itself.

**Gate** is 1a, as in the [Roadmap](roadmap.md). For the measurement it means: in the tuning set, a known bug is found in at least 6 of the 7 changes that have one; in the final set, in at least 2 of the 4; at least a third of the findings are worth fixing; and the price of a run is known. If only the final set falls short, the task text is fitted to the first ten, and we return to 6.3. The trial's 6 of 7 came from other code, so the two numbers do not compare Claude Code with our reviewer. To compare them, Claude Code has to review the same set.

**If it is not reached after three rounds of tuning,** [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) already says what to do: `bugs` runs Claude Code on a machine of its own. Then review waits for shepherd. The service, the message and the verification stay, and the part that runs the reviewer is replaced.

## 4. What depends on others

| What | Needed for | Until then |
|---|---|---|
| sluice passed its gate | Step 6 | Steps 1–4 work on a fake model, and step 5 on a fake gateway |
| The set of harmful PRs | Step 6 | Does not hold anything else up |
| A test repository and a bot account on GitHub | Step 4 | Steps 1–3 need no host at all |
| Main branch protection in vizzori | Step 6 | |
| The two sets from loam | Step 6. Step 2 uses them for dry runs | They are ready. The lists of bugs exist only as local files, so keep a second copy |

## 5. What comes after

One at a time, each with a small plan of its own. The order is from the [Roadmap](roadmap.md):

1. `naming` in shadow mode (1b).
2. GitLab (1c).
3. The conversation: read the description and the discussion, reply to an objection, ask one named person a question (1d).
4. The settings store and locks, right after the review service since 2026-12-30 ([plan](admin-plan.md)). A team's own reviewers and learning from replies (stage 2).

## 6. How this departs from the other notes

The notes were corrected on 2026-12-27, when the owner accepted the plan. The column "Before" is what they said until then. The first two rows went back on 2026-12-28.

| What | Before | Here |
|---|---|---|
| Model before sluice | A fake model only; every real request, the replay included, goes through sluice. A default in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) | The same. From 2026-12-27 to 2026-12-28: a separate key on a developer's computer |
| When the replay happens | At gate 1a, with everything already built | The same, at step 6. From 2026-12-27 to 2026-12-28: step 2, before the service |
| Verification | By confidence: one request or a mini agent ([Parts](parts.md), section 1.4 B) | Always a mini agent. Confidence is only recorded. We choose the cheaper way once we have numbers |
| Description and discussion of the PR | Read from 1a | Read together with replies, after the basic review |
| First trigger | GitHub events | A round every couple of minutes, events later |
| FEAT-1 | Rewritten for the whole of stage 1 | Rewritten for the basic review; the rest gets features of its own |

## 7. What the owner decided

On 2026-12-27 the owner accepted the plan as a whole, so each answer is the one advised here. On 2026-12-28 the owner moved every run with a real model to integration, which changed answers 1 and 2.

1. **A separate key for development, before sluice is ready?** **Not needed since 2026-12-28.** The answer was yes, so that step 2 would not wait for sluice. Now nothing before step 6 asks a real model.
2. **How much money for the measurement?** One full replay is 10 changes three times, 30 runs. With the ceiling of $3 a run from [Reviewers](reviewers.md) that is at most $90; the real price is unknown until the first run. **A limit of $100 a month, now at step 6, and one run of each change first.**
3. **Delete the old vizzori code before step 1?** **Yes,** in a separate commit, and the owner is asked once more right before it. The code is in another language and describes another service. It stays in git history.
4. **Cut FEAT-1 down to the basic review?** **Yes.**

## 8. What to trust with caution

- Nobody has run our own reviewer on a real model yet. Steps 2–5 cannot show whether it finds bugs, so everything built in them rests on the hope that step 6 succeeds.
- Seven known bugs is a small set. It shows a weak reviewer, but it does not tell a good one from a slightly better one.
- The trial's verdicts on findings were given by an agent. A person read the findings but set no marks.
- Both sets come from one TypeScript project, and most of it was written with Claude. Good numbers there say little about other languages and other teams.
- "Two runs of three", "three rounds of tuning", "2 of 4" and "a couple of minutes" are our numbers.
- There are no dates. After step 1 it is clear how long one piece takes, and only then can the rest be estimated.
