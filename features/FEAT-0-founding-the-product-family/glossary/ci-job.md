# CI job

One unit of work inside a [CI run](ci-run.md), on one runner.

plow's CI package names the one job of a run the core started that may call plow's core, and the
[run proof](run-proof.md) shows that the caller is that job, in the first execution of the run. A
second execution of any job of that run, such as a retry, voids the run. plow needs no name for a
job beyond that: one [attempt](attempt.md) gets one key, whatever jobs its run holds, and an artifact
is attributed to the run. In a team's own CI run, which job called plow does not matter either,
because no such call signs, pushes, verifies or merges.

| CI | Its word |
|---|---|
| GitLab CI/CD, GitHub Actions, CircleCI, Forgejo Actions, Azure Pipelines | job |
| Bitbucket Pipelines | step |
