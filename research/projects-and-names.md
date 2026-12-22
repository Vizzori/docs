# Which projects we need and what to call them

Date: 2026-12-21. The product name and the repository rule are decided, see Decision. The rest is a proposal; the owner decides. The overall picture is in [Services we need](services-we-need.md) and [Running our own agents](own-agents.md).

## Decision (2026-12-21)

- **The product is called Vizzori.** The plumb repository was renamed to **vizzori**. GitHub redirects the old plumb addresses both in the browser and for git. It does not redirect `uses:` lines in CI files.
- **The old Vizzori repository was deleted** to free the name. Repository names on GitHub are not case-sensitive. According to GitHub's documentation, a deleted repository can be restored within 90 days.
- **The repository rule from section 2 is recorded in [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md)** in place of ADR 1, "five repositories". Everything new goes into vizzori as folders. A new repository is created only if the code host requires it or if the trust boundary cannot be held inside vizzori.
- **Review with a question to a person can be called Vizzori Inspector.** Rule from section 4: the product name always comes first.
- **The word plumb in the documents was replaced on 2026-12-21** by a mechanical edit: 1514 replacements in 62 files and 2 folders. loam reports the same as before the replacement: 0 errors, 50 warnings. The word remains only where the text is about the name itself. To keep the edit visible, it must be committed separately from other edits.
- **What to change in sluice and in the vizzori code when they move their docs version (`DOCS_REV`) past this edit.** Until then nothing breaks for them.
  - vizzori: in `loam.json` and in CI, change `--service plumb` to `vizzori`, regenerate the scenarios, rewrite the steps that contain the word plumb and update their hashes in `tests/levels.toml`. In the boundary check, change `svc_plumb` to `svc_vizzori`. The code accepts only `plumb.review/v1` and `plumb.audit/v1`, while the contract now says `vizzori.review/v1` and `vizzori.audit/v1`. We propose to remove the old code: the trial passed on 2026-12-22, and the owner decides (question 2 in [services-we-need.md](services-we-need.md)). So the new code is written with the new names from the start.
  - sluice: 2 steps in `tests/acceptance/src/steps/arch.rs` look for the text "plumb's", while the documents now say "vizzori's". In `expected-failures.txt`, lines 58–60 name the old scenario file. Change this in the same PR that moves `DOCS_REV`. The certificate name `plumb-review` is better changed before the gateway's first installation.

## 1. Answer

**No new repositories of our own are needed.** 4 remain live: loam, docs, vizzori (formerly plumb) and sluice. plow is archived. An exception was decided on 2026-12-22: the page will have a repository of its own, `vizzori-page`. It will appear when work on the page's code starts ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)).

**Everything new goes into vizzori as folders:** the review program, the code host connections, shepherd, the closed part, the image recipe for the agent machine, the server installation files, the stand and the templates. sluice lacks only a Dockerfile and an image release.

**Names:** sluice, loam and docs stay. plow stays archived, and its name is not used again. plumb was renamed to vizzori, see Decision.

## 2. Projects

| What | When | Where it lives | Why |
|---|---|---|---|
| Review program | Stage 1 | Folder in vizzori | One codebase for all code hosts |
| Connections to GitHub, GitLab, Bitbucket | Stage 1 | Folder in vizzori, inside the closed part's boundary | Both review and the closed part with the host key use them |
| CI files for GitHub and GitLab | Stage 1 | Folder in vizzori; the user copies them to their own repository | Everything works without a marketplace listing |
| Trial repositories on code hosts | Stage 1 | A separate repository on each code host, with content from a folder in vizzori | A code host's CI works only on that host. This is a stand, not a product |
| A bot account on each code host | Stage 1 | At the code host | Free gitlab.com does not give project tokens, so a separate user is needed |
| Team settings repository | Not needed since [ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) | Settings live in the closed part's database | Since ADR 26 the CI file only wakes the service |
| sluice image | Piece 3a | Folder in sluice | There is no Dockerfile or compose yet |
| shepherd, closed part | Stage 3 | Folders in vizzori, each with its own image | The trust boundary runs inside the repository |
| Agent machine image | Piece 3a | Folder in vizzori | Needed from the first machine |
| Server installation files | Piece 3a | Folder in vizzori | Everyone who installs the server installs them |
| Page | Stage 4 | Its own repository `vizzori-page`, decided 2026-12-22 ([ADR 25](../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md)). Before, this row said a folder in vizzori | Its libraries must not get into the closed part's image or into vizzori's CI |
| Documentation for people | Stage 2 | Folder in vizzori | The plan asks for it at stage 2 |
| Marketplace listings: GitHub Marketplace, the GitLab catalog, the Atlassian listing | Maybe never | A separate repository, as the code host requires | Needed only for the listing |

