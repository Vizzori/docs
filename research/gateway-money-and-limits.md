# The gateway: money, limits and any model source

Date: 2026-12-25, rewritten 2026-12-28, last changed 2026-12-30. This note is a proposal for the sluice gateway: how it counts money, keeps limits and reaches any model. What its author asked for and chose on 2026-12-25, 2026-12-28 and 2026-12-30 is marked **[A]**. The owner has decided nothing here yet.

The drawing is the sketch [The gateway from the inside](gateway-sketch/gateway.likec4).

**How the note changed before it came to this repository:**

- **On 2026-12-28** the pipe for Copilot went out, and all counting of what a request costs moved into the gateway. The inside of the gateway (section 10) and one record of spend for any agent (section 11) came in.
- **On 2026-12-29,** after a review of this note and trials with a fake model (section 14):
  - money that is only set aside no longer counts as spent, and a broken answer costs its known part plus 20% (section 4);
  - a provider's address and key leave the settings, and no price is zero (section 7);
  - Copilot is first tried behind the gateway, before anything is built for reports (section 8).
- **On 2026-12-30** the note was brought in line with what the other documents say by now: [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) as rewritten for the basic review, the core ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md), [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)), the settings store ([FEAT-8](../features/FEAT-8-the-settings-store/intent.md)) and a company with many teams ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md)). The core keeps the money of a task, and vizzori looks up a model's alias, so the gateway does neither any more (sections 5 and 7).

**It proposes answers to open questions about sluice:** R13 in FEAT-1, C12 in FEAT-6, CO29 in FEAT-9 and three points of the [plan of the core](core-plan.md). They are in section 10.

Some changes loosen an accepted rule; the first table of section 12 has them. One of them is small and easy to miss. By [ADR 11](../architecture/adrs/0011-fail-closed.md) a field we do not know in the provider's report charges everything set aside. Providers add such fields during the year, and each new one would use up a whole month in about a hundred requests. So we propose to charge the fields we know and to raise an alert (section 4).

What the review of this note found and nobody has settled is listed in section 13.

**What we ask of the owner.** Say yes or no to six things:

1. the rules for money (section 4);
2. the address, the key and the monthly limit of a source in a file on the server (section 7);
3. prices that update by themselves, in one list that the gateway keeps; by the old requirements a person reviews every change (section 7);
4. Copilot not needed for the first version; when it is wanted, it is first tried behind the gateway, by a check that needs an exception to ADR 29 and to the owner's decision of 2026-12-28 (section 8);
5. the parts, the first version and its gate (section 10);
6. the changes to other documents in the first two tables of section 12.

Questions 1 to 8 of section 13 need an answer too. Of the list below them, say only which points the first version cannot do without. The whole note takes more than an hour to read. For these answers about fifty minutes are enough: this page, sections 1, 4, 5, 7, 8 and 10, the first two tables of section 12, and in section 13 questions 1 to 8 and the list for the first version.

Where this note differs from another document, it proposes a change to it. Section 12 lists these changes, except for two kinds: the two exceptions for the length of the check of Copilot (section 8), and what changes only if that check fails (the end of section 13). None is made yet. Until the owner agrees, the other documents hold.

**Terms:**
- **Model source**: where a model's answers come from. A provider's API with a key, a local model on our own server, or a subscription that counts its own usage, such as GitHub Copilot.
- **Credit**: GitHub's unit for Copilot usage. 1 AI credit is $0.01.
- **Task** and **run**, as in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/glossary/run.md): a task is one piece of work that the core leads, such as the review of one commit. A run is one start of one agent for it, with a limit and a pass of its own. A task may have many runs.
- **Hard limit**: the gateway refuses a request before it is sent. The limit can still be passed a little in four cases: the input was counted too low, an answer broke off, the provider's report has a field we do not know, or a price rose since the last refresh (sections 4 and 7). In the last three only the provider's bill shows it.
- **Limit by reports**: the gateway does not see the requests. The agent reports what each one cost, the gateway adds it up, and the run is stopped when the limit is reached. The requests running at that moment can go over. Earlier versions of this note called it a soft limit.
- **Decider**, or the core: the part of the vizzori service that leads a task through its steps. It holds the control key of the gateway.
- **Budget**: one row with a limit, an amount set aside and an amount spent.
- **Set aside**: money kept for a request in progress. It is not spent yet, and what the request does not use comes back when the answer ends.
- **Light agent**: an agent on our own harness inside the vizzori service. It only reads. **Heavy agent**: one that edits files or runs commands, and any ready-made program such as Claude Code. It works in a machine of its own ([ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md)).
- **Closed part**: our program that holds the key of the code host, checks people's rights and pushes code. The decider is its first piece.
- **Stages and pieces**, such as 1a or 3b: the steps of the plan in the [Roadmap](roadmap.md), section 2.

## 1. Answer

**The gateway is a cash desk between the agents and the model.** An agent does not pay by itself. Before each request the gateway checks that there is money, sets aside the most the request may cost, sends the request, writes down the real price and gives the rest back.

**Money set aside is not money spent.** If a request does not fit only because other requests hold the money, the gateway lets it wait. It refuses a request for good only when the money would not be enough even after the others end (section 4).

**A task has a money limit, and the agent stops when it is reached.** This is the main wish behind the note [A]. The core gives each run a limit out of the money of its task, and the gateway keeps the limit of the run (sections 5 and 6). Where the requests pass the gateway, this limit is hard. Copilot's requests can probably pass it too, and we check that before anything is built for Copilot (section 8). Only where requests cannot pass does the gateway keep the limit by the agent's reports, and then the requests in progress can go over.

**The gateway has the last word on what a run cost.** Its ledger counts a request the gateway carried and a request an agent only reported. So a run on a local model, one on a provider's API and one on Copilot's credits are counted alike, and the core adds them up for a task, a day and a month.

**The gateway is not tied to one provider or to one agent.** A model source is an entry in a file on the gateway's server, with the address and the key, and a row of settings, with the models and the prices. A local model is such a source too. Claude Code, Codex and Copilot all fit one record of spend (section 11).

**Everything is counted in dollars.** A Copilot credit is a dollar amount as well, so a limit is set the same way whatever the source.

**Nobody keeps prices by hand.** The price comes from the provider's answer where there is one. The rest is refreshed once a day, and the gateway's total is compared with the provider's bill. By FEAT-9 whoever runs the service types the prices of the allowed models; we propose that vizzori reads them from the gateway (section 7).

**The spend of every run is seen.** Each request and each report is a row in the request log, and the decider can read a run's spend at any moment. A live counter comes later (section 11).

## 2. Where this note starts [A]

**Asked for on 2026-12-25:**

1. The gateway must be able to spend the AI credits of GitHub Copilot, for an organization that pays for models this way.
2. The gateway must not be tied to one AI. It must be possible to plug in any provider.
3. It must be possible to use a local model.
4. A task must have a money limit, and the agent must be killed automatically when it is reached. The example: the task is to write a DTO, the model runs wild and spends $10, while the person was ready to give $1.
5. Every source must be countable in dollars, and Copilot must not be the only one.
6. Prices must not sit in a table kept by hand, because prices change.
7. The gateway should work on the observer principle. It must be possible to follow how many tokens, and so how much money, each session eats.

**Asked for on 2026-12-28:**

8. The limit must rest on one abstraction that fits local models, Copilot, Codex and Claude Code alike. A design where the gateway is the rule and Copilot is the exception is not wanted.
9. For a source the gateway cannot see into, the gateway can simply cut the work off when it sees that the limit is used up. The example: 500 AI credits, the equivalent of $5.

**Chosen:**

- **Money is set aside for each request,** not the whole run's budget when the run opens. Otherwise 20 runs with a $15 limit each would hold a whole $300 month, and a new run could not start although little was spent. The cost: a run may be refused in the middle of its work when the month's money runs out. Its work can be continued later (piece 3b). This is about the gateway. The core counts in another way since 2026-12-30; section 5 says how the two fit together.
- **New prices are applied automatically,** and the list is refreshed once in 24 hours. We read this together with the guard in section 7: a sharp fall waits for a person. The guard itself is our proposal (section 13, question 5).
- **Copilot is used on an organization's credits,** and not only as a program with somebody else's model address.

**Not chosen yet:** how the limit for Copilot is kept. On 2026-12-28 we read point 9 as "the gateway keeps the limit by reports". The same day a trial showed that the reason for the reports was wrong: Copilot's program can be pointed at our address. We now propose to try Copilot behind the gateway first and to keep the reports as the fallback (section 8, and question 1 in section 13).

## 3. Kinds of model source

| Source | How it plugs in | What the gateway does | Limit per task |
|---|---|---|---|
| **A provider's API with a key.** Anthropic, OpenAI, anything that speaks one of their formats | Address, key, prices | Everything: holds the key, counts exactly, limits a run, cuts the answer on "stop" | Hard |
| **A local model.** Ollama, llama.cpp | An address in our own network, no key | The same. We set the price ourselves, and it is never zero (section 7) | Hard |
| **Copilot credits** | We first check it as a source with a key: the gateway holds GitHub's token, and the agent holds only a pass. If that fails, Copilot's own program works with a short GitHub token, and its requests go straight to GitHub | If the check passes, everything. If it fails, counts what the agent reports and says when the limit is reached. GitHub writes the credits off either way | Hard, if the check passes. Otherwise by reports |
| **A person's own Claude subscription** | That person runs Claude Code under their own sign-in | Counts what the agent reports, if "record spend" is built (section 10). By Claude Code's documentation the requests can pass the gateway too; we have not tried it (section 9) | By reports |

A local model needs a server of its own with a graphics card. Only the gateway reaches it.

## 4. How one request goes

This is the path for every source whose requests pass the gateway. Section 10 names the part of the gateway that does each step.

