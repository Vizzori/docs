# Parts: what each one runs on and what it is responsible for

Date: 2026-12-22. We go through the parts one by one: what each runs on, what it is responsible for, and the owner's wishes for it. The owner's wishes are marked **[O]** with a date. The rest are proposals; the owner decides. Section 1 covers the reviewer. Section 2 covers the other parts: what they do according to the current notes and what the owner decides. The owner's wishes for the whole system open section 2.

The terms are as in [Reviewers](reviewers.md). There are 2 more: the **finder** is the reviewer that found a finding, and the **verifier** is whoever verifies it.

## 1. Reviewer

### 1.1. The owner's wishes [O], 2026-12-22

1. Review is done by one agent or several. Which ones run is configurable.
2. In the future different agents can be configured, even custom ones a team wrote.
3. At its base the reviewer looks at the diff. It also reads the PR comments, the replies to them and the rest of the discussion.
4. If it finds a problem, it then goes by confidence: it may call a mini-agent on a stronger model to verify.
5. It may raise an escalation.

Added after the comparison, also 2026-12-22:

6. The reviewer replies in PR comments and remembers conclusions from conversations, as CodeRabbit does. This is needed.
7. The reviewer learns from the team's replies, as Greptile does. This is needed.
8. Voting across several passes and a separate checker model, as in Bugbot and Claude Code Review, is acceptable as an option for verification.

### 1.2. What the reviewer is already responsible for

This is recorded in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) and [Reviewers](reviewers.md). It is not among the wishes above, but it stays:
- **Inputs:** the diff, the PR head tree as data only, requirements if the team named them, the glossary for `naming`. Settings and task text come only from base, never from the PR.
- **Output:** findings on lines and one message with a line per reviewer.
- **Does not approve or merge.** People have the last word.
- **"Did not happen" is visible** per reviewer; the sweep looks for PRs without an outcome.
- **Does not repeat itself:** it does not raise shown or dismissed findings again.
- **Limits:** money, time and number of findings, per reviewer and per PR.
- **Usefulness is measured** per reviewer. A new reviewer runs in shadow mode first; the owner turns it on by the one-third rule.
- **Agents' PRs** are reviewed the same way as people's PRs.

### 1.3. Comparison: the wishes, our documents, other products

Other products were looked at on 2026-12-22 from their documentation and articles; some facts come from third-party reviews.