**One rule inside vizzori.** The closed part holds the host key. So its image is built only from its own code. Shared code for code hosts lives inside its boundary, and a named person reviews every change to it. Review takes this code from the closed part, not the other way round.

**What changes in [ADR 1](../architecture/adrs/0001-five-repositories.md), "five repositories".** The rule "draw the trust boundary inside the repository" stays. In place of "exactly five", [ADR 23](../architecture/adrs/0023-new-code-goes-into-vizzori.md) records: a new repository is created only if the code host requires it or for a boundary that cannot be held inside. Trial repositories and marketplace listings do not count. A team settings repository is no longer needed: settings live in the closed part's database ([ADR 30](../architecture/adrs/0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). Templates now come from vizzori, not from plow.

## 3. Code hosts: where the job definition does not come from the PR

Review rule 1: the job definition is taken from the main branch. Otherwise the PR author rewrites the job and takes the keys.

| Code host | How to do it |
|---|---|
| GitHub | The `pull_request_target` event. Code from the PR is only read, never run |
| GitLab | The CI file lives in another project. Works on any plan |
| Bitbucket Cloud | **No way found.** It seems the file is taken from the author's branch. Then we will need a small service that polls the code host, or a paid plan. We will check on a trial repository before connecting Bitbucket. Bitbucket comes later, with the same three jobs |

**A short-lived model key for CI** can be had without a service of our own. The Claude API accepts a token that CI signs. GitHub has instructions for it. GitLab and Bitbucket should work the same way, but we have not tried them.

## 4. Names

| Name | Fits | Why |
|---|---|---|
| **sluice** | Yes, best of all | The name says what it is, a gateway; nothing to explain. The Rust crate name is taken by another library with 18 million downloads. That does not hurt us: we release an image, not a crate |
| **loam** | Yes | Kept by rule. The package is already published under its own prefix |
| **docs** | Yes | Nobody searches for it or installs it |
| **plow** | Archived | Homebrew already has another program under this name. The name is not used for shepherd |
| **plumb** | Partly | A plumb line checks whether something is straight. That fits review, but not shepherd or the page. The b is silent: people say "plum" |

**plumb's main drawback.** In December 2026 a fast-growing project called Plumb appeared on GitHub, with 886 stars in nine days. It is a tool that finds and checks vulnerabilities by itself. It is not our competitor, but a company's security team might find it by searching "plumb agent" and get the wrong idea.

**If we change it, the candidates:**

| Name | Meaning | Is it taken |
|---|---|---|
| **polder** | A polder: land won back from the water and held by dikes. Water passes through sluices in them. Agents work inside, and sluice is the sluice in the dike | npm: an abandoned package from 2022. crates.io and Homebrew: free. No strong projects with this name |
| **ruslo** | Ruslo: a riverbed, the ground over which water flows | Free everywhere. But it means nothing in English, and a Ukrainian reader may see a hint of Russia in "Rus-" |
| **berm** | A berm: an earth step that protects an embankment from water | crates.io: taken by a recent project in our own niche |

The bare names on npm and crates.io are taken for every option, the current ones included. So we will publish under our own prefix, like loam.

**Names meaning "the one who comes and inspects".** Checked on 2026-12-21; the verification confirmed every conclusion.

