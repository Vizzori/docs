# Bitbucket Cloud, Bitbucket Pipelines and Bitbucket Data Center

Bitbucket is two products with two APIs. Bitbucket Cloud is a code host, with Bitbucket Pipelines as
its continuous integration (CI) system, and Bitbucket Data Center is a self-hosted code host. Each
fact names the product it is about. What this note is for, and how to read it, is in the
[README](README.md).

## Versions and plans

- Cloud: the plans are Free, Standard and Premium. Merge checks that really block, and the reset of approvals on a push, need Premium. ([merge checks](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/))
- Cloud: app passwords stopped working on 2026-06-09, and the built-in issue tracker and wiki went away on 2026-08-20. The tracker port would need another product. (to confirm)
- Data Center: 11.0 came out on 2026-12-09, and 10.2 and 9.4 are long-term support releases. ([end of life policy](https://confluence.atlassian.com/support/atlassian-support-end-of-life-policy-201851003.html))
- Data Center has no CI of its own, so a team runs one of another product beside it. (to confirm)
- Pipelines exists only with Bitbucket Cloud. (to confirm)

## Repositories and ids

- A repository is a repository, and its namespaces are a workspace and a project. In Pipelines a CI run is a pipeline, a CI job is a step, and a CI package would be a pipe.
- Cloud: workspaces, projects, repositories and accounts each have a UUID. A pull request has a number inside its repository. ([API description](https://api.bitbucket.org/swagger.json))
- Data Center: projects, repositories and users have a numeric id beside the key and the slug that the REST paths use. Only the numeric id can fill a reference. ([event payload](https://confluence.atlassian.com/bitbucketserver/event-payload-938025882.html))

## Permission levels

- Cloud: the levels of a repository are read, write and admin. Nothing fits `triage` or `maintain`, so those two stay unused. ([repository access](https://support.atlassian.com/bitbucket-cloud/docs/grant-repository-access-to-users-and-groups/))
- Cloud: only a repository admin can read the permissions of other people, and an access token cannot ask about permissions at all. ([REST introduction](https://developer.atlassian.com/cloud/bitbucket/rest/intro/))
- Data Center: the levels of a repository are read, write and admin, with project and global levels above them. Reading them needs repository admin. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))

## Protected branches and tags

- Cloud: a branch restriction has a kind, such as `push`, `force`, `delete` or `restrict_merges`. Its exceptions are named users and groups, and reading it needs repository admin. ([branch restrictions API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-branch-restrictions/))
- Cloud: a push restriction with no users and no groups refuses a push from everybody. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: it is open whether an access token can be an exception. The changelog says yes from 2026-09-15 on, and the REST introduction says no. ([changelog](https://developer.atlassian.com/cloud/bitbucket/changelog/)) (to confirm)
- Cloud: no protection for tags was found, so every tag counts as unprotected. (to confirm)
- Data Center: branch permissions can refuse every change, creation, deletion, rewriting history, and changes without a pull request. Users, groups and access keys can be exempt, and each exemption is an exception the adapter has to read. ([branch permissions](https://confluence.atlassian.com/bitbucketserver/using-branch-permissions-776639807.html))
- Data Center: a branch permission's pattern can cover tags too, so a tag can be protected. ([branch permissions](https://confluence.atlassian.com/bitbucketserver/using-branch-permissions-776639807.html))

## Pull requests and approvals

- Cloud: drafts exist, and a draft cannot merge until it is marked ready. ([draft pull requests](https://support.atlassian.com/bitbucket-cloud/docs/draft-pull-requests/))
- Cloud: an approval carries the person and a time, but no commit, so it is at an unknown head unless the host removes approvals on a push. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: one Premium setting resets approvals when the source branch changes, and another keeps them when the diff stayed the same. With the second one on, an approval can stand at a head nobody approved. ([merge checks](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/))
- Cloud: without Premium a merge check warns and does not block, so `approvals_enforced` is missing. The author's own approval does not count toward the minimum. ([merge checks](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/))
- Cloud: from 2026-11-26 on the API lists a pull request's merge checks and says which of them block (`mergeability/checks`). ([changelog](https://developer.atlassian.com/cloud/bitbucket/changelog/))
- Data Center: merge checks for a minimum of approvals, for all reviewers and for builds block the merge, set for a project or a repository. ([merge checks](https://confluence.atlassian.com/bitbucketserver/checks-for-merging-pull-requests-776640039.html))
- Data Center: each participant has a status and `lastReviewedCommit`, which is the head at the moment of the approval. An approval's head can therefore be read. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))
- Data Center: a pull request has a `draft` field. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))

## Merge at an expected head

- Cloud: the merge call takes a message, a strategy and whether to close the source branch, and no expected head. Its 409 covers only refs that change during the merge itself, so `merge_at_head` is missing. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: where the target branch has an active merge queue, the same call puts the pull request into the queue. ([merge queues](https://support.atlassian.com/bitbucket-cloud/docs/manage-pull-requests-with-merge-queues/))
- Data Center: the merge call takes the pull request's `version` and answers 409 when it is out of date. It compares no commit. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))
- Data Center: it is open whether every push to the source branch raises `version`. Until the documentation or a run of the conformance suite shows it, `merge_at_head` is missing. (to confirm)
- Data Center: an HTTP access token of a project or a repository cannot merge a pull request. A merge needs the token of a user account. ([HTTP access tokens](https://confluence.atlassian.com/bitbucketserver/http-access-tokens-939515499.html))
- Data Center: merge queues exist from 10.2 on and auto-merge from 8.15 on. Where the merge call would use either, the adapter has to refuse. ([10.2 release notes](https://confluence.atlassian.com/bitbucketserver/bitbucket-data-center-10-2-release-notes-1738146526.html))

## Threads, comments and markers

- Cloud: a resolved comment names who resolved it and when, so `thread_resolver` is met. The call that resolves one needs only the read scope for pull requests. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: the API has no labels on pull requests, so `label_history` is missing and a marker shows as a pinned comment and a status. ([API description](https://api.bitbucket.org/swagger.json))
- Data Center: a comment has `threadResolved`, `threadResolver` and `threadResolvedDate`, so `thread_resolver` is met. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))
- Data Center: the REST API shows labels on repositories only, and none on pull requests were found. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/)) (to confirm)

## Active markup

- Cloud: the list holds `@` mentions, the variable `{{commit_messages}}` in a pull request description, code suggestions, and links to pull requests and commits. ([reviewing a pull request](https://support.atlassian.com/bitbucket-cloud/docs/review-code-in-a-pull-request/))
- Pipelines: `[skip ci]` or `[ci skip]` in a commit message stops a push from starting a pipeline. ([start conditions](https://support.atlassian.com/bitbucket-cloud/docs/pipeline-start-conditions/))
- With Jira connected, a Smart Commit in a commit message can comment on a work item, log time on it and move it. ([Smart Commits](https://support.atlassian.com/jira-software-cloud/docs/process-issues-with-smart-commits/))
- Data Center: HTML tags in Markdown are escaped. ([Markdown guide](https://confluence.atlassian.com/bitbucketserver/markdown-syntax-guide-776639995.html))
- Data Center: the full list of active forms, such as mentions, suggestions and issue keys, is open. (to confirm)

## Webhooks

- Cloud: with a secret set, a delivery carries `X-Hub-Signature`, a hash-based message authentication code (HMAC) with SHA-256 over the raw body. No signed time was found, so no replay window applies. ([webhooks](https://support.atlassian.com/bitbucket-cloud/docs/manage-webhooks/))
- Cloud: `X-Request-UUID`, `X-Hook-UUID` and `X-Attempt-Number` come as headers beside it. It is open whether `X-Request-UUID` stays the same over the retries of one delivery. ([webhooks](https://support.atlassian.com/bitbucket-cloud/docs/manage-webhooks/)) (to confirm)
- Data Center: with a secret set, a delivery carries `X-Hub-Signature`, an HMAC with SHA-256 over the body, and `X-Request-Id`. ([webhooks](https://confluence.atlassian.com/bitbucketserver/manage-webhooks-938025878.html))
- Data Center: after repeated failures the host skips a webhook for 10 seconds, growing to 10 hours. ([webhooks](https://confluence.atlassian.com/bitbucketserver/manage-webhooks-938025878.html))

## Starting and reading a run

- Pipelines: `POST /2.0/repositories/{workspace}/{repository}/pipelines` takes a target with a commit, a ref and a selector, and answers 201 with the pipeline's `uuid` and build number. `run_reference` is therefore met. ([pipelines API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/))
- Pipelines: the steps of a run, their state and their logs can be read by API. ([pipelines API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/))
- Pipelines: no public call returns a step's artifacts, and a request for one is open at Atlassian. `run_artifact` is missing, so no attempt can hand over its patch and no verify run its result. ([open request](https://jira.atlassian.com/browse/BCLOUD-19330))
- Pipelines: executing the failed steps again updates the same pipeline, and executing everything again makes a new one. ([viewing a pipeline](https://support.atlassian.com/bitbucket-cloud/docs/view-your-pipeline/))
- Data Center: this does not apply, because a run belongs to the CI beside it.

## Proof of a run

- **Kind:** `signed` for Pipelines (to confirm). The token names the repository, the run and the step, and the API gives the commit. ([token claims](https://support.atlassian.com/bitbucket-cloud/docs/deploy-on-aws-using-bitbucket-pipelines-openid-connect/))
- **How:** a step asks for a token with an audience of its own (`oidc: audiences:`), so the audience can be plow. ([token audiences](https://support.atlassian.com/bitbucket-cloud/docs/integrate-pipelines-with-resource-servers-using-oidc/))
- **How:** `pipelineUuid` must be the `uuid` the start call returned, and `repositoryUuid` the attempts or trusted repository. `stepUuid` names the step, and the core reads the step's name from the pipeline's list of steps. ([pipelines API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/))
- **How:** the token names no commit, so the core reads the commit of the run it started from the API. ([token claims](https://support.atlassian.com/bitbucket-cloud/docs/deploy-on-aws-using-bitbucket-pipelines-openid-connect/))
- **Confirm first:** that the API shows every source of the definition a run used, YAML sent with the start call and a dynamic pipeline app among them. (to confirm)
- **Confirm first:** that the API tells the first execution of a step from a later one in the same pipeline. (to confirm)
- **Confirm first:** the signing algorithm and the key set's address, which the pages read do not give. (to confirm)
- The token has `repositoryUuid`, `pipelineUuid`, `stepUuid`, `workspaceUuid`, `branchName`, `iss`, `aud` and `sub`. It has no commit, no protected-ref claim and no one who started the run. ([token claims](https://support.atlassian.com/bitbucket-cloud/docs/deploy-on-aws-using-bitbucket-pipelines-openid-connect/))
- For a driver's call the token would also have to tell a branch from a tag and a run of a fork from one of the repository. Until that is known, a team's CI calls plow as a machine identity. (to confirm)
- `read_back` through a step's log looks possible too, because each step has a log of its own, read with HTTP ranges. How late the log of a running step is served is not stated. ([pipelines API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/)) (to confirm)
- Data Center: no proof of its own, because the CI beside it gives the proof.

## Credentials the CI puts into a job

- Pipelines: every step gets `BITBUCKET_OAUTH_TOKEN`, valid while the step runs. Until 2027-04-30 a step with no `auth` block gets read and write on the repository and on pipelines, and an `auth` block limits it. ([step options](https://support.atlassian.com/bitbucket-cloud/docs/step-options/))
- Pipelines: it is open whether an `auth` block with an empty list of scopes takes the token away fully. (to confirm)
- Pipelines: `git push` works in a step through a preset origin and a local proxy, with no credential in the environment. Clearing the environment is therefore not enough, and the proxy has to be out of reach too. ([pushing back](https://support.atlassian.com/bitbucket-cloud/docs/push-back-to-your-repository/))
- Pipelines: workspace and repository variables reach every step, and only deployment variables are bound to one. An attempts or a trusted repository can therefore hold none, and neither can its workspace. ([variables and secrets](https://support.atlassian.com/bitbucket-cloud/docs/variables-and-secrets/))
- Pipelines: Atlassian's pages disagree on whether a step gets a signed token by default. A step that runs untrusted code should set `oidc: false`. ([step options](https://support.atlassian.com/bitbucket-cloud/docs/step-options/)) (to confirm)
- Pipelines: no setting was found that closes the outgoing network of a step in the cloud. On a self-hosted runner the network is the team's own. (to confirm)

## Pinning the CI definition

- Pipelines: a start call can carry YAML that replaces the file for that run. The core has to read back what its run really used. ([pipelines API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/))
- Pipelines: a configuration shared from another repository is named by a branch or a tag, and a commit is not documented. The hardening check has to refuse such an import. ([shared configurations](https://support.atlassian.com/bitbucket-cloud/docs/share-pipelines-configurations/))
- Pipelines: a dynamic pipeline app, a Premium feature, can rewrite the definition when a run starts, for a repository or a whole workspace. ([dynamic pipelines](https://support.atlassian.com/bitbucket-cloud/docs/dynamic-pipelines/))
- Pipelines: it is open whether the API shows that such an app is set. (to confirm)
- Data Center: this does not apply, because the CI beside it holds the definition.

## Protected CI paths

- Pipelines: `bitbucket-pipelines.yml` and every file it imports. ([shared configurations](https://support.atlassian.com/bitbucket-cloud/docs/share-pipelines-configurations/))
- Cloud: the exact place of the CODEOWNERS file under `.bitbucket/` is open. (to confirm)

## Accounts and the bot token

- Cloud: an access token of a repository, a project or a workspace acts as a user of its own, of the account kind `app_user`. `readActor` can therefore tell such a bot from a person. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: an OAuth access token lives one hour. ([REST introduction](https://developer.atlassian.com/cloud/bitbucket/rest/intro/))
- Cloud: after a rotation the old access token can stay valid for up to 30 minutes. ([rotating an access token](https://support.atlassian.com/bitbucket-cloud/docs/rotate-an-access-token-for-a-repository/))
- Cloud: it is open whether an access token can be rotated or revoked by API. (to confirm)
- Cloud: the write scope for pull requests also covers approving one, so the adapter's write surface has to leave the approve call out. ([API description](https://api.bitbucket.org/swagger.json))
- Data Center: an HTTP access token expires in whole days. It can be deleted by API, but not by a request that itself uses an access token. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))
- Data Center: a user has the type NORMAL or SERVICE. A bot that runs on a NORMAL account looks like a person, so the config has to name it by its stable id. ([REST API 11.0](https://developer.atlassian.com/server/bitbucket/rest/v1100/))

## Known gaps

- Pipelines: no artifact can be read by API, so neither an attempt nor a verify run can work there. ([open request](https://jira.atlassian.com/browse/BCLOUD-19330))
- Cloud: no merge at an expected head, so plow merge is off and a person merges. ([API description](https://api.bitbucket.org/swagger.json))
- Cloud: without Premium, approvals are not enforced and do not reset on a push. ([merge checks](https://support.atlassian.com/bitbucket-cloud/docs/suggest-or-require-checks-before-a-merge/))
- Cloud and Data Center: protection rules and permissions are shown only to a repository admin, whose account could also write. ([branch restrictions API](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-branch-restrictions/)) It is open whether a credential exists there that can read them and write nothing, and plow takes no other. (to confirm)
