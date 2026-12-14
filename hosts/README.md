# Host notes

What is known about each code host and each continuous integration (CI) system that plow could meet,
one file for each, all in one form.

plow reaches every host through the same ports
([ADR 0015](../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md)), and an adapter maps one
host onto them. Each adapter comes with a feature of its own, and that feature starts from the note
about its host: which fact answers which operation, and what it has to confirm first.

These notes are no requirements. They are no list of supported hosts either: no adapter exists yet,
and a note here promises none. A host without a note can get an adapter too, and its feature then
writes the note first. Where a note and a requirement disagree, the requirement holds.

## How to read a note

- Each fact is one short bullet, with a link to its source where there is one. A fact with no link
  has no source page on record, so an adapter's feature looks for one before it relies on the fact.
- A fact that ends with "(to confirm)" was not found in official documentation, or two pages
  disagree about it. Until it is confirmed, it counts as missing.
- The facts were read on 2026-12-14 from official documentation and public source code. Nothing was
  run against a live host, and hosts change, so an adapter's feature reads each fact again and its
  conformance run proves it.
- An exact quote from a host's page is checked on that page before it goes into a requirement.

## The form

Every note has these headings, in this order. A heading that does not apply to a host says so in one
line. An adapter's mapping requirement uses the same headings (PLOW-ARCH-ADAPTER-CONFORMANCE in
[plow's architecture requirements](../features/FEAT-0-founding-the-product-family/specs/plow/arch.spec.md)).

| Heading | What it answers |
|---|---|
| Versions and plans | from which version, and on which plan, the host has what plow needs |
| Repositories and ids | the host's own words for a repository, a namespace, a CI run and a CI job, and which of its ids stay the same on a rename |
| Permission levels | which of the host's roles or rights fits which [permission level](../features/FEAT-0-founding-the-product-family/glossary/permission-level.md), and how one is read (`readPermission`) |
| Protected branches and tags | what makes a branch or a tag protected, which exceptions a rule can have, and who may read them (`protectedHead`) |
| Pull requests and approvals | drafts, who approved and at which head, whether the host enforces the approvals, and whether the bot's own approval could count (`readPullRequest`, `readApprovalPolicy`, `botPosture`) |
| Merge at an expected head | whether the host refuses a merge whose head moved, and what a merge queue does to that (`mergeAtHead`) |
| Threads, comments and markers | who resolved a thread, whether an edit shows, and who set a label (`readThread`, `readComment`, `readMarkerEvents`) |
| Active markup | the text the host, or its CI, acts on, which the sanitizer has to neutralize |
| Webhooks | how a delivery is signed, what its id is, which events there are, and how a failing webhook shows (`verifyDelivery`, `webhookHealth`) |
| Starting and reading a run | how a run starts and gives its reference, how a second execution shows, and where artifacts and logs come from (`startRun`, `readRun`, `rerun`, `fetchArtifact`, `fetchFailedLogs`, `idempotencyKey`) |
| Proof of a run | which run proof the host's documentation would allow, how it would work, and what to confirm first (`proveRun`) |
| Credentials the CI puts into a job | what a job holds by default, what can be switched off, and what remains |
| Pinning the CI definition | what the commit of the CI definition fixes, and what can change a run from outside that commit (`verifyHardening`) |
| Protected CI paths | which files of the repository the CI definition uses (`protectedPaths`) |
| Accounts and the bot token | which kinds of account there are, which fits each of plow's identities, and how a bot token ends (`readActor`) |
| Known gaps | what is missing, and what plow then leaves to a person |

## The hosts

The run proof is judged by one definition, the same for every CI
([run proof](../features/FEAT-0-founding-the-product-family/glossary/run-proof.md)): `signed`,
`read_back` or `none`. The column says what the official documentation would allow, not what an
adapter does. An adapter's own feature confirms the kind before its manifest names it.

| Host | Kind of host | Run proof its documentation would allow | Main gap |
|---|---|---|---|
| [Azure DevOps with Azure Pipelines](azure-devops.md) | code host, CI, tracker | `read_back` (to confirm): no page says that the log or the artifact of a running job can be read | no signature on webhooks, and no record of who resolved a thread or set a label |
| [Bitbucket Cloud with Bitbucket Pipelines](bitbucket.md) | code host, CI | `signed` (to confirm): the token names the run and the step, and the API gives the commit | no call returns an artifact, so no attempt and no verify run can work, and a merge takes no expected head |
| [Bitbucket Data Center](bitbucket.md) | code host | does not apply: the CI beside it gives the proof | a merge compares the pull request's version and not its head (to confirm whether that is enough) |
| [CircleCI](circleci.md) | CI | `signed`: the token names the run and the job, and the API gives the commit (one call to confirm) | no run can be started for a repository of GitLab, and no service account was found |
| [Forgejo with Forgejo Actions](forgejo.md) | code host, CI, tracker | `signed` (to confirm): the token names the run, and only the one job whose definition asks for it can get one | the automatic token of a job cannot be narrowed, and the API shows no account type |
| [Gitea with Gitea Actions](gitea.md) | code host, CI, tracker | `read_back` (to confirm): only the source shows that the log of a running job can be read | no released version signs a token for a job |
| [GitHub with GitHub Actions](github.md) | code host, CI, tracker | `signed`: the token names the run, its execution and the commit, and the job by a claim or by the definition | an identity that only reads cannot see who may bypass a ruleset |
| [GitLab with GitLab CI/CD](gitlab.md) | code host, CI, tracker | `signed`: the token names the run, the job and the commit | a security policy can change a run from outside the repository, and no call that shows one is known (to confirm) |
| [Jenkins](jenkins.md) | CI | `read_back`: the log of a running build can be read in parts | part of the CI definition is in no commit, and a job has no stable id |