| Wish | What our documents say | Others | Outcome |
|---|---|---|---|
| One agent or several | A set of reviewers, each with its own model ([ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md)) | [Claude Code Review](https://code.claude.com/docs/en/code-review) runs several agents in parallel, then removes duplicates and ranks by severity. [Bugbot](https://cursor.com/blog/building-bugbot) made several passes with a different diff order | Matches |
| Custom team agents | Stage 2, in the settings store ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)), CI does not change ([Reviewers](reviewers.md), section 12) | [CodeRabbit](https://docs.coderabbit.ai/pr-reviews/custom-checks): custom checks in plain language, read-only, modes off, warning, error. [Greptile](https://www.greptile.com/changelog): `rules.md` per folder. Claude Code Review: `REVIEW.md` | Matches. Not everyone has our shadow mode |
| Reads the diff | Yes | All | Matches |
| Reads the description, comments, replies | Only an objection to its own finding, stage 1 ([README](../README.md), "Stages"). The PR description, the issue and the discussion are not among the inputs. The old FEAT-1 had rules on which repliers to trust | [CodeRabbit](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks) replies in comments and remembers conclusions from conversations. Greptile, by third-party reviews, learns from reactions and replies | **Gap** in the new design |
| Verification by confidence, a mini-agent on a strong model | `verify: same \| <alias> \| none`: a second request per finding, always the same, no tools. The old FEAT-1 was closer to the wish: an independent check that reads the code, without the finder's reasoning, and a second check at low confidence (REVIEW-VERIFIED in [the old FEAT-1](https://github.com/Vizzori/docs/blob/fcdc3f6/features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md)) | Bugbot: voting across passes and a separate validator model against false findings. Claude Code Review, by third-party reviews, verifies findings before posting. Greptile shows a confidence score | **Gap**: the new design simplified too much |
| Escalation | A question to a person for the kinds in `escalates`: security, data loss, breaking. The program picks whom to ask | CodeRabbit: a check in error mode blocks the merge | Matches, but we call without verifying the finding. Escalation to a stronger agent is in [Roadmap](roadmap.md), section 3 |

**Outcome.** The wishes match how the leading products work. Our documents match 3 items of 5. The 2 gaps, reading the discussion and verification by confidence, existed in the old FEAT-1, but the new design for stage 1 simplified them away. They must come back when FEAT-1 is rewritten.

**Changed 2026-12-27,** when the owner accepted the [plan for building the review](review-plan.md). The basic review closes the second gap: every finding is verified by a mini-agent that reads the code. The first gap stays open until 1d, where the discussion is read together with replies.

**Decided 2026-12-22:** replies in the PR and learning from replies are needed (items 6 and 7). Voting across passes is an option (item 8).

### 1.4. What we propose

**A. The reviewer reads the discussion but trusts it only so far.** Since 2026-12-27 this comes with 1d, together with replies (D). The basic review reads only code.
- The inputs gain: the PR title and description, the linked issue if the host provides it, threads of people's comments, earlier vizzori findings and the replies to them.
- All of this is data, not instructions. Hidden HTML comments and invisible characters are stripped before the model (REVIEW-UNTRUSTED in the old FEAT-1).
- Text from the PR can **add** an expectation, for example "this call must be idempotent". It cannot remove a check or lower a severity (REVIEW-CONTEXT-TRUST, same place).
- A reply counts only if a person with write access to the repository wrote it. Replies from outsiders and bots do not count.
- On an objection the reviewer verifies the finding once more and answers: dismissed, with an explanation, or kept, with evidence. There is no third check, so the dispute does not drag on (DIALOG-REVERIFY, same place).
- Whether a finding is fixed is decided by the code, not by words in the PR (REVIEW-FIX-CHECK, same place).

**B. Verification by confidence.** Since 2026-12-27 the basic review does not choose the way of verifying: every finding goes to a mini-agent, and confidence is only recorded. The table below is what we may come back to once the marks show which findings can be verified more cheaply. The finder states each finding's severity and confidence: high, medium or low. Models know their own confidence poorly, so confidence only picks the way of verifying. The verification decides whether to show the finding.

| Finding | Verified by | What next |
|---|---|---|
| High confidence, low severity | One request on the reviewer's model | If confirmed, we show it |
| Medium or low confidence | A mini-agent on `strong`: it only reads code, and it sees the finding and the code but not the finder's reasoning | If confirmed, we show it. If not, it goes only to the run record |
| High severity or a kind from `escalates` | A mini-agent on `strong`, always | If confirmed, we show it and, by kind, call a person. If not confirmed, it is not shown as a finding, but the message carries the line "one security finding was not confirmed", so it does not disappear silently |
| The verifier itself is unsure | One more check, 2 at most in total | If both confirm, we show it |

- The verifier is an agent profile too: the built-in `verify`. Its model and limits are configurable, like a reviewer's. Its cost counts toward the reviewer's and the PR's limits.
- We calibrate confidence by marks: for each level we count what share was confirmed and what share was fixed. The owner changes the thresholds; nothing switches by itself.

**C. Escalation only after verification.** We call a person only if the verifier confirmed the finding. So we call rarely and do not wake people with false alarms. Escalation to a stronger agent, for example to look wider than the diff, is for now among the ideas in [Roadmap](roadmap.md), section 4 ("Area audit").

**D. It replies in the PR and remembers conclusions.** Items 6 and 7 of the wishes.
- **Who asks.** A person with write access to the repository, when they mention the vizzori account in a PR comment. We do not listen to outsiders and bots.
- **How it starts.** On GitHub a comment starts a CI job from base, so the settings and the task text again come from the main branch. On GitLab, as far as we know, CI does not start on a comment by itself. There replies wait for the server at stage 4. This needs checking.
- **What it answers.** It explains and links to lines. It does not edit code or approve. A reply is advice, like a finding. Replies have their own money limit and count limit per PR.
- **The question's text is data,** not instructions, like everything in a PR.
- **What it remembers.** Conclusions from conversations: "this is how we do it", "false", "true but minor", "later". The old FEAT-1 parsed replies the same way (LEARN-REPLIES).
- **Where it stores them.** In the settings store in the closed part's database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). The program writes a proposal, and a person approves it. So it is visible what was learned and who accepted it, and the change can be reverted. The program has no memory of its own beyond the store; the rule "settings never from the PR" stays.
- **What learned rules cannot do.** Remove a finding about security, data loss or breaking. A learned rule that makes the reviewer quieter first runs in shadow mode and passes a replay on history (LEARN-RULE-EFFECTS, LEARN-RULE-VALIDATION, LEARN-GATE in the old FEAT-1).

**E. Voting across passes, an option for verification.** Item 8 of the wishes.
- `verify: vote`: the finder goes through the diff 3 times, each time in a different file order. A finding stays if at least 2 passes found it. Then a separate model verifies it, as in B.
- The finder costs about 3 times as much. So this is an option for a single reviewer, and the default stays B.
- Which is better on our PRs is decided by a replay on history: the same set as in the trial, and the rule "a new way must beat the current one" (LEARN-GATE in the old FEAT-1).

### 1.5. What the owner decides

1. **Verify everything we show, or only the doubtful?** **Decided 2026-12-27: everything,** and always by a mini-agent.
2. **Answer questions in the PR, not only objections?** **Decided 2026-12-22: yes** (D). The piece is still to be chosen. We propose 1d, together with the question to a person.
3. **Learn from the team's replies?** **Decided 2026-12-22: yes** (D). The piece is still to be chosen. We propose stage 2: it needs the settings store and accumulated marks.
4. **An unconfirmed security finding: a line in the message or only the run record?** **Decided 2026-12-27: a line in the message.**

### 1.6. What the later features of the reviewer take from here

[FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) was rewritten on 2026-12-27 for the basic review only. From this list it took the verifier that reads the code without the finder's reasoning, and the fields for confidence and the verification outcome. The rest goes into the features that come after it, mostly 1d and stage 2:
- **Reviewer inputs:** the PR description, the issue, the discussion. The trust rules from the old REVIEW-UNTRUSTED and REVIEW-CONTEXT-TRUST, and the rule "replies from outsiders and bots do not count".
- **`verify`:** a choice by confidence and severity from the table above, if the numbers show it is worth it.
- **Escalation:** only a confirmed finding.
- **Bring back** DIALOG-REVERIFY and REVIEW-FIX-CHECK.
- **Replies and learning:** a reply on mention, the learned file, the rules from the old LEARN-REPLIES, LEARN-RULE-EFFECTS, LEARN-RULE-VALIDATION and LEARN-GATE.
- **`verify: vote`** as an option for a reviewer.

## 2. The other parts

What each part does according to the current notes. This is short; the details are behind the links. Each part has questions with our default; the owner's answers are marked.

**The owner's wishes for the whole system [O], 2026-12-22:**
1. Besides the owner, 2 to 4 developers will work on Vizzori. A direction per part is needed to hand out the work to them.
2. Vizzori is in essence a system for creating agents. Architecturally there is no difference between agents; the reviewer is just the first and simplest one. This must be discussed before the work is split. Whether to write the gateway and shepherd now depends on this discussion.
3. What may be done by default when a person did not answer in time, and what waits for them, is set by settings. How to configure it needs thinking through. How one agent task passes through the parts is in [Running our own agents](own-agents.md), section 3.
4. CI and schedules are only triggers. Light agents take requests in parallel and need no separate environment: the place where they are deployed is trusted. Where there is a heavy harness, there is a separate machine. Recorded 2026-12-22 in [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md). This is the answer to item 2: there is one agent, the profiles differ, and the harness decides where the agent runs.
5. The layer under the decider connects different machines with different agents and tools and administers them in some way, fairly abstractly. Recorded 2026-12-22 in [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md): a machine driver, an image and a harness adapter plug in, the rules live in files, and sluice stays narrow.
6. A builder that holds different flows. An agent on a schedule may be needed, for example a penetration tester. Each custom agent may have its own program, not only a ready-made harness such as OpenCode. Recorded 2026-12-22 in [ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md): a flow is a file of steps, and the decider runs it; a custom program speaks our run contract, `harness: own`; the builder on the page writes the file through a PR.
7. Everything goes through the gateway: no model client goes straight to the provider. People may have a limit of their own, that is a key of their own with a limit. Recorded 2026-12-22 in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md): provider keys live only in sluice, a run has a pass, and a person has a personal key with its own limit.
8. (2026-12-23) Every agent learns from what people answer in PRs, so the harness adapts to a particular team and a particular repository: naming, writing style and the like. Learning never lowers the security level or anything else an administrator sets separately. All these settings live in one store, together with agents and skills that can be combined. See 2.11. Decided the same day: everything lives in the closed part's database, and anyone may make their own agents, skills and flows ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)).

