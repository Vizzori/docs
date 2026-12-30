# The page of one pull request and its run

Date: 2026-12-30. **A proposal; who may open a run is settled together with the roles** (section 6). It describes the page that shows how the review of one pull request went. It has a screen of its own in [the common mock-up](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn), a private artifact in Russian with invented data. The names of steps, runs and facts are those of [the plan of the core](core-plan.md) and of the [reviewer's contract](reviewer-contract.md). What these plans call a flow is called a harness on the page since 2026-12-30; here "harness" still means the program that drives agents inside a machine, such as OpenCode.

**Decided 2026-12-30.** An agent only answers, and the core decides what happens next. The work of every agent is shown: when four agents reviewed a pull request, a person sees four and not "one reviewer". An answer of an agent that nobody checked, neither another agent nor a person, never goes into the pull request; it is shown on this page with the mark that it was not verified.

**Asked for by the owner on 2026-12-30:** a pull request can be sent to a person for review, and a flow can work together with the pipeline of the team, for example its tests.

## 1. What the page shows

A person comes from the list of pull requests on the start page.

| Part of the page | What is there |
|---|---|
| **Runs** | One review for each push, with a switch between them |
| **Head** | How the review ended, how many runs of agents there were and of which reviewers, money against the budget, time, files read out of files changed |
| **Findings** | Each one with its state: shown, refuted, not confirmed, not verified, or confirmed but from a reviewer in shadow mode. A chosen finding shows its way through the graph: who found it, who verified it, why it was shown or not |
| **A person** | Whether somebody was asked to review, and what they answered. A button sends the pull request to a person: whom, and what to look at |
| **Graph** | It begins with the trigger and what happened. Then every step of our program, every run of an agent, the pipeline of the team and the person who reviews. The four look different. Each arrow has its reason |
| **Details of a run** | Who, model, effort; why it was started; what it got; what it answered and what was missing; which files it opened; how it ended; answers of the model, time and money, each against its limit |
| **Inside a machine** | A heavy run is one node. It opens into a graph of the agents that worked in it, as the harness told it |

**Rules of the page:**

1. What could not be read is shown as "unknown", never as zero and never as "running". A sum with an unknown part says "at least".
2. A run that did not start is drawn too, with the reason: no money, a newer push, waits for its turn.
3. "Did not happen" is never shown as "no findings".
4. An agent's words are plain text. Markup, links and commands in them do nothing.
5. What our program measured and what an agent said about itself stand apart. All that is inside a machine is told, not measured, and the page says so.
6. When a harness does not report what happened inside, the page says that, and not "one agent".

**States of a run:** works, waits, done, partial, failed, skipped, stopped by a newer push, unknown, not begun.

**The pipeline of the team.** When a team turns this on, the review waits for it on the same commit, 30 minutes by default. The result goes to the reviewers, and it is one of four: green, red with the output of the tests that fell, did not finish in time, or there is no pipeline for this commit. None of the four stops the review. vizzori does not start the pipeline and does not count its cost.

- The settings name the pipelines to wait for. Without that, a pipeline that wakes vizzori and vizzori would wait for each other.
- The output of the tests is a stranger's text. The page shows it as plain text and reads it at the code host; the journal does not hold it.

**A person who reviews.**

- They are asked in two ways: by the flow, or by hand with the button on this page. The flow asks once the message is written. When it also waits for the pipeline, it asks only after green tests. The button does not depend on the pipeline.
- A request by hand is a task of its own with one step, because the finished run is closed. The page draws both as one graph and says that the request grew out of the run.
- The author of the pull request is not in the list of people to ask. Whoever asked by hand can take the request back as long as there is no answer. The graph keeps the request and shows who took it back. A request that was there before ours, for example from the rules of the repository, stays.
- The answer counts for one commit. A new push needs a new request. When the code host does not say for which commit somebody approved, and the core cannot tell, the page says "approved, not counted: unknown for which commit", and the person is asked again. This state is not drawn in the mock-up, where every example is at GitHub.
- The message in the pull request does not wait for them, so the author sees the findings at once.
- They approve or send back at the code host, under their own account, and vizzori reads the answer. It never approves for anybody: that is a requirement of [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/spec.md).
- They get the request, a link to this page, the findings and the result of the tests.
- When they are silent for a day, vizzori reminds them once and tells the author.
- The person who is asked finds the request on their start page.

The graph goes from top to bottom. On a phone it becomes a list with the same order and the same reasons. `select` and `message` are one node, because nothing can happen between them. A step with nothing to do is named in one line and not drawn.

## 2. The examples in the mock-up

| Example | What it shows |
|---|---|
| Small | One agent, no findings |
| Big, in parts | 17 nodes: the trigger, four parts, the joints, a reviewer in shadow mode whose finding is verified last and stays out of the pull request, six verifiers |
| Something was missing | The previous version is brought and the reviewer runs again; an unsure verifier gets a file, then a second verifier is asked |
| The money ran out | A partial run, a failed one with an unknown cost, runs that did not start, findings nobody verified |
| Runs now | Three pushes: one works and has a silent machine, one was stopped, one is done |
| An agent on a machine | OpenCode with three helpers inside, and a program of a team that reports nothing |
| Did not happen | The gateway did not answer twice |
| Tests and a person | Three pushes. The tests are red: the reviewer gets their output, nobody is asked. The person sends the pull request back. The person has not answered yet |
| You are asked | The page as the person who reviews sees it. The pipeline did not finish in time |

## 3. Where each thing comes from

The page asks the closed part, and the closed part puts the journal and the records together. The browser reads neither by itself.

| On the page | Source |
|---|---|
| Which trigger started it, and what happened | Journal, once triggers have names there: section 12.1 of the plan of the core and [Agents and triggers](agents-and-triggers.md) propose it |
| Runs of a pull request, their commits | Journal of the core: a task for each commit, all of them in one call |
| Nodes, arrows, reasons | Journal: `from`, `because`, `rule` of each run |
| Who, model, effort | Journal: the profile with its version, the model that answered |
| What a run got | Hashes from the journal. The names of files and skills from files beside the record of the run |
| What it answered, its words, files and searches | Record of the run, written by the reviewer's side |
| Status, cause, what was missing, the last sign of life | Journal |
| The way of a finding | Journal: the runs it came from, and why it was dropped or left out |
| What a program step did | Journal, in a few numbers |
| Money, and what was counted when the cost is unknown | Journal, which has the cost from sluice |
| Limits of a run, budget of the review | Journal: the limit set aside before the run |
| Agents inside a machine | Journal: `inside`, told by the harness adapter |
| Which settings applied | Journal: the version of the flow, the version of each level of the settings, and from which level a rule came |
| Result of the pipeline | Journal, once step 8a of the core is there, see section 4 |
| Output of the tests that fell | The code host, at that moment |
| Who was asked to review, by whom, and the answer | Journal, once step 8a of the core is there. The words of the person come from the code host |
| Author of the pull request | Journal |
| Its title, and whether this person may read it | The code host, at that moment |

## 4. What is not recorded yet

**From the core.** Section 3.8 of its plan has every field that agents and our program need. Only the first steps of the core are written, on a branch that is not merged. Two things came later, and the plan of the core proposes them as its step 8a:

1. **A step that waits for the pipeline of the team** and reads its result.
2. **A question of the kind "review this pull request"**: who was asked and by whom, when, until when, and the answer that was read at the code host.

**Decided 2026-12-30: the findings of a reviewer in shadow mode are verified too, and this can be turned off.** They are verified last, from the money that is left. When nothing is left, or when it is turned off, they are recorded as not verified. That it is on by default is our reading.

**From the reviewer:**

1. A number for each finding that stays the same in the record, so that the journal can point to it.
2. For each opened file, whether it belongs to the change.
3. In the record of today a finding and its verification share one run. The page needs them apart, which is step 6 of the contract.

**From a harness adapter:** for each inner run its name, who started it, the model, begin, end and how it ended. A short text about its task and its answer is welcome and not required. The cost of each inner run stays unknown when the harness does not say it; sluice knows only the sum for the pass, and by model.

## 5. Who may see a run

**Not decided. The owner settles it together with the roles (2026-12-30).** What follows is our proposal.

The page holds names of files, pieces of code and the words of agents about it. So it is as closed as the repository.

- The right is asked at the code host each time the page is opened, and is not stored. When the host does not answer, the text is not shown.
- An administrator gets no exception. Without a right to the repository they see the graph and the numbers, and no text, no names of files and no title.
- Findings about security that nobody confirmed are on this page with their text. The message in the pull request still has only one line about them.
- The page sorts nobody by spending ([ADR 18](../architecture/adrs/0018-spend-shown-by-outcome.md)).

**How vizzori tells who may see it.** It has to know the person's login at the code host. With the login and the token that the administrator gave, it asks the host whether this login may read the repository. How a person is tied to a login is not decided; one way is that the person connects their account once, after signing in. It is question 12 of the [page's plan](admin-plan.md) and is settled together with the roles. The page of a run cannot be built before that.

