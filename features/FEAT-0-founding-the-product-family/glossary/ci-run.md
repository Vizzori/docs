# CI run

One run of a repository's CI definition for one commit: what a [CI system](ci-system.md) starts, and what holds
one or more [CI jobs](ci-job.md).

An attempt is a CI run of the team's attempts [repository](repository.md), which plow's core starts
through the launcher identity for attempts. A step run is a CI run of the team's trusted repository,
which the core starts through a launcher identity of its own, to call one privileged [step](step.md)
or to run an attempt's tests. Before either gets anything from the core, it proves that it is the
run the core started ([run proof](run-proof.md)), and only its first execution counts. For a
released task the core starts a new run of the team's CI through the trigger identity. plow names a
run by an opaque reference that carries the adapter and the CI's stable id. What a run leaves behind
is a run artifact, and what it prints is a run log; plow takes an attempt's patch only from the run
artifact of the run it started, and a round that fixes a failed run gets only its masked logs.

| CI | Its word |
|---|---|
| GitLab CI/CD | pipeline |
| GitHub Actions | workflow run |
| Bitbucket Pipelines | pipeline |
| Azure Pipelines | run |
| Jenkins | build |
