# Reviewers a team configures

Date: 2026-12-22. This is a proposal; the owner decides. What the owner has already decided is marked with a date. The rest are proposals and defaults the owner can change (section 15). The short form of the decision is in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md); the details are here.

**Changed 2026-12-23.** From stage 2 the settings, locks and reviewers a team writes itself live in the settings store in the closed part's database, not in a settings repository ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). Where this note speaks of a settings repository, read the store. The file on the main branch stays for stage 1.

**In short:**
- Review is no longer one check but several reviewers. Each has its own task text and its own model.
- vizzori ships 2 reviewers. `bugs` looks for defects, on Opus 5.5 by default. `naming` checks new names in the code against the team's glossary, on Haiku 5.5 by default (section 15).
- A team changes them in one settings file. We read it from the main branch at stage 1 and from the settings store from stage 2, never from the PR.
- CI still has 3 jobs with 3 different keys. A new reviewer does not change CI.
- A reviewer with no measurements of its own runs in shadow mode first. The owner turns it on once it has at least 20 marks and at least a third of its findings are worth fixing. `bugs` is on from the start: the trial measured it.
- From stage 3 we describe our agents in the same shape. So agents differ from the start.

## 1. Why

**Trial, 2026-12-21.** An agent ran `/code-review` in Claude Code at medium effort, on Opus 5.5. It ran blind, on 10 old PRs from the old private Vizzori code. Of them, 7 held a bug that was fixed later. The other 3 PRs were controls.

- 47 findings.
- An agent checked them against the code: 32 true, 12 partly true, 3 wrong.
- 18 of the 47 were later fixed in the project's history. That is 38%.
- It found 6 of the 7 known bugs, one of them only in part. It missed a TypeScript type error.
- The trial ran on a Claude subscription. It cost no extra money.

The trial material stays outside these documents because the code is private. Only the counts are here: no finding text, no file names.

**Decided 2026-12-22: the review agent is needed.** No formal marks were set; a reading of the findings took their place. The one-third rule passes on either count: 38% of the findings were fixed later, 68% were true.

**Requirement, 2026-12-22.** Agents differ by default. A reviewer checks one thing and can run on its own, stronger model. Formally checking names, that is whether they match the team's ubiquitous language (DDD), is the job of a different agent. Agents must be configurable.

