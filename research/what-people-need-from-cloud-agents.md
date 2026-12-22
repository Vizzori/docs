# What a person needs when cloud AI agents write code for them

Date: 2026-12-20. The question is treated in general, not tied to any project. It continues in [What companies build](how-companies-build-cloud-agents.md), with rumors and research about cloud agents.

**How it was done.** 7 AI agents read documentation, changelogs, reviews, articles and company reports in parallel. Another agent then tried to refute the 48 main claims against primary sources: 30 held, 12 were refined, and 6 were corrected as wrong or misleading. Nobody tried the products by hand: this is what is written about them.

**How to read it.**
- Documentation pages usually have no date. Where a link has no date next to it, this is the state on 2026-12-20.
- "Not found" means "not on the pages we read", not "does not exist".
- Companies' figures about themselves are not checked by anyone.
- Strength of evidence: **strong** means different kinds of sources agree (complaints across products, research, the products' own decisions); **medium** means there is data, but few people, one product or not quite about the cloud; **weak** means single voices or our own inference.
- Votes and scores in different products' trackers cannot be compared with each other: the number of people differs.
- This was written by a Claude agent, and Anthropic's Claude Code is one of the products compared. Anthropic's data is marked as vendor data.

---

## 1. Answer

A person needs **a conversation with an agent that works somewhere else**, not a report on a finished attempt. They want to hand over the job, close the laptop, look in at any moment, correct or stop it, and at the end quickly make sure everything works.

Over 2026 almost all major products moved toward this (our inference from their changes). Their center is neither the repository nor the run, but a long session. It [outlives the machine](https://ampcode.com/docs/markdown/orbs/sizes-and-costs), [opens from different devices](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/) and [continues after the pull request](https://code.claude.com/docs/en/claude-code-on-the-web) (PR).

People work in two ways, and one person switches between them:
- **"hand it off and leave"**: the task is clear, and only the result matters;
- **"do it together"**: the task is unclear, and the person watches, corrects and argues.

### Ten needs by importance

The order is our estimate: how often the need comes up and how bad it is when it is not met.

| # | What is needed | Why | Strength |
|---|---|---|---|
| 1 | **Check the result quickly and honestly**: proof that it works and a way to try it yourself | Writing became cheap, and checking became expensive. The agent says "done" when it is not | Strong that this is the main pain. Weak on which proof helps |
| 2 | **An honest state and a timely call**: working, waiting for me, stuck, crashed, done | The loudest complaint specific to the cloud is "it spins, but nothing happens" | Strong |
| 3 | **Step in and know it got through**: write, answer, stop | People step in most often when the agent misunderstood or went the wrong way | Strong that it is needed. Weak that it improves the outcome |
| 4 | **Lose nothing**: the conversation and the files outlive the machine | Few complaints, but each is serious: hours of work and unpushed commits are lost | Medium |
| 5 | **See the work log when you want**, at the level of detail you choose, and have a full record | Not everyone watches, and not always. But when details are hidden with no way back, people get angry | Strong that access is needed. Weak that watching improves the result |
| 6 | **An environment where the project builds and is checked**: secrets, network, packages, several repositories | Without it the agent works blind, and the person learns about it from a bad result | Strong |
| 7 | **Agree before the start**: short questions, and a plan where the task is unclear | A misunderstanding is cheaper to catch before the work | Medium |
| 8 | **Review comments lead to fixes in the same conversation and the same PR**, failed checks included | Otherwise you explain everything again each time | Medium |
| 9 | **Take the work to your own machine and hand it back**, with the context and uncommitted files | The last steps and manual checks are often done on one's own machine | Medium |
| 10 | **Clear boundaries**: who sees, whose rights the agent works with, who approves, what it costs and when it stops | In a team, someone else's message can act with your rights, and the bill comes as a surprise | Medium |

What this rests on:

1. **Checking.** A typical complaint: the agent said "done", I go to look, and [half the time something is wrong](https://news.ycombinator.com/item?id=49208355) (2026-08-07). In 20,574 real sessions, 23% of the problems people noticed were [the agent's wrong report about itself](https://arxiv.org/abs/2605.29442) (2026-08-31, local agents). About half of the PRs that passed the tests [maintainers would not have accepted](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) (2026-03-10, 4 people, agents up to the end of 2025). In the .NET team, 9 PRs started from a phone during one flight gave colleagues [5–9 hours of review](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) (2026-03).
2. **State.** A session [hangs for more than 30 minutes, the "stop" button does not work, and money keeps going](https://github.com/anthropics/claude-code/issues/11018) (since 2025-11, open). Similar issues exist at [Cursor](https://forum.cursor.com/t/176705) and [Codex](https://github.com/openai/codex/issues/55890). In a Microsoft study with 16 developers, a tool with a plan, a log and a status panel raised the number of tasks closed per minute [by 63%](https://arxiv.org/abs/2609.33113), and people noticed better that the agent had finished or was waiting (2026-09-27). But it did not noticeably add to the sense of control or trust. Factory, Warp, GitLab, OpenHands and Claude Projects added a "waiting for you" section.
3. **Stepping in.** Among 203 developers, 65% step in when the agent [misunderstood or went the wrong way](https://arxiv.org/abs/2611.10058) (2026-11-06). Experienced people approve less and interrupt more often: [about 9% of turns against 5% for newcomers](https://www.anthropic.com/research/measuring-agent-autonomy) (2026-02-18, vendor data, local work).
4. **Losses.** At Claude Code [the container did not start, and hours of work were lost](https://github.com/anthropics/claude-code/issues/63714) (2026-05-29). At Codex [unpushed commits were locked in an unreachable environment](https://github.com/openai/codex/issues/54666) (2026-10-16). The complaints have few votes, 8 each.
5. **Work log.** See section 6.
6. **Environment.** A request for safe secrets in the cloud got [186 votes](https://github.com/anthropics/claude-code/issues/32733) at Claude Code. Since then [secrets stored outside the machine](https://code.claude.com/docs/en/cloud-environments) have appeared, but not for every case. At .NET the success rate rose from 41.7% in the first month to about 71%. The author ties this to the choice of tasks, instructions, environment setup and better models.
7. **Agreement.** Approving each action barely works: in an Anthropic study, a planted dangerous command was caught by [13.6%](https://claude.com/blog/auto-mode-default-in-claude-code) of 1,053 participants (2026-08-07, vendor data, local work). By the same product's statistics, people reject plans in 39% of cases and requests for single actions in 3%. It seems people really do read plans.

Needs 8–10 are covered in sections 2, 4 and 5.

---

## 2. The person's journey

### Before the start

**Wants:** to state the task in their own words where they already are (an issue in the tracker, Slack, a phone, a terminal). To know the agent understood it right. To be sure the agent has everything it needs to build.

**Today:**
- You can start from almost anywhere: the web, a phone, a terminal, an editor, a chat, a tracker, a schedule. HubSpot, Stripe and Shopify start from chat or GitHub. HubSpot explains this by saying [people are already there](https://product.hubspot.com/blog/cloud-coding-agents-at-hubspot) (2026-01-23).
- A plan is optional almost everywhere. It is required in [Factory's Spec Mode](https://docs.factory.com/autonomy-and-safety/specification-mode.md). Jules, which is shutting down, always showed a plan, but [approved it by itself on a timer](https://jules.google/docs/review-plan/) if the person left.
- Questions at the start help if the task is vague: success rose [from 55% to 61–70%](https://arxiv.org/abs/2603.26233), and [three good questions helped as much as five](https://arxiv.org/abs/2604.14624) (both studies used a simulated user). A bad plan is [worse than none](https://arxiv.org/abs/2604.12147).
- Codex also sets up the environment in the conversation: it looks at the repositories, installs tools and [asks for what is missing](https://learn.chatgpt.com/docs/environments/cloud-environments).

**Missing:** a clear "this task is within the agent's reach or not" and an honest "the project will not build here, and here is why".

### While it works

**Wants:** to leave and not worry. When looking in, to understand within seconds where the agent is and whether it is heading the right way. On seeing something wrong, to say one sentence.

**Today:**
- All 6 main products let you follow a working agent: Claude Code, Copilot, Codex, Cursor, Devin, Factory. Steps are usually collapsed but can be expanded.
- A message sent mid-task now comes in three kinds: **"fix it now"** (arrives after the current step), **"do it later"** (a queue) and **"a side question"**, which does not get in the way of the work. [Codex](https://learn.chatgpt.com/docs/prompting) lets you choose. The [Cursor](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) API answers whether a message was accepted or is queued.
- A closed tab does not stop the work, for example [at Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web).

**Missing:** certainty that "stop" and a message got through, especially [from a phone](https://github.com/anthropics/claude-code/issues/71603).

### When it is stuck

**Wants:** to be called once, for a reason, with a ready question. To answer from a phone. For the question to wait for an answer instead of killing the work.

**Today:**
- Cursor sends a signal to the phone, and in Slack it [asks the right person](https://cursor.com/changelog/multiplayer-slack) and posts in the channel what it is waiting for (2026-12-07).
- Devin gathers similar requests [into one card](https://docs.devin.ai/release-notes/2026.md) (2026-11-12).
- Factory first asks a coordinator, and asks a person [only when the decision is theirs](https://docs.factory.com/workstreams/steer.md).
- At Claude Code, a cloud session waiting for permission to use an external service [can expire while it waits](https://code.claude.com/docs/en/claude-code-on-the-web).
- Cursor explains why a cloud agent must be more independent: a stuck one [can stand idle for hours](https://cursor.com/blog/cloud-agent-lessons) (2026-06-02).

**Missing:** a difference between "the build takes long" and "it hung". Funnel engineers write that waiting for checks [looks exactly like hanging](https://funnel.io/devblog/mention-and-it-starts-building-a-coding-agent-that-lives-in-slack) (2026-12-10).

### When it is done

**Wants:** to understand in a couple of minutes what was asked, what was done, what proves it and where to look first. To try it themselves. To send it back with comments.

**Today:**
- Proof: video and screenshots ([Cursor](https://docs.grok.com/build/agents-window/cloud-agent/capabilities), [Devin](https://docs.devin.ai/work-with-devin/testing-and-recordings.md)), a check report in the PR ([Factory](https://docs.factory.com/automations/automated-qa.md), [OpenHands](https://docs.openhands.dev/openhands/usage/use-cases/qa-changes.md)), a running app at a private address ([Codex](https://learn.chatgpt.com/docs/environments/cloud-environments), [Copilot](https://github.blog/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/)).
- Line comments go to the agent, and it fixes the same PR. It fixes failed checks by itself, but with a limit: at Cursor [no more than 10 times per PR](https://docs.grok.com/build/agents-window/cloud-agent/capabilities) (Teams and Enterprise plans), at Stripe [no more than two runs](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents). Then a person is called.
- Taking the work to your own machine ranges from a patch and a branch to a shared machine over SSH.

**Missing:** proof you can trust. One developer had 543 tests pass and the screenshots looked fine, yet the page [was plainly broken](https://christophermeiklejohn.com/ai/zabriskie/agents/reliability/2026/05/03/click-the-button.html) (2026-05-03).

### After the merge

**Wants:** a month later, to understand why the code is the way it is and who is responsible for it. For the agent not to repeat the same mistake.

**Today:**
- Copilot puts [a link to the session record](https://github.blog/changelog/2026-03-20-trace-any-copilot-coding-agent-commit-to-its-session-logs/) in the commit (2026-03-20). One user calls such a link [a lifesaver for old bugs](https://news.ycombinator.com/item?id=49498363); others see it as advertising.
- Devin analyzes a past session and [suggests a better task statement](https://docs.devin.ai/product-guides/session-insights.md).
- Knowledge builds up in rule files, skills and memory. We found no product that says who cleans out what is outdated.

**Missing:** almost everything. We found the least about this stage, and users themselves hardly write about it. First examples exist inside companies: an agent [comes back a day later and checks whether the fix helped](how-companies-build-cloud-agents.md#after-the-merge).

---

## 3. Product comparison

**First, about names, which have changed:**
- **Jules** is shutting down: read-only from 2026-11-11, end on [2026-12-31](https://jules.google/docs/changelog/2026-10-29). Google suggests moving to [Antigravity Remote Agents](https://antigravity.google/docs/migration/jules/). It is not in the table.
- **Cursor** has been called [Grok Build](https://forum.cursor.com/raw/179623) since 2026-11-30, after its [purchase by SpaceX](https://cursor.com/blog/joining-spacex). Below it is "Cursor".
- **Copilot** has two kinds of cloud sessions. "Sandbox" is for a person's requests. "Actions" is for tasks from the tracker and `@copilot` in a PR. They behave differently.

### The main four

| | Claude Code (cloud) | GitHub Copilot (cloud) | Codex Cloud | Cursor (Grok Build) |
|---|---|---|---|---|
| **Live view** | The whole conversation; steps collapsed, with a detailed view | Live log, commands visible; since 2026-12-15 files and the terminal in the sandbox are available to everyone, and the running app is rolling out gradually | Progress can be followed in the conversation; the machine's screen, not in every task. The docs do not really say which steps are visible | Conversation, terminal, files, machine screen, app |
| **Write mid-task** | Queued until the agent reads it; can be taken back | After the current step; costs credits | The person chooses: now or into the queue; the queue can be edited | Waits for the next step; shows whether accepted or queued (API) |
| **Stop and resume** | The session stays; the machine sleeps, then is deleted; the conversation comes back, running commands do not | Sandbox: a snapshot with files. Actions: only what was pushed to the branch remains | The machine can be brought back for up to 7 days | Cancel ends the run; a new one continues the same conversation |
| **Plan** | Optional, waits for approval | Optional; on the web in words, in the app a mode with approval | Optional | Optional, the plan can be edited |
| **Review and comments** | Line comments; after the PR, if enabled, fixes checks and answers comments | A normal PR, `@copilot`, a batch of comments; Agent Merge fixes checks and conflicts | Line comments; a "last turn only" view | Watches its own PR, 180 days at most; fixes checks up to 10 times (Teams, Enterprise) |
| **Take to your machine** | To the terminal, as a separate copy | The same session on the web, phone, editor, terminal (sandbox) | SSH; the docs disagree on moving local work to the cloud | Both ways; the terminal moves uncommitted work, the desktop app does not |
| **In parallel** | A session and a branch per task; projects with "waiting for you" and "ready for review" sections | A list on every page, status in issues and boards | A machine of its own per task | No limit stated; projects with a coordinator |
| **Colleagues** | Personal; sharing is read-only; together in Slack | Actions: visible to everyone with repository access. Sandbox: personal, sharing is read-only; together in Slack and Teams | Personal; environments and team tasks can be shared | Visible to the team with repository access. Writing in someone else's session is allowed by default, except on Enterprise |
| **Notifications** | Desktop app, browser; the phone is described in detail only for local sessions | Review request, status on the phone, Slack, Teams | Computer, push, email, SMS, Slack | Push, lock screen, inbox, Slack |
| **Cost** | Plan usage; no per-session price | Tokens and session time; credits usually cannot be tied to a session | Balance; in some organizations an estimate per chat | Price of each request; monthly limit |
| **Retention** | 30 days (commercial plans) | Actions: the record for 28 days, and the session itself can only be archived; sandbox: as long as the account lives | Machine up to 7 days; nothing found on chats | Machine 30 days idle; conversation with no limit, or 90 days (Enterprise) |

### Other important ones

| | Devin | Factory | OpenHands | Coder Agents (all on the customer's side) | Amp |
|---|---|---|---|---|---|
| **Live view** | A feed of steps, terminal, editor, screen; since fall 2026 steps no longer expand by themselves | Record, changes, files, terminal | Conversation, files, commits | Conversation, changes, price; screen is experimental | Steps collapsed; changes, terminal, screen, app |
| **Write mid-task** | Interrupt or queue; side chat | Now or queue; side chat | When it takes effect is not described | At the next step or after the turn | Now, by default |
| **Stop and resume** | Sleep and wake; resume within 14 days | Stop the turn; the machine sleeps and wakes | "Stop agent" and "stop machine" are separate | The conversation outlives the machine | The machine is deleted after 7 idle days; the conversation stays |
| **Plan** | A separate mode | Required in Spec Mode | Exists; an approval step is not described | A mode with an "execute plan" button | Not found |
| **Review and comments** | Its own review page, fixes checks | Its own page, fixes up to 250 times per PR | `@openhands`, a check report | Changes and PR next to the chat | Comments right on the app page |
| **Take to your machine** | Both ways with uncommitted work; SSH | SSH; between sessions only a summary | VS Code button | The same machine in your own editor | A live copy of the changes on your machine |
| **In parallel** | Coordinator and child sessions | Coordinator, task board | Child sessions, projects (experimental) | 5 agents and 10 subtasks, then a queue (Community, Premium) | A shared conversation with a coordinator |
| **Colleagues** | A choice before the start: who sees and who writes; the admin sets the limit | A copy under a shared account, writing allowed | Read-only | Read-only, for named people | Visible to the workspace; writing for no more than 7 days |
| **Notifications** | Inbox, phone, chat, email | "Waiting for you", chat, inbox, sound | Sound, off by default | A browser signal | Phone, computer |
| **Cost** | Per session; a limit per session (Enterprise) | Credits, if showing them is allowed | Per conversation, "estimate" | On the conversation card | In the conversation menu |
| **Retention** | History stays; period not found | Not read | The record stays; files go with the machine | Archive 30 days | The conversation stays |

The tables' sources are listed by product in section 10.

---

## 4. Who needs what

| Who | Main question | What they need to see and do | What is missing now |
|---|---|---|---|
| **A solo developer** | What is waiting for me? Can I trust this? | A list of sessions by state, the work log on demand, writing and stopping, changes with proof, spend | A clear price for one task, a reliable "stop" |
| **A developer in a team** | Is someone already on this? Can I join? Whose rights does the agent work with? | The same, plus reading others' sessions, the right to write apart from the right to read, a name on every message | Safely picking up a sick colleague's session: in Claude Code and Copilot it can only be read, in Cursor it can be written to, but at risk to the colleague's secrets; warnings about overlapping work |
| **A reviewer** | What was asked, what proves it, where to look? | A short summary with risk and proof, a link to the record, who steered the agent | Such a summary as a standard; protection from a flood of others' PRs |
| **A team lead** | Where is work stuck? Is quality holding? | What waits for a decision and for how long, rework, reverts, cost. They hardly need the live view | Waiting time next to output; the price of a whole feature |
| **A product owner** | Is this what I asked for? | Set a task in words, open a working version, accept or send back | Accepting the result apart from approving the code: not found at the big agents; it exists at [LobeHub](https://lobehub.com/blog/lobehub-acceptance-pipeline) and, for appearance, at [Chromatic](https://www.chromatic.com/docs/review/) |
| **An administrator** | Who, where and with what rights? How to stop it and prove it? | Roles, networks, secrets, money limits, retention period, an action log | One view across different vendors; clarity on what happens when a limit is hit mid-work |

What the facts say:
- At epilot, 40 of 629 PRs in 60 days were made by non-engineers, and a link to a working version was [a required condition](https://buttondown.com/viljami/archive/our-entire-company-ships-code-now-40-prs-from-non-engineers-in-60-days/) for them (2026-04-13). Reviewers pay for this: at [Photoroom](https://www.photoroom.com/inside-photoroom/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory) (2026-12-10) the bottleneck came back.
- Usually a person runs [two to four agents at once](https://arxiv.org/abs/2609.33113) (14 interviews). In another study with 24 people, the manageable limit named most often was [three](https://arxiv.org/abs/2612.16094) (2026-12-10), although scores were higher with five and ten. The spread is huge, and the tasks were toy ones.
- 57% of the people LeadDev surveyed consider measuring the value of agents by tokens [useless](https://leaddev.com/reporting/the-tokenmaxxing-hype-didnt-last-long), although 58% do exactly that (2026-08-17).

---

## 5. Disputes, complaints and gaps

### Where products differ

| Question | Some | Others |
|---|---|---|
| A message mid-task | Right away: [Amp](https://ampcode.com/news/steer-dont-queue) (2026-09-08) | Into a queue: [Ramp](https://engineering.ramp.com/post/why-we-built-our-background-agent), on purpose. Codex changed the default several times in a year |
| Watching and stepping in | Ramp: everything is visible, come in and help | [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents): from task to PR usually without a person, because people's attention costs more |
| Who sees a session | By default only the author: Claude Code, Codex | Everyone: [Shopify](https://shopify.engineering/under-the-river) and [Ramp](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect) do not allow private sessions. Shopify does it so that people learn from each other |
| Does the approval of the person who gave the task count | No: [Copilot](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations) | Yes, and one is enough: [Claude in Slack](https://claude.com/docs/claude-tag/admins/configure-github) |
| Is a second person needed | Yes, and not the task's author: [Checkout.com](https://www.checkout.com/blog/how-agent-hal-ships-software-checkout-com) | By risk level: [Runway](https://runway.com/news/engineering/building-a-software-factory), [Linear](https://linear.app/data/code-review) |

### What people are unhappy about

- **False "works" and "done".** It recurs at Claude Code, Codex and Cursor.
- **Details were hidden.** Claude Code in February ([1,085 points on Hacker News](https://news.ycombinator.com/item?id=46978710)), [Codex](https://github.com/openai/codex/issues/39903) (83 votes, closed as done) and, much more quietly, [Cursor](https://forum.cursor.com/t/167429) in August 2026 got the same protest. All three cases are about local tools, not the cloud.
- **Too much to review.** There are more PRs than attention. A request to allow banning PRs and issues from agents in one's own repository got [1,838 votes](https://github.com/orgs/community/discussions/159749) on GitHub.
- **You pay [for hanging](https://github.com/anthropics/claude-code/issues/11018)**, and [paid usage starts without asking](https://github.com/openai/codex/issues/28382) (2026-06-15).
- **It goes out under my name without asking**: signatures, co-authors, [ads in PRs](https://news.ycombinator.com/item?id=47577440) (2026-03-30).
- **A session is hard or impossible to delete.** It holds code and secrets, so this is a matter of [personal data](https://github.com/openai/codex/issues/24610), not of tidiness.

What people praise: the laptop can be closed, [keys are not at risk](https://news.ycombinator.com/item?id=49500411), many tasks run at once, and there is a ready PR at the end.

### What no ready-made product does well

Some companies solve part of this [in-house](how-companies-build-cloud-agents.md#what-serves-as-proof).

1. Proof you can trust, not a picture from the agent itself.
2. Picking up the work of a colleague who fell ill without getting their rights and secrets.
3. One feature, split across people, agents and repositories, on one screen.
4. A warning that two agents edit the same thing. Pairs of PRs from different agents conflicted in [41.7% of cases, and pairs from the same agent in 19.8%](https://arxiv.org/abs/2607.04697) (2026-07).
5. The price of a whole feature, not of a request.
6. Accepting a result without reading the code. First attempts exist, but not at the big agents.
7. A link after merge: incident, change, session, lesson for the future.

---

## 6. Live view

### Is it needed

**Yes, as an option. No, as the main means of control.**

For:
- All 6 main products let you follow progress. 5 of them describe that steps can be expanded; for Codex in the cloud we found only "follow progress" and the machine's screen. None of them shows only state and spend. Inside companies this happens: at Bitrise a person sees [only milestones](how-companies-build-cloud-agents.md#what-they-show), and at LinkedIn only the finished PR.
- In December 2026 GitHub also added a terminal to cloud sessions, to give control [closer to local work](https://github.blog/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/).
- 57% of 203 people surveyed say they [watch the output and step in](https://arxiv.org/abs/2611.10058).
- When details are hidden with no way back, people protest (section 5).

Against:
- In 17 interviews (12 people from one large company where the authors also work), people [rarely watched live](https://arxiv.org/abs/2606.05391) (2026-06-03). They noticed trouble by indirect signs: too long, too many turns. The tasks there were small, though.
- No one showed that watching improves the outcome. We did not find a study where some people watched live and others read the record afterward. When the overseer is a model rather than a person, such a comparison exists: these are [different skills](https://arxiv.org/abs/2610.41025), and a good review after the fact does not promise good live oversight.
- A more convenient view of steps added confidence but not accuracy, and it added the most confidence [when the person missed an error](https://arxiv.org/abs/2602.16844) (2026-02-18, 12 people each, not about code).
- Amp collapsed steps because people run many agents, and watching each one means keeping them [on too short a leash](https://ampcode.com/news/less-noise) (2026-09-25).

The opinion that a live view "only reassures" is not tested by anyone either.

### For whom

This is our inference from reviews and research; there are no direct measurements.

| Who needs it | Who hardly needs it |
|---|---|
| Runs one unclear task | Runs five or more tasks |
| Has just started to trust the agent, or joined a new project | Gave a small, clear task |
| Is figuring out why the agent got stuck | A team lead, a product owner |
| Is getting ready to correct or take over the work | A reviewer: the outcome and the record matter to them |

### In what form

In layers, from short to full, and the person picks the layer:

1. **State and plan step.** "Fixing a test, step 3 of 5, 12 minutes, waiting for checks". Needed by everyone, always. It is better supported than the rest: by the Microsoft study (16 people) and by the fact that many products arrived at it.
2. **A short feed of steps.** Which files it reads and changes, which commands it runs and how they ended, plus the changes so far. Needed by a developer who looks in: it shows that the agent went the wrong way.
3. **The full record.** The whole conversation and command output, one click away, both live and afterward. Needed for analysis and trust.
4. **Terminal, screen, running app.** On request, as a separate right. Needed to try it yourself or to take over the work.

A plan with progress is good as the first layer, but not alone: it says what the agent *is going to* do, not what it did.

### What it costs in security

**Reading and control are different risks. Control costs more.**

Reading:
- If the same record is shown at the end anyway, a live view opens almost no new way out for data (our inference). It adds one more reader of the same stream, only earlier. In most cloud products the vendor gets the whole conversation anyway.
- We did not find a leak through an agent's live view as such. But build logs open to everyone are also plain read-only text, and they [have leaked data more than once](https://labs.cloudsecurityalliance.org/research/csa-research-note-bex-public-ci-log-secret-exfiltration-2026/), most recently on 2026-12-15. So what matters is not "live or later", but who reads and whether the record holds secrets.
- Other major leaks went through [PRs, comments and commits](https://oddguan.com/blog/comment-and-control-prompt-injection-credential-theft-claude-code-gemini-cli-github-copilot/) (2026-04-15).
- What "live" really adds: a persistent channel that must be protected ([an example at Cursor](https://github.com/cursor/cursor/security/advisories/GHSA-whx2-4gvm-m3r3), fixed 2026-03-31); showing text before it is fully received ([GitLab Duo](https://www.legitsecurity.com/blog/remote-prompt-injection-in-gitlab-duo), fixed); no time to check before showing; a shared link also opens [future messages](https://code.claude.com/docs/en/share-sessions).
- Images and links that load from outside by themselves are dangerous both live and in the record. [Codex for macOS](https://cveawg.mitre.org/api/cve/CVE-2026-14898) fixed this by turning off external images (2026-07).

Control:
- Someone else's message can act with the session owner's rights. This [happened to Cursor users](https://forum.cursor.com/t/cursor-cloud-agent-sessions-are-shared-across-users-act-on-behalf/158866) (2026-04-23). Since 2026-12-07, for agents started in shared places, each message by default runs [with the sender's rights](https://cursor.com/changelog/multiplayer-slack), with exceptions.
- Text pasted from someone else's issue comes with the trust given to the person who pasted it. We did not find a product that marks such text.

Security benefit:
- Eyes hardly catch harm. In a study where more than a hundred developers worked with a planted agent on their own machine, [94% did not notice the sabotage](https://arxiv.org/html/2606.05647v1) (83 of the 88 who worked without automatic checks; 2026-06-04).
- Automatic checking that **stops before the action** works better: in a model calculation by the UK's AISI, even a weak check of this kind beat the best of those that [watch afterward](https://arxiv.org/abs/2512.13526) (2025-12-15).
- So a live view must not be presented as a security measure. Its benefit is noticing a wrong path earlier.

**How to show it at lower risk** (most techniques are already used somewhere):
- structured events, not the raw terminal stream;
- the view comes from a log outside the isolated machine, not from the machine itself ([Anthropic's design](https://www.anthropic.com/engineering/managed-agents), 2026-04-08);
- secrets [never enter the machine at all](https://code.claude.com/docs/en/cloud-environments), and masking is only a second line;
- plain text without external images or live links;
- a short delay until the text is checked. We did not find it at cloud coding agents, but other systems have it: [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-streaming.html) holds back the answer by default until the check ends;
- the right to read apart from the right to write, and the terminal and ports off until someone asks for them;
- at Warp, hiding secrets [does not work in a shared session view](https://docs.warp.dev/agents/local-agents/session-sharing.md), and this is an example of what not to do.

**When refusing a live view makes sense** (our inference): the record may not be stored or taken outside the boundary at all; real secrets have to be in the machine; the viewer has no access to the repository; or the view would require punching a separate way out of the machine. Even then, state, plan step, spend and "stop" remain: they carry almost no data and cover most of the need.

**Section summary.** If the full record is shown afterward anyway, banning live viewing protects little, and it takes away the person's chance to correct in time.

---

## 7. Principles for whoever builds such a product

1. **The conversation matters most, not the run.** One task, one session, from the task statement to the fixes after review comments.
2. **The machine is disposable; the work is not.** The conversation and the files are stored outside the machine.
3. **The state does not lie.** "Waiting for you", "computing for a long time", "hung" and "crashed" are different things. "Waiting for you" is separate from "for your information".
4. **Every message gets an answer about its fate**: accepted, queued, not delivered. "Stop" always works and keeps what was done.
5. **The person picks the level of detail.** Short by default, with the full record one click away.
6. **"Done" only with proof.** The agent's words are kept apart from what the tools showed.
7. **Few stops, but important ones.** Do not ask about every action: use isolation, automatic blocking of what is dangerous, and rare questions that matter.
8. **Reading and control are different rights.** A message acts with the rights of the one who wrote it.
9. **Limit what is unchecked, not the number of agents.** The bottleneck is people's attention.
10. **Enter where people already work,** and keep one shared place for "what is waiting for me", comparison and money.
11. **Money without surprises**: a limit, a pause with a question, a price per task.
12. **Easy to take over and give back**, together with unfinished files.

---

## 8. Questions only the product owner can decide

1. **Who is the product for first**: the one who runs one task together with an agent, or the one who watches over many? The main screen depends on it.
2. **Who sees a session by default**: only the author, the team or everyone? Openness teaches; privacy protects.
3. **May a colleague write in someone else's session?** With whose rights and at whose cost?
4. **Does the approval of the person who gave the task count?**
5. **Where may the full record be kept, for how long, and who may delete it?**
6. **Does the record hold anything the viewer must not see?** If the viewer already has access to the repository, the answer may be "no".
7. **For which tasks is a plan required**, and which go ahead right away?
8. **Does a message correct the agent now by default, or wait in a queue?**
9. **Can a person accept the result without reading the code?** What does "accepted" mean then?
10. **What happens when the money runs out mid-task**: a pause, a question or a stop?
11. **Who is responsible for the agent's code after merge?**

---

## 9. What is not checked

- **Reddit was not read**: the site forbids automated reading, and an attempt through a normal browser was refused too. This is a large gap in the reviews.
- The products were not run. Screens are described from documentation.
- Almost all research is about local agents that a person sits next to. Research on cloud agents was found later and is gathered [in the second document](how-companies-build-cloud-agents.md#6-research-on-cloud-agents-specifically); it consists of PR counts and analyses of a single system. We did not find a study that tested a live view, notifications or stepping in specifically in the cloud.
- We did not find research on whether screenshots, video and risk labels help people review agents' PRs. For PRs by people, images and video are linked [with more comments, but not with faster merging](https://arxiv.org/abs/2611.23289).
- What exactly is visible on the screen of a running Codex Cloud task cannot be checked without signing in to an account.
- Many 2026 papers are preprints without peer review, and some samples are 12–24 people.
- There are few reviews of Devin, OpenHands and Jules. For Devin, Factory and OpenHands almost everything is the vendors' own words.
- Not found out: the limit on concurrent tasks at Claude Code, Copilot, Codex and Cursor; chat retention at Codex Cloud; the retention period at Devin and Factory; when exactly Claude reads a queued message, and what happens to unpushed files when the machine is deleted.
- Documents contradict themselves: GitHub on whether cloud sessions are open by default; OpenAI on moving local work to the cloud; Devin on 14 or 30 days to resume (the changelog is newer and says 14).
- The data on Ramp is partly from the press.
- Every "not found" is the outcome of several searches, not proof that the thing does not exist.

---

## 10. Sources

Where there is no date, it is an undated documentation page, read on 2026-12-20. Of the links already given in the text, only the main ones are repeated here.

**Claude Code (Anthropic), documentation and changelog:** [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web) · [quick start](https://code.claude.com/docs/en/web-quickstart) · [sharing](https://code.claude.com/docs/en/share-sessions) · [projects](https://code.claude.com/docs/en/claude-projects) · [environments and secrets](https://code.claude.com/docs/en/cloud-environments) · [data retention](https://code.claude.com/docs/en/data-usage) · [phone](https://code.claude.com/docs/en/mobile) · [changelog](https://code.claude.com/docs/en/changelog) · [Claude in Slack](https://claude.com/docs/claude-tag/concepts/how-it-works)

**GitHub Copilot, documentation and changelog:** [track and manage](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents) · [session data](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data) · [two kinds of sessions](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github) · [risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations) · [plan in the conversation](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate) · [Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests) · [usage](https://docs.github.com/en/copilot/how-tos/manage-and-track-spending/monitor-ai-usage) · [status on the phone, 2026-02-26](https://github.blog/changelog/2026-02-26-github-mobile-track-coding-agent-progress-in-real-time-with-live-notifications/) · [one session everywhere, 2026-10-28](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/) · [terminal and app, 2026-12-15](https://github.blog/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/)

**Codex Cloud (OpenAI), documentation and changelog:** [environments](https://learn.chatgpt.com/docs/environments/cloud-environments) · [messages, plan](https://learn.chatgpt.com/docs/prompting) · [machine screen](https://learn.chatgpt.com/docs/browser) · [code review](https://learn.chatgpt.com/docs/code-review) · [notifications](https://learn.chatgpt.com/docs/notifications) · [changelog](https://learn.chatgpt.com/docs/changelog)

**Cursor, now Grok Build, documentation and changelog:** [overview](https://docs.grok.com/build/agents-window/cloud-agent) · [capabilities](https://docs.grok.com/build/agents-window/cloud-agent/capabilities) · [access settings](https://docs.grok.com/build/agents-window/cloud-agent/settings) · [API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) · [security and retention](https://docs.grok.com/build/agents-window/cloud-agent/security-network) · [plan mode](https://docs.grok.com/build/agents-window/agent/plan-mode) · [a message waits for a step, 2026-08-19](https://cursor.com/changelog/08-19-26) · [together in Slack, 2026-12-07](https://cursor.com/changelog/multiplayer-slack) · [spending caps](https://docs.grok.com/x-subscription/spending-caps)

**Devin:** [2026 changelog](https://docs.devin.ai/release-notes/2026.md) · [what a session shows](https://docs.devin.ai/work-with-devin/devin-session-tools.md) · [handing off work](https://docs.devin.ai/cli/handoff.md)

**Factory:** [workstreams](https://docs.factory.com/workstreams/overview.md) · [steering](https://docs.factory.com/workstreams/steer.md) · [shared sessions](https://docs.factory.com/factory-app/multiplayer-sessions.md) · [PRs](https://docs.factory.com/workstreams/pull-requests.md)

**OpenHands:** [conversations](https://docs.openhands.dev/openhands/usage/agent-canvas/conversations.md) · [conversations and machines](https://docs.openhands.dev/enterprise/conversations-and-sandboxes.md)

**Coder Agents:** [architecture](https://coder.com/docs/coder-agents/architecture.md) · [sharing](https://coder.com/docs/coder-agents/chat-sharing.md)

**Amp:** [machines](https://ampcode.com/docs/markdown/orbs) · [price and lifetime](https://ampcode.com/docs/markdown/orbs/sizes-and-costs) · [together](https://ampcode.com/docs/markdown/collaborate/multiplayer)

**Others:** [Warp, "waiting for you"](https://docs.warp.dev/factories/factory-home/) · [GitLab Duo, sessions](https://docs.gitlab.com/user/duo_agent_platform/sessions/) · [Antigravity Remote Agents](https://antigravity.google/docs/remote-agents/)

**Companies about their agents (their own words):** [.NET, Microsoft, 2026-03](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) · [Stripe, 2026-02-09](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) · [Ramp](https://engineering.ramp.com/post/why-we-built-our-background-agent) · [Shopify, 2026-05-28](https://shopify.engineering/under-the-river) · [HubSpot, 2026-01-23](https://product.hubspot.com/blog/cloud-coding-agents-at-hubspot) · [Runway, 2026-11-20](https://runway.com/news/engineering/building-a-software-factory) · [Linear, 2026](https://linear.app/data/code-review) · [Funnel, 2026-12-10](https://funnel.io/devblog/mention-and-it-starts-building-a-coding-agent-that-lives-in-slack) · [Photoroom, 2026-12-10](https://www.photoroom.com/inside-photoroom/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory)

**Research:**

| Paper | Date | Who and how many | Kind |
|---|---|---|---|
| [Survey on overseeing agents](https://arxiv.org/abs/2611.10058) | 2026-11-06 | 203 developers | preprint |
| [Oversight in practice](https://arxiv.org/abs/2606.05391) | 2026-06-03 | 17 interviews, 12 of them at the authors' company | preprint |
| [ParallelPilot, status panel](https://arxiv.org/abs/2609.33113) | 2026-09-27 | 14 interviews, 16 people in the study | preprint |
| [Oversight without constant oversight](https://arxiv.org/abs/2602.16844) | 2026-02-18 | 3 studies of 12 people each, not about code | preprint |
| [UNAGI, how many agents at once](https://arxiv.org/abs/2612.16094) | 2026-12-10 | 24 people | preprint |
| [Discrepancies in 20,574 sessions](https://arxiv.org/abs/2605.29442) | 2026-08-31 | records of local sessions | preprint |
| [Agent sabotage](https://arxiv.org/html/2606.05647v1) | 2026-06-04 | more than 100 developers | preprint |
| [Checking after and before the action, UK AISI](https://arxiv.org/abs/2512.13526) | 2025-12-15 | study on models | preprint |
| [Collisions of parallel PRs](https://arxiv.org/abs/2607.04697) | 2026-07 | 33,596 agent PRs | preprint |
| [Agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy) | 2026-02-18 | Claude Code telemetry | vendor |
| [Auto mode](https://claude.com/blog/auto-mode-default-in-claude-code) | 2026-08, revised 2026-10-22 | 1,053 people | vendor |
| [METR, passed tests but not accepted](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) | 2026-03-10 | 4 maintainers, 296 PRs | note |
