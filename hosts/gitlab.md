# GitLab with GitLab CI/CD

GitLab is a code host, a continuous integration (CI) system and a tracker in one product. One
instance could answer all three ports and event intake, each through a credential of its own. What
this note is for, and how to read it, is in the [README](README.md).

## Versions and plans

- ID tokens carry the `job_project_*` claims from GitLab 18.4 on, so 18.4 is the lowest version that can give a run proof. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- Signing tokens for webhooks came in 19.0 behind a flag and are generally available from 19.1. Below 19.1 the capability `delivery_auth` is missing, and the sweep works alone. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- Service accounts are on the Free plan from 18.11, and in 18.10 behind a flag. An older instance on Free has no machine account that can start a run, so no attempt and no step run can start there. ([service accounts](https://docs.gitlab.com/user/profile/service_accounts/))
- Free allows up to 100 service accounts, for each top-level group on GitLab.com and for the whole instance on Self-Managed. Premium and Ultimate have no limit. ([service accounts](https://docs.gitlab.com/user/profile/service_accounts/))
- Approval rules, merge trains and the exclusivity of scoped labels are Premium features. External status checks are an Ultimate feature.
- Security policies, which can add jobs to a pipeline, are an Ultimate feature. ([security policies](https://docs.gitlab.com/user/application_security/policies/))
- `approvals_enforced` and `merge_at_head` depend on the plan and on project settings, so a list of versions does not settle them and each project needs its own check. A project whose plan cannot be read has to count as one on Free.
- It is open whether the Free plan can limit a group CI/CD variable by environment scope, which the hardening check of a trusted repository would rely on. ([CI/CD variables](https://docs.gitlab.com/ci/variables/)) (to confirm)

## Repositories and ids

- A repository is a project, which also holds its CI and its issues. A namespace is a group, nested groups included, and the API calls its id `namespace_id`.
- A pull request is a merge request, numbered by its `iid`. A CI run is a pipeline, a CI job is a job with a `job_id`, and a CI package would be a CI/CD component.
- Project, group, `iid` and job ids are integers, which a reference carries as strings. A group's path changes on a rename, so a team is matched by the group's id.
- The default `sub` claim is built from the project's path and breaks on a rename. The setting `ci_id_token_sub_claim_components` can change it, but neither `sub` nor `project_path` can fill an id. ([cloud services](https://docs.gitlab.com/ci/cloud_services/))
- In a merge request pipeline `project_id` is the source project, while `job_project_id` is the project that runs the job. The CI project of a token is therefore `job_project_id`. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))

## Permission levels

- Developer fits `write`, Maintainer fits `maintain` and Owner fits `admin`. No role fits `triage`.
- Every role from Reporter up to below Developer fits `read`. Minimal Access, Guest, Planner and no membership fit `none`, because on a private project a Guest cannot read the code.
- From 18.7 a Planner can view the content of a private repository. `none` still errs low for that role. ([permissions](https://docs.gitlab.com/user/permissions/))
- A Security Manager role, in beta in 18.11, sits between Reporter and Developer. It cannot push, so it fits `read`, but it can approve merge requests. ([permissions](https://docs.gitlab.com/user/permissions/))
- A role can be inherited through membership of a group, and an inherited role counts like a direct one.

## Protected branches and tags

- A protected branch can still take pushes from Developers. It is a protected branch in plow's sense only when Developers cannot push, no user, group or deploy key is granted push on its own, and force-push is off.
- A tag is protected in that sense only while a protected-tag rule covers it and lets no role, user, group or deploy key below Maintainer create it.
- The push entries of a rule name the role, the account or the key they let in, so a refusal can say who may push. An entry whose `group_id` or `deploy_key_id` is null, because the reader may not see that group or key, is still a granted push right. ([protected branches API](https://docs.gitlab.com/api/protected_branches/))
- The list of protected branches gives a wildcard rule as its pattern, not as the branches it covers. The adapter has to match the names itself. ([protected branches API](https://docs.gitlab.com/api/protected_branches/))
- A wildcard rule, or an exact-name rule whose branch does not exist, lets an account that may push or merge create a new branch the rule covers. An exact-name rule for a branch that exists lets nobody create one.
- An account may merge to a protected branch only when the rule's allowed-to-merge list names its role, the account or one of its groups.
- It is open which roles may read the protected branch rules and the project's approval settings, because the API pages name none. ([protected branches API](https://docs.gitlab.com/api/protected_branches/)) (to confirm)

## Pull requests and approvals

- The create and update calls take no draft field, so a draft is the title prefix `Draft:` and removing the prefix marks it ready. Anyone with write permission can remove it, so a draft is a signal only. ([merge requests API](https://docs.gitlab.com/api/merge_requests/))
- On Free, approvals do not block a merge, so `approvals_enforced` is missing there.
- On Premium and Ultimate, approval rules and the settings that exclude the author's and the committers' approvals make up the approval policy. By default the author's approval is blocked, committers may approve, and approvals are removed when commits are added. ([approval settings](https://docs.gitlab.com/user/project/merge_requests/approvals/settings/))
- By default a merge request's author can override the project's approval rules on it. The host enforces the policy only with "Prevent editing approval rules in merge requests" on (`disable_overriding_approvers_per_merge_request`). ([approval settings](https://docs.gitlab.com/user/project/merge_requests/approvals/settings/))
- `approval_state` gives the rules that apply to one merge request, needs Premium or Ultimate, and lists only approvers who match a rule. `/approvals` works on every plan and lists everyone who approved, so plow's own floor of approvals needs that one. ([approvals API](https://docs.gitlab.com/api/merge_request_approvals/))
- Both carry each approver's user id, so no approval has to be read from a note or an event. An approval is at the current head only while the setting `reset_approvals_on_push` is on, and is otherwise at an unknown head.
- For `botPosture`: the bot is an eligible approver when any approval rule lets it in, a rule open to all eligible users and a code owner rule included. An account with Maintainer or above can change the approval policy.
- The endpoints that approve, unapprove or change approval rules are separate calls, so a write surface can leave them all out.
- The commits revert API writes a commit without git, so it does not fit a host where every commit arrives through `push`. A git revert on a new branch, pushed and then opened as a merge request, gives the same result.
- Developers can set commit statuses, so a status is never evidence.

## Merge at an expected head

- `PUT /projects/:id/merge_requests/:iid/merge` takes `sha`, which must match the head of the source branch. When the head moved, GitLab answers 409, and nothing is merged. ([merge requests API](https://docs.gitlab.com/api/merge_requests/))
- `sha` is optional, so an adapter has to send it on every call. A group or an instance can require it on every merge call. ([merge requests API](https://docs.gitlab.com/api/merge_requests/))
- 405 says that the merge request cannot be merged and 422 that the merge failed. Both are a refusal by policy, not a moved head. ([merge requests API](https://docs.gitlab.com/api/merge_requests/))
- `auto_merge`, which replaces `merge_when_pipeline_succeeds` (deprecated in 17.11), makes GitLab merge later. An adapter that needs the answer at once never sends it. ([merge requests API](https://docs.gitlab.com/api/merge_requests/))
- By default a direct merge skips the merge train. Where merge train enforcement is on, behind a flag in 19.2 and generally available in 19.3, a direct merge is refused with 405. ([merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/))
- It is undocumented whether `sha` still guards a merge that `auto_merge` puts on a train. Until it is known, `merge_at_head` is missing on a project with merge trains on, or whose merge train setting cannot be read. ([merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/)) (to confirm)
- It is open which field gives the base branch's head before a merge, which `readMergeRecord` needs. (to confirm)

## Threads, comments and markers

- Threads are resolvable discussions, and `resolved_by` names who resolved one. A note's edit data shows whether its text was changed.
- A marker can be a label. `resource_label_events` says who set or removed each label and when, so `label_history` is met.
- Scoped labels are exclusive only on Premium and Ultimate, so plow's core keeps each kind of marker exclusive itself on every plan.
- The marker `needs-human` would be the scoped label `plow::needs-human`. Every other kind has to stay outside the `plow::` scope, because on Premium and Ultimate a second `plow::` label removes that one.

## Active markup

- Quick actions are lines that start with `/`. GitLab runs them when a description is saved, for merge requests and issues alike, and in notes, also in text that comes through its API.
- The list also holds closing patterns, suggestion blocks, `@` mentions with `@all` among them, and commit trailers.
- The title prefix `Draft:` changes a merge request's state.

## Webhooks

- A signed delivery carries `webhook-signature: v1,<base64>`, a hash-based message authentication code (HMAC) with SHA-256 over `{id}.{timestamp}.{body}`, beside the headers `webhook-id` and `webhook-timestamp`. The timestamp is signed, so a replay window applies. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- The signature header can hold several `v1,` entries parted by spaces, and a delivery is valid when any one verifies.
- `webhook-id` and `webhook-timestamp` are sent on unsigned deliveries too, so their presence proves nothing. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- `X-Gitlab-Token` is a shared secret sent as plain text, so it counts as no authentication, alone or beside a valid signature. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- `webhook-id` has the same value as `Idempotency-Key`, which stays the same across retries, so it can be the delivery id. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- The signing token is a 32-byte key in the form `whsec_<base64>`. The API never returns it and shows only `signing_token_present`. ([project webhooks API](https://docs.gitlab.com/api/project_webhooks/))
- `object_kind` gives the event. A `merge_request` event with the action `merge` is `pull_request_merged`, one whose `changes` holds `labels` is `marker_changed`, and any other is `pull_request_updated`.
- A `note` event is `comment_created`, and a `pipeline` event with the status `failed` is `ci_run_failed`. Every other `pipeline` event and every other `object_kind`, `issue` included, maps to none, so a marker set on an issue reaches the core only through the sweep.
- GitLab turns a webhook off for a time after 4 failures in a row, from one minute up to 24 hours, and for good after 40. ([webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/))
- Reading a project's webhooks needs the Maintainer or Owner role. `webhookHealth` is `unknown` unless the config names an identity that may read them. ([project webhooks API](https://docs.gitlab.com/api/project_webhooks/))

## Starting and reading a run

- `POST /projects/:id/pipeline` starts a run, and its answer carries the pipeline's `id` and `sha`. `ref` is a branch or a tag and never a commit, so the core has to read the commit back. ([pipelines API](https://docs.gitlab.com/api/pipelines/))
- A run started this way has `pipeline_source` `api`, and its `user_id` is the account that made the call.
- GitLab runs a pipeline on a protected branch, through the API too, only for an account that may merge or push to that branch.
- Pipeline trigger tokens act with their owner's permissions and set the source to `trigger`, so they do not fit a launcher identity.
- Project settings can refuse pipeline variables to an account. The lowest role that may set them is Maintainer by default on Self-Managed and Dedicated, and nobody for new projects in new namespaces on GitLab.com. ([CI/CD variables](https://docs.gitlab.com/ci/variables/))
- Pipeline inputs are the other way to pass an attempt's id. They are generally available in the pipelines API from 18.1, with at most 20 for each pipeline by default. ([pipelines API](https://docs.gitlab.com/api/pipelines/))
- It is open whether the limit on pipeline variables leaves pipeline inputs untouched. ([CI/CD inputs](https://docs.gitlab.com/ci/inputs/)) (to confirm)
- `GET /projects/:id/pipelines/:pipeline_id/jobs` lists a run's jobs. Retried jobs show only with `include_retried=true`, so that flag is how the core sees a second execution. ([jobs API](https://docs.gitlab.com/api/jobs/))
- Artifacts come from the job artifacts API and logs from the job trace API, both by job, so `run_artifact` is met. ([jobs API](https://docs.gitlab.com/api/jobs/))
- `CI_PIPELINE_ID` with `CI_JOB_NAME` can be the idempotency key, because a retried job keeps both. For the same reason `rerun` has to start a new pipeline and never retry one.
- A scheduled pipeline runs as the schedule's owner, whose id is then the token's `user_id`. A schedule a person runs by hand carries that person's `user_id`, so the two can be told apart.
- A job whose log passes the instance's limit, 100 MB by default, fails. The runner has a limit of its own, `output_limit`, 4 MB by default. ([job logs administration](https://docs.gitlab.com/administration/cicd/job_logs/))
- GitLab's documentation says that masking a variable is no guaranteed protection, so logs still need plow's own scrub. ([CI/CD variables](https://docs.gitlab.com/ci/variables/))

## Proof of a run

- **Kind:** `signed`. The token names the project, the run, the job and the commit of the top-level CI definition. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- **How:** a job that declares `id_tokens`, with an audience of its choice, gets a token signed with RS256 in a variable when it starts. The audience can therefore be plow. ([`.gitlab-ci.yml` reference](https://docs.gitlab.com/ci/yaml/))
- **How:** `pipeline_id` must be the `id` the start call returned, and `job_project_id` the attempts or trusted project. `user_id` must be the launcher, `pipeline_source` `api` and `ref_type` `branch`. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- **How:** the token names the job by `job_id`, not by name, so the core reads the name of that job from the pipeline's job list. A retried job is a new job in the same pipeline, and a second one of the same name voids the run. ([jobs API](https://docs.gitlab.com/api/jobs/))
- **How:** `ci_config_sha`, with `ci_config_ref_uri`, gives the commit of the CI definition. It is null when the top-level definition lives in another project, and such a token proves no commit. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- **Confirm first:** what `ci_config_sha` holds in a pipeline whose CI a security policy replaced. (to confirm)
- **Confirm first:** the address of the key set on a self-managed instance, which its discovery document at `/.well-known/openid-configuration` should name. ([OpenID Connect provider](https://docs.gitlab.com/integration/openid_connect_provider/)) (to confirm)
- **Confirm first:** whose `user_id` the token of a retried job carries, the launcher's or that of the person who retried it. (to confirm)
- The issuer is the instance itself. The key set of GitLab.com is `https://gitlab.com/oauth/discovery/keys`. ([cloud services](https://docs.gitlab.com/ci/cloud_services/))
- A token whose `project_id` differs from its `job_project_id` comes from a fork. From 19.5 the claim `source_project_id` says the same more clearly. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- A pipeline that a job starts with its job token through the trigger API has another `pipeline_id` and the source `pipeline`. It can never pass as the run the core started.
- `ref_protected` says only that a protected-branch rule covers the ref, not who may push to it. The proof of that comes from `protectedHead`.
- `runner_id` names the runner that took the job. `runner_environment` is the same for every runner of a self-managed instance, so it proves nothing. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- From 18.9 a token carries `job_source`, and it carries `job_config` (`sha`, `url`) only when a security policy added the job. A token with `job_config` is therefore not one of the jobs the CI package names. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- A token lives until the job's timeout, or 5 minutes when no timeout is set. The documentation shows no way to ask for another audience while the job runs. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- For a driver's call the token names the project, the run, the ref, its kind and a fork. A team's project whose CI definition lives elsewhere loses only the commit, which such a call does not need. ([ID token claims](https://docs.gitlab.com/ci/secrets/id_token_authentication/))
- `read_back` through the job log looks possible too, but it would be slow: the runner sends the log every 60 seconds by default, and every 3 seconds once somebody has it open. Both values can be set from 19.5, and from runner 18.7 each log line starts with a timestamp. ([job logs administration](https://docs.gitlab.com/administration/cicd/job_logs/))
- The trace endpoint's page does not say that it answers for a running job, while `glab ci trace` is documented as following one. Artifacts come after the script, so they cannot carry a key. ([`glab ci trace`](https://docs.gitlab.com/cli/ci/trace/)) (to confirm)

## Credentials the CI puts into a job

- Every job gets `CI_JOB_TOKEN`, which acts with the permissions of the user who caused the job to run and works only while the job runs. ([job token](https://docs.gitlab.com/ci/jobs/ci_job_token/))
- No project setting turns off the job token's rights in its own project on the Releases API, which creates tags, and on the Deployments, Environments and Badges APIs. The job token can also start a pipeline through the trigger API. ([job token](https://docs.gitlab.com/ci/jobs/ci_job_token/))
- With "Allow Git push requests to the repository" (`ci_push_repository_for_job_token_allowed`) a job token pushes as the user who started its job, and that push starts no pipeline. The setting is off by default. ([job token](https://docs.gitlab.com/ci/jobs/ci_job_token/))
- The rest of what can be switched off: a token in the Git remote URLs, the project's registry and packages, and the other projects in the job token allowlist.
- Besides `CI_JOB_TOKEN`, other variables GitLab sets in a job give a right in GitLab, so each of them has to be gone before untrusted code runs. The runner can fetch and upload the job's artifacts itself, outside the environment the code runs in.
- A job's ID token is also a variable in its environment. It gives a right in plow, so it has to go before the first dependency is installed. ([`.gitlab-ci.yml` reference](https://docs.gitlab.com/ci/yaml/))
- From 19.7, and in 19.6 behind a flag, a job whose `id_tokens` entry has `target_audience` can exchange its ID token at `$CI_SERVER_URL/api/v4/token_exchange` for another credential. The hardening check should allow no such entry. ([`.gitlab-ci.yml` reference](https://docs.gitlab.com/ci/yaml/))
- A project's secure files can be downloaded with a job's job token, so a trusted project should hold none.
- A CI/CD variable of the project, or of any group above it, reaches every job its environment scope does not exclude. The scope is what keeps one from the job that runs a patch's tests.
- A protected, masked variable reaches every pipeline of a branch that a protected-branch rule covers, by name or by wildcard, and of a tag that a protected-tag rule covers, and no other pipeline. That is where a team's machine token fits. ([CI/CD variables](https://docs.gitlab.com/ci/variables/))
- From 18.1 a project can let merge request pipelines read protected variables, only when both branches are protected and in the same project and the user may push or merge to the target. An agent branch that no rule covers stays outside. ([merge request pipelines](https://docs.gitlab.com/ci/pipelines/merge_request_pipelines/))
- A run of an agent's commit can read such a variable while a protected-branch rule covers the agent branch. It can also while an account below Maintainer can push to or create a branch such a rule covers, or create a tag a protected-tag rule covers.
- A Developer's right to merge to a protected branch that already exists opens no such way. A merge is a person's reviewed act, and it creates no new branch.

## Pinning the CI definition

- `ci_config_sha` is the commit of the top-level CI definition only. It says nothing about what that file includes, so the hardening check has to read every include.
- An `include:` of another project and a CI/CD component can each be taken at a full commit SHA. A branch, a tag or `~latest` can move.
- GitLab fetches an `include:remote` when it creates a pipeline, and no commit pins it. From 17.9 `include:integrity` pins one by its SHA-256 hash, and a mismatch fails the pipeline. ([`.gitlab-ci.yml` reference](https://docs.gitlab.com/ci/yaml/))
- Pipeline execution policies, an Ultimate feature, add jobs to a project's pipeline or replace its CI configuration, on every branch and for every pipeline source. They come from a policy project, so no commit of this repository pins them. ([pipeline execution policies](https://docs.gitlab.com/user/application_security/policies/pipeline_execution_policies/))
- It is open how an adapter can read, through an API, whether a project or a group above it has a security policy project linked. ([security policies](https://docs.gitlab.com/user/application_security/policies/)) (to confirm)
- Policy variables and pipeline variables rank above the variables in the CI definition, and a schedule or a trigger can set them too. A job that calls plow can take the core's address from none of these, and not from a pipeline input either. ([CI/CD variables](https://docs.gitlab.com/ci/variables/))
- A job can declare an `id_tokens` entry or inherit one, so the check has to read both to know which jobs can get a token plow accepts.
- A job's `tags:` decide which runners may take it. A tag that a runner outside the pool also carries opens the job to that runner.
- Jobs share a cache by its key. The job that runs a patch's tests must not save a key that a job calling plow restores.

## Protected CI paths

- The list starts with `.gitlab-ci.yml`, or the custom CI configuration path from the project's settings.
- It holds every local `include:` target. A target given by a wildcard or a CI/CD variable covers every path it can match, paths a patch adds included.
- It holds every file of the repository that is included by an `include: project` naming the repository itself, or by a top-level CI definition kept in another project. The sources of CI/CD components kept in the repository belong to it too.
- It holds the `.gitlab/` directory, and a CODEOWNERS file at the root, in `docs/` or in `.gitlab/`.
- Where an include cannot be resolved to path patterns, the list is not complete and the adapter gives none.

## Accounts and the bot token

- The bot users of access tokens and service accounts are both marked as bots, so `readActor` can answer from the host.
- A launcher fits a service account with the Developer role, in the project it starts pipelines in and nowhere else. On the branch runs start on it needs the right to merge, not to push.
- The trigger identity fits a service account with the Developer role in the target project, allowed to merge and not to push on the default branch.
- An account can own a schedule on a protected branch only with at least the Developer role and the right to merge there. The sweep's schedule therefore fits a service account of its own.
- GitLab shows a project's job token settings only to Maintainers and Owners, and a group's CI/CD variables only to an Owner of the group. A token that can only read the API limits what the account can do with such a role. ([job token scope API](https://docs.gitlab.com/api/project_job_token_scopes/))
- An access token's expiry is a date that takes effect at 00:00 UTC, so the nearest date is only a backstop. ([service accounts](https://docs.gitlab.com/user/profile/service_accounts/))
- The rotation API gives a new token and revokes the old one at once, so a bot token can end with its batch. A project access token can rotate itself with the `api` or the `self_rotate` scope. ([project access tokens API](https://docs.gitlab.com/api/project_access_tokens/))
- Rotating a token that is already revoked revokes every active token of its family. After an unclear answer the rotation must not be repeated with the old token. ([project access tokens API](https://docs.gitlab.com/api/project_access_tokens/))
- On rotation `expires_at` defaults to one week where an expiry is required, so the call has to send the nearest date itself. ([project access tokens API](https://docs.gitlab.com/api/project_access_tokens/))

## Known gaps

- Security policies can change a run from outside the repository, and no API that shows one is known. ([security policies](https://docs.gitlab.com/user/application_security/policies/)) (to confirm)
- Some rights of the job token cannot be switched off. They have to be listed in the manifest, and the token has to be gone before untrusted code runs. ([job token](https://docs.gitlab.com/ci/jobs/ci_job_token/))
- `approvals_enforced` is missing on Free, and on Premium and Ultimate while authors may edit the approval rules, which is the default. ([approval settings](https://docs.gitlab.com/user/project/merge_requests/approvals/settings/))
- `merge_at_head` is missing on a project with merge trains on.
- The settings the hardening check reads are shown only to high roles, so the reader's account holds one while its credential can only read. ([job token scope API](https://docs.gitlab.com/api/project_job_token_scopes/))