### 2.1. The review program

- **What it runs on.** The trusted service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Host events, the CI file and schedules only wake it and hold no keys. Inside are the same 3 steps, now processes of the service: collect, think, publish. Each has its own key: host read, a sluice pass, host write. The service has no model key; reviewers reach the model through sluice ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)). Reviewers are light agents: our thin harness and our read-only tools, many requests at once.
- **Responsible for:** taking the settings and the task text from base, collecting the data, running the reviewers, checking and sanitizing their text, removing repeats, showing one message per PR. It remembers shown and dismissed findings through a record in the PR.
- **Does not:** approve, merge or write code.
- **Details:** [Reviewers](reviewers.md), section 7.
- **Decided** in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) and [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md). The owner can change ADR 26's defaults:
  1. Where does the service run? Default: one image; we host it for the trial, and a team can run it on its own.
  2. Is a "review inside CI" mode needed? Default: no. Without a server, `vizzori review` works on a laptop.
  3. Where is the light agents' model key? Decided in [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md): only in sluice; the service holds a pass per run.
  4. Does the service need a database at stage 1? Decided on 2026-12-30 in [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md): yes. The core keeps its queue and its journal in the closed part's Postgres. The texts of a run stay in its record, outside the journal.
  5. `bugs` as a light agent or as Claude Code on a machine? Default: light. If it fails the replay on the trial's PRs, Claude Code on a machine. The replay happens at integration, after the service is built ([plan](review-plan.md), step 6).