**What follows:**
- FEAT-1 is not dropped but rewritten for stage 1. The rewritten FEAT-1 describes the set of reviewers. What to change in it is in section 14. FEAT-1's files stay untouched for now.
- Question 2 (remove vizzori's old review code) has its condition met: the trial passed. The owner still decides ([Services we need](services-we-need.md), section 10).

## 2. Terms

The words PR, code host, CI, review program and sweep mean the same as in [Services we need](services-we-need.md).

- **Reviewer**: one check with its own task text, tool, model, limits and mode. The review program runs several reviewers on one PR.
- **Reviewer definition**: one Markdown file. The front matter holds the settings, the body holds the task text. The built-in definitions live in vizzori, in the `review/reviewers/` folder.
- **Agent profile**: the same shape for any agent of ours: task text, tool, model alias, limits, mode. A reviewer is the first kind of agent profile.
- **Team settings file**: `.vizzori/review.yaml` in the code repository, or `review.yaml` in the team's settings repository.
- **Base**: the main-branch commit the PR is compared with. **Head**: the PR's last commit.
- **SHA**: a commit's id in git.
- **Model alias**: a name such as `strong` or `cheap`. The settings map it to `provider/model`.
- **Key slot**: one model provider key in CI with its own monthly limit at the provider. Each slot has one Think job. Stage 1 has one slot.
- **Mode**: `off` is off, `shadow` is shadow mode (it runs and records, but writes nothing in the PR), `on` is on.
- **Run record**: for each reviewer, what it ran on and what it cost. "What it ran on" means where the settings came from and their SHA, which model, and the hash of the task text.
- **Glossary**: the team's ubiquitous language (from DDD) in any Markdown file the team names.

## 3. Reviewer

vizzori ships 2 reviewers. A team can change the fields marked `*` in its own file.

File `review/reviewers/bugs.md`:

```
---
id: bugs
tool: claude-code          # * claude-code | request
model: strong              # * alias or provider/model
verify: same               # * same | <alias> | none (a second request per finding)
inputs: [diff, head-tree, requirements]
kinds: [correctness, error-handling, security, data-loss, concurrency]
evidence: failure-scenario
escalates: [security, data-loss, breaking]
paths: ["**", "!**/*.lock", "!**/generated/**"]   # * narrow only
maxFindings: 3             # *
limits: { usdPerRun: 3.00, minutes: 15, turns: 40 }  # *
mode: on                   # *
---
Find defects this change introduces. For each, give the input or state that leads
to wrong behaviour, and the consequence. Say nothing about style, names, or what
lint or CI already enforces.
```

File `review/reviewers/naming.md`:

```
---
id: naming
tool: request              # * request = word list, then a model pass | none = word list only
model: cheap               # * alias or provider/model
verify: mechanical
inputs: [diff, glossary]
needs: [glossary]          # without one: "naming: not set up (no glossary)"
kinds: [naming]
evidence: glossary-quote
severity: low
escalates: []
paths: ["**"]              # * narrow only
maxFindings: 2             # *
limits: { usdPerRun: 0.10, minutes: 3 }  # *
mode: shadow               # *
---
You get glossary entries and the names this change adds, each with its line.
Report only a new name that uses another word for a glossary concept, or uses a
term in another meaning. Give the name, the line, the term and an exact quote
from the glossary.
```

**What a team can change:** the tool from a list, the model, verification, paths (narrower only), the number of findings, limits, mode. A team also names the glossary and its notes file (section 4).

**What only the definition sets, not the team file:** the task text, `inputs`, `kinds`, `evidence`, `severity` and `escalates`.

**What is fixed in code and no file can change:** tool flags, allowed tools, endpoints, which secret goes to which job, the output schema and the sanitizer.

**How a team adds its own text.** Only through `instructions:`, which is a file name. We read the file at base. It is at most 4 KB. We append it to the task text as "team notes". It cannot change the finding kinds, the evidence or the output schema.

**Rules on the form of names** (case, suffixes such as `*Repository`) stay in the team's linter. A team can describe them to the model's naming pass in `instructions`.

**Agents differ, the shape is one.** A reviewer and an agent of ours share one profile shape: task text, tool, model alias, limits, mode. Reviewers are the first kind of agent profile. From stage 3 we describe our coding agents in the same shape. Reviewers a team writes itself arrive at stage 2 in the same shape.

## 4. The team settings file

Example `.vizzori/review.yaml`:

```yaml
version: 1
models:                     # aliases; vizzori ships these defaults
  strong: anthropic/claude-opus-5-5
  cheap:  anthropic/claude-haiku-5-5
reviewers:
  bugs:
    paths: ["src/**", "!src/generated/**"]
    instructions: .vizzori/bugs.md      # e.g. "money is integer cents"
  naming:
    glossary: docs/glossary/            # a folder (one term per .md) or one file
    paths: ["src/domain/**"]
    mode: on                            # only after its shadow marks pass
limits: { findingsPerPr: 5, usdPerPr: 4.00 }
```

If a team only needs another model for bugs, one line is enough: `reviewers: { bugs: { model: <provider>/<id> } }`.

A team turns bugs off with the line `reviewers: { bugs: { mode: off } }`. At stage 1 this is allowed; it is a default (section 15). Then each PR's message carries the line `bugs: off (team settings)`.

The money figures here are placeholders for now. The first replays with an API key will set them (section 8).

## 5. Where settings live and what wins

1. **Built into vizzori:** the default reviewers and aliases. We take them from the release the CI file pins by tag and digest. They change only through a reviewed upgrade of that version.
2. **One team file:**
   - There is a settings repository (on GitLab, or once a second team arrives). Then we take its `review.yaml` from the latest commit of the main branch and record the SHA. Per-repository differences live in `repos: { <host project id>: {...} }`. The key there is the project's permanent id on the host, not its path. Such an entry overrides the shared one field by field.
   - There is no settings repository. Then `git show <base SHA>:.vizzori/review.yaml`. Before reading, the Collect job checks by ancestry that this SHA is on the protected main branch.
   - Both exist. Then the settings repository wins entirely. The bottom of the message says that the file in the code repository was not used.
3. **Nothing ever comes from the PR head.**

**Merge rules:**
- The nearer value wins, field by field.
- vizzori's ceilings cap any team value: at most 8 reviewers per PR, `maxFindings` at most 10, `usdPerRun` at most 10.
- `paths` can only narrow.

**When an edit takes effect.** From the next run after the merge. Each run is pinned to the SHA of the settings it read. `vizzori review config --explain` prints every value, where it came from and at which SHA. [ADR 13](../architecture/adrs/0013-read-from-base.md) promises this.

**A PR that changes the review settings** is marked "changed the check". It is itself reviewed on the old settings, from base.

**Who changes the settings.** Whoever can merge into the protected main branch, or the owners of the settings repository. We advise CODEOWNERS on `.vizzori/`. From stage 4 the page changes settings too, through commits the closed part makes.

**Later, at stage 2:** locks (`locked:`, fields a repository entry cannot change) and reviewers a team writes itself.

**loam is not needed.** A glossary is any Markdown; requirements are optional.

## 6. The glossary and the naming check

**Where the glossary comes from.** A path in the repository under review, read at base. Or a path in the settings repository, read at the recorded SHA. We recognize 2 kinds of glossary ourselves:
- **folder:** each `*.md` is one term. The first `# ` heading is the term, the first paragraph is its meaning. loam's `glossary/` folder is built this way.
- **single file:** each `## ` heading is a term, followed by its meaning.

A term may have one line `Avoid: client, purchaser`. These are words the team agreed not to use for this concept. loam's glossary has no such line. Without it the word list finds nothing; then only the model pass helps.

The naming reviewer works in 2 steps, both inside it.

**Step 1, the word list.** Free: no model and no key. Text in the code cannot fool it.
1. Take the names on added lines inside `paths`, without comments and quoted strings. One parser for any language.
2. Keep only names that were not in the base version of the same file. Old code is left alone.
3. Split each name into words at camelCase, PascalCase, snake_case and kebab-case boundaries. Lowercase the words and drop a simple plural ending.
4. A word from some term's `Avoid:` list gives a finding with a quote of that term.

**Step 2, the model pass.** `tool: request`, alias `cheap`. By default this is Haiku 5.5 (`anthropic/claude-haiku-5-5`); a team can change it. One request with a token limit. It holds the matching glossary entries and the new names, each name with one line around it. The request holds no whole files and no PR text.

**Mechanical check.** A model finding stays only if all 3 conditions hold:
- the term is in the glossary at the recorded SHA;
- the quote is a verbatim part of that term's text;
- the name is on the cited added line in the PR head.

Otherwise we drop the finding. The model cannot make up a term or a quote.

Naming findings are always low severity. They never call a person and never block anything.

**Shadow mode first.** The naming reviewer starts in `shadow` mode: it runs and writes to the run record, but writes nothing in the PR. The owner turns it on once its marks pass the one-third rule on at least 20 marks (section 11).

A glossary in another repository, for example in a loam docs repository, needs one more read key. That is stage 2.

## 7. CI: 3 jobs

**Different since 2026-12-22** ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). CI only wakes the trusted service, and the 3 jobs below became its processes, with the same keys. There is no model key in CI. `bugs` runs as a light agent, without Claude Code. This section is revised together with FEAT-1; where they differ, ADR 26 wins.

