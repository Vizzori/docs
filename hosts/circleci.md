# CircleCI

CircleCI is a continuous integration (CI) system. It hosts no code and no issues, so it answers the
CI port only, beside a code host of another product. "Cloud" means circleci.com and "Server" means
the self-hosted product. What this note is for, and how to read it, is in the [README](README.md).

## Versions and plans

- Cloud works in front of GitHub, GitHub Enterprise Server, GitLab.com, self-managed GitLab, Bitbucket Cloud, Forgejo (beta) and Cursor Origin (beta). Server works only in front of GitHub. ([code host integrations](https://circleci.com/docs/guides/integration/version-control-system-integration-overview/))
- The same page names neither Azure Repos nor Bitbucket Data Center, so those two pairings are open. ([code host integrations](https://circleci.com/docs/guides/integration/version-control-system-integration-overview/)) (to confirm)
- API v3 is marked current and is on cloud only. Nine v1 and v1.1 calls that start runs and execute them again go away on 2027-02-01. ([API introduction](https://circleci.com/docs/api-intro/))
- Server lacks the newer start call, the call that reads one job by its id, and API v3. Its tokens have the V2 form, and the V3 form from 4.9.9 and 4.10.4.

## Repositories and ids

- A CI project is a project, a CI run is a pipeline, which API v3 calls a run, and a CI job is a job. A workflow is one execution inside the run.
- The organization, the project, the pipeline definition, the run, the workflow and the job each have a UUID. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- The project's id is CircleCI's own and not the code host's repository id. The config has to tie the two. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- With some code hosts (the GitHub App, GitHub Enterprise Server, Cursor Origin and Forgejo) the config file can live in another repository than the code that is checked out. ([pipeline values](https://circleci.com/docs/reference/variables/))

## Permission levels

- CircleCI has roles of its own for an organization and a project: admin, contributor and viewer. They say nothing about a repository, whose levels come from the code host's adapter. ([roles](https://circleci.com/docs/guides/permissions-authentication/roles-and-permissions-overview/))

## Protected branches and tags

- This does not apply: it comes from the code host's adapter.

## Pull requests and approvals

- This does not apply: it comes from the code host's adapter.

## Merge at an expected head

- This does not apply: the merge belongs to the code host's adapter. ([code host integrations](https://circleci.com/docs/guides/integration/version-control-system-integration-overview/))

## Threads, comments and markers

- This does not apply: it comes from the code host's adapter.

## Active markup

- No list of the words in a commit message that make CircleCI skip a run was read. (to confirm)

## Webhooks

- The header `circleci-signature` holds `v1=` and a hash-based message authentication code (HMAC) with SHA-256 over the raw body, so `delivery_auth` is met. The secret is optional, so a delivery from a webhook without one has to be refused. ([outbound webhooks](https://circleci.com/docs/guides/integration/outbound-webhooks/))
- A delivery can come more than once, and the payload's `id` is the delivery id. No signed time is documented, so no replay window applies. ([webhook reference](https://circleci.com/docs/reference/outbound-webhooks-reference/))
- The events are `workflow-completed` and `job-completed`. One that failed would be `ci_run_failed`. ([webhook reference](https://circleci.com/docs/reference/outbound-webhooks-reference/))

## Starting and reading a run

- The start call on cloud is `POST /api/v2/project/{provider}/{organization}/{project}/pipeline/run`. It takes `definition_id`, a branch or a tag for the config and for the checkout, and at most 100 parameters with values up to 512 characters. ([API description](https://circleci.com/api/v2/openapi.json))
- 201 gives the run's id, so `run_reference` is met, and 200 means that no run was created. In API v3 the call is `POST /api/v3/runs`. ([API description](https://circleci.com/api/v2/openapi.json))
- The call takes no commit, so the core has to read back which commit the config came from. ([API description](https://circleci.com/api/v2/openapi.json))
- The definition's id fixes which config file runs. Whoever starts the run picks only the branch or the tag it is read from. ([API description](https://circleci.com/api/v2/openapi.json))
- On Server the start call is `POST /project/{slug}/pipeline`, and artifacts are read by the job's number.
- The start call works for repositories of GitHub, GitHub Enterprise Server, Bitbucket Cloud, Forgejo and Cursor Origin, and not for those of GitLab. `run_reference` is missing there, and no attempt and no step run can start. ([code host integrations](https://circleci.com/docs/guides/integration/version-control-system-integration-overview/))
- `GET /pipeline/{id}/workflow` and then `GET /workflow/{id}/job` list the jobs of a run. ([API description](https://circleci.com/api/v2/openapi.json))
- Executing a run again makes a new workflow under the same run id. The first execution is the run's first workflow.
- Artifacts are listed for each job, so `run_artifact` is met. They are kept for a limited time, so the core should fetch one as soon as the run ends. ([artifacts](https://circleci.com/docs/guides/optimize/artifacts/))
- `CIRCLE_PIPELINE_ID` with `CIRCLE_JOB` can be the idempotency key. `CIRCLE_WORKFLOW_ID` cannot, because it changes when the run is executed again.
- A scheduled run may act as CircleCI's own system actor, which is no account of the code host. Where the host names its own schedule as the starter, the sweep can go by that.

## Proof of a run

- **Kind:** `signed`. The token names the project, the run, the workflow and the job, and the API gives the job's name and the commit. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- **How:** a job runs `circleci run oidc get --v3 --aud <audience>`, so the audience can be plow. The audience is the only claim a job can choose. ([custom claims](https://circleci.com/docs/guides/permissions-authentication/oidc-tokens-with-custom-claims/))
- **How:** in a V3 token `run-id` must be the id the start call returned, and `project-id` the attempts or trusted project. In V1 and V2 tokens the run is `pipeline-id`, which in V3 names the pipeline definition. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- **How:** `job-id` names the job by id, so the core reads `GET /api/v2/jobs/{job-id}`. Its name must be the one the CI package names, its `pipeline_id` the started run, and its status `running`. ([API description](https://circleci.com/api/v2/openapi.json))
- **How:** `workflow-id` must be the run's first workflow, and `ssh-rerun` must be false. Executing a job again with SSH gives a person a shell in it, and SSH can stay on for such a job even when the project turns it off. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- **How:** the token names the config only by its ref, so the commit comes from the API. `GET /api/v2/pipeline/{id}` gives `vcs.revision`, and `GET /api/v2/pipeline/{id}/config` gives the source and the compiled config with its orbs expanded. ([API description](https://circleci.com/api/v2/openapi.json))
- **Confirm first:** that `GET /api/v2/pipeline/{id}/values` returns `pipeline.config.sha`, the commit the config file came from. Without it the commit is known only where the config and the code are in one repository. ([pipeline values](https://circleci.com/docs/reference/variables/)) (to confirm)
- **Confirm first:** how the core reads a job's name by its id on Server, which has no such call. (to confirm)
- The token is signed with RS256 and lives one hour. The issuer is `https://oidc.circleci.com/org/<organization id>`, and its keys are at that address with `/.well-known/jwks-pub.json`. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- The claim names start with `oidc.circleci.com/`, and the list also holds `org-id`, `config-ref`, `config-source` and `checkout-ref`. No claim holds a commit or the job's name. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- `sub` holds the id of the user who started the run, and no claim for the kind of event that started it was seen. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/)) (to confirm)
- The documentation describes no switch that keeps the token from one job. plow therefore tells the jobs apart by `job-id`, and never by a job having no token. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/)) (to confirm)
- For a driver's call the token names the project, the run and `checkout-ref`. A build of a fork gets a token only while "Pass secrets to builds from forked pull requests" is on, so that setting has to be off. ([token claims](https://circleci.com/docs/guides/permissions-authentication/openid-connect-tokens/))
- It is open whether `checkout-ref` always says if it is a branch or a tag. Until it is known, a ref of an unclear kind counts as no branch. (to confirm)
- `read_back` would work too: a job can store an artifact, and CircleCI's help page says that the API serves it before the job has ended. ([artifacts of a running job](https://support.circleci.com/hc/en-us/articles/360045457592))
- API v3 also gives the output of one step (`GET /api/v3/jobs/{id}/stdout`). It is open whether it does so for a job that still runs. ([jobs API v3](https://circleci.com/docs/api/v3/jobs.md)) (to confirm)

## Credentials the CI puts into a job

- The credential of a checkout depends on the code host: none over SSH for the GitHub App, GitHub Enterprise Server, Forgejo and Cursor Origin, a read-only deploy key for GitHub OAuth and Bitbucket Cloud, and an SSH key for GitLab. ([SSH keys](https://circleci.com/docs/guides/integration/add-ssh-key/))
- A signed token is in the environment of every job, as `CIRCLE_OIDC_TOKEN`, `CIRCLE_OIDC_TOKEN_V2` and `CIRCLE_OIDC_TOKEN_V3`. All three have to be gone before untrusted code runs. ([dynamic configuration](https://circleci.com/docs/guides/orchestrate/dynamic-config/))
- It is open what a job needs to ask for a token with another audience, and so what has to be out of reach of untrusted code besides the three variables. (to confirm)
- A setup job also gets `CIRCLE_CONTINUATION_KEY`, which can replace the rest of the run's config. ([dynamic configuration](https://circleci.com/docs/guides/orchestrate/dynamic-config/))
- Any member of the organization can create a context, which holds secrets, and restrictions on contexts are not available to Bitbucket organizations. The hardening check has to show that no context reaches a job that runs untrusted code. ([contexts](https://circleci.com/docs/guides/security/contexts/))

## Pinning the CI definition

- An orb version from the registry is fixed when it is named as `x.y.z`. An orb named by a URL can change. ([orbs](https://circleci.com/docs/orbs/use/orb-intro/))
- A setup workflow continues with a config made while the run goes on, so no commit pins it. The project's settings must allow none (`setup_workflows`). ([dynamic configuration](https://circleci.com/docs/guides/orchestrate/dynamic-config/))
- Executing a job again with SSH has to be off (`disable_ssh`). API v2 shows both settings. ([API description](https://circleci.com/api/v2/openapi.json))
- The organization setting "Allow triggering pipelines with unversioned config" has to be off too. No call that reads it was found, and a setting the adapter cannot read counts as failed. ([unversioned config](https://circleci.com/changelog/ability-to-test-run-pipelines-with-local-config-files-via-the-circleci-cli)) (to confirm)

## Protected CI paths

- The default folder is `.circleci/`. A pipeline definition can name another file and another repository, shown as `pipeline.config.file_path` and `pipeline.config.repository`. ([pipeline values](https://circleci.com/docs/reference/variables/))

## Accounts and the bot token

- API v2 takes personal tokens only. Such a token has the level read, write or admin, never more than its owner's rights, and expires within one year. ([API tokens](https://circleci.com/docs/guides/toolkit/managing-api-tokens/))
- No service account was found in the documentation, so each launcher, the trigger identity and the reader of the settings needs a machine user of its own. ([API tokens](https://circleci.com/docs/guides/toolkit/managing-api-tokens/)) (to confirm)
- The bot token does not apply: it belongs to the code host's adapter.

## Known gaps

- A run cannot be started for a repository of GitLab. ([code host integrations](https://circleci.com/docs/guides/integration/version-control-system-integration-overview/))
- A launcher is a full user account, and its rights come from its roles in the organization and at the code host. ([API tokens](https://circleci.com/docs/guides/toolkit/managing-api-tokens/))
- No call that reads the setting for unversioned config was found, so the hardening check would fail until one is. (to confirm)
- It is open which rights the account that reads the settings needs. (to confirm)