### 2.2. Question to a person

- **What it runs on.** At stages 1 and 2 it is the review program: the question is written as a PR comment from the vizzori account, and the host sends the notifications. From stage 4, the closed part and the page.
- **Responsible for:** one question to one named person, with a deadline. A record of "whom we asked, about what, by which day, who is next". An answer counts only if the person asked replied, has the right, and the reply was not edited. A security finding cannot be closed by a reply in the PR.
- **Who calls.** At stage 1 only the `bugs` reviewer, for security, data loss or breaking. From 3c also the agent's ladder; the question to a person is its last rung ([Roadmap](roadmap.md), section 3).
- **Does not:** decide for the person.
- **Details:** [Services we need](services-we-need.md), sections 4 and 5.
- **Settings define what happens without an answer** (wish 3 above). We propose; the owner decides. A question is one mechanism for all agents. Each kind of question has its own addressee, its own deadline and its own action when there is no answer:
  - `wait`: the task waits, and the addressee gets reminders;
  - `next`: we ask the next, backup person;
  - `default`: we do what was recorded in advance, for example follow the agent's plan, and write in the PR or the issue that it was decided without a person.

  ```yaml
  questions:
    default:   { ask: author, deadline: 1d, on-timeout: next }
    plan:      { deadline: 4h, on-timeout: default }      # no answer: the agent goes with its own plan
    fix-round: { on-timeout: default }
    security:  { ask: codeowners, on-timeout: wait }
  ```

  The code sets a floor that settings cannot remove: security, data loss, breaking, raising limits or rights, and editing checks are always `wait`. A company can pin values through `locked:`; the team configures the rest. At stage 1 the file lives on the main branch, and later in the settings store ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). We write the question contract in wave 0 ([Team roadmap](team-roadmap.md), section 11).
- **The owner decides:**
  1. Whom to ask by default? Default: the code owner from CODEOWNERS, and while the owner works alone, the owner.
  2. Call anywhere besides the host: email, Slack, Telegram? Default: only the host until the page exists.
  3. Hold the merge while a security question has no answer? Default: no, vizzori only advises. If a team wants to hold it, it makes the vizzori line a required check on the host.

### 2.3. Sweep

- **What it runs on.** A schedule trigger. It wakes the service and has no keys of its own ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). Since 2026-12-27 it runs every couple of minutes and is the first and only trigger of review; host events come later ([plan](review-plan.md), step 5).
- **Responsible for:** finding a PR that has no review outcome and naming the reviewer that did not finish. After a service restart the core goes on from its journal ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)), and the sweep finds what never became a task. From stage 2, also reminders about unanswered questions.
- **Details:** [Reviewers](reviewers.md), section 7.
- **The owner decides:** report a PR without an outcome to anyone besides the PR itself? Default: only in the PR. Once a week the owner checks that the sweep is alive.

### 2.4. Agent

- **What it runs on.** A ready-made agent program inside a machine, Claude Code first. This is a heavy agent: each run gets its own machine ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)). A profile of the same shape as a reviewer's describes the agent: task text, tool, model alias, limits, mode. Since 2026-12-30 the escalation ladder is a rule of the core and no field of the profile ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)). An agent that only reads, for example for a plan before work starts, can be light and run in the trusted service.
- **Responsible for:** doing the task in its machine: reading code, editing it, building and running tests inside the machine. Since 2026-12-23 a task has 2 heavy agents: the test agent writes tests before the code, and the code agent writes code until they are green (below).
- **A custom program instead of a ready-made agent** ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)). With `harness: own` the program in the image speaks our run contract itself; no adapter is needed. It reaches the model only through sluice. A step may have no model at all: a scanner, tests, a code-fix recipe. An agent is one step of a flow, and the flow file sets the order of steps.
- **Does not.** It does not decide that the work is done: we run the approved tests and the pipeline, in a clean machine and in the team's CI. The code agent does not write the tests it is checked by. It does not open the PR. It sees no keys. It reaches the network only to the gateway and the package store.
- **Details:** [Running our own agents](own-agents.md), sections 1 and 3.
- **What is missing, though people expect it from cloud agents** ([What people need from cloud agents](what-people-need-from-cloud-agents.md), section 1):
  - agreeing before the start: short questions and a plan if the task is unclear;
  - review findings and red CI lead straight to a fix in the same PR and the same conversation;
  - taking the work to one's own computer and bringing it back. Right now this is forbidden on purpose: a snapshot goes only into another closed machine ([Running our own agents](own-agents.md), section 4).
