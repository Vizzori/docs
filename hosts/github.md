# GitHub with GitHub Actions

GitHub is a code host, a continuous integration (CI) system and a tracker in one product. In this
note "cloud" means github.com and GHE.com, and "Enterprise Server" means the self-hosted product.
What this note is for, and how to read it, is in the [README](README.md).

## Versions and plans

- On 2026-12-14 Enterprise Server 3.19 to 3.22 were the maintained releases and 3.23 was a release candidate. 3.19 closes on 2027-01-06 and 3.20 on 2027-03-17. ([Enterprise Server releases](https://docs.github.com/en/enterprise-server@3.21/admin/all-releases))
- Enterprise Server 3.21 is the first version whose start call is documented to return the run's id, so it is the natural floor for `run_reference`. ([workflows API, 3.21](https://docs.github.com/en/enterprise-server@3.21/rest/actions/workflows))
- The REST API version 2026-03-10 is current, and 2022-11-28 closes on 2028-03-10. The older one is the default when a call sends no `X-GitHub-Api-Version` header, so an adapter should always send the header. ([API versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions))
- Branch protection and rulesets on private repositories need Pro, Team or Enterprise. On Free they cover public repositories only. ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection))
- Two things are cloud only and absent from the 3.19 to 3.23 documentation: the claim `check_run_id` and the job key `cache-mode`. Workflow lockfiles are absent from 3.21 to 3.23, and Actions policies are in 3.23 but not in 3.21 or 3.22. ([token claims, 3.23](https://docs.github.com/en/enterprise-server@3.23/actions/reference/security/oidc))

## Repositories and ids

- A repository is a repository, and a namespace is an organization or a user. A CI run is a workflow run, a CI job is a job, and a CI package would be a reusable workflow or an action.
- The token carries `repository_id` and `repository_owner_id` beside the names. Names change on a rename, so only the ids can fill a reference. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- A repository belongs to one organization or user, so its chain of namespaces has one level. An enterprise above it shows as `enterprise_id` on Enterprise Cloud and Enterprise Server. ([token claims, Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/oidc))
- For repositories created, renamed or transferred after 2026-07-15 the default `sub` holds owner and repository ids, and older ones keep names unless they opt in. Its form can also be customized, so `sub` never fills an id. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))

## Permission levels