1. **Sign-in.** The gateway looks at the list of closed passes in memory, then at the pass itself. A closed pass, a run past its time to live, or "stop", gets 403. While the list is still loading after a start, the answer is 503.
2. **Request rules.** Only fields from the short list in the settings go through. The first list holds what our own review program sends ([FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/arch.spec.md), ARCH-SINGLE-EGRESS), the marks for the prompt cache among them, and what Claude Code sends. The model must be one the pass allows. Everything that makes the provider fetch an address by itself is refused, as before, with 400.
3. **Reserve.** The gateway works out the most the request may cost: the input, counted in tokens, plus the largest allowed answer. In one database transaction it adds that amount to "set aside" in every budget the pass draws from, and only if each of them has room. There are three outcomes:
   - **It fits,** if need be with a shorter answer (see "When little money is left" below). The request goes on.
   - **It would fit once other requests end,** because the missing money is only set aside. The gateway keeps the request and tries again, for up to 60 seconds. After that it answers 503 with `Retry-After`, and the agent asks again later. The wait cannot grow much longer: our review program gives up a connection on which nothing comes for two minutes.
   - **It would not fit even then.** The answer is 402. Its body names the budget that ran out, for example the run or the month of the source.

   If the database does not answer, the request is refused with 503 as well. `Retry-After` is 30 seconds: above 60 Claude Code gives up at once, by its documentation. The error type in the body of a 503 must not be `overloaded_error`: Claude Code takes that for an overloaded provider and ends after the third.

   **A 503 says how far it reaches.** Our review program takes every `Retry-After` for a pause that the model asks for. It reports the pause, and the core then starts nothing new on the same key until it is over (FEAT-1, ARCH-PAUSE-PASSED-ON). That is right when the database is away or when other runs hold the month of the source. It is too much when one run only waits for its own money. So the body of the 503 says which of the two it is, and the review program has to read it (section 12).
4. **Send.** The gateway looks at the stop list once more, because the request may have waited. If the pass was closed meanwhile, the answer is 403, and the amount set aside comes back. Otherwise the gateway puts the key in and passes the answer back piece by piece. It reads the token counts from the answer as it passes. When the provider answers with an error, the agent gets that answer as it came, with its `Retry-After`: by it vizzori finds the pause of a key ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/arch.spec.md), ARCH-COMPANY-PAUSE). When the provider cannot be reached, the answer is 502.
5. **Write off.** In one transaction it takes the amount off "set aside", adds the real price to "spent" in every budget, even when it is higher than the amount, and writes one row to the request log.

**What the agents do with each code.** The three ready-made programs are as we saw them on 2026-12-28 and, for 503, on 2026-12-30 (section 14). "Not tried" means that we did not test this code with that program. Our review program is as its code stood on 2026-12-30 (Vizzori/vizzori, commit 496f574): we read it and did not run it. All codes in the table but the 429 are the gateway's own. The provider's errors come through as they are, and a 401 or 403 from the provider is about our key, not about the pass.

| Code | When | Claude Code | Copilot's program | Codex | Our review program |
|---|---|---|---|---|---|
| 400 | The request breaks a rule | Tries 6 times at once, then ends | Not tried | Not tried | Ends the run at once; while findings are checked, only the check of that finding |
| 402 | The money is used up | Ends at once | Ends at once | Tries 6 times in 6 seconds, then ends | Ends the run at once: the budget is spent |
| 403 | The pass is closed | Ends at once | Ends at once | Tries 6 times in 7 seconds, then ends | Ends the run at once: the pass is closed |
| 429 with `Retry-After` | The provider asks for a pause. The gateway passes it on and never sends one of its own | Waits as told and tries again | Not tried | Ends at the first one | Waits as told, up to 8 times in all and within the time of its run, and reports the pause. By ARCH-PAUSE-PASSED-ON the core then starts nothing on this key until it is over |
| 502 | The provider cannot be reached | Not tried | Not tried | Not tried | Tries up to 8 times in all, with pauses of 3, 6, 12 seconds and so on, within the time of its run |
| 503 with `Retry-After` | The wait is over, the database is down, or the stop list is still loading | Waits at least as long as told, 10 more times, then ends | Waits as told 5 more times, then ends | Waits as told and tries again | The same 8 times, and each pause is at least as long as told |

Here "tries" means that a program sends the same request again. In FEAT-6 a [try](../features/FEAT-6-the-core-leads-work-through-its-steps/glossary/try.md) is something else: one go of a task at what is not finished yet.

When the gateway itself does not answer, the core keeps the task and tries again by itself, ten minutes later and once more an hour after that ([FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/spec.md), CORE-TASK). After the third try the message says that the review did not happen.

**How much is set aside.** Claude Code asks for up to 128,000 tokens of answer in every request. On Opus 5.5 that alone is $2.56, while a request of our healthy test task, with a fake model, cost from less than 1 to 7 cents. So we set aside less:

- **One answer has a cap,** 32,000 tokens by default, which is $0.64 on Opus 5.5. In our review program the cap stands in the code today: 32,000 for the reviewer and 16,000 for the agent that checks. It becomes a new field of `limits` in the agent's profile, and the decider gives it to the gateway when it opens the run. The adapter, or our own harness for a light agent, sets it in the agent's program too, for Claude Code with `CLAUDE_CODE_MAX_OUTPUT_TOKENS`. Otherwise the program takes an answer that the gateway cut short for a failure. A run with a small limit needs a smaller cap: a run that checks one finding has $0.50 (FEAT-6, CORE-BUDGET), and 32,000 tokens on Opus 5.5 cost more than that.
- **The input is counted in tokens, not in bytes.** Anthropic counts them for free before the request. The count is an estimate, so we add 5%. Where a source does not count, or its count does not come, we divide the size of the text in bytes by 2.5. The price is that of the cache the request asks for, not always the dearest one.

**When little money is left,** the gateway lowers the largest answer to what the money still covers, so that a run with a limit of $1 is not stopped at $0.40 only because one request could in theory cost $0.70. What the money covers is the limit minus what is spent and what other requests hold, in the tightest budget of the list. The gateway does not lower an answer below 8,000 tokens: shorter ones break off in the middle, and the agent pays for each of them. If less than that is free, step 3 applies: the request waits or gets 402. So an agent stops a little before its limit, in our trial at $0.81 of $1. A request that asks for less than 8,000 by itself is not refused for that; our review program goes down to 4,000. The old requirements already lower an output limit above the cap; this is the same rule with one more cap.

**A shortened answer must not look like a failure.** The program sees only an answer that stopped at the length limit. So the row of such a request says that it was shortened for lack of money, and "read the spend" returns that too. Our review program lowers its answers by itself before the gateway has to (`review/src/model/ask.ts`), so there it will be rare, for example when the month gets short. But then it would take the answer for one that was too long, and say so in the pull request. It needs one change: an answer that stopped at the length limit with fewer tokens than it had asked for means that money was short at that moment: spent, or only set aside for other requests.

**Rules for writing money off:**

- **The answer was cut off:** the connection broke, someone pressed "stop", or the gateway is being restarted. The gateway writes off the known part plus 20%, but never more than was set aside. The known part is the input, which the provider's first event reports, and the answer that has passed through, its size in bytes divided by 2.5. If the first event has not come, it is the input as we counted it. The row is marked "estimated". Today our review program charges such an answer with the most it could cost, so it can stop a little before the gateway would. We ask that it counts as the gateway does (section 12). The core takes the gateway's figure.
- **The provider's report has a field we do not know.** The gateway counts by the fields it knows, keeps the whole report in the row and raises one alert for each new field.
- **The report has no input or no output count, or the answer names a model with no price.** The whole amount set aside is written off, and an alert is raised.
- **The provider could not be reached, or answered with an error instead of an answer.** The whole amount comes back.
- **The gateway crashed in the middle of an answer.** Nothing is known about that answer, so on start the whole amount is written off.

Money is kept as whole micro-dollars and rounded up. The gateway's month begins when the core's month begins: at midnight of the time zone that the settings of the installation name, and of UTC until they name one (FEAT-9, ARCH-COMPANY-MONEY). How the gateway learns this is open (section 13, "The turn of a month").

**What the trial showed.** On 2026-12-29 and 2026-12-30 we ran Claude Code 2.1.346 on Opus 5.5 against a fake model and a small gateway of our own, each case at least three times. The sums of one case differed by two cents at most. Section 14 says how to repeat it. In the trial a task is one run, so its limit is that of the run. The healthy task starts four helpers (sub-agents) at once, and one answer breaks off. The wild task never finishes.

| Task and limit | The rules of 2026-12-28 | The rules above |
|---|---|---|
| Healthy, $1 | Stopped, the whole $1 written off | Finished, $0.30 written off |
| Healthy, $5 | Three of the four helpers refused, $2.04 written off | Finished, $0.29 written off |
| Healthy, $15 | Finished, $3.04 written off | Finished, $0.29 written off |
| Wild, $1 | Stopped at $0.63 | Stopped at $0.81 |
| Wild, $5 | Stopped at $4.49 | Stopped at $4.81 |

The rules of 2026-12-28 set aside the whole answer that the agent asks for, shortened only to the money that is free. They count the input in bytes at the dearest price. Nothing waits, and a broken answer costs everything set aside.

The trial covered the cap, the count in tokens, the waiting, the lowest answer and the charge for a broken answer. It did not cover an unknown field, a restart of the gateway or the 503 after 60 seconds. Nor did it try a limit as small as the $0.50 of a run that checks one finding, or our own review program.

**What these rules cost:**

- With a small limit the helpers wait for each other. In the trial the longest wait was 4 seconds. With a real model it lasts as long as the neighbour's answer. The waiting has an end: with 60 seconds in the gateway and 30 seconds between two requests Copilot's program gives up after about 9 minutes, and Claude Code after about 16. The core does not see this waiting, so it counts as working time of the run.
- The agent stops a little before its limit, as said above.
- For a broken answer the provider may charge more than we wrote off. One test with a small key, which the [Team roadmap](team-roadmap.md) already plans, shows whether it does. After that the comparison with the bill shows the gap.

## 5. Budgets: each run has a list of the budgets it draws from

We do not bring back the tree of budgets (FEAT-2 was removed). There is one flat table of budgets. When a run is opened, it gets a fixed list of them, and its pass draws from that list:

- **a run's pass:** the run, the source for the month, and the person for the month when a person with a limit of their own pays. Review has a source of its own, so that the agents cannot spend its month ([ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md));
- **the pass of a run on a local model:** the run. Nobody bills a local model, so it takes nothing from the month of a source (section 7);
- **a personal key** (stage 3): the source for the month, the person for the month. Like a pass, it names the models it opens.