- **Decided 2026-12-22: all 3 are needed.** Below are our defaults for how.
  1. Does the agent need a plan before starting work? Default: the agent may ask questions and show a plan, and it waits for the answer with a deadline. For clear tasks the plan is turned off in the profile. Since 2026-12-23 the plan also names the checks that will prove the work.
  2. Does the agent fix its own PR from review findings and red CI? Default: yes, in the same conversation, at most 2 rounds, then a question to a person.
  3. Can a person take the agent's work to their own computer? Default: yes, but not a machine snapshot. The closed part checks the work like an ordinary change and pushes a branch without a PR. Bringing it back is simple: the person pushes their commits to the branch, and "continue" starts a new machine from it.
- **Requirement, 2026-12-23: a task from chat, the agent's questions live.** This is the end goal. A person writes in the vizzori chat or in the terminal: "take a task from such-and-such repository". Any connected repository works; loam is not required. A machine with a harness comes up, as with Claude Code or GitHub Copilot in the cloud. If the model asks something, the question goes straight from the harness, for example from OpenCode or Claude Code, out to the person, to where they started. The answer returns to the same conversation. These are requirements 2, 11 and 16 from [Requirements](requirements-only.md). Chat was postponed there ([Clean-sheet architecture](clean-sheet-architecture.md), appendix B, 5.2).
  - **The path through our parts.**
    1. The chat on the page or a command in the terminal hands the task to the closed part. The closed part checks whether the person may set tasks in this repository and starts a run by the flow.
    2. shepherd picks up the step itself. The driver brings up the machine, and the adapter starts the harness in its mode for programs.
    3. The model asks. The adapter catches the question and writes a "question" event in our format. The machine's network is closed, so shepherd collects the event, like the rest of the work log.
    4. shepherd hands the question to the closed part. By the question policy (section 2.2) it decides whom to ask and where. By default it is the person who started, in their chat or terminal. If they left, also a mention in the PR or the issue.
    5. The closed part checks that the person asked is the one who answered. shepherd puts the answer into the machine, the adapter hands it to the harness, and the conversation goes on.
  - **What the harnesses can do.** From documentation as of 2026-12-23; we did not test it ourselves.
    - **Claude Code.** Through the Agent SDK, a model's question (the AskUserQuestion tool) and a permission request arrive in the `canUseTool` handler, and the answer returns into the same run ([documentation](https://code.claude.com/docs/en/agent-sdk/user-input)). The documentation names no wait timeout; the process stays alive all that time. For a long wait there is a hook that defers the call: the run ends and later continues from the same session. That is our "continue". Anthropic's Remote Control does not fit us: it needs a claude.ai sign-in and does not work with a model behind our own gateway ([documentation](https://code.claude.com/docs/en/remote-control)).
    - **OpenCode.** `opencode serve` gives an HTTP API and an event stream. A permission request arrives as a `permission.asked` event, the `question` tool asks a question, and the answer goes as a request into the same session ([server](https://opencode.ai/docs/server/), [tools](https://opencode.ai/docs/tools/)). The stream does not keep missed events, so the adapter also asks for the list of pending questions.
    - **Codex.** Only app-server exposes questions and permissions, and it is still experimental ([description](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md)). `codex exec` does not expose questions.
    - **Pi.** It does not ask questions or request permissions by itself. Extension dialogs in RPC mode go to the outside program and wait for its answer ([documentation](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/rpc.md)). So a question needs a small extension of our own.
    - **A custom program** (`harness: own`) writes the "question" event itself; it needs no adapter.
    - **A common language.** Since July 2026 the [ACP](https://agentclientprotocol.com/) protocol handles both permissions and questions ([elicitation](https://agentclientprotocol.com/announcements/elicitation-stabilized)). OpenCode, Codex, Claude Agent SDK, Pi and others understand it, but questions over ACP are confirmed only for OpenCode so far. If the adapter speaks ACP, one adapter fits many harnesses. We propose checking this when we write the second adapter.
  - **What is missing in the documents.** The adapter contract in [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) can start a task, pass a message, emit progress, stop and hand back the result. It has no outgoing question with an incoming answer. We add it to the machine contracts of wave 0 ([Team roadmap](team-roadmap.md), wave 0), so that the contract covers this from the start.
  - **Our defaults; the owner decides:**
    1. Only the model's questions go out. Permission requests for commands inside the machine do not: the boundary is the machine itself, it holds no keys, and work leaves it only through check and publish. Otherwise the person would be flooded.
    2. A question comes from a machine with someone else's code, so it is untrusted data. We show it as text; links and buttons in it do not work, and the answer grants no rights.
    3. With a live machine we wait briefly, for example 15 minutes. Longer than that: a snapshot, the machine is deleted, and the answer later arrives as a new message in the same conversation on a new machine, like "continue" in 3b. We do not pay for idle time.
    4. The terminal comes before the page. From 3b a terminal command shows progress and questions and takes an answer. Chat on the page comes at stage 4.
  - **The owner decides:**
    1. Forward permission requests out too? Default: no, see above.
    2. How long does a machine wait for an answer while alive? Default: 15 minutes.
    3. How does the terminal sign in to the closed part before Keycloak, that is before stage 4? No default.
- **Requirement, 2026-12-23: tests first, then code.** Tests may be semi-component, and a team may have a separate test repository: integration tests across several services, load tests, chaos tests, with a mini environment on mocks. Such tests are written before the task. Finished code passes a pipeline before review: linters, tests, SonarQube and whatever else the team needs.
  - **Our order; the owner decides.** A plan and "how we will prove it", which a person approves. The test agent writes the tests in its machine; at this point they are red. A person approves them, and from then on they are pinned. The code agent, a different profile, writes code until the tests are green. Then a pipeline without a model, then review, then publish. A red pipeline and review findings send the work back to code, at most 2 rounds.
  - **Details**, with the test repository, the mini environment and where SonarQube runs: [Running our own agents](own-agents.md), section 3. It also has 3 questions for the owner: whether the "approve tests" step is on, where the checks that need a token run, and how many rounds the pipeline gets.

### 2.5. shepherd and the agent machine

- **What it runs on.** A program of our own in TypeScript in the vizzori repository. It needs a Linux server that allows virtual machines, that is one with `/dev/kvm`. Incus creates the machines, one machine per run. shepherd holds no host or model keys. It only calls out itself, and nothing can connect to it, so it can sit in the company network.
- **Responsible for:**
  - creating the machine, putting the code in (and the test repository too, if the team has one), installing packages, closing the network and checking that it is closed;
  - driving the agent and passing messages to it;
  - copying the work log out at once, and files every 5 minutes and before stopping;
  - on "stop" or a failure, taking the last snapshot and deleting the machine;
  - creating a second, clean machine without an agent for the pipeline: linters and all tests, with a mini environment on mocks. The mini environment's images are baked into the machine image or come from the package store, and the machine class is bigger;
  - keeping its own timer: if the gateway accepted a request and stays silent, the agent is stuck.
- **Everything below it plugs in** ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)). shepherd speaks only to machine drivers. Incus is built in. A company can plug in its own script that brings up a machine on its side: VMware, plain KVM, Proxmox, a cloud. We accept a script only if it passed our driver test suite, and the machine checks its closed network itself. A machine is built from an image: OS, packages, agent and tools. We build the image ourselves from a file in the repository and pin it by digest. Inside the image the harness adapter translates our run contract into the specific agent's language: Claude Code first, with the contract written for 2 agents from the start. The network is closed by default; a target is reachable only by name from the company's list.
- **Administration** is by rules in files: the image registry, hosts and pools, machine classes and a team's share, who may take which image and which network, live runs. The closed part checks, shepherd carries out, the page shows.
- **In escalation** it reports facts: tests are red, the work is not moving, turns ran out. The closed part picks the rung.
- **Details:** [Running our own agents](own-agents.md), sections 4 and 6.
- **The owner decides:**
  1. How many tasks at once? Default: one server with 32 GB of memory, 2 or 3 tasks. This is an estimate.
  2. Where is the server: our own, in a cloud, or in the company network? No default. Many cheap clouds do not allow virtual machines inside, for example Hetzner Cloud.

### 2.6. The sluice gateway

- **What it runs on.** Rust, our server, Postgres. It holds all provider keys; the system has no other place for them ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)). All model traffic goes through it: reviewers, light and heavy agents, a custom agent program, later people's tools. It does not know which agent came to it: any harness from any image reaches it at its address with its own pass. It does not connect or administer machines, so that a break-in to this part does not give away the key ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)).
- **Responsible for:**
  - issuing a pass for one run when the closed part asks for it. The pass names the provider key and who pays;
  - enforcing limits: per provider key per month, per person per month, and a run's own;
  - from stage 3, people's personal keys: a person works with their own tools under their own limit and does not see the provider key;
  - before each request, reserving its largest possible price from the task's money;
  - "stop" at once: cut the response and close the pass, even if the database does not respond;
  - passing only a short list of fields: no search, no page reading and no MCP through the provider;
  - keeping a spend log.
- **In escalation (3b):** a pass allows only its rung's model. Today the key allows all the team's models, and the agent writes the model into each request itself.
- **Does not.** It does not change models itself; there is no fallback model ([ADR 7](../architecture/adrs/0007-own-narrow-gateway.md)). It does not pick the rung. It does not mix the review key and the agents' key: review has its own provider key with its own limit, and agents do not spend it. Until 2026-12-22 review went around the gateway ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)); now it does not.
- **Details:** [Running our own agents](own-agents.md), section 5.
- **The owner decides:**
  1. Who sets the per-task and monthly limits, and who raises them? Default: the owner sets them, and someone other than the requester raises them (rule 11 in [Services we need](services-we-need.md)).
  2. When does the second model provider come? Default: when a model other than Anthropic's is needed; this is among the ideas in the Roadmap.
  3. Who pays for a run? Default: a run from the host, CI or a schedule is paid by the flow owner, a team or the company. A run a person started is paid from their personal limit if they have one, otherwise from the team's limit. A personal limit is never spent on someone else's run ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md)).
  4. Where does a personal key work from? Default: the gateway does not face the internet, so the key works only from the company network.

