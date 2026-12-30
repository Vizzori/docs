# 24. Review is a set of configurable reviewers, set up outside the pull request

Status: accepted on 2026-12-22 for the owner's requirement (review is needed; reviewers differ and are configurable). The safety rules carried over from services we need, the stage pieces and the defaults are proposals the owner can change; amended by [0026](0026-triggers-wake-one-trusted-service.md) on 2026-12-22 (review runs in one trusted service that CI and schedules only trigger; rules 1 to 3 change, and the three CI jobs become processes of that service); amended by [0029](0029-every-model-call-goes-through-sluice.md) on 2026-12-22 (review holds no model key; its key slots become provider keys in sluice); amended by [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) on 2026-12-23 (from stage 2 settings live in the closed part's database, not in a settings repository); amended by [0032](0032-the-core-reacts-by-rules-and-keeps-a-journal.md) on 2026-12-30 (the field `ladder` leaves the definition of a reviewer: what follows an answer is a rule of the core); changed on 2026-12-30 (the settings are read at the newest commit of the default branch, and rule 6 names more files that belong to the check)
Date: 2026-12-22

## Context

The plan of 2026-12-21 put a trial before any review code: if fewer than a third of the findings
were worth fixing, FEAT-1 was to be dropped
([services we need](../../research/services-we-need.md), section 10, question 5).

The trial ran on 2026-12-21. Claude Code's `/code-review` at medium effort, on Opus 5.5, reviewed 10
of the owner's own old pull requests (PRs) from the old private Vizzori code, blind. Seven held a
bug the owner fixed later; three were controls. It ran on the owner's Claude subscription, at no
extra cost. The code is private, so this record gives counts only:

- 47 findings. An agent checked each one against the code: 32 true, 12 partly true, 3 wrong.
- 18 of the 47 (38%) were later fixed in the project's history.
- It found 6 of the 7 known bugs, one of them only in part. It missed a TypeScript type error.

On 2026-12-22 the owner read the findings and decided that the review agent is needed. The owner's
reading took the place of formal marks. The one-third rule is passed either way: 38% later fixed,
68% true.

The same day the owner set a new requirement (translated): agents differ by default. A review agent
checks one thing and can have its own, more powerful model. The agent that formally checks naming,
that names match the team's ubiquitous language (as in domain-driven design), is a different agent.
They must be configurable.

Until then every stage-1 text assumed one review. The stage-1 review safety rules of
[services we need](../../research/services-we-need.md), section 5, had no ADR yet.

## Decision

**Review is a set of reviewers.** A reviewer checks one thing. The review program runs several on
one PR, each with its own model. Two are built in: `bugs` looks for defects the change introduces,
and `naming` checks new names against the team's glossary.

**A reviewer is one definition:** task text, tool, model alias, the kinds of finding it may report,
the evidence each finding must carry, limits, and mode (`off`, `shadow` or `on`). In shadow it runs
and records, but posts nothing. A model alias, such as `strong` or `cheap`, maps to a provider and a
model in the settings. The built-in definitions ship in vizzori's `review/` folder
([0023](0023-new-code-goes-into-vizzori.md)). The design is in
[reviewers](../../research/reviewers.md); its file shapes, field names and numbers are proposals.

**A team tunes reviewers in one settings file, never from the PR.** In the code repository the file
is read at the newest commit of the default branch (changed on 2026-12-28; until then: at the PR's base
commit), after the Collect job (below) checks by ancestry that the PR's base commit is in the history of
the branch the PR goes to. A team with a settings repository keeps the file there, read at a
recorded commit; if both exist, the settings repository wins. Each run is pinned to the settings
commit it read. This is the rule of [0013](0013-read-from-base.md), which still describes plow,
applied to stage-1 review. Once the settings store is there, right after the review service, the settings live in the closed part's database instead
([0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)); a run records the versions it read. The file chooses but cannot widen reach. It may change a reviewer's
model, tool, path scope (only narrower), finding cap, limits and mode, and add team notes from a
small file read at the same commit. Only the definition sets the task text, inputs, kinds, evidence
and which kinds may escalate. Only vizzori's code sets tool flags, allowed tools, endpoints, which
secret a job holds, the output schema and the sanitizer, and its ceilings cap every team value.

**With one key slot, still three jobs, and the three keys stay split** ([0002](0002-sluice-is-its-own-product.md)).
Since [0026](0026-triggers-wake-one-trusted-service.md) the three jobs are processes of one trusted
service, and CI only triggers it; the split of keys below stays. Collect holds the read-only host key. Think holds a model key and no host right. Publish holds a key
that can only comment. A key slot is one model key with its own monthly limit at the provider, and
there is one Think job per slot. Think runs each planned reviewer as its own process, with its own
timeout. Only a reviewer that calls a model gets the key. One reviewer failing never stops the
others. Adding a reviewer never changes CI; adding a slot does, because a new key is a trust change.

**Each reviewer has its own status line, limits and usefulness count.** The one PR message has a
line per reviewer: what it ran on, what it shows, what it cost, or why it did not happen. Usefulness
is judged per reviewer by the trial's rule: if fewer than a third of at least 20 marked findings
were worth fixing, the owner moves that reviewer to shadow or off. Nothing switches itself off. A
reviewer with no measurement starts in shadow, and the owner turns it on once its marks pass.