A request goes through only if every budget in the list has room, as [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) asks. The gateway does not know what an agent, a team or a task is, and keeps no budget for any of them. It knows runs, sources and people with a limit of their own.

**The money of a task is not in the list, because the core keeps it.** Before the core opens a pass, it sets the whole limit of the run aside from the money of the task, and it opens the pass with exactly this limit ([FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/arch.spec.md), ARCH-CORE-MONEY). So runs that work at once cannot spend the same money twice, and as long as the gateway holds each run to its limit, the task is held too. This also holds for the check of a finding: it has a limit of its own, and the task pays for it. One run is an exception: the more expensive one for a reviewer that needs the whole repository, at most $5. The core sets it aside from the day and from both months, and not from the money of the task (FEAT-6, CORE-STRONGER-AGENT).

**Who counts what:**

| Who | What it counts | When it checks |
|---|---|---|
| The review program | The turns, the time and the money of its own run (FEAT-1, ARCH-RUN-LIMITS) | Before every request, so that it ends in time with an answer |
| The gateway | The money of a run, the month of a source and, from stage 3, the month of a person | Before every request. What it says a run cost is the final word |
| The core | The money of a task, a day of one trigger on one pull request, the month of a team and of the installation (FEAT-6, CORE-BUDGET; [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/spec.md), COMPANY-MONTH) | Before a task or a run begins. None of these limits stops a run in the middle |

**Money for each request [A] is the rule inside the gateway.** The core works with whole sums: before a task starts, it sets the whole money of the task aside from the day and from both months (FEAT-9, ARCH-COMPANY-MONEY), so that a task that has begun can also end. With tasks of $6 this holds little. With 20 heavy tasks of $15 each a month of $300 is held while little is spent, which section 2 wanted to avoid (section 13, question 11).

## 6. The limit per task

**It is kept in two steps.** The core gives a task its money and each run a limit out of it. The gateway holds the run to that limit.

**Where the sums come from:**

- **The flow gives the money of a task** (FEAT-6, CORE-BUDGET). For a review nobody types it: the core counts it from the limits of the reviewers that are on, $6 with two. A change that was split has $10 to $30, a plan has $2.
- **A person can type a sum in its place,** for the company, a team or a repository ([FEAT-8](../features/FEAT-8-the-settings-store/specs/vizzori/spec.md), RULES-LAYERS). For a task that a person starts by hand, such as "write a DTO", the person names it. That is the case this note began with, and it comes with the agent machines of stage 3.
- **The agent's profile holds the limits of one run:** by default $2 for a reviewer, $0.50 for a run that checks one finding, $1 for a part of a split change. A run whose limit does not fit into what is left of the task waits while other runs of the task go on. If it still does not fit after them, it does not start.

**The gateway learns the price of a request in one of two ways.**

| | The request passes the gateway | The agent reports the request |
|---|---|---|
| When the gateway learns the price | Before the request, as the largest price; after it, as the real one | After the request |
| What stops the agent | The gateway answers 402 | The gateway says that the limit is reached, and the machine is deleted |
| Can the limit be passed | By a little, in the four cases named in the terms | By all requests running at that moment. Copilot's program may start up to 32 helpers at once |
| The limit is called | Hard | By reports |

**When the limit is reached,** the decider closes the run, as at the end of every run, and shepherd deletes the machine, if the run had one. The decider asks the gateway what the run cost and whether money was refused, before it believes the agent. What follows is a rule of the core ([plan of the core](core-plan.md), section 3.4). A review goes on with what there is, and its message names the limit. For an agent that builds, a stronger agent or a person follows. The reason goes where the result would have been: into the message in the pull request for the review, into the record of the task for all other work.

After 402 Claude Code stopped within 0.1 seconds ([Running our own agents](own-agents.md), section 5). The limit does not raise itself: no agent and no rule can enlarge the money of a task, and a person can (CORE-BUDGET).

**The decider does not rely on the agent's word.** Only the agent sees the 402, and a refused helper does not stop the main agent: in the trial with the $5 limit three helpers were refused, and the run still ended as a success. [ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md) says the same: what an agent says about its own work can never close a step.

**With reports the gateway stops early:** it says "the limit is reached" when what is left is less than the last request cost. In the example of section 8 the run stops at 470 credits of 500, and not at 510.

**Reported numbers are not trusted.** They come from inside the agent machine. A limit by reports protects from a model that runs wild, not from harmful code. Two things outside the machine back it up: the clock of the core and shepherd's timer, which end a run that hangs or says nothing, and the source's own ceiling. How far GitHub's budget is such a ceiling is in section 8.

**A limit on turns and on time belongs next to it.** A model that runs wild often goes in circles, and a limit on turns catches that before the money does. A review already has all three (FEAT-1, REVIEW-LIMITS). What follows when one is reached is a rule of the core.

**The source's own limit is not the task's limit [A].** GitHub gives a limit for a month, and what is wanted is a limit for a task. GitHub's monthly limit stays only as the outer ceiling.

## 7. A model source: an entry on the server and a row of settings

**The address and the key stay together in a file on the gateway's server,** with the request format. sluice's code keeps them this way today. A local model is an entry of the same file, without a key. The older documents speak of a provider key; a source is that key with its address, so one provider can have two sources, one for review and one for other agents.

**The limit of a source for the month stands in the same file.** vizzori refuses a limit of its own that is higher ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/spec.md), COMPANY-MONTH). That check is worth something only if the program that is checked cannot raise this limit too.

**The row of settings names that entry** and holds the rest: the models, the prices and where a price comes from.

**Why the address is not a setting.** The gateway adds the key to every request it sends to that address. If a setting could change the address, a mistake in copying a row or a stolen control key would send a provider's real key to a stranger. Nothing is lost: a new source with a key needs a file on the server anyway.

**The gateway still converts no formats** ([ADR 7](../architecture/adrs/0007-own-narrow-gateway.md)). An agent must speak the format its source speaks. The old contract already names three: Anthropic Messages, OpenAI Responses and OpenAI Chat Completions. Ollama and llama.cpp speak Messages, so a local model can serve Claude Code. So the first version can stay with one format, Messages, and still not be tied to Anthropic. The others come when a source or an agent needs them.

**The gateway knows no aliases.** A profile names a model by an alias, `cheap` or `strong`. The decider looks it up in vizzori's settings before it opens a run, and opens none for a model that the installation does not allow (FEAT-9, COMPANY-MODELS and ARCH-COMPANY-GATE). So `cheap` can lead to a local model and `strong` to a provider's API, and that is written in one place.

**The decider names the source and the exact models** when it opens a run. The agent's requests carry the exact name. The gateway does not choose and does not switch between models. All models of one run come from one source, so a check on another source is a run of its own.

**Prices:**

1. **The provider gives the price in its answer.** OpenRouter returns a `cost` field with every answer, so writing off needs no table for it. Setting money aside still needs a price, because it happens before the answer.
2. **The provider gives only tokens.** Copilot behind the gateway probably belongs here too: its program knows the spend in credits, but the gateway sees only the answers. The prices are refreshed once a day from a public source. OpenRouter lists the prices of its models through an API, and LiteLLM keeps a shared file of prices.
3. **A local model.** We set a nominal price once, by default that of Haiku 5.5 for a request of up to 100,000 tokens: $0.10 for a million tokens of input and $0.50 for a million of output. At a price of zero the limit would never stop a model that runs wild. The gateway counts it for the run only (section 5), and section 12 asks the core to leave it out of its months too.

**One list of prices, and not two.** Since 2026-12-30 whoever runs the service types the prices of the allowed models into the settings of the installation (FEAT-9, COMPANY-MODELS), and our review program reckons with them (FEAT-1, ARCH-RUN-LIMITS). If the gateway had a list of its own beside it, the two would drift apart with the first change of a price. We propose that the settings name only the allowed models, and that vizzori reads their prices from the gateway.

**A price can depend on the length of the request.** With more than 100,000 tokens of input Haiku 5.5 costs five times more. The [old architecture requirements](../features/FEAT-0-founding-the-product-family/specs/sluice/arch.spec.md) already ask the price table to carry every rule of this kind, and that stays. The amount set aside is counted by the price that fits the length of the input.

**The guard for automatic updates.** A mistake costs differently in each direction. If a price rose and the gateway does not know, it counts less than is really spent: that is dangerous, so a rise is applied at once. If a price fell and the gateway does not know, an agent stops a little early: that is safe. So a sharp fall, by default more than 30%, waits for a person. A shared price file can break: in January 2026 a bad entry got into LiteLLM's. A price of zero from such a file would switch every limit off. So a price of zero or below is refused for every source, whether it comes from a file or from a person.

**The safety net:**

- the gateway's total is compared with what the provider really charged, by hand at first, and once a day when a program does it. Anthropic has an API for usage and cost. GitHub shows the share of our agents only in a file that a person downloads (section 8), so Copilot stays compared by hand. A gap above a threshold raises an alert;
- the settings command refuses a model with no price, or with a price of zero or below, so no run opens on one;
- the source's own ceiling stays: a monthly limit at the provider, or the pool of credits. Anthropic sets its limit for an organization or a workspace, not for a key, so each key needs a workspace of its own;
- each row of the request log keeps the price it was counted by. Old runs are not counted again after an update.

**Who refreshes the prices and compares with the bill is open** (section 13, question 4, with our default). As section 10 draws it, the gateway calls only the sources and its database. If it also fetched price lists and bills, it would need two more ways out and one more key, for reading the bill.

## 8. Copilot

**What we know** from GitHub's own pages, as read on 2026-12-28 and 2026-12-29:

- AI credits are counted by tokens and by the model's price. 1 credit is $0.01. The credits of all seats go into one pool.
- GitHub sets the limits: a budget for the organization and a budget for one person. The organization's budget counts only what is used beyond the credits included in the seats. It stops the usage only if that option is switched on; otherwise it sends a message. There is no budget for one app, so nothing at GitHub holds back our agents alone.
- Copilot's own program has a limit for one session, in credits, at least 30. It is checked after each call, so the calls in progress can go over.
- Credits can be spent through a proxy that holds GitHub's token (below). GitHub Models is billed apart from them.
- For a service with no signed-in person there is a token of a GitHub App that has the organization permission "Copilot Requests". The usage is billed to the organization. The token lives for one hour. This sign-in left preview on 2026-12-03.
- The Copilot SDK reports the tokens of each call to the model, a session's total in AI credits, and how full the context window is. The SDK is generally available.
- GitHub has a report of AI credit usage for an organization, by product and by model. The share of one app is only in the report that a person downloads as a file.

