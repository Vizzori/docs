# Plan for building the page: sign-in, the start page, harnesses

Date: 2026-12-30. **Accepted on 2026-12-30.** Where section 9 gave only an advice, the advice was accepted with the plan. Questions 12 and 13 stay open. It is the shortest way to a page where a person signs in, lands on their own start page, and an administrator sets up review from there. What is stored and who may change it is in [ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md), why the page has a repository of its own is in [ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md), and what a reviewer is made of is in [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md) and [Reviewers](reviewers.md).

**Requirement, 2026-12-30.** An agent is light. How many reviewers work (2, 3 or 4) and which model each one uses is configurable, later on a web page by an administrator. Work on that page starts right after the reviewer.

**Requirement, 2026-12-30.** Start from the very beginning: a person signs in, then lands on their own start page. They sign in through the company's directory (LDAP, FreeIPA), a provider such as Keycloak, accounts of our own, or several of these together. The requirements for this are written: [FEAT-5](../features/FEAT-5-sign-in/intent.md).

**Requirement, 2026-12-30.** People have different roles, and not everyone writes code, so nobody is asked for their account at a code host when they sign in. An administrator can connect vizzori to a particular GitHub or GitLab and give the system an access token. The roles are thought through separately, later.

**Requirement, 2026-12-30.** A person with the right role configures the flow of a review on the page, in the manner of plannotator.

**Decided 2026-12-30: vizzori configures agents and harnesses, and does not know what a review or writing code is.** A harness is a graph of agents, programs and people. What starts a harness, or a single agent, is a **trigger**. A person creates a trigger, gives it a name, such as "Review", and says which harness it uses. So a review of a pull request is a harness like any other, and a team can draw one of its own. What this changes elsewhere is in section 7.

**Requirement, 2026-12-30.** A pull request can be sent to a person for review, both by a harness and by hand with a button, and a harness can wait for the team's pipeline, for example for the tests.

**Requirement, 2026-12-30.** The settings of review and its flow are **one page, and it is a graph**, like the blueprints of Unreal: agents, programs, people and the rules between them, drawn and joined by hand. Later everyone makes their own harness for a task there. Example: an orchestrator makes a plan and hands out the work, and when it is done, reviewers check it. Whether an agent works as a session of its own or inside the orchestrator's session is a setting.

**Decided 2026-12-30: how long the words of agents are kept is a setting,** 90 days after the pull request is closed by default. It covers what agents wrote and the names of files in a run. The graph of a run and its numbers stay.

**Decided 2026-12-30: findings that are not in the pull request are shown in the person's cabinet,** which this plan calls the start page. Findings of a reviewer in shadow mode are verified too, and a setting turns this off.

**Decided 2026-12-30: Postgres from the start.** The closed part has one database for the core, the page, the settings of every person and the descriptions of harnesses. sluice keeps its own.

A clickable mock-up of sign-in, the start page and the graph, with invented data and in Russian, is in [a private artifact](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn).

## 1. Answer

Seven steps after the requirements, and an eighth in which people draw harnesses of their own. Sign-in and the start page come first and wait for nobody. After step 4 the settings already live in the database and a command changes them; the page is only a more convenient way to make the same calls.

| Step | What works after it | How we check |
|---|---|---|
| **0. Requirements** | Three features, written: sign-in ([FEAT-5](../features/FEAT-5-sign-in/intent.md)), the start page ([FEAT-7](../features/FEAT-7-the-start-page/intent.md)), and the settings store with its screen ([FEAT-8](../features/FEAT-8-the-settings-store/intent.md)) | They have been read; `loam validate --all` has no errors |
| **1. Sign-in and the start page** | A person signs in by any of the ways that are on, sees their name and what they may do, and signs out | Without sign-in 401. After signing out the old cookie opens nothing |
| **2. One description of the settings** | `vizzori review config --explain --json` prints every value, its level, and what cut it down | Prepared layers give exactly the values we expect |
| **3. The store and its commands** | `vizzori settings` on the server shows, changes, locks, compares and restores settings | On a real Postgres: a lower level cannot lift a lock, and nothing is ever overwritten |
| **4. Review reads the store** | A change made by the command counts from the next review | With the store off, the message says "did not happen", and no default is used |
| **5. The graph of a review** | The page shows review as a graph. An administrator clicks an agent and changes it, everyone else sees what applies to them | Without the right 403, and a limit is not raised without a fresh sign-in |
| **6. Your pull requests** | The start page lists a person's pull requests and how each review ended | A person never sees a pull request they cannot open at the code host |
| **7. Together on the server** | An administrator changes a model in the browser, and the next pull request is reviewed by that model | The whole way once, and the settings come back from a backup |
| **8. Drawing on the graph** | A person with the right changes the rules by joining cards, tries the harness on prepared cases, draws one of their own, and picks it in a trigger | Each prepared case gives on the page what the core gives without it. What is locked cannot be removed |

