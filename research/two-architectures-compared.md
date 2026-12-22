# Two architectures: what to take from each

Date: 2026-12-21. This is a proposal; the owner decides. Other documents were not changed.

**What we compare:**
- **Ours**: the plan in [Where to start](start-with-review.md).
- **The new one**: [Clean-sheet architecture](clean-sheet-architecture.md). A separate AI session wrote it. It saw only [Requirements](requirements-only.md).

**Terms.** A PR is a proposed code change; in GitLab it is called a merge request. A host is GitHub, GitLab or Bitbucket. CI is the automatic build and tests on the host. Numbers like 5.12 are items of the requirements list.

## 1. The answer

**We stay with ours and take five things from the new one.** The base does not need to change.

Ours is better at the start: first a trial, then one review command. To get the first review, the new one builds at once a dispatcher, a cash desk (a gateway to the model), a database and two host connections. That is a lot for one person.

The new one is better in its rules. We take:
1. **The blind pass.** The model first looks at the code without seeing the PR description. The description can deceive.
2. **The "checks changed" mark.** A program, not the model, writes: "tests, CI settings or review rules were changed".
3. **Rules about people.** "Stop" always works. The work of a person who left is paused. A schedule pauses if nobody looked at 3 results in a row.
4. **The page and Keycloak sign-in earlier.** Not as the ninth piece, but when a second person or our own agent appears.
5. **A second way to start review.** A program asks the host once a minute what is not yet checked. This is the fallback, section 4.

The first step does not change. It is the same in both: run a ready-made review over several of our own PRs.

## 2. Where both agree

The new session did not know about ours, but it reached the same points. So these points most likely follow from the requirements themselves. But AI wrote both, so this is an argument, not proof.

- The model only proposes. An ordinary program writes outward, and it cannot "approve" or "merge".
- There are no keys where untrusted code runs.
- The agent machine is disposable, and snapshots of the work live outside it.
- Waiting for a person is a record, not a running program.
- The order: review, then a question to a person, then the agent.
- Sign-in through Keycloak, with LDAP and FreeIPA connected to it.
- Any host. GitHub first, GitLab right after it.

## 3. Where they differ

| Question | Ours | New | What we take |
|---|---|---|---|
| What we build first | A command on the computer | A dispatcher, a cash desk, a database, two hosts, a locked-down container | **Ours** |
| When we decide whether we need our own review | Before the big build | After it | **Ours** |
| Who starts review | The repository's CI | Our own server, polling the host once a minute | **Ours**, polling as the fallback |
| Deception through the PR description | Only the harm is limited | The first pass does not see the description; the second cannot remove what was found | **New** |
| A PR weakens the checks on itself | Caught only for our own agent | Marked in any PR | **New** |
| How an argument ends | One verification; beyond that, nothing is said for minor findings | Two rounds, then "author disagrees" | **Mix**, section 5 |
| Whose answer counts | A comment on the host | Only an answer on the page after sign-in | **Both, in turn**, section 5 |
| "Stop" for a "do not interrupt" task | No ordinary one, only an emergency one | Always works | **New**. Ours has a bug: 5.12 requires "stop" always |
| A person left the company | Nothing is said | Pause, snapshot, a question to the team: "who takes over" | **New** |
| When a schedule pauses | After 3 failures | After 3 unreviewed results | **Both** |
| How agent code reaches the host | The bot pushes by itself if CI on its branches has no secrets | By default a person clicks "Send" | **Ours**, with the button where secrets cannot be shut off |
| A ready-made agent | 10 tasks before our own build, a nightly report | Comparison on 10 tasks, schedules last | **Ours** |
| Where the agent sits | Not decided: in the machine or outside it | In one sandbox with untrusted code | **An experiment decides** in piece 7 |
| Money limit | First at the model provider | Our own cash desk from the first piece | **Ours**, the cash desk by piece 7 |
| What to write it in | The engine already exists in Rust | TypeScript | **Ours**: the session did not know the code exists |