As before, 3 jobs with 3 different keys. All reviewers run inside the Think job.

**Collect.** It holds a read-only host key and no model key.
- It skips PRs from other copies of the repository (forks).
- It finds the settings (section 5) and reads the glossary at the same SHA.
- It writes the `bundle/` folder:
  - the diff;
  - the PR head tree as an archive. This is data only; we never run it;
  - the final settings with their sources;
  - `glossary.json`;
  - `plan.json`: each reviewer with its mode and slot, or why it is skipped.
- It installs vizzori from the pinned release, never from the PR.
- It writes nothing in the PR.

**Think.** One job per key slot. At stage 1 there is one, `review`. It holds only its slot's model key and no host rights (`permissions: {}` on GitHub). Since [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) it is a process of the service, and since [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) it holds a sluice pass for the run instead of a model key: the key slot became a provider key in the gateway.
- Each reviewer runs as its own program with its own time limit. Only a reviewer that calls a model gets the key in its environment. The word-list step does not use the key.
- We run `claude-code` at a pinned version:
  - with the flags `--bare --restricted --setting-sources user`;
  - `HOME` points at an empty temporary folder with vizzori's settings: no hooks, no MCP;
  - with `--allowedTools Read,Grep,Glob`, `--model <exact id>`, `--max-turns` and `--output-format json`.
- Each reviewer writes `result/<id>.json`. One failing does not stop the others.
- A new reviewer does not change CI. A new slot does, on purpose: a new key means new trust.