```mermaid
flowchart LR
  s0["0. Requirements"] --> s1["1. Sign-in and start page"]
  s0 --> s2["2. One description"]
  schema["Fields of a reviewer<br/>(the reviewer's work)"] --> s2
  set["Fields of the set, and rules<br/>(the core's work)"] --> s2
  s2 --> s3["3. Store and commands"]
  s3 --> s4["4. Review reads it"]
  s1 --> s5["5. Graph of a review"]
  s3 --> s5
  s1 --> s6["6. Your pull requests"]
  service["The review service"] --> s6
  s4 --> s7["7. Together"]
  s5 --> s7
  s7 --> s8["8. Drawing on the graph"]
  rules["The rules of the core"] --> s8
```

Step 6 is not on the way to step 7: if it is late, the start page opens without the list. Neither sluice nor shepherd is on this path, so it can fill the time while review waits for sluice's gate.

## 2. What the first version can do

**Can:**
- sign a person in, and open their own start page: who they are, what they may do, the sections open to them;
- list their pull requests and how each review ended (step 6);
- show everyone the review settings that apply to them. The rest of this list is for administrators;
- set how many reviewers there are, and for each its mode (off, shadow, on), model, limits and number of findings;
- set the model of the second agent that verifies findings, and whether it also verifies those of reviewers in shadow mode;
- choose the skills of a reviewer from those that exist;
- set the limits shared by the whole pull request, with a sum of its own for a big one;
- choose when a review starts: on each new commit, or only when a person asks. There is one trigger, "Review", and it comes ready;
- set how long the words of agents are kept;
- do this at three levels: company, team, repository. Every value shows which level it came from;
- lock a value at the company level;
- show that a weaker setting waits, who can confirm it and by which command, and let a second administrator confirm or refuse it;
- show who changed what, when and why, and bring an old version back as a new one.

**Cannot yet, and says so:** new rules, triggers and harnesses of one's own (step 8), what waits for you, the usefulness and price of each reviewer, agent tasks, pauses and schedules, a change of the settings of the installation ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md)) ([Team roadmap](team-roadmap.md), section 8), a person's own limit and own agents. They stand in the menu or on the start page as "later". A reviewer's paths, the effort of each model and the order of the reviewers stay in the store and in the command; the first screen does not change them, and it loses nothing that is set there.

## 3. Steps

Each step is one to three pull requests of up to 300 lines.

### Step 0. Requirements

Written on 2026-12-30:
- **Sign-in.** [FEAT-5](../features/FEAT-5-sign-in/intent.md), with [ADR 21](../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md) rewritten.
- **The start page.** [FEAT-7](../features/FEAT-7-the-start-page/intent.md). The page joins the map as a service of its own, and [ADR 19](../architecture/adrs/0019-the-console-holds-no-right.md) is rewritten with it (section 7).
- **The settings store and its screen.** [FEAT-8](../features/FEAT-8-the-settings-store/intent.md): the levels, the locks, versions, the commands, review reading from the store, and the page that edits it. RULES-LAYERS, which waits since [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) was cut down, comes back here in new words. RULES-CITED goes on waiting for learned rules: it says which rule a finding rests on, and settings are no such rules.
- **Not written yet:** the list of pull requests (step 6), which waits for the roles, and drawing on the graph (step 8). Each gets a feature of its own.

### Step 1. Sign-in and the start page

The first piece of the closed part's folder in vizzori, and the first screen of the page.

- **The sign-in window asks for the password, and the closed part learns only who came,** through OpenID Connect. The window is Keycloak in our look, installed together with vizzori (decided on 2026-12-30): it connects the directory and other providers and keeps own accounts. The browser gets a session cookie that scripts cannot read. The page then needs no server, no secret and no token: it is a set of files.
- **Everyone with an account in a way that is on may sign in** (section 9, question 10). Signing in gives no right to change anything. Who is an administrator comes from a group in the directory or at the provider, by an id that does not change; for an own account an administrator says so. Giving this right is a weaker setting and waits for a second person; until the settings store is there, only the command on the server gives it.
- **Sessions are kept in the database of the closed part.** Whoever comes first, this step or step 2 of the plan of the core, sets it up (step 3 says how), and the other joins.
- **Two calls:** who I am and what I may do, and sign out. vizzori ships them as an OpenAPI file in its release.
- **The `vizzori-page` repository** is created here, with branch protection, CODEOWNERS and CI that holds no key. The client and the stand-in are built from the OpenAPI file of a pinned release.
- **The start page** shows the person's name, their rights and the sections open to them. What does not exist yet is marked "later", without invented numbers.
- Before anything else we try Keycloak by hand: FreeIPA, own accounts and another provider at once; a directory that is down; how soon a locked person loses access; a second factor, and whether each way can show that one was used; whether the sign-in window refuses an own account with a name of the directory, and what it does while the directory is away; a fresh sign-in on demand. Step 5 rests on the last two.