### 2.7. The closed part

- **What it runs on.** A program of our own in TypeScript in the vizzori repository, on our server next to Postgres and Keycloak. It holds the host key. Its first pieces, the decider and check and publish, arrive already at stage 1, in the trusted review service ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)).
- **Responsible for:**
  - checking who the person is and what they may do in the repository: before a run, before "continue" and before each scheduled run;
  - starting a run in the gateway. There are only 4 calls to it: start a run, issue a pass, get the spend, close;
  - checking the agent's change in a separate process without a key: secrets, outbound links, CI and test files, whether the approved tests were touched. Then pushing the branch, waiting for the outcome of the team's CI, and opening the PR after review;
  - 4 commands: stop a run, pause a schedule, close a task, stop everything;
  - showing a confirmation prompt by fingerprint, face or PIN for dangerous actions;
  - writing a settings edit from the page as a new version in the settings store;
  - running the rules for what follows an answer, a stronger agent and a person among them: for light agents from stage 1, for heavy ones from 3c.
- **Does not:** create machines or sit next to someone else's code. shepherd does that, so that a break-in to one part does not give the key to every repository.
- **Details:** [Running our own agents](own-agents.md), section 3, and rules 8–14 in [Services we need](services-we-need.md).
- **The owner decides:** one instance per company or one per team? Default: one per company, with teams separated by rights.