**What is broken in the new one.** A checker found 12 weak spots, 7 of which break mandatory requirements. The main ones:
- until a person clicks "Send", there is neither a PR nor a build. This conflicts with "hand over and leave" and with nightly tasks;
- the system pauses "do not interrupt" work by itself;
- in the first piece, a false security finding cannot be closed;
- schedules come after a piece that cannot start without an outside team;
- a hacked page can swap a person's decision.

## 4. Who starts review: CI or polling

Two independent judges disagreed here. One looked at it as a builder and chose CI. The other looked at security and chose a server: an ordinary CI secret can be read by anyone who writes to the repository.

I came up with a middle way: a small program that polls instead of CI. The check showed that **it is not worth starting with it**:
- it is more work, not less. CI already has a queue, retries, a log and separate machines; here they would have to be written;
- if the computer goes to sleep, the PR shows no sign at all. That looks like "all clean", and 3.5 forbids it;
- on a work computer, the agents running there can get every key from it at once: the model key and the host keys. A container does not protect against them.

**CI has the same two problems, only smaller.** They must be closed in piece 2:
- on GitHub, an ordinary run stays silent on a merge conflict. So we add an hourly job: it finds open PRs with no result and sets a red badge;
- an agent that writes to the repository can get the model key. First we put a small money limit on the key. Before pieces 4 and 6 we remove the key from CI: the provider issues short-lived access, and only to runs from the main branch.

**So this is the plan.** We build one command: "check this PR and update one message". What starts it can be changed. In piece 2 it is CI.

**We take polling when both are true:**
- there is a separate computer or server that is always on and where no agents run;
- CI does not fit. For example, other people write to the repository and the key cannot be hidden. Or CI does not see people's answers.

For a company's GitLab this is not known yet. First we find out whether review can run in its CI and whether the key can be hidden there. If not, polling. If that GitLab is closed to the outside, the program needs its own computer inside the company's network.

**For the switch to go smoothly, the command needs these from the start:**
- a repeated run updates its own message instead of writing a second one;
- the "running" line has a deadline: "started at 14:02, no result by 14:30, so it did not happen";
- a failed review is retried at most twice, then a red badge with the reason. GitHub counts a gray "neutral" as a passed check;
- PRs from forks of the repository are skipped, and we say so.

