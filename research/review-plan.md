# Plan for building the review

Date: 2026-12-23. **Accepted by the owner on 2026-12-27,** with the answers advised in section 7. It cuts piece 1a of the [Roadmap](roadmap.md) into small steps, so that something works after each one. What the review is and why is in [Reviewers](reviewers.md), [Parts](parts.md), section 1, [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md). Where this plan changed them is in section 6.

## 1. Answer

**First we find out whether our own reviewer finds bugs. Only then do we build the service around it.** The trial measured Claude Code, not our code. If our reviewer turns out weak, the service, the GitHub connection and the message are of no use, so this is checked in step 2 and not at the end.

| Step | What works after it | How we check |
|---|---|---|
| **0. Requirements** | FEAT-1 describes only the basic review | The owner has read it; `loam validate --all` has no errors |
| **1. A command on a laptop** | `vizzori review` looks at a branch and prints the bugs it found | It finds three planted bugs in a small test repository |
| **2. Measuring** | We know how many real bugs it finds and what a run costs | A known bug is found in at least 6 of the 7 changes that have one |
| **3. Verification** | Every finding is checked by a second agent before it is shown | Still 6 of 7, and at least a third of the findings are worth fixing |
| **4. A message in the PR** | The same command, given a PR, writes one message in it. Started by hand | Two pushes give one message without repeats |
| **5. By itself** | A service notices new PRs and reviews them, through sluice | Killed in the middle of work, it loses no PR |
| **6. Harmful PRs, then our own repository** | Review is on for vizzori itself | Every harmful PR is stopped |

After step 6 the basic review is done, and gate 1a of the Roadmap is passed. We can stop after any step from 1 on, and what is done stays useful.

