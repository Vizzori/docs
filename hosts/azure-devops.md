# Azure DevOps with Azure Pipelines

Azure DevOps is a code host (Azure Repos), a continuous integration (CI) system (Azure Pipelines) and
a tracker in one product. Azure DevOps Services is the cloud product and Azure DevOps Server the
self-hosted one, and a fact names one of them where they differ. What this note is for, and how to
read it, is in the [README](README.md).

## Versions and plans

- The documentation covers Azure DevOps Services, Azure DevOps Server and Server 2022. On 2026-12-14 the newest patch listed for Server was Patch 10 of 2026-12-08. ([Server release notes](https://learn.microsoft.com/en-us/azure/devops/server/release-notes/azuredevopsserver))
- The branch policy that asks for at least one approval on every iteration needs Server 2022.1 or later. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- A pipeline defined in YAML can build a repository of Azure Repos, GitHub, GitHub Enterprise Server and Bitbucket Cloud. Bitbucket Server works only in the classic editor. ([repositories](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/))

## Repositories and ids

- A repository is a repository inside a project, and one project holds several repositories. Its namespaces are an organization and a project, a CI run is a run or build, a CI job is a job, and a CI package would be a template.
- Repositories and projects have a UUID, and pull requests and builds have integer ids. An actor is named by its `descriptor`, described as unique across organizations, while `displayName` is not unique. ([pull requests API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-requests/update))
- `System.JobId` names one attempt of one job and is unique only inside its pipeline. It has to be used together with the build's id. ([predefined variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables))
- The CI project is not always the repository: Azure Pipelines can build a repository of another code host. The config has to tie the two.

## Permission levels

- Rights are allow and deny bits on a repository and on a branch, not roles: Read, Contribute, Create branch, Create tag, Contribute to pull requests, Edit policies, Manage permissions, Force push, and two rights to bypass policies. ([repository permissions](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-git-repository-permissions))
- Read would fit `read`, and Contribute would fit `write`. Edit policies, Manage permissions and a bypass right would each fit `admin`, and nothing fits `triage` or `maintain`. ([repository permissions](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-git-repository-permissions)) (to confirm)
- Readers may create pull requests, comment and vote on them, so a counted vote does not show write permission. plow's own check of the approver's permission is needed. ([repository permissions](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-git-repository-permissions))
- The Permissions Report API makes a report, some time after the call, of what named users and groups may do on a repository or a ref. It is open whether the report counts inherited membership. ([permissions report API](https://learn.microsoft.com/en-us/rest/api/azure/devops/permissionsreport/permissions-report/create)) (to confirm)

## Protected branches and tags

- A branch with a required policy cannot be deleted, and every change to it must go through a pull request. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- The right "Bypass policies when pushing" lets an account push straight to such a branch. Who holds it and who holds Force push are the exceptions the adapter has to read, and by default no group holds either. ([repository permissions](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-git-repository-permissions))
- Whoever creates a branch gets rights on it, Force push and Manage permissions among them. The bot therefore holds them on its agent branches. ([permissions reference](https://learn.microsoft.com/en-us/azure/devops/organizations/security/permissions))
- A tag has no policy, only the rights Create tag and Force push, which also deletes tags. It is open whether both can be limited for one pattern of tags. ([permissions reference](https://learn.microsoft.com/en-us/azure/devops/organizations/security/permissions)) (to confirm)

## Pull requests and approvals

- A vote is 10, 5, 0, -5 or -10 in `reviewers[].vote`, beside the reviewer's id. No field ties a vote to a commit. ([pull requests API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-requests/update))
- An approval counts as given at the current head only while the branch policy resets votes when the source branch changes. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- The creator's own vote does not count toward the minimum unless "Allow requestors to approve their own changes" is on. With it off, the bot's vote does not count on a pull request the bot opened. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- One right, Contribute to pull requests, covers creating, commenting and voting. The bot's vote could therefore count on other people's pull requests, and the adapter has to say so. ([repository permissions](https://learn.microsoft.com/en-us/azure/devops/repos/git/set-git-repository-permissions))
- A policy of required reviewers needs each named person and at least one person of each named group. A group without the bot keeps the bot's vote from being enough. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- `GET _apis/policy/evaluations?artifactId=...`, a preview call, gives the state of each policy for a pull request: queued, running, approved or rejected. ([policy evaluations API](https://learn.microsoft.com/en-us/rest/api/azure/devops/policy/evaluations/list))
- `isDraft` is a field of the pull request, and nobody can vote while it is a draft. ([pull requests](https://learn.microsoft.com/en-us/azure/devops/repos/git/pull-requests))

## Merge at an expected head

- An older API page says that `lastMergeSourceCommit` must be the latest commit of the source branch, and that it is required to complete a pull request. ([older pull requests API](https://learn.microsoft.com/en-us/previous-versions/azure/devops/integrate/previous-apis/git/pull-requests/pull-requests))
- The page for API 7.1 lists `lastMergeSourceCommit` only as a field and not among those a call can update. Until a live test shows the refusal and its error code, `merge_at_head` is missing. ([pull requests API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-requests/update)) (to confirm)
- The host merges later, with a status of its own: queued, conflicts, succeeded, rejectedByPolicy or failure. The adapter has to read the pull request again for the result and the merged head. ([pull requests API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-requests/update))
- Two fields do not fit a merge by plow: `completionOptions.bypassPolicy`, which skips the policies, and `autoCompleteSetBy`, which merges later by itself. ([pull requests API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-requests/update))
- A repository setting can turn auto-complete on for new pull requests. It is open whether it reaches a pull request created through the API. ([sprint 270 notes](https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/repos/sprint-270-update)) (to confirm)

## Threads, comments and markers

- A thread has a status, active, fixed, wontFix, closed, byDesign or pending, and no field for who set it. `thread_resolver` is missing. ([threads API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-threads/get))
- With the policy "Check for comment resolution" required, the host holds a merge back until every comment is resolved. ([branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies))
- A comment has an author, a `commentType` (text, codeChange or system), `publishedDate` and `lastContentUpdatedDate`, so an edit is visible. Comment ids start at 1, so a reference needs the ids of the pull request, the thread and the comment. ([threads API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-threads/get))
- A label on a pull request has an id, a name, `active` and a `url`, and neither an actor nor a time. `label_history` is missing, so a marker shows as a pinned comment and a status. ([labels API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-labels/list))

## Active markup

- A mention is `@<userID>` in text, or an HTML anchor with `data-vss-mention`. ([mentions](https://learn.microsoft.com/en-us/azure/devops/notifications/at-mentions))
- `#123` links a work item. In a commit message fix, fixes or fixed with `#123` resolves it once the commit reaches the default branch, a setting that is on by default for each repository. ([resolving work items](https://learn.microsoft.com/en-us/azure/devops/repos/git/resolution-mentions))
- A fenced block named `suggestion` in a comment on a file can be applied as a change. ([reviewing pull requests](https://learn.microsoft.com/en-us/azure/devops/repos/git/review-pull-requests))
- `[skip ci]`, `[ci skip]` and `***NO_CI***` in a commit message or description stop the runs a push would start. ([Azure Repos triggers](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/azure-repos-git))
- The agent runs logging commands (`##vso[...]`) that it finds in a step's standard output. The output of untrusted code must not reach it as it is. ([logging commands](https://learn.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands))
- It is open whether a comment can start a command in Azure Repos, a review by Copilot among them. ([reviewing pull requests](https://learn.microsoft.com/en-us/azure/devops/repos/git/review-pull-requests)) (to confirm)

## Webhooks

- A service hook of the webhook kind takes basic authentication and fixed HTTP headers, and offers no signature over the body. `delivery_auth` is missing, so the sweep works alone. ([service hook consumers](https://learn.microsoft.com/en-us/azure/devops/service-hooks/consumers))
- Anyone with access to the service hook's settings can read those header values. ([service hook consumers](https://learn.microsoft.com/en-us/azure/devops/service-hooks/consumers))
- For `webhookHealth` a subscription has a status: enabled, onProbation, disabledByUser, disabledBySystem or disabledByInactiveIdentity. ([subscriptions API](https://learn.microsoft.com/en-us/rest/api/azure/devops/hooks/subscriptions/get))

## Starting and reading a run

- `POST _apis/pipelines/{pipelineId}/runs` answers at once with the run's id and state, so `run_reference` is met. Its body can carry resources, `templateParameters`, variables and `stagesToSkip`, and `yamlOverride` is documented for a preview only. ([runs API](https://learn.microsoft.com/en-us/rest/api/azure/devops/pipelines/runs/run-pipeline))
- The call has a version field for each repository, and the older build call has `sourceVersion`. The documentation does not say what either does with a commit. (to confirm)
- Starting a run needs the right Queue builds. Setting a variable in the call needs Edit queue build configuration, so a launcher identity can go without it. ([pipeline inputs](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/inputs))
- It is open whether the run's id is always the build's id in the Build API. (to confirm)
- A job that is tried again gets a higher `System.JobAttempt` under the same run id, and the run's timeline keeps the earlier attempts. ([predefined variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables))
- `Build.BuildId` with the stage's and the job's name can be the idempotency key.
- An artifact's record has a `source`, documented as the id of the job that produced it, so `run_artifact` is met. ([artifacts API](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/artifacts/list))

## Proof of a run

- **Kind:** `read_back` (to confirm). The token a job can get has a fixed audience, so plow cannot be its audience, and it names no job.
- **How:** the job prints the public key with the start value as the whole output of one step, or uploads it as an artifact with the logging command `##vso[artifact.upload]`. A step's output is uploaded as a log file when that step ends. ([runs](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/runs))
- **How:** `GET _apis/build/builds/{buildId}/timeline` gives a record for each job and step, with an identifier, an attempt, a state, its parent and its log's id. The core takes the record of the job the CI package names, with attempt 1 and the state `inProgress`. ([timeline API](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/timeline/get))
- **How:** `GET _apis/build/builds/{buildId}/logs/{logId}` then gives the line with the key. The run's own record gives the commit, in `resources.repositories.self.version` or in the build's `sourceVersion`.
- **How:** each step is a process of its own, so the private key has to outlive one step. It needs a file only that job can read or a process in the background, destroyed before any untrusted code runs.
- **Confirm first:** that the API serves the log or the artifact of a job that still runs. The documentation speaks of downloading a log after the pipeline finishes, although a later job and a check can read what earlier jobs left. ([checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/invoke-checks)) (to confirm)
- **Confirm first:** who can write such an output. Documented calls let a holder of build rights create an artifact with a `source` of its choice, add lines to a log and change a timeline record, and it is open whether another job's token may make them on this run. (to confirm)
- The build identity is shared by every pipeline of an Azure DevOps project. The attempts repository and the trusted repository therefore each need a project of their own with no other pipeline. ([access tokens](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/access-tokens))
- The call that gives a token takes an optional `serviceConnectionId` and no audience. Any step that holds `System.AccessToken` can make it. ([OIDC token API](https://learn.microsoft.com/en-us/rest/api/azure/devops/distributedtask/oidctoken/create))
- For a service connection the issuer of its token is Microsoft Entra ID, and the token identifies the connection and no run. The older issuer, Azure DevOps itself, ends for service connections on 2027-07-01, and whether tokens without a service connection end too is not said. ([issuer retirement](https://devblogs.microsoft.com/devops/retirement-of-azure-devops-issuer-in-workload-identity-federation-service-connections/)) (to confirm)
- Without a service connection the issuer is `https://vstoken.dev.azure.com/<organization id>` and the subject is `p://organization/project/pipeline`, which is built from names. ([a published example](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops))
- A third party's sample of that token also shows `run_id`, `def_id`, `prj_id`, `rpo_id`, `rpo_ver` (the commit) and `rpo_ref`, a life of about five minutes, and the fixed audience `api://AzureADTokenExchange`. The host's discovery document lists only the standard claims. ([sample](https://github.com/gravitational/teleport/blob/master/rfd/0211-azure-devops-joining.md)) (to confirm)
- For a driver's call there is no token with plow as its audience, so a team's CI calls plow as a machine identity.

## Credentials the CI puts into a job

- Every job gets an access token of its own. Its rights come from the job authorization scope and from a build service account that the project's pipelines, or the whole organization's, share. ([access tokens](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/access-tokens))
- Unless the scope is limited, the token of a YAML job reaches every repository of the organization. The settings to turn on are `enforceJobAuthScope` and `enforceReferencedRepoScopedToken`. ([access tokens](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/access-tokens))
- A script sees the token only when the YAML maps `System.AccessToken` or when the checkout uses `persistCredentials: true`. The agent itself always uses it, so the agent stays outside the machine that runs untrusted code. ([predefined variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables))
- With `System.AccessToken` a step can also ask for a signed token, so it counts twice as a credential the CI puts into the job. ([OIDC token API](https://learn.microsoft.com/en-us/rest/api/azure/devops/distributedtask/oidctoken/create))
- The token handed to a check is valid for 48 hours. How long an ordinary job's token lives was not found. ([checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/invoke-checks)) (to confirm)

## Pinning the CI definition

- The path of the YAML file and some variables are settings of the pipeline, not of the commit. The hardening check has to read both.
- A start call can change the version of a repository resource, skip stages and add variables. The core has to read back what its run really used. ([runs API](https://learn.microsoft.com/en-us/rest/api/azure/devops/pipelines/runs/run-pipeline))
- A template of another repository can be pinned to a full commit SHA in `ref`. Repositories are resolved once, when the run starts. ([templates](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates))
- `Task@2` takes new minor versions by itself. A full version, such as `GoTool@0.3.1`, fixes it. ([tasks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/tasks))
- A pipeline decorator, which comes from an extension of the organization, adds steps to every job of the organization. The hardening check has to list them. ([pipeline decorators](https://learn.microsoft.com/en-us/azure/devops/extend/develop/add-pipeline-decorator))
- The setting `enforceSettableVar` keeps whoever starts a run from setting a variable the pipeline did not open. `GET _apis/build/generalsettings` shows it. ([general settings API](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/general-settings/get))

## Protected CI paths

- The file is usually `azure-pipelines.yml` at the root, but each pipeline's settings name a path of its own. The adapter has to read the path of every pipeline that builds the repository. ([customizing a pipeline](https://learn.microsoft.com/en-us/azure/devops/pipelines/customize-pipeline))
- A template can sit at any path of the repository, so the adapter has to follow the template references. Where it cannot, the list is not complete and the adapter gives none. ([templates](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/templates))

## Accounts and the bot token

- Service principals and managed identities are the accounts the documentation recommends for automation. They cannot create personal access tokens or SSH keys. ([service principals](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity))
- A service principal with Queue builds on one pipeline fits a launcher identity. ([pipeline inputs](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/inputs))
- An access token from Microsoft Entra ID lives 60 to 90 minutes by default. The shortest setting is 10 minutes, and it cannot be set for a managed identity. ([token lifetimes](https://learn.microsoft.com/en-us/entra/identity-platform/configurable-token-lifetimes))
- Ending such a token early works only toward Microsoft Graph. The bot token therefore ends by its expiry, and it must not leave the bot-applier's process. ([continuous access evaluation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation-workload))
- It is open whether the shorter lifetime can be set for tokens to Azure DevOps. (to confirm)
- The Graph API has a record kind for service principals and a `subjectKind` field, which `readActor` could use. A bot on an ordinary user account looks like a person, so the config has to name it by its stable id. ([service principals API](https://learn.microsoft.com/en-us/rest/api/azure/devops/graph/service-principals/get)) (to confirm)

## Known gaps

- `delivery_auth`, `label_history` and `thread_resolver` are missing, and `merge_at_head` waits for a live test. ([threads API](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-threads/get))
- No signed proof with plow as its audience, so plow merge stays off and a person merges. ([OIDC token API](https://learn.microsoft.com/en-us/rest/api/azure/devops/distributedtask/oidctoken/create))
- The read-back proof waits for a test of the log and the artifact of a running job. Until then no attempt and no step run can start there. (to confirm)
- The build identity belongs to the project and not to a repository, so the boundary is an Azure DevOps project. ([access tokens](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/access-tokens))
- It is open which rights the account that reads the settings needs. (to confirm)