**Check,** with a fake provider of sign-in and in a real browser: 401 without a session; a person sees their own name; after signing out the old cookie opens nothing; a request from another site changes nothing; when the closed part is silent, the page says "we don't know"; the image holds no key.

### Step 2. One description of the settings

The command, the store and the page must not each have their own list of fields. There is one description in `review/`, and it says for each field: what values it takes, vizzori's ceiling, whether it may only narrow, and whether a lock on it means "exactly this" or "at most this".

- The rule for merging takes a list of levels. Today it takes the release and one file.
- A value knows its level and version, and the value that was asked for when a ceiling or a lock cut it down.
- `config --explain --json` prints this. The API later gives the same answer.

The fields come from two places: those of one reviewer from whoever builds the reviewer, those of the set and the rules from whoever builds the core. Both use this one description. What the page needs from each is in section 5. We do not start a second schema.

### Step 3. The store and its commands

The tables go into the database of the closed part. It is described in section 3.9 of the plan of the core and is set up once.

- **Own tables and an own account for each part.** The store writes only settings and the page only sign-ins and sessions. Neither can write into the journal, and the core cannot change a setting.
- **Tables change by numbered files,** applied in order, each tried on a real Postgres.

- **One table of versions.** A row holds the level, whose it is, the number, the author, the time, the reason, the fields this level sets, and its locks. The store's account may add and read rows, and may not change or delete them.
- **Commands:** `vizzori settings show`, `set`, `lock`, `unlock`, `confirm`, `refuse`, `compare`, `history`, `restore`, `export`, `import`. `import` takes today's `.vizzori/review.yaml` once. The settings of the installation ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md)) are taken over by the same `import` already before this step. Their tables become part of the store.
- **A weaker setting made on the page waits for a second person,** who confirms exactly the version that was shown: another administrator on the page, or whoever runs the service by the command. It ends by itself after seven days, or when another version comes into force. What is changed by a command on the server is in force at once and is marked in the history. It counts as such only when it comes in by a way that no other machine can reach; every call with a session counts as made on the page. Which settings are weaker is said in [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md).
- **A change names the version it was made from.** If another version came into force in between, it is refused and shows what is new, so that two people do not wipe out each other's work.

**Check.** A lower level cannot lift a lock or go above it. The account of one part cannot write into the tables of another. Restoring gives a new version. Of two changes made from one version, only one comes into force. An export that is imported again changes nothing.

### Step 4. Review reads the store

- Whatever starts a review asks the closed part for the settings of this repository: today the command, later the decider of the service. Only the closed part opens the tables of the settings.
- The run record and the message name the version of each level, where they now name a commit.
- **If the closed part does not answer, the review did not happen,** and the message says so. The task tries again, three tries in all (CORE-TASK in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). It never goes on with defaults: a lock would silently stop working.
- Without a server nothing changes. If no address of a closed part is set, the command reads the file, as it does now. So vizzori still works for a team that runs only the command.

**Check.** A model changed by the command is the model of the next review. A pull request that edits `.vizzori/review.yaml` changes nothing. A review that has begun keeps its steps and its rules. A skill that lies as a file in a repository is read once at the start of a task from the main branch, never from the branch of the pull request. The definition, the limits and the rights of an agent are read again before each of its runs, as FEAT-6 has it, so that a reviewer turned off in the middle does not start.

### Step 5. The graph of a review

One page, called Harnesses. It opens on the graph and nothing else: who works, who comes after whom, what is passed on. Everything about one agent opens when its card is clicked, and limits and skills are folded even there.

- **There is one harness, "Review of a pull request", and its shape comes from the release of vizzori.** The page draws what the core will really do. A reviewer can be added, removed, turned off or put into shadow mode, and that is how the number of reviewers is chosen. Rules are shown and not yet changed.
- **The first card names the trigger** that starts the harness. The event, the repositories and who pays belong to the trigger, and the graph only shows them.
- **Programs that come with this harness are named, not drawn:** they get the change, split a big one, remove repeats, and always write a message.
- **Levels stay as they are.** A company locks a card and sets ceilings, a team has its values, a repository changes single values over them. A locked card says so and cannot be removed.
- **Eleven more calls:** list the company, the teams and the repositories that have settings, read the settings of one of them with the source of each value, save a new version, confirm one as the second person, refuse one, take one's own back, list versions, compare two of them, list the models that may be chosen, which are those the installation allows, get the description of the harness that the page draws, and send a person to sign in once more. Restoring is saving an old version again. The settings of the installation are shown and not changed here.
- **Only administrators change settings** in the first version (section 9, question 4). Others see those of the company. Which repositories a person may read is not known before the roles are decided (question 12), and the name of a private repository is not shown to everybody.
- **Some changes need a fresh sign-in** with a second factor: raising a limit, removing a lock, turning a reviewer off or into shadow mode, giving the right of an administrator, and whatever else counts as weaker. Such a change also waits for a second person, who needs the same fresh sign-in to confirm it. The closed part asks for it in its own window, and the page never draws that window.
- **The same harness can be read as a list.** This is what a phone shows, and what a person who does not use a mouse works with.