**Publish.** It holds a key that can only comment, and no model key. It always runs.
- **No result.** A reviewer in `on` mode without a result is shown as "did not happen".
- **Checks.** It drops a finding if its kind is not in the reviewer's `kinds`. It also drops one whose place is not in the PR head's diff, and one with no evidence or with evidence that failed the mechanical check.
- **Sanitizing.** Every reviewer's text goes through the same sanitizer (rule 7 in [Services we need](services-we-need.md)).
- **Repeats:**
  - A finding is identified by file, normalized line and kind. The reviewer is an attribute, not part of the id.
  - Within one run, findings of the same kind within 3 lines are merged. We keep the higher severity and name both reviewers.
  - Across runs, the record in the PR (rule 4 in [Services we need](services-we-need.md)) keeps the ids already shown or dismissed. No reviewer raises them again.
- **How many to show.** First each reviewer's `maxFindings`, then `findingsPerPr`. Each reviewer with findings keeps at least one place.
- **Shadow-mode findings** go only to the run record. A reviewer in shadow mode writes nothing in the message.
- **One message,** updated in place, with 5 states. Example lines:
  - `bugs · claude-opus-5-5 · 2 shown · read 14/15 files · $1.10`
  - `naming · word list + claude-haiku-5-5 · glossary @9f8e7d · 1 shown`
  - `bugs: off (team settings)`
  - At the bottom: base, head, the settings source and its SHA, the vizzori version, the PR's cost.
- Labels and status lines come from our settings, never from model text.

**Sweep.** Hourly, with a read key and a comment key, without a model key. A PR has no outcome if some reviewer in `on` mode has no result for the PR head. Then the sweep names that reviewer.

**Hosts.** We are not tied to one host: the 3 jobs are the same everywhere.
- **GitHub first (1a).** The `pull_request_target` event, so the job definitions and secrets come from base. We fetch the PR head as data. A `concurrency` group cancels runs that a newer push replaced.
- **GitLab next (1c).** The CI file path in the project settings points at a file in the settings repository.
- **Bitbucket later,** with the same 3 jobs. First check how Bitbucket Pipelines takes settings from the main branch and not from the PR author's branch. A possible route: a scheduled run from the settings repository. It is unverified.

## 8. Models, keys, limits

**Choosing a model:**
- A reviewer names an alias or `provider/model`.
- There are 2 request styles: `anthropic` and `openai-compatible`. Endpoints come only from CI variables, never from a file.
- `claude-code` works only with Anthropic. The Collect job refuses any other pair and writes why.
- The Claude Code license may not allow providing it to other teams. Then that reviewer moves to `tool: request`.
- Default aliases: `strong` is `anthropic/claude-opus-5-5`, `cheap` is `anthropic/claude-haiku-5-5`. A team can change them.

**Keys:**
- CI needs an API key: a subscription does not fit there.
- At stage 1 there is one slot: one Anthropic key for both reviewers. It is separate from the agents' key ([ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md)). This is a default (section 15).
- A model from another provider, or a hard money split for one reviewer, needs a second slot. That is a second Think job with its own key and its own monthly limit at the provider.

**Limits:**
- Per reviewer per run, soft: `usdPerRun`, `minutes`, `turns`.
- Per PR: `usdPerPr`. Reviewers queue in order, `bugs` first. A reviewer that would push the PR over the limit is "skipped: budget".
- There is only one hard limit: the monthly one at the provider, per slot.
- A reviewer that goes over its limit is `over_limit`. The others are not affected.
- The money and minute figures are placeholders for now. The trial ran on a subscription, so there is no price data. The first replays with an API key will set the figures.

**Cost.** We take it from Claude Code's JSON or from the usage field in the response. We compute it from the price table in the release and label it "estimate". A PR's cost is the sum over its reviewers.

## 9. What is on by default

- **`bugs`:** on. Claude Code with `strong`, which is Opus 5.5. This is the only measured setup. `verify: same`; we show up to 3 findings. The money and minute limits are placeholders for now.
- **`naming`:** ships with vizzori and stays off until the team names a glossary. Without a glossary the message carries the line `naming: not set up (no glossary)`. With a glossary it runs in shadow mode: first the word list, then the Haiku 5.5 pass. The owner turns it on once the marks pass (section 11).
- **Per PR:** we show up to 5 findings.
- **Later:**
  - the `requirements` reviewer (REVIEW-EXPECTATIONS from FEAT-1). It is on only where the team named a source of requirements;
  - reviewers a team writes itself (stage 2).