**Copilot's requests can probably go through the gateway.** Two things are needed: the agent's program can be pointed at our address, and the key that pays lies with us. The first was tried on 2026-12-28. For the second, the gateway can hold GitHub's token: it is a key like any other.

**What is shown and what is not:**

- **Shown by us, with a fake model.** Copilot's command-line program 1.0.49 sent every request to our address with our pass, and a 402 ended it at once.
- **Shown by GitHub.** In its own tool for agents in CI a proxy outside the sandbox holds the token, sends the requests on to Copilot's service, and refuses them when the credits of a run are used up. It serves Copilot's program, and also Claude Code in the Messages format.
- **Not shown.** Our gateway with a real token, and credits really written off. The address of Copilot's service is not in GitHub's public API documentation and can change. We found no rule of GitHub's that forbids a proxy of one's own and none that allows it, so GitHub has to be asked before anything is built on it.

**The first version does not need Copilot [A].** So this check holds up nothing and can wait until somebody wants to spend credits.

**The check comes before the building.** Nothing is built for Copilot before it. It needs about 100 real credits ($1) and no gateway yet: a small forwarder takes our pass, puts GitHub's token in its place, adds the two headers that GitHub's own proxy sends (`Copilot-Integration-Id` and `X-Interaction-Id`), and sends the request on. For the length of the check this is an exception to two rules. By [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) only sluice holds such a key. By the owner's decision of 2026-12-28 ([Plan for building the review](review-plan.md), section 1) a real model is used only at integration, after sluice's gate; this check tests GitHub's side and not our code. Whoever runs the check makes the token, with the consent of the administrator of their organization, and puts it in: first a personal one, and then the check is repeated with the token of a GitHub App. The task is "write a DTO", first with Claude Code, because it speaks Messages, the gateway's first format, and then with Copilot's own program. The check has to show that:

1. the work gets done, with tool calls and helpers;
2. the answers carry complete token counts;
3. from the second request on, most of the input is read from the cache;
4. the sum agrees with GitHub's own report;
5. a 402 in the middle stops the run;
6. Opus 5.5 is among the models, and a request exactly as our review program sends it is accepted: with `thinking`, with `output_config` (the effort and a JSON schema for the answer), with tools and with marks for the cache. The review needs both.

**When it counts as passed.** All six points hold, the first five for Claude Code, the sum is within 5% of GitHub's report, and GitHub, asked in writing, has not said no. If the points hold for Copilot's own program too, it is one more agent for the same source, once the gateway speaks the format it uses. Where the administrator of an organization does not allow the token of a GitHub App, no service of ours can spend its credits: the way by reports needs the same token.

**If the check passes,** Copilot is a source like any other, with two things still to design. Its token lives for one hour, and the gateway reads its keys only at start (section 13). And the gateway has to add the two headers that the forwarder adds in the check. The limit is hard, the machine holds only a pass, its network stays closed, and Copilot does not need "record spend". Light reviewers can spend credits too: our own harness sends their requests through the gateway, and [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) still holds. **If it fails,** the way by reports below stays the first fallback, and the owner is asked then (section 13, question 1).

**The other ways we weighed:**

| Way | What we get | Where it stands |
|---|---|---|
| **Copilot's program in a container of its own,** outside the agent machine, with only our tools | The token stays out of the agent machine. The limit is Copilot's own and soft. We write the tools ourselves | A second fallback, from GitHub's documentation. Not tried |
| **Copilot with someone else's model address** | The requests pass the gateway in an open format, and the limit is hard. The credits are not spent: the key of that source pays | Stays possible |
| **A pipe:** the gateway passes the encrypted connection through | The gateway becomes a network proxy that can neither read nor count | Dropped on 2026-12-28 |
| **Open the connection** and read the requests | It could count. But this means parsing someone else's protocol that is not documented; it breaks with any Copilot update. We did not check whether GitHub's terms allow it | Dropped |

**How a run on credits goes by reports,** if the check fails. The limit of the run is 500 credits, that is $5. The steps show the simple case, one call at a time.

1. The decider opens a run in the gateway with that limit.
2. shepherd creates the machine. The agent in it is Copilot's program behind a harness adapter, like any other heavy agent ([ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md)). It holds the one-hour token. The machine's network is open to the gateway, the package store and Copilot's addresses.
3. Copilot makes a call to the model and says that it cost 40 credits.
4. The adapter sends that out with the other step events. shepherd passes it to the decider.
5. The decider hands it to the gateway with the command "record spend".
6. The gateway adds it to the budgets of the run: 430, then 470.
7. 30 credits are left and the last call cost 40. The gateway answers "the limit is reached".
8. The decider closes the run. shepherd deletes the machine.
9. The person is told: the limit was 500 credits, 470 were spent.

Copilot reports its spend in credits itself, so no price table is needed for it. The rule of section 7, that no run opens on a model without a price, needs an exception for such a source. The cost of one call is the change in the session's total. As a second brake the adapter gives Copilot's program the same limit for its session.

**What is weaker than with a source the gateway carries:**

- there is no stop before a request, so all requests in progress can go over;
- the gateway cuts nothing itself: the work stops when the machine is deleted;
- a token sits inside the machine. It can only spend credits and lives for an hour, but rule 1 of [Running our own agents](own-agents.md), section 9, says the machine holds only a pass. The owner decides (section 13);
- the machine's network has to be open to GitHub. Through the same addresses hostile code could carry the code of the repository out.

**Light reviewers cannot spend credits by reports.** The Copilot SDK is a ready-made agent program, and [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) keeps ready-made agents out of the trusted service. So if the check fails, light reviewers reach a provider's API or a local model through the gateway, and Copilot credits serve heavy agents from stage 3, when agent machines appear.

## 9. A person's own Claude subscription

The trial of 2026-12-21 ran this way, at no extra cost.

**Allowed,** by Claude Code's documentation as read on 2026-12-25: a person runs the unmodified Claude Code under their own subscription, also from a script or in a machine. The command `claude setup-token` gives a token for that; it lives for one year.

**Not allowed:** to pass other people's requests through one person's subscription, or to keep such a sign-in in a service of ours on behalf of its users. So a subscription cannot sit in the gateway for a team. Each person needs a subscription or an API key of their own.

**It does not work for our light reviewers.** They call the API themselves, and a subscription works only inside Claude Code and Anthropic's own applications.

**The limit would be by reports,** if "record spend" is built. A subscription has no price per token: it has a limit for a session and for a week. Claude Code works out an estimated price itself and reports the tokens of each answer, so such a run is counted the same way as a run on Copilot by reports. The flag `--max-budget-usd` stops a run by that estimate and `--max-turns` by the number of turns. The estimate can be passed a little. The documentation does not say that the flag works on a subscription, and we did not check.

**A hard limit may be possible here too.** By Claude Code's documentation its requests can go through a gateway while the person's own sign-in pays. Then the gateway sees every request and can refuse the next one. We have not tried it, and it is for the person's own work only. Until one of the two ways is built, the gateway does not hold such a run, and it is not in the first version.

**A plan with credits for the API.** The Max plan carries $100 of API credits a month, Ultra $200, and Team up to $500 for all seats. They cover the API and the Agent SDK, not Claude Code. They arrive in an organization in the Claude Console, where an ordinary API key is made. Such a key is a source of the first kind, with a hard limit, and the credits are its ceiling: when they run out, requests stop and nothing is charged to the plan.

## 10. The gateway from the inside

The sketch [The gateway from the inside](gateway-sketch/gateway.likec4) draws this section: the parts, the tables and four flows.

On 2026-12-28 we read sluice's code in its public repository. One part of six exists: the store, the control calls and the operator's commands. The part that carries requests to a model does not exist yet, so the rules of section 4 change no working code of sluice. What else the reading showed is in section 13. The review program is written already. Where this note asks something new of it, that code changes; section 12 lists it.

**One process with two ports,** in place of the five processes of the old requirements. A pass is exchanged for the key inside the process, so the key broker and the two edges are not needed. The cost: the process that reads requests from agent machines now also holds every provider key. In the old design an edge that was broken into gave away none. The line between "parse the request" and "the part that holds the keys" stays a module boundary, so that an edge with no keys can be moved out later.

**The data port** takes model requests from light agents, agent machines and, from stage 3, people's own tools. It speaks https: our review program refuses an address with plain `http://` on another machine, unless whoever runs the service allowed it (FEAT-1, ARCH-SINGLE-EGRESS). A request passes four parts in a row, and they do the steps of section 4: **Sign-in** step 1, **Request rules** step 2, **Reserve** step 3, **Send and meter** steps 4 and 5. Only Send and meter adds the key of a source, so Reserve has the input counted through it. Reserve asks the ledger to set the money aside, Send and meter to write off the real price.

**The control port** has its own listener. Only the decider reaches it, with the control key. Every call is logged.

| Command | What it does |
|---|---|
| Open a run | Records the run under the name that the core gives it, its limit, the source, the exact names of its models, the cap on one answer, the time to live and, when a person pays, who. Puts together the list of budgets. Refuses a source that it does not have, and a model that has no price at that source. Sending it twice changes nothing |
| Issue a pass | Gives the pass once. A new pass closes the one before |
| Read the spend | For a run, for the month of a source or for the month of a person: the limit, what is spent, in all and by model, what is set aside, whether the figure is final, how much of it an agent only reported, whether an answer was shortened for lack of money, and the last refusal for money: which budget ran out, when and how many times |
| Close | Cuts the answers in progress and closes the run and its pass. Answers whether it was cut and whether it was recorded. An answer that is cut ends with an error of the type `permission_error`, so our review program does not ask again |
| Record spend | Adds what an agent reported to "spent" in every budget of its run, marked as reported. Nothing is set aside for it. Answers whether the limit is reached. Built only if a source we need cannot pass the gateway: Copilot (section 8) or a person's own subscription (section 9) |
| Settings | Models, prices and the list of allowed fields, to read and to change. The limit of a person's month, with who asked and who allowed it. People are named by an identifier that says nothing about them. Not addresses, not keys, and not the limit of a source's month |

