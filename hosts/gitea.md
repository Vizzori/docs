# Gitea with Gitea Actions

Gitea is a self-hosted code host, a continuous integration (CI) system and a tracker in one product.
A fact this note calls "seen in source" was read in the code of a release tag and is not promised by
the documentation. What this note is for, and how to read it, is in the [README](README.md).

## Versions and plans

- On 2026-12-14 the current release was 28.4.0. The numbers went from 1.27.3 straight to 28.0.0, and the documentation's main branch describes 29, which is not released. ([releases](https://github.com/go-gitea/gitea/releases))
- 1.26.4 is the oldest version whose source was read in full, and its start call can return the run's id, which 1.25.0 cannot. 28.0 is the lowest version that shows an account's type.
- The open-source edition has every feature named in this note, so no plan decides about a capability.
- How Gitea Enterprise differs was not checked. (to confirm)

## Repositories and ids

- A repository is a repository, and a namespace is an organization or a user. A CI run is a workflow run and a CI job is a job.
- A repository has a numeric id, and `GET /repositories/{id}` reads it by that id. ([source: API](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/api.go))
- Every other repository call takes an owner and a name. The adapter has to resolve the id first and compare it again after a rename.

## Permission levels

- The levels are none, read, write, admin and owner. Nothing fits `triage` or `maintain`, so those two stay unused, and admin and owner both fit `admin`. ([permissions](https://docs.gitea.com/usage/access-control/permissions))
- A team of an organization gets a level for each unit, such as code, issues, pull requests and Actions. A launcher identity can hold write on Actions with only read on code. ([permissions](https://docs.gitea.com/usage/access-control/permissions))
- `GET /repos/{owner}/{repo}/collaborators/{user}/permission` gives an account's level. ([source: collaborators](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/repo/collaborators.go))
- It is open what that call answers for a member whose team has different levels for different units. (to confirm)

## Protected branches and tags

- A branch rule turns push off or limits it to a list, and holds a merge list and unprotected file patterns. Force-push is an option of its own. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- Anyone with write permission can push commits that change only files matching an unprotected file pattern, even when push is off. Each such pattern is an exception that makes the branch unprotected, so the list has to be empty. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- The push, force-push and deletion lists can include the system users for Gitea Actions and for deploy keys. Either one lets something other than a named person push, so it makes the branch unprotected. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- Where several rules match a branch, only the one with the highest priority counts. The check has to read that rule and not the strictest one. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- A tag rule takes a list of users and teams, and an empty list means that nobody may create or change the tag.
- Reading branch and tag rules through the API needs repository admin, so the reading account holds that role while its token can only read. ([source: API](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/api.go))

## Pull requests and approvals

- The host enforces the approvals a branch rule requires, and refuses the merge without them. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- A repository admin can force a merge unless the rule has "Administrators must follow branch protection rules" on. `approvals_enforced` needs that setting on. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- Without an approvals list, every account with write permission on the code counts as an approver, the bot included. The list turned on without the bot keeps the bot's approval from counting anywhere. ([protected branches](https://docs.gitea.com/usage/access-control/protected-branches))
- An author cannot approve a pull request of their own, as seen in source, where the host answers 422. So the bot's approval never counts on a pull request the bot opened.
- A review carries its user, `commit_id`, `stale`, `official` and `dismissed`, so the host says at which head an approval was given.
- No setting was found that keeps people who added commits from approving. (to confirm)

## Merge at an expected head

- `POST /repos/{owner}/{repo}/pulls/{index}/merge` takes `head_commit_id` and answers 409 when the head differs. An empty field means no check, so an adapter has to send it on every call. ([source: pull requests](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/repo/pull.go))
- 409 also means a conflict or a rejected push, so the adapter has to read the head again before it says that the head moved. 405 is a refusal by policy.
- Three ways to merge do not fit: `merge_when_checks_succeed`, because the later merge does not carry the expected head, `force_merge`, and the manually merged mode.
- 29, not released, adds a merge queue to the branch rule. Until it is known what the merge call does there, `merge_at_head` is missing on a branch with a queue. (to confirm)

## Threads, comments and markers

- `GET /repos/{owner}/{repo}/issues/{index}/timeline` gives label entries with the user, the label and the time, so `label_history` is met. Seen in source, the body `1` means that the label was added and an empty body that it was removed. ([source: issue labels](https://github.com/go-gitea/gitea/blob/v28.4.0/models/issues/issue_label.go))
- A review comment names who resolved its thread in the field `resolver`, so `thread_resolver` is met.

## Active markup

- Closing and reopening keywords before an issue reference act when the pull request merges. An administrator of the instance can change both lists (`CLOSE_KEYWORDS`, `REOPEN_KEYWORDS`).
- The title prefixes `WIP:` and `[WIP]` make a draft, which cannot be merged. An administrator can change that list.
- Strings such as `[skip ci]` in a commit message or a pull request title make the CI skip a run (`SKIP_WORKFLOW_STRINGS`).
- Mentions of users and teams notify them.
- No command that the host runs from a line of text was found. Suggestion blocks and time-tracking text were not checked. (to confirm)

## Webhooks

- `X-Gitea-Signature` and `X-Hub-Signature-256` hold a hash-based message authentication code (HMAC) with SHA-256 over the JSON payload, written in hex. ([webhooks](https://docs.gitea.com/usage/repository/webhooks))
- The signature covers the JSON payload and not a form-encoded body. The adapter has to require the JSON content type. ([webhooks](https://docs.gitea.com/usage/repository/webhooks))
- Neither a time nor a delivery id is signed, so no replay window applies. The host's delivery id is new for each try, so the id has to be derived from the signed body.
- With no secret set, the signature headers are still sent, but empty. A delivery with an empty signature has to be refused.
- A webhook can also send a fixed `Authorization` header, which signs nothing and so counts as no authentication.
- For `webhookHealth` the API shows whether a webhook is active, not how its last delivery went. No rule that turns a failing webhook off was found. (to confirm)

## Starting and reading a run

- `POST /repos/{owner}/{repo}/actions/workflows/{file}/dispatches?return_run_details=true` answers 200 with `workflow_run_id`, so `run_reference` is met. Without the parameter the answer is 204 and names no run. ([source: actions](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/repo/action.go))
- The call needs write on the Actions unit only. `ref` is a branch or a tag and never a commit, so the core has to read the commit back.
- `GET /repos/{owner}/{repo}/actions/runs/{run}/attempts/1/jobs` lists the jobs of the first execution. A job shows `runner_id`, `runner_name`, `run_attempt` and `head_sha`. ([source: actions](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/repo/action.go))
- `GITEA_RUN_ID` with `GITEA_JOB` can be the idempotency key, because the run's id stays on a second execution. ([variables](https://docs.gitea.com/usage/actions/variables))
- Anyone with write on the Actions unit can execute a run again under the same id. The first execution is the one whose `run_attempt` is 1.
- The host records an artifact against the run and its attempt, not against a job. Another job of the same run can upload the same name again, so the core has to take an artifact by its id and refuse a second one of the same name.

## Proof of a run

- **Kind:** `read_back` (to confirm). No released version signs a token for a job, so a key in the job log is what is left.
- **How:** the CI package makes a key pair in the run's first step and prints the public key with the start value as one line. The core reads that line from the log of the job, in the run it started.
- **How:** `GET /repos/{owner}/{repo}/actions/jobs/{job_id}/logs` gives the log, and the core asks for it while the job still runs. The job's `run_attempt` must be 1 and its `head_sha` the commit the hardening check passed at. ([source: logs](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/common/actions.go))
- **How:** the log starts with the runner's own text, so the line has to be found by its fixed form and the start value. With the runner's default settings new lines reach the server within 3 to 5 seconds. ([runner configuration](https://gitea.com/gitea/runner/src/branch/main/internal/pkg/config/config.example.yaml))
- **Confirm first:** that the log of a running job can be read through the API, for each version. It was seen in source and the documentation does not promise it. ([source: logs](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/common/actions.go)) (to confirm)
- **Confirm first:** that only the runner the job was given to can add lines to its log, and that it can only append. This too was seen in source. ([source: runner calls](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/actions/runner/runner.go)) (to confirm)
- A signed token is merged for 29, which is not released. ([change](https://github.com/go-gitea/gitea/pull/39052))
- The documentation of 29 would allow `signed`: a job with `id-token: write` in its `permissions` asks for the token and chooses the audience, and no other job gets one. The token is signed with RS256, lives 5 minutes, and has `jti`, `workflow_sha` and `job_workflow_sha`, but no id of the job. ([OpenID Connect, next](https://docs.gitea.com/next/usage/actions/openid-connect))
- In 29 the issuer is the instance's address with `/api/actions/oidc`, and a job of a pull request from a fork never gets a token. ([OpenID Connect, next](https://docs.gitea.com/next/usage/actions/openid-connect))
- With no released token a team's CI can call plow only as a machine identity.

## Credentials the CI puts into a job

- `GITEA_TOKEN` follows the `permissions` key of the job or the workflow, up to a maximum the repository or its owner sets. `permissions: {}` gives it none, and the default is write. ([token permissions](https://docs.gitea.com/usage/actions/token-permissions))
- A job also gets a runtime token for artifacts and the cache.
- A secret or a variable reaches a job only where the workflow file names it. No secret can be bound to one job or one environment.

## Pinning the CI definition

- The workflow file is read from the run's commit when the run starts, so `head_sha` is the commit of the top-level CI definition.
- A remote action and a reusable workflow are fetched by their ref, so each needs a full commit SHA.
- From 1.27 on, scoped workflows of an owner or of the whole instance run inside other repositories, with the runners, the secrets and the token of those. The hardening check has to show that none applies to an attempts or a trusted repository. ([scoped workflows](https://docs.gitea.com/usage/actions/scoped-workflows))
- It is open whether a repository admin can read the instance's scoped workflows through the API. (to confirm)
- A runner registered for the owner or for the whole instance can take a job by its label, so the check has to prove the pool. A job's record names the runner that took it.
- Runner groups, which limit a runner to chosen repositories, are in the documentation's main branch. Which release has them is open. (to confirm)

## Protected CI paths

- Workflow files are read from `.gitea/workflows` and `.github/workflows` by default, and scoped workflows from `.gitea/scoped_workflows`. An administrator can change both lists, so the config has to name the folders. ([example configuration](https://github.com/go-gitea/gitea/blob/v28.4.0/custom/conf/app.example.ini))
- It is open whether any API shows the folders an instance uses. The general settings objects that were read do not. (to confirm)
- A local action or a script that a workflow calls can be anywhere in the repository. The adapter has to find each one in the workflow files.

## Accounts and the bot token

- From 28.0.0 on the API shows an account's `type`, User or Bot, so `readActor` can answer from the host. On an older version the kind has to come from a list by stable id in the config's company layer.
- An administrator can create a bot account, which has no password. ([source: user creation](https://github.com/go-gitea/gitea/blob/v28.4.0/cmd/admin_user_create.go))
- An access token has scopes and no expiry. Creating or deleting one needs the account's password or a reverse proxy sign-in, so whatever does that is not the bot-applier. ([source: API](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/api/v1/api.go))
- In 28 a deploy key can be a token over HTTPS, for one repository, read-only or read and write. It is open whether it works beyond git. ([source: deploy keys](https://github.com/go-gitea/gitea/blob/v28.4.0/modules/structs/repo_key.go)) (to confirm)
- It is open whether a deleted access token stops working at once. (to confirm)

## Known gaps

- No released version signs a token for a job, so plow merge stays off and a person merges.
- The read-back proof stands on behaviour the documentation does not promise. ([source: logs](https://github.com/go-gitea/gitea/blob/v28.4.0/routers/common/actions.go)) (to confirm)
- The workflow folders and the scoped workflows are set outside the repository, so no commit of it shows them. ([scoped workflows](https://docs.gitea.com/usage/actions/scoped-workflows))
- Before 28 the API shows no account type.
- An access token neither expires nor rotates by itself, so the bot token needs another part that issues and deletes it.