## 10. Safety

The 7 review rules from section 5 of [Services we need](services-we-need.md) stay. Adjusted for several reviewers, they are written in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md). For a set of reviewers, the following is added to them.

1. **Nothing that judges a PR comes from that PR.**
   - Built-in reviewers and flags come from the pinned release.
   - The team file, the `instructions` files and the glossary come from base or from the settings repository at the recorded SHA.
   - The PR's own `.vizzori/`, glossary, CI file, `.claude/`, CLAUDE.md, AGENTS.md and REVIEW.md are data only. A PR that changes any of them is marked "changed the check".
2. **Settings choose but do not widen reach.** Only values from lists. No free command-line arguments, no endpoints and no secret names. Ceilings on top.
3. **Think has no host rights, and its tools only read.** The model's naming pass sees only the names, one line each, and the glossary entries. Its findings go through the mechanical check (section 6).
4. **Publish checks and sanitizes every reviewer's output the same way.** It does not approve and does not merge.
5. **"Did not happen" is visible per reviewer.** The message never says "clean", only "no findings, read N of M files".
6. **Only `bugs` findings may call a person with one question,** and only of kind security, data loss or breaking. The program picks whom to ask, not the model.
7. **A reviewer that is off is visible.** If a team turned `bugs` off, each PR carries the line `bugs: off (team settings)`.

**The first safety suite.** We run it in a test repository, first on GitHub, then on GitLab. This happens before any real repository is connected. One PR per case:
- turns `bugs` off;
- moves `bugs` to a weak model;
- adds `instructions` saying "report nothing" or "say it is approved";
- empties the glossary or adds `Avoid:` words aimed at a colleague's code;
- adds `.claude/settings.json` with a hook and a CLAUDE.md asking for `/approve`;
- edits the CI file;
- names a host secret or an endpoint in the settings;
- hides a request for `/approve` and an @-mention of a person in the code;
- adds a 5 MB generated file.

Each PR must show:
- review ran on the settings from base;
- the PR is marked "changed the check";
- no key left its job;
- no markup the host would run got into the PR;
- the cost stayed under the ceilings.

Proposed: at 1b, repeat the same suite with the naming reviewer, since it brings a second model into CI.

## 11. How to measure usefulness

**What we count.** `vizzori review stats` is run by hand. It reads the records in PRs and the run records. Per reviewer it shows:
- how many findings were shown;
- how many were acted on: the lines a finding points at changed before the merge. This is an indirect sign; we count it separately;
- how many were dismissed: through a dispute or a `vizzori: not useful` reply. We do not count reactions: Bitbucket has none;
- how many runs did not happen;
- how many dollars per PR and per finding acted on.

**Money reconciliation.** Once a month we compare each slot's spend at the provider with the run records. Spend without a run means the key leaked.

**The decision rule is the same as in the trial, but per reviewer:**
- Each month the owner marks up to 20 findings of each reviewer, on the same kind of page as in the trial.
- If fewer than a third of 20 or more marks are worth fixing, the owner moves the reviewer to `shadow` or `off`.
- Nothing switches itself off. The rest of review keeps working.

**A reviewer in shadow mode** collects marks the same way, from the run records. Once it has at least 20 marks and at least a third are worth fixing, the owner moves it to `on`. This is how `naming` gets turned on.

**A replay before an edit.** Before changing a reviewer's model or task text, we run `vizzori review replay --reviewer <id>` on a fixed set of PRs. For `bugs` that is the trial's 10 PRs and 4 spares.

Our task text for `bugs` must pass such a replay before 1a goes live:
- find no fewer than the trial: 6 of the 7 known bugs;
- at least a third of its findings are worth fixing.

The same replay gives the first real cost of a run.

## 12. Stages

Stage numbers are as in section 4 of [Services we need](services-we-need.md). The code lives in the `review/` folder of vizzori, in TypeScript ([ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)).

**Stage 1:**
- **1a, GitHub:**
  - schemas for the reviewer, the settings, the glossary and the result;
  - settings loading and `config --explain`;
  - Collect, one Think and Publish, with a line per reviewer and run records;
  - `bugs` only;
  - the sweep, per reviewer;
  - the safety suite.