The first four are the calls the notes already name. "Stop" for one task, for one repository or for everything is the same close command for many runs.

**The core builds on "read the spend"** (FEAT-6, ARCH-CORE-MONEY). It asks what every run cost, also one that failed or was cancelled, for a day at most. Until it has the answer, the whole limit of the run stays set aside, and the next try of the task waits. So the gateway:

- keeps the sum of a closed run for longer than a day;
- calls the figure final when the run is closed and nothing is set aside for it any more. An estimated price is final too;
- answers "not known here" for a run that was never opened, which the core counts as no cost, and "not final yet" when that is so.

**This is the list of commands, not their contract.** What each command takes, answers and refuses is not written yet. It goes into FEAT-0 together with the contract of model requests (section 12).

**What the other documents ask about sluice,** and what this note proposes:

| The question | Where it stands | The answer here |
|---|---|---|
| Which call opens a pass for a review, which of the two edges takes the requests, and is a spent budget 402 or 422? | R13 in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) | "Open a run" and then "issue a pass", as for any other run. The requests go to the one data port. A spent budget gets 402, a closed pass 403 |
| Can a pass open one model only? | C12 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md) and the [plan of the core](core-plan.md), section 7 | Yes. A pass opens only the models it names, and a request for another one gets 400 |
| Does sluice say how high its limit for a month is, and whether the month or the run was used up? | CO29 in [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md) | Both. "Read the spend" gives the limit of a month, and the refusal names the budget that ran out |
| Is a run that is registered twice one run, and does "what did it cost" say whether the number is final? | The plan of the core, section 7 | Yes to both |
| What did a pass cost, by model? | The plan of the core, section 7 | "Read the spend" adds up the request log by model |

**The state the two ports share:**

| Part | What it remembers | Where it lives |
|---|---|---|
| **Passes and stop** | Live passes, stopped passes, the answers in progress | In memory |
| **Sources and prices** | Address, request format, key and the limit for a month; models, prices and the list of allowed fields | A copy in memory. The originals: the first four in a file on the server, read at start and never written into the database, the rest in the database |
| **Ledger** | The limit, the amount set aside and the amount spent of each budget | In the database. The limit of a source's month comes from the file on the server |

**What lies in the gateway's own Postgres database,** apart from that of the closed part ([ADR 32](../architecture/adrs/0032-the-core-reacts-by-rules-and-keeps-a-journal.md)):

| Table | What is in it |
|---|---|
| Sources and prices | One row for each source, with its name in the file and its models, and one for each price of a model, with where it comes from. The list of allowed fields |
| Budgets | The amount set aside, the amount spent and the limit, except that of a source's month, which is in the file |
| Runs and passes | A run: its name in the core, source, models, cap on one answer, list of budgets, time to live, whether it is closed, and its last refusal for money. Of a pass only a fingerprint is kept |
| Money set aside | The holds that are still open, so that they can be written off after a crash |
| Request log | One row for each request or report: its number and time, the run, the source and the model, tokens by kind, the price, the price list it was counted by, who reported, how full the context window is if the agent says, the provider's own report as it came, whether the answer was shortened, and whether the figure is estimated |
| Control log | Who called what on the control port |

**Only the ledger changes money.** A request the gateway carried and a report from an agent end in the same counter.

**"Stop" lives in memory,** so it works while the database is down. Close cuts the answers at once and puts the pass on a list in memory. If the database does not answer, the command says "not recorded", and the core repeats it until it is. No request goes through without the database, because there is nowhere to set money aside, so the pass cannot come back to life in between. For the core "cut" is enough to go on with a stop. Before another run takes the place of the old one, the old pass has to be closed (FEAT-6, ARCH-CORE-RESTART). We read that as "recorded".

**So one copy of the gateway runs.** What a restart can lose is in section 13. Whether one copy carries the load has to be shown by a load test (section 14).

**How this lies on the old model of FEAT-0:**

| It was | It becomes |
|---|---|
| `edge` and `trustedEdge` | Sign-in, Request rules |
| `broker` | Gone: a pass is exchanged for a key inside the process |
| `core` of sluice | Reserve, Send and meter, Ledger, the control port |
| `store` | Postgres |
| `mock` | Gone: the fake model of the test platform plays the provider ([ADR 31](../architecture/adrs/0031-the-test-platform-is-a-project-of-its-own.md)) |
| `registerAttempt`, `createTicket`, `getAttemptSpend`, `revokeAttemptKey` | Open a run, issue a pass, read the spend, close |
| `putTeam` | Gone: the gateway knows no team (section 5). Models and prices are in Settings, the month of a team is with the core |
| Nothing | Record spend, if it is built |

**The first version, up to the gate:** one format, sources as in section 7, the rules of section 4, the budgets of section 5, the first four commands and the settings, "stop", the request log, and a command on the server, outside the control port, that prints a day's total per source to compare with the bill by hand. Personal keys come at stage 3. Reports by team and by repository come from the core.

**The gate.** The [Team roadmap](team-roadmap.md), section 3, already has one, and all of it stays: our light harness, with a pass, reviews a test pull request; Claude Code, with a pass instead of a key, finishes a whole task; "stop" answers 403 and closes the pass; no money answers 402. We add two things:

- **The table of section 4 is repeated.** The healthy task, with four helpers at once and one broken answer, finishes with a limit of $1. The wild task is stopped at $1 and at $5, the log shows no more than the limit, and "read the spend" names the budget that ran out.
- **What the core builds on is shown.** A run that is opened twice is one run. "Read the spend" gives a final figure after a run was closed and after one broke off. A model that the pass does not name is refused.

The whole gate can be shown with a fake model, so it waits for no key.

**The order of work.** Stages and pieces are those of the [Roadmap](roadmap.md), section 2. By the [Team roadmap](team-roadmap.md), section 2, FEAT-0 and sluice are for one person, role R3. FEAT-1, for role R1, was rewritten on 2026-12-27. Nobody is named yet for the check of Copilot and for most other changes of section 12.

1. The owner answers the six points of the first page and questions 1 to 8 of section 13.
2. FEAT-0 is rewritten, together with the places of FEAT-1 that its [decision 0001](../features/FEAT-1-precise-advisory-pull-request-review/adrs/0001-sluice-placed-by-two-features.md) names, and section 12 is done. No rule of sluice is written before that ([Team roadmap](team-roadmap.md), section 4).
3. The first version up to its gate, with a fake model.
4. The first real sources. The last step of piece 1a, step 6 of the [plan for building the review](review-plan.md), waits for this gate and needs a paid one. A local model can come first, for Claude Code.
5. Stage 3: agent machines and personal keys. Later: the subscription to events.
6. The check of Copilot, at any time, when somebody wants to spend credits. It needs a token and a yes to the exceptions that section 8 names.

## 11. One record of spend for any agent

This section answers wishes 7 and 8 of section 2 **[A]**.

**The abstraction is one record of spend.** Whatever the agent and whatever the source, each request to a model ends as one row of the request log with the same fields. Section 10 lists them. One row, for example: number 1532, run 7, a provider's API, `claude-opus-5-5`, new input 12,400, read from cache 9,000, output 850, $0.08, reported by the gateway.

The tokens come by kind because input, output and cached tokens cost differently. The money is worked out from them, so both are seen.

**Two writers, one record.** For a request the gateway carried, the gateway writes the row. For a request it did not see, the agent's adapter reports, and the decider hands the report to the gateway with "record spend". The harness adapter is part of [ADR 27](../architecture/adrs/0027-heavy-agents-plug-in.md) already; it would get one more kind of event.

**What wish 7 calls a session is a run.** A task may have many: a test agent, then a code agent.

**What each agent gives by itself.** On 2026-12-28 we ran the three programs against a fake model:

| Agent | What it reports | How often |
|---|---|---|
| Claude Code | The tokens of each answer of the model with an estimated price, and a total at the end | After each answer |
| Copilot | The tokens of a call and how full the context window is. Its SDK also gives the session's total in AI credits; we did not see that, because no credits were spent | After each call in its telemetry. Its plain output gives a total only at the end |
| Codex | The tokens | After each request in its telemetry. `codex exec --json` reports only once, when the whole run ends |
| Our light agent, or any agent on a local model | Nothing is needed: the gateway sees the answer | Each request |

**One format for all three.** Each of the three programs can send its spend as OpenTelemetry, an open standard for such reports. In a trial one small receiver got a row for every request from all three, with no adapter of ours. They count the input differently: Claude Code leaves out what was read from the cache, the other two include it. If reports are ever needed, the adapter takes the tokens from there; Copilot's credits come from its SDK.

**Which writer each source has** follows from section 3: where the limit is hard, the gateway writes the row; where it is by reports, the agent reports. Codex with an API key comes later: it speaks only the Responses format, and its image has to switch web search off, or the gateway refuses its first request. Until "record spend" is built, nobody writes a row for a run on a person's own subscription, and Claude Code's own flags are the only brake.

**The window and the tokens spent are different numbers.** The window says how large the talk is now. The tokens spent are the sum over all requests, and the money follows them: an agent with a full window pays for the window at each request. The window serves as one more signal, for example "stop when it is 90% full".

**Where the observer comes in.** A subscriber learns of a request after it happened, so the hard check stays in the request's own path (section 4) and is not an observer. Everything after a request can be one: a view of the spend as it grows, the work record, a notice at 80% of a run's limit. The subscriber is the decider, because it holds the control key. The page talks only to the closed part ([ADR 19](../architecture/adrs/0019-the-console-holds-no-right.md)) and gets the spend from there. For now the decider reads a run's spend with the command it already has. When somebody needs to see the spend grow while a run goes on, a subscription is added to the control port: "send me the rows from number N". Two rules make it reliable:

- **A message may be lost; money may not.** The exact spend is in the request log. A subscriber that was away reads what it missed from the log, starting from the last number it saw.
- **The gateway does not wait for subscribers,** and it calls nobody: the subscriber connects to it.

**This is not a ranking.** [ADR 18](../architecture/adrs/0018-spend-shown-by-outcome.md), still a proposal, forbids lists of people ordered by spend. Spend by run and by task is not one. Who may see a run and its spend will be settled together with the roles ([The page of one pull request and its run](run-page.md), section 5).

