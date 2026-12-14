# Forgejo with Forgejo Actions

Forgejo is a self-hosted code host, a continuous integration (CI) system and a tracker in one
product. A fact this note calls "seen in source" was read in the code of a release tag and is not
promised by the documentation. What this note is for, and how to read it, is in the
[README](README.md).

## Versions and plans

- On 2026-12-14 the current release was 17.0.3, which ends on 2027-01-28. 15.0 is the long-term support release and ends on 2027-07-15, 16.0 ended on 2026-10-29, and 18.0 was due on 2027-01-14. ([release schedule](https://codeberg.org/forgejo/docs/raw/branch/v17.0/docs/admin/release-schedule.md))
- A job can get a signed token from 15 on. The calls that list a run's jobs, logs and artifacts are in the API from 16 on, so 16 is the lowest version that can answer all of the CI port. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- The log call takes a step and an attempt number in 17. It is open whether it already does in 16. (to confirm)
- Every feature named in this note is in the one open-source edition, so no plan decides about a capability.

## Repositories and ids

- A repository is a repository, and a namespace is an organization or a user. A CI run is a workflow run and a CI job is a job.
- A repository has a numeric id, and `GET /repositories/{id}` reads it by that id. ([API](https://codeberg.org/forgejo/forgejo/src/tag/v17.0.3/routers/api/v1/api.go))
- Every other repository call takes an owner and a name. The adapter has to resolve the id first and compare it again after a rename.
- The token carries `repository_id`, `repository_owner_id` and `actor_id`, which stay the same on a rename. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- `sub` is built from names where Actions was turned on before 16, and holds numeric ids after. It never fills an id. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- It is open whether the id claims are already in the token of 15. (to confirm)

## Permission levels

- The levels are none, read, write, admin and owner. Nothing fits `triage` or `maintain`, so those two stay unused, and admin and owner both fit `admin`. ([repository permissions](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/repository))
- A team of an organization gets a level for each unit, such as code, issues, pull requests and Actions. A launcher identity can hold write on Actions with only read on code. ([repository permissions](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/repository))
- `GET /repos/{owner}/{repo}/collaborators/{user}/permission` gives an account's level.
- It is open what that call answers for a member whose team has different levels for different units. (to confirm)

## Protected branches and tags

- A branch rule turns push off or limits it to a list, and holds a merge list, a right for deploy keys to push, and unprotected file patterns. ([branch and tag protection](https://forgejo.org/docs/latest/user/repository/protection/))
- Anyone with write permission can push files that match an unprotected file pattern, even when push is off. Each such pattern is an exception that makes the branch unprotected, so the list has to be empty.
- Where several rules match a branch, the one without a glob wins. ([branch and tag protection](https://forgejo.org/docs/latest/user/repository/protection/))
- A tag rule takes a list of users and teams, and an empty list means that nobody may create or change the tag. ([branch and tag protection](https://forgejo.org/docs/latest/user/repository/protection/))
- Reading branch and tag rules through the API needs repository admin, so the reading account holds that role while its token can only read.
- The plain branch object shows `protected`, `effective_branch_protection_name`, `user_can_push` and `user_can_merge`. It does not say who else can push, so it proves nothing by itself.

## Pull requests and approvals

- The host enforces the approvals a branch rule requires, and refuses the merge without them. ([branch and tag protection](https://forgejo.org/docs/latest/user/repository/protection/))
- A repository admin can force a merge unless the rule also binds admins (`apply_to_admins`). `approvals_enforced` needs that setting on.
- Without an approvals list, every account with write permission on the code counts as an approver, the bot included. The list turned on without the bot keeps the bot's approval from counting anywhere.
- An author cannot approve a pull request of their own, as seen in source, where the host answers 422. So the bot's approval never counts on a pull request the bot opened.
- A review carries its user, `commit_id`, `stale`, `official` and `dismissed`, so the host says at which head an approval was given.
- No setting was found that keeps people who added commits from approving. (to confirm)

## Merge at an expected head

- `POST /repos/{owner}/{repo}/pulls/{index}/merge` takes `head_commit_id` and answers 409 when the head differs. An empty field means no check, so an adapter has to send it on every call.
- 409 also means a conflict or a rejected push, so the adapter has to read the head again before it says that the head moved. 405 is a refusal by policy.
- Three ways to merge do not fit: `merge_when_checks_succeed`, because the later merge does not carry the expected head, `force_merge`, and the manually merged mode.

## Threads, comments and markers

- `GET /repos/{owner}/{repo}/issues/{index}/timeline` gives label entries with the user, the label and the time, so `label_history` is met. Seen in source, the body `1` means that the label was added and an empty body that it was removed.
- A review comment names who resolved its thread in the field `resolver`, so `thread_resolver` is met.
- Scoped labels with the exclusive option allow one label of each scope. ([user documentation](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user))

## Active markup

- Closing and reopening keywords before an issue reference act when the pull request merges. An administrator of the instance can change both lists (`CLOSE_KEYWORDS`, `REOPEN_KEYWORDS`). ([configuration](https://forgejo.org/docs/latest/admin/config-cheat-sheet/))
- The title prefixes `WIP:` and `[WIP]` make a draft, which cannot be merged. An administrator can change that list. ([configuration](https://forgejo.org/docs/latest/admin/config-cheat-sheet/))
- Strings such as `[skip ci]` in a commit message or a pull request title make the CI skip a run (`SKIP_WORKFLOW_STRINGS`). ([configuration](https://forgejo.org/docs/latest/admin/config-cheat-sheet/))
- Mentions of users and teams notify them.
- A commit or merge that closes an issue can also record spent time, written as `@1h10m` after the issue's number.
- No command that the host runs from a line of text was found, and suggestion blocks were not checked. (to confirm)

## Webhooks

- `X-Forgejo-Signature` holds a hash-based message authentication code (HMAC) with SHA-256 over the body, written in hex. The headers Gitea sends are there too. ([webhooks](https://forgejo.org/docs/latest/user/repository/webhooks/))
- Neither a time nor a delivery id is signed, so no replay window applies.
- With no secret set, the signature headers are still sent, but empty. A delivery with an empty signature has to be refused.
- A webhook can also send a fixed `Authorization` header, which signs nothing and so counts as no authentication. ([webhooks](https://forgejo.org/docs/latest/user/repository/webhooks/))
- For `webhookHealth` the API shows whether a webhook is active, not how its last delivery went. No rule that turns a failing webhook off was found. (to confirm)

## Starting and reading a run

- `POST /repos/{owner}/{repo}/actions/workflows/{file}/dispatches` with `return_run_info` true answers 201 with the run's `id`, its `run_number` and the names of its jobs, from 15.0.13 on. `run_reference` is therefore met. ([source: workflows](https://codeberg.org/forgejo/forgejo/src/tag/v17.0.3/services/actions/workflows.go))
- The call needs write on the Actions unit only.
- A short name in `ref` finds a tag before a branch, so the call should always send `refs/heads/...`.
- Seen in source, `ref` also takes a bare commit. What such a run then reports as the kind of its ref is open. (to confirm)
- A run can be read from 15, its jobs, logs and artifacts from 16, and one job with its steps from 17. 15 has no call for jobs or logs.
- A job shows its attempt number and an opaque handle, and no runner.
- `FORGEJO_RUN_ID` with `FORGEJO_JOB` looks like the idempotency key, because a second execution raises only the attempt number. ([workflow reference](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/reference.md)) (to confirm)
- Anyone with write on the Actions unit can execute a job again. The run keeps its id, the job keeps its id, and the log call answers with the newest attempt unless the call names one.
- An artifact belongs to the run, and another job of the same run can replace one with the same name. The core has to take it by its id and refuse a second one of the same name.

## Proof of a run

- **Kind:** `signed` (to confirm). The token names the run but no job, and the workflow file can give such a token to one job alone.
- **How:** a job with `enable-openid-connect: true` can ask for a token signed with RS256, and it chooses the audience in the request, so the audience can be plow. The key on a job wins over the same key on the workflow. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- **How:** `run_id` must be the id the start call returned, `run_attempt` must be 1, and `repository_id` the attempts or trusted repository. `event_name` must be `workflow_dispatch` and `actor_id` the launcher. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- **How:** `sha` is the run's commit, and the workflow file is read at that commit when the run starts. It must be the commit the hardening check passed at. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- **How:** the job is shown because, under the workflow file at that commit, only the job the CI package names has the key. The hardening check has to prove it, a key on the workflow itself included. ([workflow reference](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/reference.md))
- **Confirm first:** that a second execution of one job, and not only of the whole run, raises `run_attempt` in the token. (to confirm)
- **Confirm first:** that no other job of the run can get a token at all, also through the runtime token every job has. (to confirm)
- **Confirm first:** that `sha` in the token of a started run is always the commit its workflow file was read at. (to confirm)
- The issuer is the instance's address with `/api/actions`, and a token is valid for 1 hour by default. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- `ref_protected` must not be used. In 17.0.3 the source always sends false, although the documentation says that it reflects branch protection. ([issue on file](https://codeberg.org/forgejo/forgejo/issues/13759))
- A run of a pull request from a fork cannot get a token. ([workflow reference](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/reference.md))
- `read_back` through the job log looks possible from 16 on, if `signed` cannot be confirmed. Seen in source, the API serves the log of a job that still runs. ([source: job logs](https://codeberg.org/forgejo/forgejo/src/tag/v17.0.3/services/actions/job_logs.go)) (to confirm)
- Seen in source, only the runner a job was given to can add lines to its log, and it can only append. ([source: runner calls](https://codeberg.org/forgejo/forgejo/src/tag/v17.0.3/routers/api/actions/runner/runner.go)) (to confirm)
- The runner sends new log lines about every second by default. The log starts with the runner's own text, so the key line has to be found by its fixed form and the start value. ([runner configuration](https://code.forgejo.org/forgejo/runner/src/branch/main/internal/pkg/config/config.example.yaml))

## Credentials the CI puts into a job

- An automatic token is in the environment of every step. It can write to the repository and merge its pull requests, and it ends with the workflow. ([basic concepts](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/basic-concepts.md))
- The workflow file has no key that narrows this token. The host lets nobody switch a right of it off, so each right belongs on the manifest's list. ([workflow reference](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/reference.md))
- The repository's own rules can refuse what the token tries: a branch rule `**` with push off and no unprotected file pattern, a merge list of people, and a tag rule `*` with nobody allowed. Seen in source, a push by the token passes through the branch rules, but the whole set needs a live test. (to confirm)
- For a pull request from a fork the token can only read, and it reaches no other private repository. ([basic concepts](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/basic-concepts.md))
- A job also gets a runtime token for artifacts and the cache.
- `ACTIONS_ID_TOKEN_REQUEST_TOKEN` is in the environment of a job that may ask for a signed token, so it counts as a credential the CI puts into the job. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- A secret or a variable reaches a job only where the workflow file names it. No secret can be bound to one job or one environment.

## Pinning the CI definition

- The workflow file is read from the run's commit when the run starts, so `commit_sha` of the run is the commit of the top-level CI definition.
- A remote action and a reusable workflow are fetched by their ref, so each needs a full commit SHA. The documentation recommends that too. ([workflow reference](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/reference.md))
- A short name in `uses:` is completed by an administrator's setting (`DEFAULT_ACTIONS_URL`), which no commit pins. Only a full address is safe. ([configuration](https://forgejo.org/docs/latest/admin/config-cheat-sheet/))
- A runner registered for the owner or for the whole instance can take a job by its label. The API lists every runner a repository can see (the parameter `visible`), which is how the check can prove a pool. ([Actions administration](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/admin/actions))
- An ephemeral runner takes at most one job, and the server enforces it, which suits both pools. ([runner security](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/admin/actions/security.md))

## Protected CI paths

- Workflow files are read from `.forgejo/workflows`, `.gitea/workflows` or `.github/workflows`, and the first folder that exists is used. The three are fixed in source, and all of them have to be on the list. ([source: workflows](https://codeberg.org/forgejo/forgejo/src/tag/v17.0.3/modules/actions/workflows.go))
- A local action or a script that a workflow calls can be anywhere in the repository. The adapter has to find each one in the workflow files.

## Accounts and the bot token

- In 17.0.3 the API shows no account type, so `readActor` cannot answer from the host. The kind has to come from a list by stable id in the config's company layer.
- An access token has scopes and no expiry. Creating or deleting one needs the account's password or a reverse proxy sign-in, so whatever does that is not the bot-applier.
- An access token can be limited to named repositories. In 17 a site administrator can also create a token for a user through the API.
- From 16 on an authorized integration takes a short-lived token from an outside issuer as a user, with scopes and repositories, for the API and for git. That fits the bot token best, because no static secret exists. ([authorized integrations](https://forgejo.org/docs/latest/user/api/authorized-integrations/))
- It is open whether a deleted access token stops working at once. (to confirm)

## Known gaps

- No claim of the token names the job, the runner or the commit of the workflow file, so the proof leans on the workflow file and on the hardening check. ([token claims](https://forgejo.org/docs/latest/user/actions/security-openid-connect/))
- The automatic token has write permission in every step, and nothing in the workflow file narrows it. ([basic concepts](https://codeberg.org/forgejo/docs/src/branch/v17.0/docs/user/actions/basic-concepts.md))
- The API shows no account type, and a job's record names no runner.
- 15 has no call for jobs, logs or artifacts, so it can serve the code host port at most.
