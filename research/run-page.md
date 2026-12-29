# The page of one pull request and its run

Date: 2026-12-30. **A proposal; the owner has answered its questions, except who may open a run, which is settled together with the roles** (section 6). It describes the page that shows how the review of one pull request went. It has a screen of its own in [the common mock-up](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn), a private artifact in Russian with invented data. The names of steps, runs and facts are those of the plan of the core and of the reviewer's contract. Both are on branches of their own and not merged yet.

**Decided 2026-12-30.** An agent only answers, and the core decides what happens next. The work of every agent is shown: when four agents reviewed a pull request, a person sees four and not "one reviewer".

## 1. What the page shows

A person comes from the list of pull requests on the start page.

| Part of the page | What is there |
|---|---|
| **Runs** | One review for each push, with a switch between them |
| **Head** | How the review ended, how many runs of agents there were and of which reviewers, money against the budget, time, files read out of files changed |
| **Findings** | Each one with its state: shown, refuted, not confirmed, not verified, or confirmed but from a reviewer in shadow mode. A chosen finding shows its way through the graph: who found it, who verified it, why it was shown or not |
| **Graph** | Every step of our program and every run of an agent. The two look different. Each arrow has its reason |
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

The graph goes from top to bottom. On a phone it becomes a list with the same order and the same reasons. `select` and `message` are one node, because nothing can happen between them. A step with nothing to do is named in one line and not drawn.

## 2. The examples in the mock-up

| Example | What it shows |
|---|---|
| Small | One agent, no findings |
| Big, in parts | 16 nodes: four parts, the joints, a reviewer in shadow mode whose finding is verified last and stays out of the pull request, six verifiers |
| Something was missing | The previous version is brought and the reviewer runs again; an unsure verifier gets a file, then a second verifier is asked |
| The money ran out | A partial run, a failed one with an unknown cost, runs that did not start, findings nobody verified |
| Runs now | Three pushes: one works and has a silent machine, one was stopped, one is done |
| An agent on a machine | OpenCode with three helpers inside, and a program of a team that reports nothing |
| Did not happen | The gateway did not answer twice |

## 3. Where each thing comes from

The page asks the closed part, and the closed part puts the journal and the records together. The browser reads neither by itself.

| On the page | Source |
|---|---|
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
| Author of the pull request | Journal |
| Its title, and whether this person may read it | The code host, at that moment |

## 4. What is not recorded yet

**From the core:** the limits a run was started with (answers of the model, time, money). Everything else this page needs is in its plan, section 3.8, and none of it is written in code.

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

**How vizzori tells who may see it.** It has to know the person's login at the code host. With the login and the token that the administrator gave, it asks the host whether this login may read the repository. How a person is tied to a login is not decided; one way is that the person connects their account once, after signing in. It is question 12 of the page's plan and is settled together with the roles. The page of a run cannot be built before that.

## 6. What the owner decides

The numbers are those in the mock-up.

19. **Who may open a run?** **Put off on 2026-12-30: settled together with the roles.** Our advice stays: whoever can open the pull request at the code host at that moment. An administrator without this right sees the graph and the numbers only.
20. **Are findings shown that are not in the pull request?** Refuted, not confirmed, not verified ones, and those of a reviewer in shadow mode. **Answered on 2026-12-30: yes, in the person's cabinet on the page.** Each has its mark, and the list of pull requests says how many there are. The pull request itself still shows only confirmed ones.
21. **How long are the texts kept?** **Answered on 2026-12-30: it is a setting, 90 days after the pull request is closed by default.** It covers the words of agents and the names of files. The graph and the numbers stay. The journal holds no text and no name of a file, so deleting them later leaves the graph whole. That the company sets it, and not a team, is our default.
22. **May a program run on a machine that starts agents inside and hands over only the result?** Our default, no question to the owner now: yes, and the page says that the inside is unknown. It comes up again when the first such program is connected.
23. **Are there buttons here, such as "stop" and "run again"?** **Answered on 2026-12-30: not for now.** Whether they are worth having is looked at later.

## 7. What to trust with caution

- No part of this page is written, and no real review has been drawn with it. The data of the examples is invented, the sums too.
- We have not tried what OpenCode tells about its helpers. The inner graph in the mock-up is what we would like to get.
- 16 nodes are readable on a wide screen and on a phone. Three reviewers on eight parts would be more than 30, and that was not drawn.
- We have not checked whether GitHub and GitLab answer the question of section 5 with the token the administrator gives.