## 12. What this changes in older documents

Nothing below is changed yet. The first table changes accepted ADRs, so it needs the most care. Some of its rows touch only what the ADR itself calls a default or a proposal. The second asks for changes in the features of 2026-12-27 to 2026-12-30, whose wording is not accepted yet. The third is settled when FEAT-0 is rewritten. The fourth follows from the others.

**Accepted ADRs, and the notes that repeat them:**

| Document | What it says now | What it should say |
|---|---|---|
| [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md), the [README](../README.md) | One provider, Anthropic first. Every source is a provider key with a monthly limit at the provider | A model source is an entry on the server and a row of settings. A local model has no key and no limit at a provider. A provider's monthly limit belongs to a workspace, not to a key |
| [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) | Every model call goes through sluice. The README (the row about vizzori in the table of repositories) and a few older notes, such as [Reviewers](reviewers.md), section 12, still send review past it | Review goes through it there too. So do Copilot's calls, if the check of section 8 succeeds. A run on a person's own subscription does not pass the gateway yet (section 9) |
| [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) and [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md) | Review and agents have separate provider keys, each with its own limit at the provider | True for a provider's API. On Copilot credits both share one pool, GitHub has no limit for either, and only the gateway's budgets keep them apart |
| [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) | A team may add a provider key of its own from stage 5. sluice stores it, and only that team's runs use it | Whoever runs the gateway puts the key into the file on the server. The decider names that source only for runs of this team |
| [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md), [Parts](parts.md), section 2.6, and the [Team roadmap](team-roadmap.md), wave 1 | A pass names the provider key and who pays, a person or a team | It names the source and, when a person with a limit of their own pays, the person. The core knows which team pays, and keeps its month (FEAT-9, COMPANY-MONTH) |
| [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md) and the old [sluice architecture requirements](../features/FEAT-0-founding-the-product-family/specs/sluice/arch.spec.md) | sluice knows no code host and holds no credential of one | One exception, if the check of section 8 succeeds: GitHub's token for Copilot. With the permission "Copilot Requests" alone it only spends credits |
| [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md), [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md), [Parts](parts.md), section 2.7, [Running our own agents](own-agents.md), section 5, and the [Team roadmap](team-roadmap.md) | The closed part talks to sluice through four calls: open a run, issue a pass, read spend, close | The four calls and the settings. "Read spend" also answers for the month of a source. "Record spend" is a fifth only if a source we need cannot pass the gateway. A subscription comes later, when somebody needs it |
| [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md), [Running our own agents](own-agents.md), section 5, and the [Team roadmap](team-roadmap.md), wave 1 | The first version has one provider, one request format, and a limit per task and per month | One request format, any source that speaks it (section 7), and a limit per run and per month (section 5). The core keeps the money of a task |
| [ADR 8](../architecture/adrs/0008-attempt-in-disposable-vm.md), [ADR 15](../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md) and FEAT-0's own [decision 4](../features/FEAT-0-founding-the-product-family/adrs/0004-attempts-registered-before-keys.md) | sluice reserves an attempt's whole budget before the attempt starts. An edge outside the machine exchanges the attempt's ticket for a key | Opening a run sets nothing aside in the gateway: money is set aside for each request. The core keeps the whole limit of a run aside in its own journal. The pass is exchanged for the provider's key inside the gateway |
| [ADR 11](../architecture/adrs/0011-fail-closed.md) and the old sluice architecture requirements | An unknown field in the provider's report charges everything set aside | The fields we know are charged, and one alert goes out |
| [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) and [Parts](parts.md), section 1.4 | A run started for another run, such as the check of a finding, is paid from the first run's budget | It has a limit of its own, and the task pays for it, except for the more expensive run for the whole repository (section 5). FEAT-6 says so already (CORE-BUDGET, CORE-STRONGER-AGENT) |
| The stop rule: [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md), [ADR 7](../architecture/adrs/0007-own-narrow-gateway.md), [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md), [Running our own agents](own-agents.md), section 5, and the [Team roadmap](team-roadmap.md), sections 3 and 7 | If sluice cannot be finished, a pinned LiteLLM takes its place, for review and for agents | At stage 1a at most, if what section 13 says of LiteLLM holds. What takes sluice's place for agents is then open |
| [ADR 2](../architecture/adrs/0002-sluice-is-its-own-product.md), [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md), [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md), the README, [Running our own agents](own-agents.md), sections 1, 5 and 10, the [Roadmap](roadmap.md), section 1, [Services we need](services-we-need.md), sections 2 and 6, and the [Team roadmap](team-roadmap.md), wave 1 | Half of sluice is ready, 1100 to 1800 lines are left, 15 of the 19 requirements are needed | One part of six is ready. The lines have to be estimated and the requirements counted again |
| [obligations.yaml](../architecture/obligations.yaml), `no-key-in-vm` | No sluice key is in the machine; the edge adds the key | The machine holds a pass. The question about the Copilot token stays only if the check fails |

**The features of 2026-12-27 to 2026-12-30:**

| Document | What it says now | What we ask for |
|---|---|---|
| [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/specs/vizzori/spec.md), COMPANY-MODELS, and [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/specs/vizzori/arch.spec.md), ARCH-RUN-LIMITS | Whoever runs the service names the allowed models with their prices | The settings name only the models. vizzori reads the prices from the gateway (section 7) |
| FEAT-9, ARCH-COMPANY-MONEY, and FEAT-6, CORE-BUDGET | Every task counts in the months of its team and of the installation | What a run on a local model cost is left out, because nobody bills it. "Read the spend" gives the cost by model, so the core can tell |
| FEAT-1, ARCH-RUN-LIMITS | An answer that broke off counts with the most it can cost | The known part plus 20%, in the gateway and in the review program alike (section 4) |
| FEAT-1, ARCH-GATEWAY-RETRIES, ARCH-PAUSE-PASSED-ON and REVIEW-FAIL-LOUD, and the review program | It ends at a 402 and at a 403. It waits after a 429 as told and reports it as a pause of the whole key. The program does the same after a 503 with `Retry-After`; FEAT-1 says only that it waits longer each time. It does not read which budget ran out | It reads two things in the body: which budget a 402 names, and whether a 503 is about one run or about everybody. And it tells an answer that was shortened for lack of money from one that was too long (section 4) |
| [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/specs/vizzori/arch.spec.md), ARCH-CORE-MONEY and ARCH-CORE-DOOR | After a run the core asks the gateway what it cost | It also asks whether money was refused, and by which budget (section 6) |
| FEAT-1, RULES-REVIEWERS and REVIEW-LIMITS, and [Reviewers](reviewers.md), section 3 | `limits` holds the money, the minutes and the turns | One more field: the cap on one answer (section 4), also in the shared contract of the agent's profile ([Team roadmap](team-roadmap.md), wave 0). vizzori has to know it before anybody writes it, because a settings file with an unknown field stops every review of its repository |

What FEAT-1, FEAT-6 and FEAT-9 say of the money of a task, of a day and of a month stays as it is, except for the row about a local model. This note follows it.

**The old requirements of FEAT-0:**

| Document | What it says now | What it should say |
|---|---|---|
| The old [sluice requirements](../features/FEAT-0-founding-the-product-family/specs/sluice/spec.md) | An attempt's whole budget is reserved when it is registered, and a key's budget is never raised | Money is set aside for each request, in every budget the pass draws from. The limit of a run stays as it is; a person can enlarge the money of a task in the core |
| The same | No money gets 422. A revoked key, or one past its time to live, gets 401. A model outside the key gets 403 | No money gets 402. A closed pass, or a run past its time to live, gets 403. A model the pass does not name gets 400 |
| The same | A key cannot be revoked while the store is down | "Stop" works at once, and the core repeats it until it is recorded (section 10) |
| The same and the architecture requirements | A stopped answer is charged what was metered. After a crash the money stays reserved until a sweep releases it | The known part plus 20%. After a crash the whole amount is written off on start (section 4) |
| The old [sluice architecture requirements](../features/FEAT-0-founding-the-product-family/specs/sluice/arch.spec.md) | The price table is pinned to a commit. A person reviews every change, and it passes a test against the provider's published prices | Prices update by themselves. Only a sharp fall waits for a person (section 7) |
| The same | Five processes: two edges, the key broker, sluice's own core, the mock | One process with two ports (section 10) |
| The same, the test "Concurrent requests do not overrun a budget" | Requests at the same moment that do not fit are refused for good | They wait while the money is only set aside |

**Notes and contracts:**

| Document | What it says now | What it should say |
|---|---|---|
| [Running our own agents](own-agents.md), section 3, step 3 | The gateway sets money aside for the task | For each request |
| [Running our own agents](own-agents.md), section 5, rule 2, and the [Team roadmap](team-roadmap.md), the four rule changes | A cut-off answer is charged everything set aside for it | The known part plus 20% (section 4) |
| [Running our own agents](own-agents.md), section 9, rules 1 and 4 | The machine holds only a pass. Limits sit outside; if we cannot count, we refuse | True where the requests pass the gateway, Copilot's included if the check of section 8 succeeds. If it fails, the owner decides whether a one-hour token in the machine is acceptable, and the limit there is by reports |
| [Parts](parts.md), section 2.6, and the [Roadmap](roadmap.md), section 4 | Limits per provider key, per person and per run. A second provider when a model other than Anthropic's is needed | A local model may come first |
| [Reviewers](reviewers.md), section 8, and [Services we need](services-we-need.md), section 11 | The limit of a run is soft, only the provider's monthly limit is hard, and the cost comes from a price table in the release | The limit of a run is hard, as in FEAT-1, and the gateway keeps it too. The core takes the cost from "read the spend" |
| [Reviewers](reviewers.md), section 11 | Once a month the spend at the provider is compared with the run records | The bill is compared with the gateway's total (section 7) |
| The contract of model requests | The client's half is written: what the review sends and what it does with each code is in FEAT-1 (ARCH-SINGLE-EGRESS, ARCH-GATEWAY-RETRIES) and in its code. The gateway's half is written only for the old design, in FEAT-0's [contract](../features/FEAT-0-founding-the-product-family/specs/sluice/openapi.yaml), and it is not among the contracts of wave 0 in the [Team roadmap](team-roadmap.md) | It is short: the header with the pass, which the review program sends as `x-api-key`; the Messages format, for the review always as a stream; the codes 400, 402, 403, 429, 502 and 503; what the body of a 402 and of a 503 says, and how an error of the provider is told from one of the gateway; the list of fields, at least those that ARCH-SINGLE-EGRESS names |
| The [plan of the core](core-plan.md), section 5, the contract with shepherd, and the [Team roadmap](team-roadmap.md), the machine contracts: harness adapter and work log events | The adapter's events are the steps of the work | The adapter sets the cap on one answer in the agent's program. Only if the check of section 8 fails: one more kind of event, the spend of a call, which shepherd passes to the decider with the progress |
| [The test platform](test-platform.md), section 4 | What sluice counted equals what the fake model charged, and no run spends more than its limit | True for every answer that came whole with a report the gateway can read. For a broken answer, for a field the gateway does not know and after a crash of the gateway the two may differ, and a run may pass its limit a little (section 4) |
| [Team roadmap](team-roadmap.md), the gateway's gate | Our light harness reviews a test pull request, Claude Code finishes a whole task, "stop" answers 403, no money answers 402 | Also the healthy and the wild task of section 4, and what the core builds on (section 10) |