**A problem both ways share.** The token for comments can often do more than needed. On GitHub, judging by the [permissions table](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens), it can also submit an approval. On GitLab, an ordinary token with write access [gives access to the whole API](https://docs.gitlab.com/security/tokens/access_token_scopes/). Our code holds the ban, so we protect the main branch before connecting. On GitHub, for a private repository that needs a [paid plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). Without branch protection, the key cannot be reliably removed from CI either.

## 5. Rules that change

**The blind pass.** In [one study](https://arxiv.org/abs/2603.18740), an attacker tweaked the PR description until the AI gave in. The vulnerability was missed 32 times out of 33. Simple template forgeries did not work. So the first request goes without the description, the commit messages and the PR comments. The second goes with them and with the requirements. It can add a finding or mark one "explained in the description, check it", but it cannot remove one. This reduces deception but does not rule it out.

**The argument.** One verification, as already written in the vizzori requirements. After that:
- an ordinary finding is closed as "author disagrees" and does not come back;
- a finding about security, data loss or breaking what works is closed by a verified fix or by a named person with a reason. While there is one person, it is that person, and the PR says so.

**Whose answer counts.** On GitHub, anyone who writes to the repository [can edit other people's comments in a PR](https://docs.github.com/en/communities/moderating-comments-and-conversations/managing-disruptive-comments). And a person's own agent can write in that person's name.
- Before the page: an answer in the PR counts; edited comments are not accepted. Agents need an account of their own; create it before piece 2.
- With the page: important things are decided only there. That means closing a security finding, allowing edits to checks, and sending agent code. Each such decision is confirmed with a fingerprint, a face or a PIN: an agent can click a button in an open browser.

**"Not looked at".** Looked at means: a person clicked "looked", answered, merged or closed. Merely opening is not recorded, as 8.3 asks.

## 6. Order of pieces

The numbers are as before.

| # | Piece | What changes |
|---|---|---|
| 1 | Trial and our own command | The comparison is as before. Test the blind pass separately: 5 changes with a known bug and a forged description |
| 2 | Review in the PR | CI starts it, as before. Add the "checks changed" mark, a deadline in the "running" line, the red badge, the hourly sweep. The blind pass, if our own review was chosen |
| 3 | Review holds a conversation | How an argument ends |
| 4 | Question to a person | First a question in the PR. Right after it, the page: Keycloak sign-in, "waiting for you", answers. The piece got big |
| 5 | Second team | The team keeps its key with itself; we do not have it |
| 6 | Ready-made agent | A pause after 3 unreviewed results. What to do with the schedule of someone who left |
| 7 | Our own agent | A snapshot every 5 minutes. Work from an old machine that came back to life is not accepted. "Stop" always |
| 8 | PRs without manual work | We push by ourselves only if CI on the agent branch has no secrets |
| 9 | One place | Management: settings are changed on the page, take effect at once, it is visible who changed them, and a change can be reverted. Agents' work on a feature is there too. If the page and sign-in do not exist yet, start with them |

**When the page arrives.** Piece 4 waits for a second live person. While there is one person, there is no page and no Keycloak until piece 7. They are needed there as well, to write to an agent from a phone. If piece 7 is not needed either, they stay in piece 9. Building them earlier is not advised: one person would have to run a database, sign-in and a server just for themselves.

**If the trial picks the ready-made review.** This is likely: on a tie we take it. Then the blind pass is not in our hands. We try not to give the ready-made one the PR description. If that does not work, we say so: there is no protection against deception through the description. A ready-made reviewer can often run commands by itself. So we run it separately, without host tokens and without settings from the PR's code.

The other forks are as before: after piece 1, before piece 5 and after piece 6.

## 7. What this means for our code

Counted from the code and the test lists. The code itself was not run.

- **vizzori will be useful; how much, the trial decides.** The verification of findings is ready almost in the form the new architecture asks for. Bug finding is taken only if it wins the comparison. Before the trial, four changes are needed: another way to get the model's answer (the current Claude Opus 5.5 rejects the present one), a direct connection to the model, a command instead of a service, and a Windows build. The rest go in pieces 2 and 3.
- **sluice is early, but not in vain.** The new session came up with the same part by itself, the cash desk. The idea is right; the timing is not. Right now sluice answers "not implemented" to any model request. It will be needed for our own agent or for several teams on one key. At that point, look at ready-made ones first.
- **plow is almost empty.** The core is a stub. The host connection description and some of the tests will be useful. The new architecture is built differently, and that is one more argument to change the order of work on plow.
- **loam is not required.** The new architecture did not need it.

## 8. What else to decide or check

| Question | For which piece |
|---|---|
| Whether vizzori's findings are useful on a real model | 1 |
| Whether the company's code may be sent to the model provider | 1, if the provider is in the trial, otherwise 2 |
| Whether the GitHub repositories are private, and which plan they are on | 2 |
| Which GitLab the company runs, and whether a key can be hidden in its CI | 2 |
| Where the company's requirements live. If in Jira, a separate connection is needed | 2 |
| How to tell that a host account and a company account are the same person | 4, before the page |
| How the page opens from a phone: through a VPN or from the internet | 4 |
| Where settings live: a file in the main branch or the page's database | 4 |
| How to shut CI secrets off from agent branches on each host | 6 |
| Whether the projects build in a disposable machine | 7 |

## 9. How it was checked

- Two judges assessed both architectures without being told which one was ours. One looked as a builder, the other as a security engineer. Both chose a mix.
- One checker looked for where the new one breaks. One compared it with our code. Three checked facts against official pages.
- Three more checked the first version of this text. They are the ones who broke polling instead of CI. After that the text was rewritten, and one more checker reviewed it again. It found six places; they are fixed, and the fixes themselves were not rechecked.

**What to trust with care.** Nothing was run, neither here nor on the hosts. All the checkers are AI too. Our plan was written as a fix of the old one, so the judges could have guessed which one it was. That CI means less work was counted from documents, not measured.