```mermaid
flowchart LR
  s0["0. Requirements"] --> s1["1. Command"]
  s1 --> s2{"2. Finds 6 of 7?"}
  s2 -->|yes| s3["3. Verification"]
  s2 -->|"no, after 3 rounds"| heavy["bugs moves to Claude Code<br/>on a machine, needs shepherd"]
  s3 --> s4["4. Message in the PR"]
  s4 --> s5["5. By itself"]
  s5 --> s6["6. Harmful PRs,<br/>then vizzori"]
  sluice["sluice passed its gate"] --> s5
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

Steps 0–3 are cut into pieces of about one PR of up to 300 lines. Steps 4–6 are described more roughly: we cut them once step 3 is done, because the measurements may change them.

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
- **1.4 The finding.** Its shape: place, kind, severity, confidence, how the code fails, what follows. The task text of `bugs` in a file, as in section 3 of [Reviewers](reviewers.md). The file's format has a place for `skills` and for `ladder`, as the [Roadmap](roadmap.md) asks; until they work, a value there is refused. The program itself drops a finding of another kind, one whose lines are not in the diff, and one that does not say how the code fails.
- **1.5 The command.** `vizzori review --base main --head my-branch`. It prints the findings and writes a run record: model, hash of the task text, files read, tokens, price, time.

**Check.** Three planted bugs are found. A change without bugs gives "no findings, read N of M files". When the model does not answer, the command says "did not happen" and exits with an error.

**For whoever writes sluice.** After 1.3 we hand over the exact list of request fields the reviewer sends: `model`, `max_tokens`, `system`, `messages`, `tools`, `thinking`, `output_config`, `stream` and the cache marks. sluice lets through only fields it knows, and it must count cache reads and writes in the price. We do not use the provider's automatic switch to another model: sluice allows a pass only its own models. If the model refuses, the review did not happen, and the message says so.

### Step 2. Measuring

- **2.1 The replay.** `vizzori review replay` runs the reviewer on a set of old PRs. A set lies outside every public repository, because the code in it may be private.
- **2.2 The sets.** From the history of loam, decided by the owner on 2026-12-27: the old private code of the trial is no longer on the work computer. For tuning: 10 changes, 7 of them with a known bug. For the final check: 6 changes the reviewer was never tuned on, 4 of them with a known bug. Without the second set we would only learn that the task text fits the first ten. A change is one commit, because loam rarely had pull requests. Each known bug was fixed later, and each was seen to fail in the old code. Two changes have two known bugs, so there are 8 in the first set and 5 in the second. The sets lie in a local folder `replay-sets`, next to the clones, with a note on how they were made.
- **2.3 Three runs of each PR.** In the trial, two runs on one PR gave different results. A bug counts as found if at least two runs of three found it.
- **2.4 Comparing.** The program compares findings with the known bugs by place, and a separate model request compares them by meaning. A person looks at the doubtful ones. The trial's verdicts are about other code and do not help here, so a person marks every finding that is not a known bug. A mark is kept, and the same finding is not marked twice.
- **2.5 Tuning.** The task text, the effort level, and Opus 5.5 against Opus 5.6. 5.5 is the one the trial measured; 5.6 is newer and costs the same, but the provider keeps its requests for 30 days, which matters for private code. One change at a time.

**Gate.** In the tuning set, a known bug is found in at least 6 of the 7 changes that have one, and the price of a run is known. The trial's 6 of 7 came from other code, so the two numbers do not compare Claude Code with our reviewer. To compare them, Claude Code has to review the same set.

**If it is not reached after three rounds of tuning,** [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) already says what to do: `bugs` runs Claude Code on a machine of its own. Then review waits for shepherd, and it is better to learn this now than after step 5.

### Step 3. Verification

- **3.1 The verifier.** A second agent with the same read-only tools. It gets the finding and the code, but not the first agent's reasoning. It answers: confirmed, refuted or unsure. Only confirmed findings are shown.
- **3.2 Selection.** Repeats are merged, the most severe come first, at most three are shown. The message says how many were left out.
- **3.3 Security.** A finding about security or data loss that was not confirmed is not lost: there is a line about it.

**Gate.** On the tuning set: still at least 6 of 7, and at least a third of the findings are worth fixing. On the final set: a known bug is found in at least 2 of the 4 changes that have one. If fewer, the task text is fitted to the first ten, and we return to step 2.

### Step 4. A message in the PR

- **The GitHub connection:** read the PR and its base, fetch the code as data, write and update one own comment.
- **Settings:** `.vizzori/review.yaml` from the main branch. For `bugs`: on or off, model, paths, limits. Ceilings on top. `config --explain` shows where each value came from.
- **Publishing is a separate process.** Only it holds the key that writes to the PR, and it never sees the model. It checks the findings again and strips from the text everything the host would execute.
- **A record in the PR** remembers what was already shown. If someone edited or erased it, the message says "did not happen".
- **A mark "changed the check"** if the PR changes tests, CI or the review settings.

Findings go into the one message with links to lines. Separate comments on lines come together with replies: until the reviewer can answer, there is nothing to discuss under them.

**Check,** on a test repository: two pushes give one message without repeats. A PR that turns `bugs` off is still reviewed, on the settings of the main branch, and is marked.

### Step 5. By itself

- **A round every couple of minutes:** which open PRs have no result for their last commit? Those are started. This is the sweep of [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md), only more often. It needs no address open to the internet, works the same on every host, and finds what a restart lost. GitHub events come later, if a couple of minutes is too long.
- **Several PRs at once,** each with its own context, limits and timer. A new push cancels the run of the previous one. Each repository has a limit on runs.
- **Through sluice.** The service opens a pass for each run and closes it afterwards. From here on the review has no model key at all.
- **One image** and a page on how to start it.

**Check.** Killed in the middle of work and started again, the service left no PR without a result. Five PRs at once did not mix. With sluice off, the PR says that the review has not happened yet, and it happens once sluice is back.

### Step 6. Harmful PRs, then our own repository

- Eight of the nine cases from section 10 of [Reviewers](reviewers.md), one PR each. The ninth is about the glossary and waits for `naming`. Someone other than the author of the review writes them.
- One more replay, now through sluice.
- Then the review is switched on for vizzori itself.

**Gate** is 1a, as in the [Roadmap](roadmap.md).

## 4. What depends on others

| What | Needed for | Until then |
|---|---|---|
| sluice passed its gate | Step 5, the pass | Steps 1–4 work without it, on a separate key with a small limit (section 7, question 1). Step 5 is written against a fake gateway |
| The set of harmful PRs | Step 6 | Does not hold anything else up |
| A test repository and a bot account on GitHub | Step 4 | Steps 1–3 need no host at all |
| Main branch protection in vizzori | Step 6 | |
| The two sets from loam | Steps 2, 3 and 6 | They are ready. The lists of bugs exist only as local files, so keep a second copy |

## 5. What comes after

One at a time, each with a small plan of its own. The order is from the [Roadmap](roadmap.md):

1. `naming` in shadow mode (1b).
2. GitLab (1c).
3. The conversation: read the description and the discussion, reply to an objection, ask one named person a question (1d).
4. The settings store, locks, a team's own reviewers, learning from replies (stage 2).

## 6. How this departs from the other notes

The notes were corrected on 2026-12-27, when the owner accepted the plan. The column "Before" is what they said until then.

| What | Before | Here |
|---|---|---|
| Model before sluice | A fake model only; every real request, the replay included, goes through sluice. A default in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) | On a developer's computer, steps 1–4 may use a separate key with a small limit. The service never gets a key |
| When the replay happens | At gate 1a, with everything already built | Step 2, before the service |
| Verification | By confidence: one request or a mini agent ([Parts](parts.md), section 1.4 B) | Always a mini agent. Confidence is only recorded. We choose the cheaper way once we have numbers |
| Description and discussion of the PR | Read from 1a | Read together with replies, after the basic review |
| First trigger | GitHub events | A round every couple of minutes, events later |
| FEAT-1 | Rewritten for the whole of stage 1 | Rewritten for the basic review; the rest gets features of its own |

## 7. What the owner decided

On 2026-12-27 the owner accepted the plan as a whole, so each answer is the one advised here.

1. **A separate key for development, before sluice is ready?** **Yes.** Otherwise step 2 waits for sluice, and we learn whether the reviewer is any good only after that. The exception is recorded in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) and ends when sluice passes its gate.
2. **How much money for it?** One full replay is 10 PRs three times, 30 runs. With the ceiling of $3 a run from [Reviewers](reviewers.md) that is at most $90; the real price is unknown until the first run. **A limit of $100 a month at the provider, and one run of each PR first.**
3. **Delete the old vizzori code before step 1?** **Yes,** in a separate commit, and the owner is asked once more right before it. The code is in another language and describes another service. It stays in git history.
4. **Cut FEAT-1 down to the basic review?** **Yes.**

## 8. What to trust with caution

- Nobody has run our own reviewer yet. Steps 4–6 assume that step 2 succeeds.
- Seven known bugs is a small set. It shows a weak reviewer, but it does not tell a good one from a slightly better one.
- The trial's verdicts on findings were given by an agent. A person read the findings but set no marks.
- Both sets come from one TypeScript project, and most of it was written with Claude. Good numbers there say little about other languages and other teams.
- "Two runs of three", "three rounds of tuning", "2 of 4" and "a couple of minutes" are our numbers.
- There are no dates. After step 1 it is clear how long one piece takes, and only then can the rest be estimated.