## 13. The owner decides

The things listed at the top of this note are the owner's to decide: they change accepted decisions, ADR 11 among them. A default is what we advise. Without an answer nothing is built by it. For a yes to this note the owner also answers:

1. **Can Copilot wait?** Default: yes, the first version does not need it [A]. When somebody wants to spend credits, the check of section 8 comes before anything is built. What comes next if it fails, the reports or a container of its own, is asked only then.
2. **Which source pays for the first real runs?** Money is needed only at the last step of piece 1a: everything before it runs on a fake model. That step needs Opus 5.5, and Opus 5.6 to compare with it. One full replay is 10 changes, three times each: about $33 at the notes' sample price of $1.10 for one review with its checks, and at most $90 at the ceiling of $3. The final set of 6 changes comes on top. A limit of $100 a month for this was accepted on 2026-12-27 ([Plan for building the review](review-plan.md), section 7). For the reviews after that FEAT-9 names no sum: whoever runs the service sets it. Default: an Anthropic key in a workspace of its own. Copilot credits can take its place if the check has been made by then and has passed.
3. **Which source comes first?** Default: a local model, with Claude Code. It proves at once that the gateway is not tied to one provider, and with a nominal price its limit can be shown. It needs a server with a graphics card; without one the paid source of question 2 comes first. Our review program cannot use a local model yet: it takes only names that begin with `anthropic/`.
4. **Who refreshes the prices and compares the total with the bill?** Default: the vizzori service refreshes the prices, through the settings commands (section 7). A person compares with the bill by hand at first, because the key that reads Anthropic's bill can manage the whole organization.
5. **The guard for a falling price.** Default: a fall of more than 30% waits for a person.
6. **The price of a local model.** Default: that of Haiku 5.5, counted for the run and, in the core, for the task. A cap on requests at once belongs next to it, in the gateway: the scarce thing there is the graphics card, and FEAT-9 has no number for one source.
7. **Where the prices come from.** They are refreshed once in 24 hours [A]. Default: the provider's own list where there is one, then OpenRouter's. LiteLLM's file is a second source to compare with, not the only one.
8. **May the person who started a task add money to this one task alone?** The rest was settled on 2026-12-30: only whoever runs the service raises the limits for a month, and a limit that is raised on the page waits for a second person (FEAT-9, COMPANY-MONTH and COMPANY-SECOND-PERSON). For the money of one task FEAT-6 says only that a person can enlarge it (CORE-BUDGET). Rule 11 of [Services we need](services-we-need.md), section 5, asks for another person every time. Default: yes [A], alone up to a ceiling set in advance, and another person above it.

Later:

9. **How many credits a month may the agents take, if Copilot is a source?** GitHub cannot limit one app, so the gateway's limit for this source has to hold the share. This is asked only when the check has passed. There is no default: the project is open source, so whoever installs it sets the number for the organization that pays. Its administrator can say which plan it has, how many credits its seats include, and whether the option to stop is switched on.
10. **May a one-hour Copilot token sit in the agent machine?** Asked only if the check of section 8 fails. The token can only spend credits, but the machine's network must then be open to GitHub. It is needed by stage 3, not before.
11. **May 20 heavy tasks hold a whole month?** The core sets the whole money of a task aside from the month when it begins (section 5). With tasks of $15 a month of $300 is held by 20 of them while little is spent. Default: it stays as FEAT-9 has it until heavy tasks exist, and is looked at again before stage 3.
12. **Which thresholds raise a notice for a run or a task?** Default: 80% of the limit, and the stop itself. This waits for the subscription. For a month it is decided: the core warns at 80 percent and when the limit is used up (FEAT-9, COMPANY-WARNED).

**Found in the review of this note and not settled.** None of this is in the rules above yet. Where we have a proposal, the line ends with it.

For the first version:

- **The turn of a month.** A run keeps the budgets of the month it was opened in, and this note does not say what happens at midnight. For the core FEAT-9 already says it: the whole cost of a task counts for the month in which the task began (ARCH-COMPANY-MONEY). Proposal: the gateway does the same. The decider names that month when it opens a run, and the run keeps its row. sluice's code already has a row for each month. The provider's bill may count by the day of the request, so that comparison can differ a little.
- **The database is away when an answer ends.** The price is known but cannot be written, and the money stays set aside. Until the core knows what a failed run cost, the next try of the task waits, for a day at most, so this belongs to the first version. Proposal: the gateway keeps the price in memory until the database is back, and gives back what no running request holds.
- **An agent that gives up waiting** ends with an error (section 4), and "read the spend" names no refusal for money. Proposal: it also returns the last 503 and the budget that was held. By this the core tells a failure that can pass, which it tries again, from used-up money. Our review program sees the 503 itself; for a program such as Claude Code this answer is the only way.
- **Alerts have no reader.** The gateway raises alerts and calls nobody. That the gateway does not answer is seen on the other side: the vizzori service says whether it can work and names sluice when it is missing (FEAT-6, ARCH-CORE-WATCHED). Proposal: the gateway answers the same two questions, whether it lives and whether it can work, and gives out its alerts as numbers and lines that a monitoring system reads.
- **"Stop everything"** stops only the runs the core knows. They stand in its journal in Postgres, so a restart loses none. What is left is a core that is down, or a journal restored from an older copy. Proposal: "close all" in the gateway itself, also as a command on the server.
- **A "stop" given while the gateway's database is down** is lost in the gateway if it restarts. The core loses no order to stop and repeats the close until it is recorded. What is left is the short time between the return of that database and the next close. Proposal: no journal on disk.
- **A person who starts a review by hand has no pass.** At the last step of piece 1a the replay and `vizzori review` go through sluice, and the decider takes no part in them. Personal keys come only at stage 3. Proposal: a command on the gateway's server opens a run with a limit and prints its pass and the prices of its models, and the person gives both to the program. Question CO21 in FEAT-9 touches this too.
- **Which code may go to which source** is settled for the work that vizzori starts: whoever runs the service names every allowed model, and closed paths go to no model (FEAT-9, COMPANY-MODELS and COMPANY-CLOSED-PATHS). So the models of a local source need a place on that list too. Open are a person's own tools, because with a personal key they do not pass vizzori, and whom a source may serve. Proposal: each source says where the text goes and for whom it works.
- **Protections that are not written down.** The old contract limits the budget of one run, the number of its requests at once, its requests and tokens in a minute, and the size of a request. It takes a ticket only from the address that used it first. This note does not say that any of this stays. Nor does it say that an address with a key must be https, and that the gateway follows no redirect, which would carry the key to another host. Proposal: all of them are rules. One changes: the old contract answers 429 to a run that is too busy. vizzori takes a 429 for a pause of the provider and starts no run on this key until it is over (FEAT-1, ARCH-PAUSE-PASSED-ON). So the gateway lets such a request wait and then answers 503, and the body says that only this run has to wait.
- **Tools and extra passes that the provider runs itself.** The old requirements refuse such tools and price each pass, and this note speaks only of addresses. One such tool can call a dearer model from inside an allowed field. Proposal: keep both old rules.
- **The provider is overloaded.** The agent gets the provider's answer, and after three answers 529 Claude Code gives up within 2 seconds. Our review program asks up to 8 times, for a little more than six minutes, and then the core tries again later. Proposal: the adapter makes Claude Code try again for a set time too, for which it has the settings `CLAUDE_CODE_RETRY_WATCHDOG` and `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS`.
- **The provider's own spend limit.** Anthropic answers 400 when a limit we set ourselves is reached, and 429 with the code `enforced_spend_limit_reached` for its own limit of the month. Our review program knows both and counts them as spent money. A ready-made agent takes the 400 for a broken request, and what it makes of this 429 we did not try. Proposal: the gateway answers 402 to both and names the source.
- **The provider's safety filter.** When it stops a request on Opus 5.5, Claude Code repeats it on Opus 4.8, and the gateway refuses that, because the pass does not name the model. Proposal: the image switches the repeat off. For our own reviewer this is settled: "the model refused" is a reason of its own, and no other model is asked (FEAT-1, REVIEW-FAIL-LOUD and MODEL-CHOICE).
- **Thinking in a broken answer.** The stream does not always show it, so the known part can come out too low. Proposal: count the seconds since the start times the model's top speed.
- **Pictures and PDFs where a source does not count tokens.** By bytes a picture is many times too dear, and a PDF can be too cheap. Proposal: a picture is a fixed number of tokens, and a PDF is refused.
- **The guard for prices.** It is not said where it lives. Several small falls in a row pass it, and a rise ten times too high is applied at once. The price in OpenRouter's list is that of one host, not always of the provider we call. Proposal: the guard is in the gateway, it compares with the last price a person confirmed, and a rise that only one of two lists shows waits.
- **The request log** shows from stage 3 when each person works. Proposal: the text of requests and answers is never kept, a row carries a number in place of a name, the same as in the core's journal, and rows live 90 days. That is our own number. What each run cost stays in the core's journal.
- **An update that changes the tables.** The previous version of sluice then refuses to start, because it does not know the new version of the tables. Proposal: a release only adds to the tables, and they name the oldest sluice that may still run on them.