**Check,** in a real browser: each button makes one call; 403 without the right, and a refusal that asks for a fresh sign-in; a refused save says why and loses nothing that was typed; a value that could not be read shows as not known, never as zero; text from an agent with markup in it shows as plain text; everything that can be done by dragging can also be done from the keyboard.

### Step 6. Your pull requests

- The list is read from the journal of the core, which holds the pull request, its author, the time, and how each reviewer ended. No second table is written. Today all this is only in the message in the pull request.
- An administrator connects vizzori to a GitHub or a GitLab and gives the system an access token. The token goes to the closed part. The page never shows it again, and nobody else sees it.
- [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) splits this access in two, one key that only reads and one that only writes comments (ARCH-KEYS-SPLIT). So the administrator gives two tokens, or the closed part has to keep the two rights apart in another way. This is settled before the step begins.
- Which pull requests are whose, and who may see which repository, waits for the roles (section 9, questions 12 and 13). **This step does not begin before they are answered.**
- A row says how many findings are in the pull request and how many are seen only here: refuted, not confirmed, not verified, or from a reviewer in shadow mode.
- A row opens the page of that one pull request: which agents worked, what each got, returned and cost. It is described on its own.
- **How many reviewers are set and how many agents worked are two numbers.** A big change is split, and each part gets an agent of its own. The settings show the first number, the page of a pull request the second.
- If the host does not answer, the list says "we don't know".

**Check.** Two people see different lists. A person who lost access to a repository no longer sees its pull requests. A review that did not happen is shown as such, not as "no findings".

### Step 7. Together on the server

- The files that install the server get the closed part, its database, Keycloak and the page's image by digest.
- The page is open only inside the company's network.
- The database is backed up together with sluice's. It holds the journal of the core as well, so settings and journal come back from one copy.
- Keycloak keeps own accounts in a database of its own. It may stand on the same Postgres server, and it belongs in the backup too.

**Check.** An administrator signs in, changes a model, and the next pull request is reviewed by it. The change is brought back, and the review after that uses the old model. The database is deleted and restored from the backup, and the history is whole.

### Step 8. Drawing on the graph

The same page. What changes is how much of the graph a person may redraw.

**How the graph is read**

- **A card is one session** of an agent, a program, or a person. Its answers are listed on the right. Which answers an agent can give is part of the agent: one says "findings" and "not enough code", another "confirmed", "no errors" and "not sure". vizzori passes an answer on by the wires and does not know what it means.
- **Two kinds of agent look different:** a light one reads and answers, one with a machine of its own changes files and runs commands.
- **Two kinds of program:** checks that we run on a clean machine, and a pipeline of the team in GitHub Actions or GitLab CI whose result we only wait for; starting one is added later (section 8, point 9). It answers "green", "red" or "did not come in time".
- **A person is asked in one of three ways:** to review the pull request ("approved", "sent back", "no answer"), to approve a result, or to decide when an agent is not sure.
- **A solid wire always passes the result on. A dashed one is a rule** and works only on that answer. An answer without a wire is hollow, and the core does what it does by default; the panel says what that is.
- **A wire that goes back has a number of times,** two at most.

**Inside a session or a session of its own**

| | Inside the orchestrator's card | A card of its own |
|---|---|---|
| What the agent sees | All the work of that session | Only what was passed to it |
| Limit | Shared | Its own |
| Who decides what comes next | The orchestrator | The core, by the rules on the graph |
| For the core | The whole card is one run | A run of its own |

An agent is moved from one to the other by dragging it, or by a choice in its panel. An agent that checks somebody's work is a card of its own by default. Inside the session whose work it checks it may help, but that does not count as an independent check, and the page says so. A verifier never stands inside, and a group does not stand inside another group.

**What else there is**