## 6. What the owner decides

The numbers are those in the mock-up.

19. **Who may open a run?** **Put off on 2026-12-30: settled together with the roles.** Our advice stays: whoever can open the pull request at the code host at that moment. An administrator without this right sees the graph and the numbers only.
20. **Are findings shown that are not in the pull request?** Refuted, not confirmed, not verified ones, and those of a reviewer in shadow mode. **Answered on 2026-12-30: yes, in the person's cabinet on the page.** Each has its mark, and the list of pull requests says how many there are. The pull request itself still shows only confirmed ones.
21. **How long are the texts kept?** **Answered on 2026-12-30: it is a setting, 90 days after the pull request is closed by default.** It covers the words of agents and the names of files. The graph and the numbers stay. The journal holds no text and no name of a file, so deleting them later leaves the graph whole. That the company sets it, and not a team, is our default.
22. **May a program run on a machine that starts agents inside and hands over only the result?** Our default, no question to the owner now: yes, and the page says that the inside is unknown. It comes up again when the first such program is connected.
23. **Are there buttons here, such as "stop" and "run again"?** **Answered on 2026-12-30: not for now.** Whether they are worth having is looked at later. The button that sends the pull request to a person is the only one.
24. **When is a person asked to review?** **Answered on 2026-12-30: both ways, by the flow and by hand with the button.** That the plain flow `review` asks nobody by itself, and that a flow asks only when the tests are green, are our defaults.
25. **Does vizzori start a pipeline itself?** **Answered on 2026-12-30: at first it only reads the result. Starting one is added later,** as a switch on the step, "start it when it was not started". A pipeline has no trigger of its own: the flow starts it on reaching the step, and only when this commit has no run yet. So the switch changes neither the flow nor the triggers.

