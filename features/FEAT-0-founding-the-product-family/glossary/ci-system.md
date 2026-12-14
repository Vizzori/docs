# CI system

The continuous integration (CI) system that runs jobs for a [repository](repository.md)'s commits
and, where it signs them, the issuer of the [workload identity tokens](workload-identity-token.md)
of those jobs.

plow reaches it only through its CI port, `ci`, which is the same for every CI. The core starts each
attempt as a [CI run](ci-run.md) of the team's attempts repository and each step run in the team's
trusted repository, each through a launcher identity of its own, and checks that a caller is the run
it started ([run proof](run-proof.md)). It restarts a team's run through the trigger identity, and
fetches run artifacts and the run logs of failed CI jobs. The CI system also names the protected
paths of its own definition and is checked for hardening, the attempts repository before an attempt
runs and the trusted repository before each validate, apply, verify and merge step. A CI's project is
not always a repository of the code host: the config's company layer ties the two, the CI project by
its stable id.

In the model, the CI system is the element `ci`, which stands for the CI and its identity issuer; it
is not the team's CI, the [driver](driver.md), which is the element `teamCi`. A team's CI system need
not come from its [code host](code-host.md)'s vendor. plow's steps reach each CI system as one CI
package of that CI's own kind. What is known about each CI is in
[the host notes](../../../hosts/README.md).