- **"What happens if":** a person picks a prepared case, such as "the checks are red", and the graph shows who works, in which order, and how it ends. The core answers this from its rules. No model is asked and nothing is spent.
- **The page checks the graph while it is drawn.** A card nobody reaches, an answer that leads nowhere, or an answer of an agent that goes into a pull request and was checked by nobody do not let it be saved (section 9, question 31). Tests and a pipeline only pass an answer on; they do not check it. A harness that no trigger uses is only pointed out. Limits that add up to more than the whole are only pointed out.
- **A remark is tied to a card,** as in [plannotator](https://github.com/backnotprop/plannotator). A proposed version is approved, or sent back with remarks. A person makes the changes. An agent that proposes a version by the remarks comes later.
- **Every change is a version** with a reason, and an old one comes back as a new one. A run under way ends by the version it began with. Where the cards stand is not a change.

**The step comes in four parts**

| Part | What can be drawn | What it needs |
|---|---|---|
| **8a** | The rules of a review, prepared cases, remarks and approval | Steps 5 and 6 of the plan of the core |
| **8b** | **A harness of one's own from light agents,** from a template or from nothing, and a trigger that uses it. A review of one's own is possible from here on | Step 6a of the plan of the core: flows and triggers kept in the store, several agents side by side whose answers meet in one step, and answers that an agent names itself. By the roadmap flows from the store come at stage 4; here they come right after 8a. No machines |
| **8c** | A person and a pipeline as cards | Steps 8 and 8a of the plan of the core: it asks a person, reads at the code host how a pipeline and a review by a person ended, and can run a step only after a certain answer |
| **8d** | Agents with a machine of their own: orchestrators, coders, checks that we run; a card with its agents kept for other harnesses | shepherd |

The pages of the agents and of the triggers are described on their own. The border: the page of an agent says what the agent is, a harness says who works with whom and what follows an answer, and a trigger says when, where, for whose money, and which harness.

**Check.** A card that is locked cannot be removed by a call either. A person without the right can propose and not approve. An approval counts only for the exact version that was shown. Every prepared case gives the same on the page and in the core's own test. An agent inside a session gets no pass and no limit of its own.

## 4. What depends on what

| What | Needed for | Until then |
|---|---|---|
| A yes to the `vizzori-page` repository | Step 1 | Step 0 |
| The fields of a reviewer, and the fields of the set with its rules (section 5) | Step 2 | Steps 0 and 1 |
| The database of the closed part (step 2 of the plan of the core) | Steps 1 and 3 | Whoever comes first sets it up |
| At least two working reviewers | Choosing "how many" to mean something, step 7 | Steps 3 to 5 work with one reviewer and prepared data |
| A review of a pull request that writes its message (step 4 of the [review plan](review-plan.md)) | Step 4 | It is written, but not merged |
| The service (step 5 of the review plan) | Step 6. For the settings it only makes a change visible without starting a review by hand | The command |
| sluice; shepherd before step 8d | Nothing here | |
| The roles, and how a person is matched to their pull requests | Step 6 | An administrator and everyone else |
| A server and a provider of sign-in | Step 7 | A fake provider |
| The rules of the core and the split of a big change (its steps 5 and 6), and a call that plays a prepared case | Step 8a | The mock-up |
| Flows from the store, and triggers with a name that say which flow to start | Step 8b | The page shows the harness that comes with the release |
| A core that can ask a person (its step 8), and results of pipelines read from the code host | Step 8c | The cards are not offered |
| shepherd | Step 8d | Cards that need a machine say so |

## 5. What the page needs from the settings of the reviewers

**Decided 2026-12-30.** A reviewer only reviews, and says what it was missing. The core decides everything that follows. So the settings have two owners. The main points of the core's plan were accepted the same day; names and numbers may still change. The reviewer's side is a proposal with some points decided. Both are linked in the table. We write no schema of our own.

| Whose | What | Where it is described |
|---|---|---|
| **The reviewer** | Its task (the system prompt), skills, model and effort, kinds of finding, paths, limits of one run | [What a reviewer does](reviewer-contract.md), a proposal |
| **The core** | Which reviewers work and in which order, the mode of each, the verifier, limits for the whole pull request, how a big change is split, rules for what follows an answer | [Plan for building the core](core-plan.md), sections 3.4 and 3.5 |

**What the reviewer's side says already:** a reviewer is found by its `id`; the nearer value wins; paths may only narrow; a list of skills replaces the whole list above it, unless that one is locked.

**What the core's side says already:**

| | How levels are merged | What a lock means |
|---|---|---|
| `start` | The nearer one wins: `every-commit`, the default, or `by-hand` | It stays |
| `reviewers` | By `id`, value by value. One from above can be turned off below, not removed | Nobody below adds one, or turns one on or off |
| `order` | The nearer list replaces the whole list | The order stays |
| `verifier` | The nearer one wins. There is one for all reviewers, because a finding of two is verified once | It stays |
| `verifyShadow` | The nearer one wins, one value for all reviewers in shadow mode. On by default | It stays |
| `limits` | The nearer one wins, up to the ceiling. A big pull request has a sum of its own | A ceiling |
| `split` | The nearer one wins: the size of a part, the most parts, who looks at the joints | It stays |
| A rule: `when`, `about`, `do` | The nearer one with the same `when` and `about` replaces it whole | Nobody below replaces it or writes a narrower one |

**One field belongs to neither:** how long the words of agents are kept. By our default the company sets it for all teams, and a lower level does not change it. The page of one run describes what it covers.

So the choice of 2, 3 or 4 works: a smaller number removes the entries of this level and turns the inherited ones off. Where `reviewers` is locked above, the choice is closed. The money of a task is counted from the reviewers that are on (C22 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)), unless a person types a sum. A third of it is kept for verifying, and the page counts the limits of the reviewers against the rest.

