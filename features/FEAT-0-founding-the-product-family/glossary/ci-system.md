# CI system

The continuous integration (CI) system that runs jobs for a [repository](repository.md)'s commits,
and the issuer of the [workload identity tokens](workload-identity-token.md) of those jobs.

plow reaches it only through its CI port, `ci`. The core starts each attempt as a
[CI run](ci-run.md) of the team's attempts repository through the launcher identity, restarts a
team's run through the trigger identity, and fetches run artifacts and the run logs of failed CI
jobs. The CI system
also names the protected paths of its own definition and is checked for hardening, the attempts
repository before an attempt runs and the trusted repository before each validate, apply, verify
and merge step. In the model, the CI system is the element `ci`, which stands for the CI and its identity
issuer; it is not the team's CI, the [driver](driver.md), which is the element `teamCi`. A team's
CI system need not come from its [code host](code-host.md)'s vendor. plow's steps reach each CI
system as one CI package of that CI's own kind.

| CI | Its CI package | Tier | Adapter |
|---|---|---|---|
| GitLab CI/CD | a CI/CD component | strong, when the CI definition is in the same project, every include of another project and CI/CD component it takes is pinned to a commit, and it takes no remote file | this feature |
| GitHub Actions | a reusable workflow or an action | to be confirmed by its feature; ticket at the key broker until then, since its token carries no protected-ref claim and sluice holds no code host credential | a later feature |
| Forgejo Actions | to be decided by its feature | run-level once its feature confirms its claims; ticket until then | a later feature |
| Gitea Actions | to be decided by its feature | ticket until its feature confirms its claims | a later feature |
| Bitbucket Pipelines | a pipe | run-level once its claims are confirmed; ticket until then | a later feature |
| CircleCI | to be decided by its feature | run-level once its feature confirms its claims; ticket until then | a later feature |
| Azure Pipelines | a template | ticket | a later feature |
| Jenkins | a shared library | ticket | a later feature |