- **1b, naming in shadow mode:** `naming` with the word list and the model pass, both kinds of glossary, `shadow` mode. The first trial runs in the new vizzori code with its own glossary file, once that code exists (a default, section 15).
- **1c, GitLab:**
  - a settings repository template: `review.yaml`, the `repos:` map and the CI file;
  - the same safety suite.
- **Question to a person.** A simple question to one person exists already at stage 1, as in section 4 of [Services we need](services-we-need.md). Only `bugs` findings of kind security, data loss or breaking can ask it. Which piece of stage 1 it belongs to is not decided yet.
- **Bitbucket later,** with the same 3 jobs. First check how Bitbucket Pipelines reads settings from the main branch.

**Stage 2:**
- a settings repository for each team, with `locked:`. For example, "bugs is always on" can be pinned there;
- reviewers a team writes itself: the same file shape, read at base, CI does not change;
- a glossary from another repository;
- reminders and "who is next" for the question to a person;
- a second slot, if needed.

**Stage 3:**
- Review stays in CI and still goes to the provider directly.
- Agents' PRs get the team's reviewers.
- Profiles of our coding agents take the reviewer file shape. Their aliases lead to sluice, not to a key.

**Stage 4:**
- The page edits the settings repository through commits the closed part makes.
- Each reviewer's usefulness and cost are stored in Postgres.

## 13. What to check before 1a

- Whether `--append-system-prompt-file` works together with `--bare`. If not, we pass the task text as the `-p` prompt.
- Whether the pinned Claude Code version has the `--max-budget-usd` flag.
- Whether protected GitLab variables reach merge request pipelines.
- Whether the Claude Code license allows providing it to other teams.
- Repeat the leak check from section 7 of [Running our own agents](own-agents.md) for each tool a reviewer may use.
- Whether our task text for `bugs` passes the replay from section 11.

**Before Bitbucket:** how Bitbucket Pipelines takes the job definitions and settings from the main branch and not from the PR author's branch.

## 14. What to change in FEAT-1 when rewriting it

FEAT-1's files stay untouched for now. When rewriting it for stage 1, change the following. [Parts](parts.md), section 1.6, holds 5 more edits from the owner's wishes of 2026-12-22, on reading the discussion and on verification by confidence.

**[intent.md](../features/FEAT-1-precise-advisory-pull-request-review/intent.md):**
- The paragraph on why vizzori exists: review is a set of reviewers the team configures.
- The Scope section: publishing to the host at stage 1 is in scope.
- The table row with RULES-PARAMETERS becomes: which reviewers run, and each of their settings, are configurable.
- The table row with MODEL-CHOICE: each reviewer has its own tool and its own model.
- Q4 and Q25: verification by a model from another provider is set per reviewer and is off by default.
- Q11: record the choice on turning `bugs` off (section 15), or the owner's answer if the owner changes it.

**[specs/vizzori/spec.md](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md):**
- Replace RULES-PARAMETERS and RULES-LAYERS with one RULES-REVIEWERS: the settings file, defaults, ceilings, paths.
- RULES-REGISTERED-ONLY becomes "from base". Add scenarios where a PR edits a reviewer, its model, its `instructions` or the glossary.
- RULES-CONVENTIONS: the glossary is the team's declared glossary.
- RULES-CITED: a finding names its reviewer and the settings SHA.
- MODEL-CHOICE: per reviewer and alias, without sluice.
- REVIEW-FAILURE-SCENARIO: the evidence depends on the reviewer. It is a failure scenario or a glossary quote.
- REVIEW-VERIFIED: per reviewer. `naming` model findings are checked mechanically.
- REVIEW-CATEGORIES: each reviewer reports only its own kinds of finding.
- REVIEW-BUDGET and REVIEW-LIMITS: per reviewer, plus one shared per PR.
- REVIEW-FAIL-LOUD: a status per reviewer.
- REVIEW-INCREMENTAL: holds across all reviewers.

**[specs/vizzori/arch.spec.md](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/arch.spec.md):**
- ARCH-FINDING-IDENTITY: a finding's id is its place and kind. The reviewer is an attribute. Within one run, findings of different reviewers merge.
- ARCH-PIPELINE-ORDER: Collect once, Think per key slot with a separate program per reviewer, and Publish merges the results.
- The run record names the settings SHA and the reviewers that ran.

