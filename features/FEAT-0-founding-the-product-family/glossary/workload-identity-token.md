# Workload identity token

A short-lived token that a [CI system](ci-system.md) gives a running job, signed by an issuer, with
which the job proves which CI project and which [CI run](ci-run.md) it belongs to, without holding a
secret.

Only plow reads such a token. The adapter of each CI that signs tokens publishes a workload identity
profile, by plow's schema `plow/workload-identity-profile`: the issuer and its key set, the
audiences, the allowed signing algorithms, which claims plow reads, and which it requires. Every id a
profile takes from a token is a stable id, never a path. The issuer is not always the CI.

plow uses the token for two things:

- **A run the core started.** Where the CI's tokens name the run, the token is its
  [run proof](run-proof.md), of the kind `signed`. What the token does not carry, the core reads from
  the CI for the run it started.
- **A team's own CI.** The token lets the team's CI call the steps a [driver](driver.md) calls, when
  it names the CI project, the run, the ref and its kind, and tells a fork. Otherwise that CI calls as
  a [machine identity](machine-identity.md).

The token alone never calls validateAttempt, applyAttempt or mergeTask: only a step run the core
started does, with its run proof and its [step ticket](step-ticket.md). Nor does the token buy a
model key: on every CI an [attempt ticket](attempt-ticket.md) does.

What each CI's token carries is in [the host notes](../../../hosts/README.md). See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