**What the core describes for the graph** (sections 3.2, 3.5, 3.10, 3.11 and 5 of its plan; proposals):
- **one description of a flow** that the core makes from the flow and the settings, and the page draws: the steps, who does each, every answer it can give, where the answer goes, from which level that comes, and what is fixed. What does not work yet is marked, and the page shows it as "later". The names are those of the journal, so the graph of a harness and the graph of a run can be laid over each other. How a step is called on the screen is the page's own;
- a call that plays a prepared case by the rules, for "what happens if". It takes the flow, the settings as they are or as proposed, and the name of a case. It gives back the runs of each step with their reason, rule and highest price, and what the message would hold. With the standard rules it works from step 1 of the core, with proposed settings from its step 6;
- what is fixed in a review and what may be chosen. Getting the change, verifying, removing repeats and the message are fixed. With harnesses of one's own this becomes a property of the harness that comes with the release (section 7);
- the step of a person. In a review it stands between choosing the findings and the message. A person may let the findings go out or leave some of them out, and cannot confirm one that the verifier did not confirm;
- a person who is asked because the verifier is not sure answers "a defect", "no defect" or "I do not know". The answer goes into the record with their name. After "a defect" the finding is shown in the pull request as confirmed by that person (decided on 2026-12-30);
- a group of agents inside one session is part of the description of the program that runs it, which the core calls a harness: which profiles are inside, and how many at once. The one that leads is the profile that names this harness.

**What we ask both for, together with step 2:** each field is described once, with its values, its ceiling and what a lock on it means; the merge takes a list of levels; the source of a value names its level, version and lock; aliases and allowed models have one source; `config --explain` prints JSON.

**The mock-up shows where this goes, not the first version.** Everything on the graph can be redrawn there, as after step 8d, and a harness with cards that need a machine says that it waits for them. The triggers on it are only listed. The separate sum for a big pull request, the lock on the set and the levels of single values are not on it.

## 6. What changes in the roadmap

By the [Roadmap](roadmap.md) the settings store is stage 2 and the page is stage 4. This plan takes one narrow piece of each and puts it right after the review service.

| What | By the roadmap | Here |
|---|---|---|
| The settings store, three levels, locks | Stage 2, with learning. The settings of the installation at stage 1a, [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md) | Now, for review settings only. Stage 2 finds the store ready |
| The closed part | Stage 3, with the host key | Now, with the settings only. It holds no host key yet |
| Sign-in | Stage 4, for everyone | Now, for everyone. Only administrators change anything |
| The page | Stage 4, all sections | Now, sign-in, the start page and the graph of a review |
| 1b, `naming` in shadow mode | After 1a | Not moved. It is one of the reviewers to choose from |
| 1c, GitLab | After 1b | Not moved. Settings do not depend on the code host |
| 1d, a question to a person | After 1a | After this page |
| Flows from the store | Stage 4 | After step 8a, for flows of light agents |
| Step 6 of the review plan, the real model | When sluice passes its gate | Not moved. It does not wait for the page |

Proposed order: the reviewer and its service, then steps 1 to 7 here, then 1d and the rest of stage 2. Step 1 needs only its requirements, so it can also go beside the reviewer if there is somebody to do it. The real model is connected whenever sluice is ready.

**The price.** Before this plan three programs would run at this point: the review service, sluice and Postgres. With it there are six: also the closed part, Keycloak and the page. And the page is built before we know whether the reviewer finds bugs. If it does not, `bugs` moves to a machine; its settings keep their shape, so the page stays useful.

**Safe to put off:**
- the personal level on the page, and people's own agents, skills and flows. The table has room for them from the start;
- sharing with a team, and learned rules;
- changing settings by team owners and by people of a repository;
- the list of pull requests on the start page (step 6), and with it the roles;
- drawing on the graph (step 8). Its last part, agents with a machine of their own, waits for shepherd. Harnesses of one's own from light agents do not;
- every other section of the page;
- editing which model an alias means.

**Not safe to put off:**
- locks and ceilings checked in the closed part, not on the page;
- versions that cannot be overwritten, and the backup;
- a second person who confirms a weaker setting made on the page;
- a second factor for administrators, and a fresh sign-in for the risky changes;
- "did not happen" when the settings could not be read;
- refusing a change that was made from an old version.

The [Roadmap](roadmap.md), the [Team roadmap](team-roadmap.md) and the stage list of ADR 30 were changed to match on 2026-12-30.

## 7. What changes in other documents

**Because vizzori does not know what a review is.** The plan of the core has taken this over in its section 12, which is a proposal in its details. ADR 26, ADR 24 and FEAT-1 are not changed; each belongs to whoever wrote it.

