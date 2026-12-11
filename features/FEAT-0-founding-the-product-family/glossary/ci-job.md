# CI job

One unit of work inside a [CI run](ci-run.md), on one runner: the exact execution that a
[workload identity token](workload-identity-token.md) of the strong tier names.

sluice issues at most one attempt key for one CI job, and only for the job plow registered for the
attempt. Where a CI's token does not name the job, a token cannot tell one job of a run from another,
so the CI is below the strong tier: no attempt starts there until the later feature that adds such a
CI answers OQ-34 in [the intent](../intent.md), and its attempts then get their keys only through a
[one-time ticket](one-time-ticket.md).

| CI | Its word, and the claim that names it | Adapter |
|---|---|---|
| GitLab CI/CD | job, `job_id` | this feature |
| GitHub Actions | job, `check_run_id` | a later feature |
| Bitbucket Pipelines | step, `stepUuid` (to be confirmed) | a later feature |
| CircleCI | job, `job-id` | a later feature |
| Forgejo Actions | job, with no claim that names it | a later feature |
| Azure Pipelines | job, which its token does not name | a later feature |