## 7. What to trust with caution

- No part of this page is written, and no real review has been drawn with it. The data of the examples is invented, the sums too.
- We have not tried what OpenCode tells about its helpers. The inner graph in the mock-up is what we would like to get.
- 17 nodes are readable on a wide screen and on a phone. Three reviewers on eight parts would be more than 30, and that was not drawn.
- 30 minutes for the pipeline and one day for a person are our numbers.
- We have not checked whether GitHub and GitLab answer the question of section 5 with the token the administrator gives.

**Which rights this needs,** by the documentation of the code hosts, read on 2026-12-30 and not tried:

| What | GitHub App | GitLab token |
|---|---|---|
| Result of a pipeline | Checks, read | `read_api` |
| Output of a test that fell | Actions, read | `read_api` |
| What a person answered | Pull requests, read. A review names its commit | `read_api`. The documented answer does not name the commit of an approval |
| Ask a person to review | Pull requests, write | `api` |
| Start or restart a pipeline, later (question 25) | Actions, write. A start takes a branch or a tag, a commit is not mentioned, and the file of the pipeline has to allow it | `api` |

Sources: [rights of a GitHub App](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps), [starting a workflow](https://docs.github.com/en/rest/actions/workflows), [reviews at GitHub](https://docs.github.com/en/rest/pulls/reviews), [scopes at GitLab](https://docs.gitlab.com/security/tokens/access_token_scopes/), [approvals at GitLab](https://docs.gitlab.com/api/merge_request_approvals/). The pages of GitLab name no scope for each call; the column follows from what its scopes are described to allow. A pipeline that reports to GitHub only through the older commit statuses may need one more right; that was not looked up.