| Where | Says now | Has to say |
|---|---|---|
| The plan of the core, section 3.5 | Said until 2026-12-30: the steps of a review come with the release, and no setting adds or removes one | This holds for the harness that comes with the release. A harness of one's own has the steps its author drew |
| The plan of the core, section 3.5 | Said until 2026-12-30: `reviewers`, `verifier`, `verifyShadow`, `split` and `start` are settings of the core | They are settings of that one harness. `start` belongs to the trigger, and so does what makes two starts the same work: for a review, a pull request at one commit |
| The plan of the core, section 3.11 | Said until 2026-12-30: findings that go out without being verified are refused | An answer that goes out and was checked by nobody is refused, whatever it is about (section 9, question 31) |
| [ADR 26](../architecture/adrs/0026-triggers-wake-one-trusted-service.md) | The decider maps an event to profiles | A trigger has a name, and names the harness or the agent it starts |
| [ADR 24](../architecture/adrs/0024-review-is-a-set-of-configurable-reviewers.md), [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) | What vizzori does in a review | The same, as a promise of the harness we ship |

**One word means two things.** On the page a harness is the whole graph. ADR 26 and the plan of the core call the graph a flow, and a harness there is the program that drives one agent, such as OpenCode. **Proposed together with the core:** the code and the documents keep "flow" for the graph and "harness" for the program, and the page says "harness" to people. The description that the core hands to the page holds no words for people, so both can stay.

**What stays in vizzori for every harness,** because it does not depend on what the harness does: limits of money and time, no key in any agent, nothing is approved or merged, one check of every output before it leaves, and "stop".

**ADR 19 and ADR 21**

Both described the console of plow and were rewritten on 2026-12-30:

**[ADR 19](../architecture/adrs/0019-the-console-holds-no-right.md), the page holds no right.** Kept: no key, every action can be made without the page, a number that could not be read is never shown as zero. Changed: the page calls the closed part, not plow's core; it is a set of files with no server of its own; it writes to no repository; the first thing a person sees is their own start page.

**[ADR 21](../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md), sign-in.** Kept: the closed part speaks only OpenID Connect and sees no password, and people and groups are named by ids that do not change. Changed: a directory, a provider and own accounts, in any combination; sluice takes no part.

[ADR 22](../architecture/adrs/0022-the-core-applies-the-changes-people-make.md) writes changes into a config repository, and ADR 30 has replaced that. What still holds in it, a change in force at once and a fresh sign-in for the risky ones, moved into the new ADR 19. ADR 22 is marked as replaced.

## 8. Defaults

1. Three features rather than one: neither sign-in nor the start page waits for the settings of the reviewers.
2. The first version stores review settings only. The table does not know what it stores, so agents, skills and flows need no new one.
3. The reason for a change is required.
4. The page is not open to the internet.
5. The page is called Harnesses.
6. A new agent on the graph is a session of its own.
7. Where the cards stand is kept beside the harness and makes no new version.
8. A person reviews in GitHub or GitLab, and vizzori reads the answer. It does not approve for them.
9. **Decided on 2026-12-30** (question 25 of the [page of a run](run-page.md)): at first vizzori only reads the result of a pipeline. Starting one is added later, as a switch on its card, "start it when it was not started". It needs a right to write.
10. When nothing else is drawn: after a red pipeline the harness stops and says so; when the pipeline is late or there is none, it goes on and says so. A person who is silent is reminded, and the harness goes on waiting: silence approves nothing.
11. In the harness "Review of a pull request with tests" a person is asked after the answer is in the pull request, so its author does not wait for that person, and only when the pipeline is green. The author of a harness can turn this condition off, and it exists only where the harness waits for a pipeline. The button on the page of a run does not depend on it. A red pipeline goes to the agent together with the output of the tests.

## 9. What is decided, and what is open

**Open: 12 and 13.** Questions 4 and 10 to 13 are marked in the mock-up with the same numbers. The graph carries no such marks. Numbers 19 to 25 belong to the page of one run, 26 to 29 to the pages of the agents and of the triggers; 30 and 31 stand below the list.