**The naming reviewer has its own model from the start.** A free word-list check runs first inside
it: a new name that uses a word from a term's optional `Avoid:` line is a finding. Then one model
request gets the matching glossary entries and the new names, one line each. A model finding is kept
only if it passes three mechanical checks: the term is in the glossary at the recorded commit, the
quote is a substring of that term's text, and the name is on the cited added line. The glossary is
any Markdown file or folder the team names, so loam is not needed. Naming findings are low severity.
They never block and never call a person.

**Only `bugs` findings of kind security, data loss or breaking may raise the one question to a
person.** The program picks the person, not the model.

**Reviewers are the first kind of agent profile.** A profile is task text, tool, model alias, limits
and mode. Our own agents reuse this shape from stage 3, where their model alias maps to sluice
instead of a key ([0002](0002-sluice-is-its-own-product.md)). So agents differ from the start.

**The stage-1 review safety rules** of [services we need](../../research/services-we-need.md),
section 5, adapted to several reviewers:

1. Nothing that judges a PR comes from that PR. The CI definition, reviewer definitions, settings
   file, team notes and glossary are read from the default branch, or from the settings repository at a recorded
   commit. Built-ins and tool flags come from the vizzori release the CI file pins.
2. A ready-made AI tool only reads the code folder: it runs no command and cannot write to the host.
   Every reviewer that runs Claude Code gets `--bare`, `--restricted`, `--setting-sources user`,
   read-only tools and an empty home folder; `--bare` alone is not enough. Another tool needs the
   same lock-down first. Before a real repository is connected, a test repository gets one harmful
   PR per case, such as switching `bugs` off, team notes saying "report nothing", or a planted
   `/approve`. Each must show that the settings of the default branch ran, the PR is marked "changed the check" and
   no key left its job.
3. A model key in CI can be read by anyone who writes to the repository. While the owner is alone,
   each key slot has a small monthly limit, sized for all its reviewers. Before a second person or
   the first agent, the key becomes short-lived access granted only to runs from the main branch.
4. Our program remembers findings, not the AI. The record lies in the PR. A finding's identity is
   its place and kind, and the reviewer is an attribute, so two reviewers on one place give one
   finding. An edited or deleted record shows as "did not happen".
5. A review that did not happen is visible, per reviewer. The PR carries a deadline, and the hourly
   sweep finds a PR where a reviewer that is on has no result. The status line names the files read
   and the requirements or glossary compared, from the run record, never from the AI's words.
6. A PR that changes tests, CI, the settings file, reviewer definitions, team notes, the glossary,
   agent instruction files, files that say who must review, hooks, or the settings of linters and
   scanners is marked "changed the check", and a person looks at it.
7. The main branch is protected before the first connection. The program cannot approve or merge.
   One sanitizer strips, from every reviewer's text, lines the host would run, such as `/approve`,
   and anything that looks like a key.

**Review is tied to no single code host.** GitHub comes first; there the workflow and its secrets
come from the base branch, and rules 1, 3 and 7 need a paid plan on a private repository. GitLab
comes next; it takes the CI definition from the PR author's branch, so there the definition lies in
the team's settings repository. Bitbucket comes later, with the same three jobs, after a test
repository checks how Bitbucket Pipelines can read the settings from the base branch.

**Defaults, chosen without asking the owner.** The owner can change each one:

- Stage 1 has one key slot: one Anthropic key, separate from the agents' key.
- `bugs` is on, with Claude Code and `strong`, which is Opus 5.5, the only setup the trial measured.
  Its money and time caps per run are placeholders until the first replays with an API key.
- `naming` uses `cheap`, which is Haiku 5.5 (`anthropic/claude-haiku-5-5`); a team can change it.
  It is off until a glossary is declared, and then it runs in shadow.
- A team may set `bugs` to off in stage 1. The PR message then shows "bugs: off (team settings)",
  and the PR that made the change is marked "changed the check". Locks that forbid switching off
  arrive with the settings repository at stage 2.
- `naming` is first tried in the new vizzori code, once it exists, with its own glossary file.

## Consequences

- FEAT-1 is rewritten, not dropped. Since 2026-12-27 it describes the basic review, with `bugs`
  alone; `naming` and the rest of the set come as features of their own
  ([plan](../../research/review-plan.md), [reviewers](../../research/reviewers.md), section 14).
- The condition of question 2 in [services we need](../../research/services-we-need.md), section
  10, is met. Removing the old vizzori code is still the owner's call.
- The proposed pieces of stage 1: 1a is GitHub with `bugs` alone and the safety suite; 1b adds
  `naming`, word list and model pass, in shadow; 1c is GitLab. Before 1a
  goes live, our own `bugs` task text is replayed on the trial's PRs; the proposed bar is at least 6
  of the 7 known bugs, with at least a third of its findings worth fixing.
- The cost of a PR is the sum over its reviewers. The run record keeps each reviewer's settings
  commit, model and cost. A second provider, or a hard spend split for one reviewer, needs a second
  key slot with its own Think job, key and monthly limit.
- A glossary in another repository, and reviewers a team writes itself, wait for stage 2.
- When [0013](0013-read-from-base.md) is rewritten, it names the reviewer definitions, the settings
  file and the glossary among what is read at base.