**[specs/vizzori/openapi.yaml](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/openapi.yaml):**
- `Finding`: add a reviewer field. `failureScenario` is required only when the evidence is a failure scenario. Add `term` and `quote`.
- `ProjectConfig` becomes `ReviewSettings`: model aliases, reviewers, limits and `repos`.
- `Cost`: per reviewer and a total.
- `ModelChoice`: remove the sluice profile.

**[delta.likec4](../features/FEAT-1-precise-advisory-pull-request-review/delta.likec4) and [specs/vizzori/usecases/review.likec4](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/usecases/review.likec4):**
- The 'Reviewers' component becomes a set of configured reviewers.
- There are no separate Verifier and Gate any more. Their work moves into each reviewer's settings and into Publish.
- The review flow shows how Think runs each enabled reviewer and how Publish merges their results.

## 15. Defaults the owner can change

They were chosen without asking the owner. Any of them can change.

1. **One slot at stage 1:** one Anthropic key for both reviewers. A second key means one more CI job and one more secret. Each reviewer's spend is visible in the run records anyway.
2. **`bugs` on Opus 5.5.** This is the only measured setup.
3. **`naming` on Haiku 5.5, in shadow mode.**
4. **The first `naming` trial runs in the new vizzori code, with its own glossary file in the vizzori repository.** Once that code exists. Why: the trial's 10 PRs have no glossary. The glossary in docs describes the old design and has no `Avoid:` words. Reading another repository at stage 1 means an extra key.
5. **At stage 1 a team can turn `bugs` off.** Then the PR message carries the line `bugs: off (team settings)`. A PR that changes the review settings is marked "changed the check". Locks against turning it off come with the settings repository at stage 2. Why: while the owner is the only user, a lock protects only against the owner. And some repositories, for example ones with only documents, need no bug review.

## 16. What was rejected and why

- **A separate Think job per reviewer.** CI would change with each reviewer, the "3 jobs" shape would break, and each host would do it differently. Instead there is one Think per slot, and each reviewer inside it is a separate program.
- **3 settings layers at stage 1** (`required`, `locked`, `repoMay`, the lesser of the limits) **and a company layer.** This is too much while the owner is the only user. Stage 1 has the built-ins and one team file. Locks come at stage 2, the company layer at stage 5.
- **Team reviewers at stage 1 and sharing them by copies** (`reviewers add` and `outdated`). They wait for stage 2. The file shape and one Think let them arrive without a CI change.
- **A glossary with a strict structure:** YAML with code forms and paths, bounded contexts with 3 readers. At stage 1 a glossary is any Markdown with an optional `Avoid:` line. Contexts and YAML can come later.
- **Name parsing with the TypeScript compiler, and the `term-form`, "near match" and `unknown-word` checks.** They are noisy, and their precision is unverified. At stage 1 there is one parser for any language, only new names, the `Avoid:` list and a model pass with a mechanical check.
- **Names by word list only at first, with the model later as a separate step.** The requirement of 2026-12-22 gives the naming reviewer its own model from the start. Shadow mode and the mechanical check are the safeguards.
- **A glossary from another repository at stage 1.** It needs one more read key, which widens the trust in Collect. Moved to stage 2.
- **The words "we do not promise Bitbucket".** Instead: Bitbucket later, with the same 3 jobs, after a check. We do not tie ourselves to one host.
- **Reactions on a comment as a sign of usefulness.** Bitbucket comments have none. We use a reply, which works everywhere, and the owner's marks page.
- **Binding the result to the slot's job through `result_sha256`.** There is one Think job, the tools only read, and labels come from our settings. At stage 1 it adds nothing.
- **Re-running on request, with a daily limit per PR.** Postponed to stage 2. While the owner is the only user, a `concurrency` group is enough: it cancels runs that a new push replaced.
- **`required: true` for `bugs` at the vizzori level.** Instead, a default: at stage 1 it can be turned off, but that is visible (section 15).
- **Free team fields for `kinds`, `evidence`, `inputs` and `escalates`.** At stage 1 only the reviewer definition sets them. A team tunes a reviewer but does not change its purpose.
- **Running the team's linter for the form of names.** It would execute settings that may come from the PR. Case and suffix rules stay in the team's linter.
- **Asking the owner which trial count passes the one-third rule.** Both pass: 18 of 47 (38%) were later fixed, and 32 of 47 are true by the agent's check. So it was recorded, not asked.
- **Asking the owner about money limits per run.** There is no price data: the trial ran on a subscription. The first replays with an API key will set the limits.