1. **How do reviewers differ?** **Answered on 2026-12-30: by task and by model, and one task may run on two models. The second one starts in shadow mode.** Two models on one task cost about twice as much, and nobody has measured whether they find more. Shadow mode measures it.
2. **Who are the third and the fourth reviewer?** Only `bugs` and `naming` are described. **Answered on 2026-12-30: for now the same task on a second model. Next comes `requirements`, which checks the change against written requirements, and later a task a team writes itself.** Until a definition exists, the page does not offer that task.
3. **Does the number count reviewers in shadow mode or off?** **Answered on 2026-12-30: it is the size of the set. On the graph each of them is a card, and one in shadow mode or off looks different.** One reviewer is allowed too: a repository without a glossary has no use for `naming`.
4. **Who changes what in the first version?** **Answered on 2026-12-30: everyone signs in, administrators change all three levels, the others see what applies to them.** Team owners and people of a repository get the right to change when a second person needs it. Their rights have to be checked at the code host, which is a piece of work of its own.
5. **What does a lock on a number mean?** **Answered on 2026-12-30: a ceiling. Lower is allowed, higher is not.** A lock on a mode or a model means exactly that value.
6. **Which changes need a fresh sign-in?** **Answered on 2026-12-30: raising a limit, removing a lock, turning a reviewer off or into shadow mode.** Everything else counts at once. The same day [FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md) decided more: every weaker setting made on the page also needs a second person, and the fresh sign-in does not stand in for that person. The second person is another administrator, or whoever runs the service by the command on the server (CO19 there).
7. **What checks the password?** **Answered on 2026-12-30: Keycloak, installed together with vizzori** and dressed as our sign-in window. By our default a company that has a provider and needs no other way does without ours.
8. **Is this order right:** the reviewer and its service, then this page, then the question to a person (1d)? **Answered on 2026-12-30: yes.** Drawing on the graph comes after step 7: 8a and 8b at once, 8c with the question to a person, 8d when there are machines. A review of one's own does not wait for machines.
9. **May `vizzori-page` be created at step 1, and is it public?** **Answered on 2026-12-30: yes to both,** as ADR 25 has it by default.
10. **Who may sign in?** **Answered on 2026-12-30: everyone who has an account in a way that is on.** Signing in gives no right to change anything. In FEAT-5 this is S2.
11. **What comes first on the start page?** **Answered on 2026-12-30: the person's pull requests and how each review ended.** Until the results are stored (step 6), it shows who the person is and the settings that apply to them.
12. **How do we know which pull requests are a person's?** Open; it is decided together with the roles. The access itself is decided: an administrator connects the host and gives a token. The right to open a run is checked at the host too, so a person has to be matched with their login there. How is not decided.
13. **Which roles are there, and what does each see on the start page?** Open; it is thought through separately. Until then the plan knows two: an administrator, who changes settings, and everyone else, who only looks. Sign-in and review settings do not wait for this, and step 6 does.
14. **What happens by default when the verifier is not sure?** **Answered on 2026-12-30, in the plan of the core:** one more verifier is asked. If that one is not sure either, the finding stays in the record.
15. **Does a changed flow need the approval of a second person?** **Answered on 2026-12-30: no, when the person has the right to change it. Whoever has no right proposes a version, and it counts after an approval.** A change on the page that makes something weaker needs a second person all the same ([FEAT-9](../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/intent.md)). A company can later ask for one everywhere.
16. **How does a team inherit a harness?** Nothing to answer before step 8b. The harness that comes with the release gives a team its rules one by one, by the table in section 5. A copy of one's own inherits nothing except the limits and locks of the company.
17. **Does an agent rewrite the flow by the remarks,** as plannotator works for a plan? **Answered on 2026-12-30: a person does it now, an agent later.** The agent will only propose a version, and a person approves it.
18. **Who takes over when a reviewer needs the whole repository?** **Answered on 2026-12-30, in the plan of the core:** the core starts a stronger agent by itself, once for a pull request. It is paid from the limit for the day of the review of this pull request, and not from the money of the task (C23 and C44 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)).

**Question 30. Is a finding shown in the pull request when a person, and not a verifier, said that it is a defect?** **Answered on 2026-12-30: yes, with the name of that person.** It is C18 in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md). REVIEW-VERIFIED in [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) allows only what a verifier confirmed, so it has to be changed to match.

**Question 31. May a harness write an answer into a pull request that nobody checked?** **Answered on 2026-12-30: no, never, and no setting changes that.** A verifier or a person stands between the agent that wrote the answer and the pull request. vizzori sees this on the graph without knowing what the answer is about. The page refuses to save such a harness, and the core refuses to run it, because a harness can be stored without the page.

By our default this also means: an answer of a verifier that is not sure does not count as a check, and a single agent that a trigger starts without a harness writes to the record and not into a pull request. Such a trigger gets a task of its own beside the review and spends its own money (CORE-TASK in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md)). It is about what an agent wrote. A line that vizzori writes itself, such as "the pipeline did not finish", needs nobody. Code is no answer in this sense: it may go out as a pull request of its own when the checks accepted it, and people review it there. The title and the description of that pull request are words of an agent again.

## 10. What to trust with caution

- No line of code of the store, the API or the page is written.
- The fields of a reviewer are a proposal. The names of the fields of the set and of the rules may still change. No code reads any of them. If they turn out differently from section 5, steps 2, 5 and 8 change.
- The sums and minutes in the mock-up are invented. The defaults of today are in [FEAT-6](../features/FEAT-6-the-core-leads-work-through-its-steps/intent.md): 6 dollars for a task with two reviewers. Nothing is measured.
- The graph was tried in a browser by us, and by nobody who would use it. Whether it stays clear at twenty cards is not known.
- What Keycloak can do is read in its manual and not tried. Step 1 begins with trying it.
- The files-only page is our proposal. [ADR 20](../architecture/adrs/0020-rust-for-the-products-that-hold-rights.md) expected it to have a server.
- We have not checked which token GitHub and GitLab need for this, how narrow it can be, and how it is renewed. That is found out before step 6.
- "300 lines" and "one to three pull requests" are our numbers, and there are no dates.