- `GET /repos/{owner}/{repo}/collaborators/{username}/permission` gives `permission` and `role_name`. `permission` folds maintain into write and triage into read, so the real role is in `role_name`, custom roles included. ([collaborators API](https://docs.github.com/en/rest/collaborators/collaborators))
- The five repository roles fit plow's levels one to one by `role_name`. The answer is the highest grant from the repository, a team, the organization and the enterprise. ([collaborators API](https://docs.github.com/en/rest/collaborators/collaborators))
- A custom role fits its base level where plow grants a right. Where a right is capped, its extra permissions, such as bypassing branch protection, have to be read, and the role otherwise counts as `admin`. ([collaborators API](https://docs.github.com/en/rest/collaborators/collaborators))
- The call takes a user's handle, not an id. The adapter has to compare the `user.id` in the answer with the id it meant. ([collaborators API](https://docs.github.com/en/rest/collaborators/collaborators))
- A GitHub App has no role: its rights are the permissions of its installation, on the repositories the installation covers. It is undocumented whether the collaborator call answers for an app's bot user. ([apps API](https://docs.github.com/en/rest/apps/apps)) (to confirm)

## Protected branches and tags

- Classic branch protection and rulesets apply together, and the most restrictive rule wins. ([about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets))
- Classic protection can be read completely with Administration: read. It shows `enforce_admins`, `restrictions` (the users, teams and apps that may push), `bypass_pull_request_allowances` and `allow_force_pushes`. ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection))
- `GET /repos/{owner}/{repo}/rules/branches/{branch}` lists every active ruleset rule on a branch with Metadata: read, organization rules included. It does not show who may bypass them. ([rules API](https://docs.github.com/en/rest/repos/rules))
- A ruleset's `bypass_actors` are shown only to a caller who may write the ruleset, and an organization's rulesets need the organization permission Administration: write. A read-only identity cannot read the exceptions, so such a rule proves nothing. ([rules API](https://docs.github.com/en/rest/repos/rules))
- A bypass actor of a ruleset can be an app, an organization admin, a repository role, a team, a deploy key or a user. ([rules API](https://docs.github.com/en/rest/repos/rules))
- People and apps with admin permission can always push to a branch with push restrictions. The admins of a trusted repository, organization owners included, can therefore only be the people the config names. ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches))
- Tags are protected only by rulesets that restrict creating, updating and deleting them. Their bypass list has the same gap, so a tag counts as unprotected for a read-only identity. ([available rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets))

## Pull requests and approvals

- Each review has a user with an id and a type, a `state`, a `commit_id` and a time, so the host says at which head an approval was given. ([reviews API](https://docs.github.com/en/rest/pulls/reviews))
- The author of a pull request cannot approve it. ([approving a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews))
- Required approvals count reviewers with write permission, and a code owner rule needs a named user or team. CODEOWNERS is read from `.github/`, the root or `docs/`, in that order. ([code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners))
- For `botPosture`: the app permission that opens a pull request, Pull requests: write, also covers submitting an approving review. The bot cannot approve a pull request it opened, so that permission alone does not forbid plow's work. ([app permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps))
- It is undocumented whether an app's approving review counts toward the required number on other people's pull requests. Until it is known, it counts as one that does. (to confirm)
- A draft is created with `draft: true` and marked ready only through the GraphQL mutation `markPullRequestReadyForReview`, and it cannot be merged. On private repositories drafts need Team or Enterprise. ([pull requests in GraphQL](https://docs.github.com/en/graphql/reference/pulls))
- A pull request opened with an app's installation token starts the repository's workflows as usual. One opened with `GITHUB_TOKEN` waits for a person's approval. ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token))
- Any person or app with write permission can set a commit status, so a status is never evidence. ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches))

## Merge at an expected head

- `PUT /repos/{owner}/{repo}/pulls/{number}/merge` takes `sha`, which the pull request's head must match. It answers 409 when the head differs and 405 when the merge cannot be done, on cloud and on Enterprise Server. ([pull requests API](https://docs.github.com/en/rest/pulls/pulls))
- `sha` is optional, and the GraphQL mutation `mergePullRequest` checks nothing when `expectedHeadOid` is left out. An adapter has to send it on every call. ([pull requests in GraphQL](https://docs.github.com/en/graphql/reference/pulls))
- This endpoint works neither with merge queues nor with stacked pull requests. On a branch with a required merge queue `merge_at_head` is missing, and a person merges. ([pull requests API](https://docs.github.com/en/rest/pulls/pulls))
- GitHub recommends the newer `PUT .../merge-async`, which answers 202 and can use a merge queue. The synchronous call is the one that answers at once whether the head moved. ([pull requests API](https://docs.github.com/en/rest/pulls/pulls))
- A merge needs Contents: write, the same permission a git push needs. A bot token that can push can also merge where no rule stops it, so only the adapter's closed write surface keeps the two apart. ([app permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps))
- The answer has no field for the base before the merge. The first parent of a merge or squash commit gives it, and for a rebase merge of several commits the way to find it is open. (to confirm)
- An admin may still bypass the rules. The rule suites API lists merges that passed by bypass (`result: bypass`), which helps the reconciler, and it needs Administration: read. ([rule suites API](https://docs.github.com/en/rest/repos/rule-suites))

## Threads, comments and markers

- GraphQL gives `isResolved` and `resolvedBy` for a review thread. `resolvedBy` is a user, so a thread an app resolved may name nobody and then counts as not in order. ([pull requests in GraphQL](https://docs.github.com/en/graphql/reference/pulls))
- An edit is visible through `lastEditedAt` and the editor in GraphQL. ([pull requests in GraphQL](https://docs.github.com/en/graphql/reference/pulls))
- Conversation comments, review comments and reviews are different kinds with different endpoints, so a comment reference has to carry its kind. ([comments API](https://docs.github.com/en/rest/issues/comments))
- Pull requests carry labels, and the events `labeled` and `unlabeled` record the actor and the time, so `label_history` is met. ([issue event types](https://docs.github.com/en/rest/using-the-rest-api/issue-event-types))

## Active markup

- `@user` and `@org/team` notify people. `@copilot` in a pull request comment starts GitHub's coding agent when the author has write permission. ([basic syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax))
- It is open whether `@copilot` in a comment by an app starts that agent. ([basic syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)) (to confirm)
- The closing keywords close, fix and resolve and their forms, with `#n` or `owner/repo#n`, act in pull request descriptions and in commit messages. They can close a pull request too. ([linking a pull request](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue))
- "Duplicate of #n" in a comment marks a duplicate when the author has write permission. ([marking duplicates](https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/marking-issues-or-pull-requests-as-a-duplicate))
- In a commit message `[skip ci]`, `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]` and the trailer `skip-checks: true` stop push and pull request workflows. The trailer `Co-authored-by` adds an author. ([skipping workflow runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs))
- The pull request's author can apply a suggestion block straight from the comment. ([commenting on a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/commenting-on-a-pull-request))
- GitHub documents no command it runs from a line of text. Apps installed in a repository may read commands of their own from comments, and that list is open. (to confirm)

## Webhooks

- The header `X-Hub-Signature-256` holds a hash-based message authentication code (HMAC) with SHA-256 over the raw body, so `delivery_auth` is met on cloud and Enterprise Server. `X-Hub-Signature` uses SHA-1 and has to be ignored. ([validating deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries))
- The signature covers the body only, with no signed time and no signed delivery id, so no replay window applies. A changed `X-GitHub-Delivery` passes the check, which leaves the core's own reads as the guard. ([validating deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries))
- `X-GitHub-Delivery` stays the same on a redelivery. GitHub redelivers only when a person or the API asks, within 3 days, and the server has to answer within 10 seconds. ([webhook practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks))
- For `webhookHealth`: a repository webhook shows `active` and `last_response`, and its deliveries can be listed. An app's webhook has a delivery list of its own. ([webhooks API](https://docs.github.com/en/rest/repos/webhooks))
- `pull_request` closed with `merged` true would be `pull_request_merged`, `labeled` and `unlabeled` would be `marker_changed`, and its other actions `pull_request_updated`. ([events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)) (to confirm)
- `issue_comment` and `pull_request_review_comment` created would be `comment_created`, and `workflow_run` completed with the conclusion `failure` would be `ci_run_failed`. ([events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)) (to confirm)

## Starting and reading a run

- A run starts through a `workflow_dispatch` call. On cloud the API version 2026-03-10 always answers 200 with `workflow_run_id`, and 2022-11-28 does so only when the body sets `return_run_details: true`. ([breaking changes](https://docs.github.com/en/rest/about-the-rest-api/breaking-changes))
- Enterprise Server answers 200 with `workflow_run_id` from 3.21 on. 3.19 and 3.20 answer 204 with no body, so `run_reference` is missing there. ([workflows API, 3.20](https://docs.github.com/en/enterprise-server@3.20/rest/actions/workflows))
- `ref` is a branch or a tag and never a commit, and the run takes the last commit of that ref. The call takes at most 25 inputs, and the workflow file must also exist on the default branch. ([workflow triggers](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows))
- For `readRun`, a run shows `status`, `conclusion`, `head_sha`, `path`, `run_attempt`, `event`, `triggering_actor` and `referenced_workflows`. Its jobs show `name`, `status`, `runner_id`, `runner_group_id` and `check_run_url`. ([workflow runs API](https://docs.github.com/en/rest/actions/workflow-runs))
- A run can be executed again for 30 days. It keeps the same commit, ref and first actor, and only `run_attempt` grows, so the first execution is the one whose `run_attempt` is 1. ([executing a run again](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs))
- `GITHUB_RUN_ID` with `GITHUB_JOB` can be the idempotency key, because a second execution keeps both. ([variables](https://docs.github.com/en/actions/reference/workflows-and-actions/variables))
- An artifact's record names its run, and neither a job nor the execution it came from. The core can take it only while the run still has one execution. ([artifacts API](https://docs.github.com/en/rest/actions/artifacts))
- On cloud an artifact uploaded with upload-artifact v4 or later can be read while the job still runs. On Enterprise Server that version does not work, and an artifact can be read only after the run ended. ([upload-artifact](https://github.com/actions/upload-artifact#ghes-support))
- `GET /repos/{owner}/{repo}/actions/jobs/{id}/logs` answers with a link that lives one minute. Users report that it works only after the job ended, which does not touch `fetchFailedLogs`. ([workflow jobs API](https://docs.github.com/en/rest/actions/workflow-jobs)) (to confirm)
- A scheduled workflow runs only on the default branch, can be late or dropped under load, and stops after 60 days without activity in a public repository. Its actor is a person and not an account a team chose, so the sweep has to go by the event `schedule`. ([workflow triggers](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows))

## Proof of a run

- **Kind:** `signed`, on cloud and on Enterprise Server. The token names the repository, the run, its execution and the commit of the workflow file, and on cloud the job too. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- **How:** a job whose `permissions` hold `id-token: write` asks for a token signed with RS256 and chooses the audience in the request, so the audience can be plow. The address of the request is in `ACTIONS_ID_TOKEN_REQUEST_URL`. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- **How:** `run_id` must be the `workflow_run_id` the start call returned, `run_attempt` must be 1, and `repository_id` the attempts or trusted repository. `event_name` must be `workflow_dispatch`, `actor_id` the launcher and `ref_type` `branch`. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- **How:** `workflow_sha` must be the commit the hardening check passed at. `job_workflow_ref` and `job_workflow_sha` say the same for a job that sits in a reusable workflow. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- **How, on cloud:** `check_run_id` names the job, but not by its name. The core lists the run's jobs, also while they run, matches `check_run_url` and reads `name`. ([workflow jobs API](https://docs.github.com/en/rest/actions/workflow-jobs))
- **How, on Enterprise Server:** no claim names the job. It is shown when the definition at `workflow_sha` gives `id-token: write` to one job alone, or when that job is the only one of its own reusable workflow. ([token claims, 3.23](https://docs.github.com/en/enterprise-server@3.23/actions/reference/security/oidc))
- **Confirm first:** that an Enterprise Server token carries `job_workflow_sha` in every case where the job sits in a reusable workflow. (to confirm)
- **Confirm first:** how long the credential that asks for tokens stays valid. Until it is known, assume the whole job. (to confirm)
- The issuer is `https://token.actions.githubusercontent.com`, with `/<enterpriseSlug>` after it where an enterprise turned that on, and `https://token.actions.<subdomain>.ghe.com` on GHE.com. On Enterprise Server it is `https://HOSTNAME/_services/token`. ([token claims, Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/oidc))
- The key set is at the issuer's address with `/.well-known/jwks`. A token has a `jti`, which can be taken once. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- `actor_id` is who triggered the first execution, and a second execution by another person keeps it. That is why `run_attempt` has to be checked too. ([contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts))
- The cloud issuer's discovery document lists `ref_protected`, which the claims table does not describe. The context value of that name says only that some rule covers the ref, so it proves nothing about who may push. ([discovery document](https://token.actions.githubusercontent.com/.well-known/openid-configuration))
- The documentation's example shows five minutes between `iat` and `exp`, and no text promises a number. ([OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)) (to confirm)
- No claim names a fork, but a run inside a fork carries the fork's own `repository_id`. A profile for a driver's calls can take only the events plow expects, such as `push`, `schedule` and `workflow_dispatch`, and no pull request event. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- `read_back` is weaker here and not needed: an artifact is attributed to the run, and only on cloud can it be read while the job runs. ([artifacts API](https://docs.github.com/en/rest/actions/artifacts))

## Credentials the CI puts into a job

- `GITHUB_TOKEN` is always created. It reaches only the workflow's repository and ends with the job, at most 6 hours on hosted runners and 24 hours on self-hosted ones. ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token))
- `permissions: {}` on the workflow or on a job sets every permission to none. A job's own `permissions` wins over the workflow's and the repository default is only read or write, so the hardening check has to read the workflow file at the accepted commit. ([workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax))
- With Actions: write a job could start other runs through `workflow_dispatch` and `repository_dispatch`. `permissions: {}` takes that right away. ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token))
- A token with no permissions still signs in as the app. What it can still read, such as metadata or public data, is not stated. (to confirm)
- Without `id-token: write` a job can get no signed token for any audience, which is what the job that runs a patch's tests needs. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- `ACTIONS_ID_TOKEN_REQUEST_TOKEN` sits in the job's environment, and the job picks the audience. It counts as a credential the CI puts into the job, so removing only the token it bought is not enough. ([token claims](https://docs.github.com/en/actions/reference/security/oidc))
- The runner also holds an internal token for artifacts and caches, outside `permissions` and not described in the documentation. Assume that any code in the job can upload an artifact to its own run. ([dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)) (to confirm)
- On cloud `cache-mode: none` turns a job's cache access off. Enterprise Server has no such key, and there a job on a branch can save a cache that later runs on that branch restore. ([dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching))
- Git has no credential by default, and `actions/checkout` stores one unless `persist-credentials: false` is set. Attempt and verify jobs do better without that action. ([actions/checkout](https://github.com/actions/checkout))
- The runner itself has to reach GitHub over port 443 during the job. The machine untrusted code runs in can therefore not be the runner's own. ([self-hosted runners](https://docs.github.com/en/actions/reference/runners/self-hosted-runners))
- A team's machine token fits an environment secret whose deployment rule names the default branch, because repository and organization secrets reach runs of any branch whose workflow names them. On private repositories environment secrets need Pro, Team or Enterprise. ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments))

## Pinning the CI definition

- `workflow_sha` pins the workflow file and the local files at that commit. It does not pin actions, reusable workflows or images taken by a tag or a branch. ([workflow lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles))
- On cloud the lockfile `.github/workflows/actions.lock` pins every action, with the actions it uses, to commits and repository ids. A reusable workflow call is outside it, needs a full commit SHA, and is covered by the lockfile of its own repository. ([workflow lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles))
- The setting `sha_pinning_required` refuses an action that is not pinned to a full commit SHA, on cloud and on Enterprise Server from 3.19, and can be read with Administration: read. It does not say that an action's own actions are pinned, so on Enterprise Server the check has to read those too or allow no outside action. ([Actions permissions API](https://docs.github.com/en/rest/actions/permissions))
- A container image needs a digest, which neither the lockfile nor that setting covers. (to confirm)
- An Actions policy, on cloud and on Enterprise Server from 3.23, can let only named actors, apps among them, and named events run given workflows. Whether it also stops another person from executing a run again is not stated. ([workflow execution control](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution))
- A runner group can be limited to named repositories and named workflows (`restricted_to_workflows`, `selected_workflows`), which proves a runner pool. Reading it needs the organization permission Self-hosted runners: read. ([runner groups API](https://docs.github.com/en/rest/actions/self-hosted-runner-groups))

## Protected CI paths

- The whole `.github/` folder holds workflows, the lockfile, reusable workflows, actions and CODEOWNERS. CODEOWNERS can also be in the root or in `docs/`. ([code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners))
- A local action (`uses: ./path`) can live anywhere in the repository, so the adapter has to read every workflow and list each such folder. The path of the workflows folder itself cannot be changed. (to confirm)
- An app needs the separate permission Workflows: write to change files under `.github/workflows`. A bot token without it gives a second guard, by the host. ([app permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps))

## Accounts and the bot token

- The host reports an actor's `type`, so `readActor` can tell a person from an app's bot user. ([reviews API](https://docs.github.com/en/rest/pulls/reviews))
- Each of plow's identities fits a GitHub App of its own. The two launchers and the trigger identity need only Actions: write, on their own repositories, and the settings reader needs Administration: read and Actions: read. ([app permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps))
- Actions: write is the right that starts a run. It also covers cancelling a run, executing it again, deleting runs, logs and artifacts, and approving runs of fork pull requests. ([app permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps))
- An installation token lives one hour. When it is created it can be cut down to named repositories (`repository_ids`) and to fewer permissions, so each batch can have a token for one repository. ([apps API](https://docs.github.com/en/rest/apps/apps))
- `DELETE /installation/token` revokes the token that makes the call, on cloud and on Enterprise Server, so the bot token can end with its batch. ([installations API](https://docs.github.com/en/rest/apps/installations))
- On cloud an installation token is about 520 characters long and starts with `ghs_`. Treat it as opaque, and check that the scrubbing rules match it. ([installation tokens](https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out/))
- The app's private key is the long-lived secret behind every token. It can issue a bot token, so the bot-applier must not hold it. ([app practices](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app))

## Known gaps

- A read-only identity cannot read who may bypass a ruleset, so a branch proves itself only through classic branch protection. No tag can be proved protected that way. ([rules API](https://docs.github.com/en/rest/repos/rules))
- By default anyone with write permission can start, execute again and cancel workflows, and delete logs and artifacts. Few people should hold it in the attempts and trusted repositories, and the core should fetch an artifact as soon as the run ends. ([Actions policies](https://docs.github.com/en/actions/concepts/about-actions-policies))
- GitHub's container hooks let a self-hosted runner start job containers its own way. It is open whether they can start a machine with a closed network for untrusted code. ([job containers](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/customize-containers)) (to confirm)
- Enterprise Server has no claim that names the job, no `cache-mode` and no lockfile, and its artifacts can be read only after the run ended. ([token claims, 3.23](https://docs.github.com/en/enterprise-server@3.23/actions/reference/security/oidc))