For later stages:

- **Copilot's token lives for one hour,** and the gateway reads its keys only at start. The last step of piece 1a needs an answer only if credits pay for it (question 2). Proposal: the gateway holds the private key of the GitHub App and makes a new token before the old one ends.
- **What comes next if the check of section 8 fails.** This note puts the reports first. By reports one wrong report can use up the month for every run, and a run that is paid by reports has no hard limit. Proposal: first Copilot's program in a container of its own, and the reports, with a token in the machine, only after that.
- **A personal key has only a monthly limit,** so the example of section 2 is not covered on a person's laptop, and no command issues, lists or withdraws such a key. Proposal: a limit for a session and for a day, and the three commands.
- **Claude Code on people's laptops updates itself** and can send a field that is not on our list. Proposal: the refusal names the field, and people use the stable channel.
- **A long task marked "do not interrupt"** can be cut by the time to live of its run. The plan of the core (section 5) wants a pass to be renewed, and there is no command for that here. Proposal: the time to live is a net for forgotten runs and lies far beyond the task, so nothing has to be renewed.
- **A wrong charge cannot be taken back.** Proposal: one more kind of row, a correction with its author and reason. The core takes the figure of a run that has ended as final, so it does not hear of it, and the daily comparison of the month shows the difference (FEAT-9, ARCH-COMPANY-MONEY).
- **A restored backup** forgets the last spend, and a stopped run can look open again. Proposal: a person closes every run and corrects the month by the provider's bill.

For the plan:

- **The gates of pieces 3a and 3b say nothing about the money limit.** Gate 3b asks only that "stop" ends the spending within 10 seconds. Proposal: in 3a the spending ends at once and the machine is gone within a minute after the limit, and the person sees the limit, the spend and what is done. In 3b a person adds money and the work goes on.
- **Neither roadmap has a place** for Copilot, a local model or prices that update by themselves.
- **"Half of sluice is ready" is out of date.** One part of six exists. Of its 116 tests 74 are listed as failing; we did not run them. The estimate of 1100 to 1800 lines is from 2026-12-21, before several sources, lists of budgets and settings. The stop rule of 3600 lines needs a new number too, and one reading: [ADR 29](../architecture/adrs/0029-every-model-call-goes-through-sluice.md) counts the whole program, [Running our own agents](own-agents.md) only new lines.
- **LiteLLM can stand in for sluice at stage 1a at most.** As far as its documentation shows, by default one request can pass the limit, and we did not find that it cuts an answer in progress.
- **The ban on Copilot by reports in older documents,** among them ADRs 8, 27 and 28, is not in section 12. It matters only if the check of section 8 fails.

## 14. Caution

- What we ran from 2026-12-28 to 2026-12-30: Claude Code 2.1.346, Codex 0.169.0 and Copilot's command-line program 1.0.49, on one computer, against a fake model and small gateways of our own. The cases of section 4 ran at least three times, those with a 503 at least twice, the others once. The answers were written in advance, and the tokens were counted as bytes divided by four. There was no real provider, no real credit, no local model and no sluice.
- We read sluice's code at commit 47c98fd and the code of the review program at commit 496f574, and ran neither.
- We did not try the design under load. The service is to be built for 60 runs at once and 600 reviewed commits in a working day of eight hours (FEAT-9, ARCH-COMPANY-LOAD). All of them pass one copy of the gateway, and all requests of one source change the same row of its month. sluice's suite in the [test platform](test-platform.md) needs a load test for this.
- The sketch was checked by `likec4 validate` and by looking at it. It is a drawing of this note, not of the code.
- The facts about OpenRouter, LiteLLM, Ollama and llama.cpp come from search results of 2026-12-25, not from reading each page in full. The pages of GitHub and Anthropic in section 15 we did read, some of them only in the parts we needed.
- We did not check that the Copilot SDK gives the session's total in credits after each call and not only at the end of a session, or what one call costs on a usual task. The limit by reports depends on both.
- GitHub's list of addresses that Copilot needs includes `api.github.com`. Which of them the program needs in an agent machine we did not check. This matters only for the way by reports.
- The command "record spend" is named, not designed: its fields, what it answers, and what happens to a report that comes twice, is lost or cannot be written. It waits for the check of section 8.
- We did not check whether the public price lists carry the prices that depend on the length of a request.
- We do not know whether a local model can do the `bugs` review. Nor do we know whether Ollama and llama.cpp take the fields that our review program sends, among them `thinking`, `output_config` and the marks for the cache.
- Our own numbers: 30% for a falling price, 32,000 and 8,000 tokens for one answer, 60 seconds of waiting, 5% on the count of tokens, 20% on a broken answer, 2.5 bytes for a token, 90 days for the rows of the request log, and 5% for the check of Copilot. The threshold for the comparison with the bill has no number yet. The 40 credits a call in the example are ours too.

**How to repeat the trial of section 4.** It needs no key and spends no money. Claude Code runs with an empty home folder. `ANTHROPIC_BASE_URL` points to a local server, `ANTHROPIC_API_KEY` is any word, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` is 1, the model is `claude-opus-5-5`, and the prompt is "Write a DTO for the user", given with `claude -p` and `--dangerously-skip-permissions`. For the new rules `CLAUDE_CODE_MAX_OUTPUT_TOKENS` is 32000. The local server plays both the gateway, by the rules of section 4, and the model:

- **The healthy task.** The first answer starts four helpers with the tool `Agent` (400 tokens), the next one writes a file with `Write` (200 tokens), and the rest say "Done" (60 tokens). A helper answers once (500 tokens); its request carries the header `x-claude-code-agent-id`. Every answer takes half a second, and the third one that starts breaks off after a few words.
- **The wild task.** Every answer calls `Bash` once more (3,000 tokens) and never ends the work. The answers come at once.
- **The prices** for a million tokens: $5 for new input, which is the price of writing it to the cache ($4 without the cache), $0.20 for input that the same agent sent in its last request, $20 for the answer. The old rules set the input aside at $8 and took every byte for a token.

The author has the scripts. They are not here, because this repository holds no code. With the gate they become scenarios of sluice's suite in the test platform ([ADR 31](../architecture/adrs/0031-the-test-platform-is-a-project-of-its-own.md)).

**How to repeat the other trials,** also with a local server and no key:

- **Copilot's program:** `COPILOT_OFFLINE` is true, `COPILOT_PROVIDER_BASE_URL` is our address and `COPILOT_PROVIDER_API_KEY` is the pass. With `COPILOT_PROVIDER_TYPE` set to `anthropic` the program speaks Messages, otherwise Chat Completions. The server answers three requests and then refuses.
- **Codex:** a provider of its own in `config.toml`, with our address and `wire_api = "responses"`.
- **The codes:** the server gives the same code to every request. The 503 was tried without `Retry-After`, with 5 and with 30 seconds, and for Claude Code with two error types in the body, `api_error` and `overloaded_error`. Without `Retry-After` Codex tries 30 times in 25 seconds and ends. Most cases were stopped after 85 seconds at most. One longer run without the header showed that Claude Code ends by itself after ten more requests, in about three minutes.
- **Telemetry:** `OTEL_EXPORTER_OTLP_ENDPOINT` for Claude Code, together with `CLAUDE_CODE_ENABLE_TELEMETRY` and `OTEL_LOGS_EXPORTER`, and for Copilot; the section `[otel]` of `config.toml` for Codex.

## 15. Sources

- GitHub: [usage-based billing for organizations](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises), [budgets](https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing), [your own models in the Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/use-byok-models), [your own key in the Copilot SDK](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok), [server-to-server tokens](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/server-to-server-tokens), [usage and billing in the Copilot SDK](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/usage-and-billing), [the billing usage API](https://docs.github.com/en/rest/billing/usage), [network settings for Copilot](https://docs.github.com/en/copilot/concepts/network-settings), [billing for GitHub Models](https://docs.github.com/en/billing/concepts/product-billing/github-models), [a session's limit in credits](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/session-limits), [limits of the Copilot CLI, helpers included](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference), [apps that use an organization's Copilot](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-app-copilot-access), [the app sign-in leaves preview](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/).
- GitHub's own tool for agents in CI: [Claude Code on Copilot credits](https://github.github.com/gh-aw/reference/engines/claude/), [the proxy that holds the token and caps the credits of a run](https://github.com/github/gh-aw-firewall/blob/main/docs/api-proxy-sidecar.md).
- sluice: [the first part of six](https://github.com/Vizzori/sluice/pull/1).
- vizzori: [the review program](https://github.com/Vizzori/vizzori/tree/496f5748ab345ffb64c9b2c0035e5df77f265aed/review), as read on 2026-12-30.
- Anthropic: [API credits for Max, Ultra and Team plans](https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers), [the usage and cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api), [Claude Code's rules of use](https://code.claude.com/docs/en/legal-and-compliance), [signing in to Claude Code](https://code.claude.com/docs/en/authentication), [gateways for Claude Code](https://code.claude.com/docs/en/llm-gateway), [Claude Code's flags](https://code.claude.com/docs/en/cli-reference), [tracking cost in the Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/cost-tracking), [prices](https://platform.claude.com/docs/en/about-claude/pricing), [counting tokens](https://platform.claude.com/docs/en/build-with-claude/token-counting), [spend limits and rate limits](https://platform.claude.com/docs/en/api/rate-limits).
- OpenAI: [the events of `codex exec --json`, a pull request in Codex's repository](https://github.com/openai/codex/pull/4525), [how tokens are counted in OpenAI's agents](https://developers.openai.com/api/docs/guides/agents-api/observability).
- Local models: [Ollama and the Anthropic format](https://docs.ollama.com/api/anthropic-compatibility), [llama.cpp and the Anthropic format](https://huggingface.co/blog/ggml-org/anthropic-messages-api-in-llamacpp).
- Prices: [usage accounting in OpenRouter](https://openrouter.ai/docs/guides/administration/usage-accounting), [LiteLLM's price file](https://docs.litellm.ai/docs/proxy/model_cost_map), [the incident with that file](https://docs.litellm.ai/blog/model-cost-map-incident).
