# Jenkins

Jenkins is a self-hosted continuous integration (CI) system. It hosts no code and no issues, so it
answers the CI port only, beside a code host of another product. What it can do depends on the
plugins of the installation, and a fact about a plugin names it. What this note is for, and how to
read it, is in the [README](README.md).

## Versions and plans

- On 2026-12-14 the current long-term support line was 2.580.3. ([LTS changelog](https://www.jenkins.io/changelog-stable/))

## Repositories and ids

- A CI project is a job, a CI run is a build, and a CI package would be a shared library. A build has no jobs of its own, only stages, so one build counts as one CI job.
- A job is identified by its full name, a path that is unique in the controller, and a build by that name and a number. No stable id apart from the name was found in the core. ([source: Run](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/java/hudson/model/Run.java))
- A reference therefore has to carry the controller, the name and a fingerprint of the job's settings, and the manifest has to say so.
- It is open whether a plugin gives a job an id that survives a rename. (to confirm)

## Permission levels

- Rights are separate permissions on an item and not levels: Job/Read, Job/Build, Job/Cancel, Job/Configure and Run/Replay, where Job/Configure implies Run/Replay. They say nothing about a repository, whose levels come from the code host's adapter. ([permissions](https://www.jenkins.io/doc/book/security/access-control/permissions/))

## Protected branches and tags

- This does not apply: Jenkins protects no ref. The job's settings and the code host decide what a build may run. ([shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/))

## Pull requests and approvals

- This does not apply: it comes from the code host's adapter.

## Merge at an expected head

- This does not apply: the merge belongs to the code host's adapter.

## Threads, comments and markers

- This does not apply: it comes from the code host's adapter.

## Active markup

- A plugin can start or skip a build on words in a comment or a commit message. The list depends on the plugins installed, so the config has to name them. (to confirm)

## Webhooks

- No signed outgoing webhook was found in the core, so the adapter has no delivery to authenticate. A failed run is found through the statuses on the code host and the sweep. (to confirm)

## Starting and reading a run

- `POST /job/{name}/buildWithParameters` answers 201, with the address of a queue item in the `Location` header. The item later shows `executable`, with the build's number and address, or `cancelled`, so `run_reference` is met through the queue. ([remote access API](https://www.jenkins.io/doc/book/using/remote-access-api/))
- An item that left the queue can be read for 5 minutes only. An adapter that comes later has lost the start. ([source: Queue](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/java/hudson/model/Queue.java))
- A request equal to one that is already queued, parameters included, is folded into it, and the causes of both are added together. The start value makes each request of the core different from every other one. ([source: Queue](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/java/hudson/model/Queue.java))
- A build shows its causes. For a run the core started, the launcher has to be the only one.
- A request with an API token needs no crumb against cross-site request forgery. ([remote access API](https://www.jenkins.io/doc/book/using/remote-access-api/))
- The core retries no job. A replay makes a new build with a new number, so a build has one execution, and the caller of a step has to give the idempotency key itself.
- A build's result is SUCCESS, UNSTABLE, FAILURE, NOT_BUILT or ABORTED, with no reason in a fixed form. A timeout and an abort by hand look the same, so the reason is `unknown`. (to confirm)
- An archived artifact belongs to the build and not to a stage, so `run_artifact` is met. Stashed files live only inside the run. ([core steps](https://www.jenkins.io/doc/pipeline/steps/core/))
- It is open whether an archived artifact can be read while its build still runs. (to confirm)

## Proof of a run

- **Kind:** `read_back`. A build's log can be read in parts while the build runs. ([source: build API](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/model/Run/_api.jelly))
- **How:** the build's first step, which is the CI package's own, makes a key pair and prints one line with the public key and the start value. The core sent that value as a parameter of the start call.
- **How:** the core reads `GET /job/{name}/{number}/logText/progressiveText?start={offset}`, where `X-Text-Size` gives the next offset and `X-More-Data` says that the build still runs. It takes the first line of that form. ([source: build API](https://github.com/jenkinsci/jenkins/blob/master/core/src/main/resources/hudson/model/Run/_api.jelly))
- **How:** the line has to come before any checkout, because the Git plugin prints the commit message of the commit it checks out. A committer's own text could otherwise come first. ([source: Git plugin](https://github.com/jenkinsci/git-plugin/blob/master/src/main/java/hudson/plugins/git/GitSCM.java))
- **How:** output of a shell step is collected every 250 milliseconds at first and at most every 15 seconds later, so the line should arrive within seconds. ([durable task step plugin](https://github.com/jenkinsci/workflow-durable-task-step-plugin))
- **Confirm first:** that the commit a build ran, and every library it loaded with its version, can be read from the build. (to confirm)
- **Confirm first:** that nothing the team's own plugins or library hooks print can come before the key line. (to confirm)
- A build has one log and one artifact store for all its stages and agents. The proof has to be made before any untrusted code starts anywhere in the build, because that code can print a line of the same form.
- A log for each Pipeline node needs the plugin Pipeline: REST API. It is open whether that plugin serves the log of a node that still runs. ([Pipeline: REST API](https://plugins.jenkins.io/pipeline-rest-api/)) (to confirm)
- The plugin OpenID Connect Provider gives a signed token, issued by the controller, with the job's URL as `sub` and the build's number. The URL is a path, which can fill no id, and the token names no stage and no commit by default, so it does not give `signed`. ([OpenID Connect Provider](https://plugins.jenkins.io/oidc-provider/))
- An administrator can set further claims, which the controller fills from build variables. In versions before 111.v29fd614b_3617 whoever could configure a job could override those variables and so forge another job's token (CVE-2025-47884). ([security advisory](https://www.jenkins.io/security/advisory/2025-05-14/))
- For a driver's call the same token has no stable id of the CI project and no ref. A team's CI therefore calls plow as a machine identity. ([OpenID Connect Provider](https://plugins.jenkins.io/oidc-provider/))

## Credentials the CI puts into a job

- No token that a build gets by default was found. (to confirm)
- A global credential is available to every Pipeline on the controller, and a folder's credential to every Pipeline in that folder. The jobs that run untrusted code need a folder, or a controller, that offers them none. ([using credentials](https://www.jenkins.io/doc/book/using/using-credentials/))
- A build runs by default as the internal SYSTEM user with full permissions, and can start other jobs. The hardening check has to show that builds run with less. ([build authorization](https://www.jenkins.io/doc/book/security/build-authorization/))
- An inbound agent connects to the controller by TCP or by WebSocket, and by WebSocket it uses the same address as the API. The agent therefore stays outside the machine that runs untrusted code. ([controller isolation](https://www.jenkins.io/doc/book/security/controller-isolation/))
- Builds should not run on the controller itself, and the agent for untrusted code should be one that is thrown away. ([controller isolation](https://www.jenkins.io/doc/book/security/controller-isolation/))

## Pinning the CI definition

- The repository, the branch, the script path, the libraries and the agents of a job are settings on the controller, in no commit. The hardening check has to read them and compare them with what the config pins. ([shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/))
- The permission Job/ExtendedRead, from a plugin, shows a job's settings without the right to change them. ([Extended Read Permission](https://plugins.jenkins.io/extended-read-permission/))
- A shared library's version can be a branch, a tag or a commit, and only a commit pins it. A global trusted library can run any Java method, so whoever can push to it controls the controller. ([shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/))
- Replay runs a build with an edited script. Only the build of the core's own queue item counts, so a replayed one proves nothing. ([Pipeline development](https://www.jenkins.io/doc/book/pipeline/development/))
- An agent's label decides which machine takes a build, and it is part of the same settings or of the script.

## Protected CI paths

- `Jenkinsfile` is only the default name. The real path is the job's script path, so the list has to come from the job's settings. ([Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/))
- Shared libraries are normally kept in other repositories, so paths in the target repository do not cover them. Each one has to be listed as an outside source. ([shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/))

## Accounts and the bot token

- A launcher is a Jenkins user with an API token. With project-based matrix authorization its rights can be given on one item only. ([Matrix Authorization](https://plugins.jenkins.io/matrix-auth/))
- A build acts as an account of Jenkins and as no account of the code host. The sweep is therefore called with the machine identity's token.
- The bot token does not apply: it belongs to the code host's adapter.

## Known gaps

- No signed proof that a profile could take, so plow merge stays off and a person merges. ([OpenID Connect Provider](https://plugins.jenkins.io/oidc-provider/))
- Part of the CI definition is in no commit, and a job has no stable id. ([shared libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/))
- Administrators and installed plugins can change any build, log or artifact. The controller is part of what plow has to trust, and the hardening check cannot prove it clean. ([permissions](https://www.jenkins.io/doc/book/security/access-control/permissions/))
- A build's result does not say why it failed.
