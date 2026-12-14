# Workload identity token

A short-lived token that a [CI system](ci-system.md) gives a running job, signed by an issuer, with
which the job proves which [repository](repository.md), [CI run](ci-run.md) and [CI job](ci-job.md)
it is without holding a secret.

sluice publishes a profile for each CI, by its schema `sluice/workload-identity-profile`, that maps
the token's claims into a run identity and sets the CI's tier: strong, run-level or ticket. plow
pins that profile, and sluice's key broker and plow's core each verify tokens themselves. Only a
strong token buys an attempt key; below strong, no attempt starts until the later feature that adds
such a CI answers OQ-34 in [the intent](../intent.md), and then only a
[one-time ticket](one-time-ticket.md) buys the key. On every tier the token alone never calls
validateAttempt, applyAttempt, recordVerification or mergeTask: only a step run the core started
does, with its token and a [step ticket](step-ticket.md), and at the ticket tier, whose token cannot
name the run, no such run starts until that feature also decides how it gets its step ticket
(OQ-42). Every id a profile
takes from a token is a stable id, never a path. The issuer is not always the CI. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

| CI | Its token | Tier | Adapter |
|---|---|---|---|
| GitLab CI/CD | a job's OpenID Connect (OIDC) id_token | strong, when the CI definition is in the same project, every include of another project and CI/CD component it takes is pinned to a commit, and it takes no remote file | this feature |
| GitHub Actions | the job's OIDC token | to be confirmed by its feature; ticket at the key broker until then, since its token carries no protected-ref claim and sluice holds no code host credential | a later feature |
| Forgejo Actions | the OIDC token a workflow or job opts into | run-level once its feature confirms its claims; ticket until then | a later feature |
| Bitbucket Pipelines | the step's OIDC token | run-level once its claims are confirmed; ticket until then | a later feature |
| CircleCI | the job's OIDC token | run-level once its feature confirms its claims; ticket until then | a later feature |
| Azure Pipelines | a token for a service connection, issued by Microsoft Entra ID | ticket | a later feature |
| Jenkins | a token from its identity token plugin, issued by the controller | ticket | a later feature |
| Gitea Actions | the OIDC token of an unreleased version; its claims are to be confirmed | ticket until its feature confirms its claims | a later feature |