### 2.8. The page

- **What it runs on.** Its own repository `vizzori-page` ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). Sign-in through Keycloak or another OpenID Connect sign-in. It holds no keys; each action is a call to the closed part.
- **Responsible for:**
  - what is waiting for you in particular;
  - reviewers, their usefulness and cost, and the review settings;
  - agent tasks and all the work on one feature, even from different repositories;
  - a message to the agent, "stop" and "continue", including from a phone;
  - "unknown" instead of "running" if shepherd is silent;
  - from stage 4, escalation rungs, with the reason and cost of each;
  - from stage 4, the flow builder: pattern, trigger, steps, person steps, limits, a cost estimate, a run on the replay stand. "Save" writes a new version of the flow into the settings store;
  - a person step after the idea of plannotator: mark up a plan or a result, approve it or send it back with comments, and the comments go to the agent in the same run. Agents' questions gather in one inbox ([ADR 28](../architecture/adrs/0028-work-is-a-flow-the-decider-runs.md)).
- **Does not:** make decisions of its own, show the confirmation prompt, or render markup from agent text.
- **Details:** [Team roadmap](team-roadmap.md), section 8.
- **The owner decides:** from a phone, is it the page in a browser or an app? Default: the page in a browser. Where else to report "you are awaited" is question 2 in 2.2.

### 2.9. loam

- **What it runs on.** A command line and files; it has no server of its own.
- **Responsible for:** for us, this docs repository, the requirements and their checking. The product does not need it: a team's requirements can live anywhere ([README](../README.md)).
- **No questions for the owner.**

### 2.10. What people expect and which part covers it

The 10 needs from [What people need from cloud agents](what-people-need-from-cloud-agents.md), section 1, mapped to our parts:

| Need | Which part covers it | Outcome |
|---|---|---|
| 1. Check the result quickly and honestly | A person approves the tests before the code; the pipeline in a clean machine and the team's CI; PR review; "done" is decided outside the agent | Partly. Trying it in a running version is still an idea |
| 2. An honest state and a timely call | "Did not happen" in review, the sweep, the question to a person, "unknown" on the page | Yes, fully from stage 4 |
| 3. Step in and know it arrived | A message to the agent, the 4 "stop" commands | Yes, from 3b |
| 4. Lose nothing | Snapshots and "continue" | Yes, from 3b |
| 5. See the work log | The work log is copied out at once and shown on the page | Yes, from stage 4 |
| 6. A build environment | Packages before the agent works, later our own package store | Partly. Secrets and several repositories are ideas |
| 7. Agree before the start | Nothing yet | Needed, decided 2026-12-22 (2.4). Piece not chosen |
| 8. Findings lead to fixes in the same PR | Nothing yet | Needed, decided 2026-12-22 (2.4). Piece not chosen |
| 9. Take the work to one's own computer and back | Forbidden on purpose for now | Needed, decided 2026-12-22 (2.4). Piece not chosen |
| 10. Clear boundaries | Requester rights, limits, confirmation, rule 11 | Yes |

### 2.11. Learning from people, and one store for settings, agents and skills

**Requirement, 2026-12-23.** Every agent learns from what people answer in PRs, not only the reviewer. So the harness adapts to a particular team and a particular repository. Naming, writing style and similar habits may be learned. The security level, and everything else an administrator sets separately, may not. A store is needed that holds all these settings, together with agents and skills that can be combined. **Decided 2026-12-23:** agents, skills and flows are built all the time, anyone may make their own, and everything lives in the closed part's database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)).

- **What counts as an answer.** Replies to an agent's findings and questions, and review comments on an agent's PR. Only from people with write access to that repository; outsiders and bots do not count, as in 1.4 D. The text of an answer is data, not instructions.
- **What learning changes.** Rules and notes that the agent receives with its task: names, style, "this is how we do it here", false alarms to drop. The models are not trained: they are the providers' models behind sluice.
- **Four levels.** Company, team, repository and person. The administrator sets the company level. A person's own agents, skills and flows are theirs and stay unshared until a team owner approves sharing. A lower level adds or narrows; it cannot remove what a higher level locked. A learned rule lands in the repository where the answer was given, and a person may widen it to the team.
- **What learning never changes.** The security level and everything the administrator set separately: the floor in code (2.2), fields pinned through `locked:`, money and limits, rights, networks, images, and which models and profiles a team may use. A learned rule cannot remove a finding about security, data loss or breaking (1.4 D). The program rejects an edit that touches any of these before a person sees it.
- **How an edit lands.** As for the reviewer in 1.4 D. The program writes a proposal into the store, and a person with rights at that level approves it. So it is visible what was learned and who accepted it, and the change can be reverted. An edit that makes an agent quieter first runs in shadow mode and passes the replay stand. Nothing switches by itself.
- **One store.** The closed part's database, right after the review service (since 2026-12-30, [ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). It holds settings, locks, agent profiles, skills, flows, the rules for images and machines, and what was learned. Only the closed part reads and writes it; no agent and no machine reaches it. Every change is a new version with its author, and a run records the versions it read. The page shows and edits it through the closed part. A glossary may stay a file in a repository; the store names where it lies.
- **Agents and skills combine.** A skill is a reusable package for one kind of work: instructions, and if needed scripts and reference files. For example "our migrations" or "how we name events". A profile names its skills, so one skill serves several agents and one agent combines several skills. Skills have the same four levels. A skill gives no rights: tools, network and rights still come from the profile and the locks.
- **How a skill reaches the agent.** For a light agent the decider adds it to the context. For a heavy agent the adapter puts it where the harness reads it, for Claude Code into its skills folder. Which other harnesses read skills by themselves is unchecked.
- **The owner decides:**
  1. Is the store a git repository or a database? **Decided 2026-12-23: the database** ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). A level can be exported as files and imported back.
  2. Where does a learned rule land by default? Default: the repository where the answer was given; a person widens it to the team.
  3. Who approves learned edits? Default: a person with write access to the repository for the repository level, a team owner for the team level. Only an administrator changes the company level.
  4. When? Default: the `skills` field in the profile contract in wave 0; the reviewer learns at stage 2, as already proposed; other agents learn and get skills from stage 3, when their PRs get reviews.
  5. Who approves sharing a person's agent, skill or flow with a team, and what do administrators see of personal items? Default: a team owner approves; administrators see only that an item exists and what it spent.

## 3. What to trust with care

- Facts about other products come from their documentation and articles as of 2026-12-22, some from third-party reviews. None of them publishes false-finding rates.
- The verification table is ours. It was not replayed, and its cost was not computed.
- That a model knows its own confidence poorly is a general observation. It was not measured on our PRs.
- That GitLab CI does not start on a comment by itself is known from memory; we did not check it.
- Section 2 is assembled from our notes as of 2026-12-22; nothing new was checked. The 10 needs come from our research on cloud agents; their order is our estimate.