| Name | Meaning | Verdict |
|---|---|---|
| **reeve** | In medieval England, oversaw the land and the work in a village | Usable, with caveats. It sounds simple, "reev". But in 2026 many small AI agent projects took this name. One of them does almost exactly what shepherd does: it takes a task and makes a PR through Claude Code. And the Cardano Foundation holds a US trademark REEVE for software |
| **dijkgraaf** | A Dutch dike warden, the head of a polder | Free everywhere, no conflicts. But it is hard to spell and to say, and a search leads to a well-known physicist with that surname |
| **hayward** | Looked after fields and hedges | Rejected. A small security tool for CI and AI agents already has this name, and the trademark belongs to a maker of pool equipment |
| **surveyor** | A land surveyor; in Britain also a building inspector | Rejected. Taken in our field: a code analyzer in Laravel, a Red Canary security tool, a US trademark |
| **assayer** | Checks the purity of metal | Rejected. There is already an AI code review with this name and a Baidu program for running agents |
| **inspector** | An inspector: looks and, if needed, calls a person | Rejected as the product name. Kusari Inspector has done AI review of PRs on GitHub since 2025, and Amazon Inspector checks PRs on GitHub and GitLab. Among AI agents there are MCP Inspector, A2A Inspector and Microsoft's Agent Inspector. The word is generic, and nobody will find us by it. Variants do not help: inspektor is taken by the Inspektor Gadget project, and inspekt sounds like Inspect, the name of Ramp's agent that makes PRs. Usable as the name of a part, see below |
| **warden** | A keeper, a warden | Rejected. Sentry has Warden, an AI agent that reviews PRs. That is exactly what we build, with 19,000 downloads a month |

**inspector as the name of a part.** Inside a product, a generic word for a part is normal, like GitHub's Actions. Review with a question to a person can be called "inspector", and the command `polder inspect`. Two conditions. The product name always comes first: the GitHub app, the bot and the packages are called polder, not Inspector. And we say that it looks and calls a named person. Otherwise it will be taken for one more vulnerability scanner next to Amazon Inspector.

**plumb's place.** The verification ranked it lower than we thought. Besides Plumb for finding vulnerabilities, there is plumber for CI security (863 stars), several small AI review projects and 2 active US PLUMB trademarks that cover software.

**Outcome:** first place polder, second reeve, third dijkgraaf. Vizzori was chosen instead of them, see Decision. polder is still free on crates.io. The only name near ours is the small Polder HQ: it checks design systems and writes a score in the PR.

**Separate names for the page and the closed part are not needed.** A person needs only one product name, plus sluice and loam. Parts inside are named by role: review, page, closed part. The word "core" is not used: in old documents it named plow's core.

**Decided 2026-12-23: the program that runs agent machines is called shepherd.** Earlier notes and records call it the runner. The word "runner" is easily confused with the runners of CI. shepherd is a folder and an image inside vizzori, not a separate product, so other projects of that name do not get in the way.

## 5. What renaming costs

**Documents.** We ran it on a copy of this repository:
- before the replacement, plumb appeared 1500 times in 61 files, and sluice 1426 times in 92 files;
- a full replacement of both names touches 124 files. After it, loam found no new errors and no new warnings;
- 1340 mentions of plumb were in FEAT-0 and FEAT-1, which we are rewriting anyway.

**Doing it halfway is dangerous.** Forget the name in `Covers:` lines, and loam shows no errors, only 143 warnings instead of 50. This repository's CI looks only at errors and lets such an edit through. So after the rename 50 warnings must remain, and a search for the old name must find it only where the text is about the name itself.

**Code.** We propose to remove the old code of the former plumb (the trial passed; the owner decides). Then it need not be renamed. New TypeScript code costs nothing if it is named right from the first line. In sluice, the package names, `loam.json` and CI must change, and 19 scenario files must be regenerated. After the gateway's first installation this becomes expensive: the database schema, the certificates, the pass prefix and the header that every client knows.

**Code hosts.** After a rename GitHub redirects links and git, but not `uses:` in CI. GitLab redirects, but `include` must be fixed. Bitbucket redirects nothing.

**When.**
- plumb: before the first line of new code and before someone else's CI refers to it.
- sluice: before the gateway's first installation. But there is no reason to change it.
- Do it as a separate mechanical change next to the docs cleanup, not inside it. Otherwise the real edits are hidden behind hundreds of replacements.

**Never touched:** loam, the git history (sluice's CI refers to the docs version by hash), plow and the old names. An old name is not given to a new repository, or the redirects disappear.

## 6. What to trust with caution

- No name was checked for trademarks. From memory, Polder is also a kitchenware brand.
- We did not check whether the domain names and the GitHub and Docker Hub organization names are free.
- The official documentation does not say which CI file Bitbucket takes for a PR. We relied on forum answers.
- The short-lived model key was not tried for GitLab and Bitbucket.
- vizzori (formerly plumb) and sluice are public on GitHub, checked 2026-12-21. On the free plan, organization secrets are available only to public repositories.
- The registries were checked on 2026-12-21. Check again before choosing a name.
