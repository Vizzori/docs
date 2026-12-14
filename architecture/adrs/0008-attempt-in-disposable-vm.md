# 8. Each attempt runs in a disposable virtual machine with no key

Status: accepted
Date: 2026-12-11

## Context

An AI coding agent reads text it did not write: the repository, issues, dependency code, tool
output. Any of it can carry instructions. Supply-chain attacks already run in package install
scripts, and some have driven AI agent command-line tools with their permission checks switched
off. Whatever the agent can reach, a crafted text can reach too.

So the question is not how to make the agent trustworthy. It is what the agent's environment
holds: if there is a model provider key, a token that writes to the code host, or a network path to
anything else, a crafted text can use it.

## Decision

Each [attempt](../../features/FEAT-0-founding-the-product-family/glossary/attempt.md) runs in a
fresh virtual machine (VM) that is thrown away when the attempt ends. The VM holds **no model
provider key, no sluice key, no write right and no access to the code host or the continuous
integration (CI) system**.

- **Phase 1, preparation.** The VM installs dependencies from the package mirror, without
  credentials and with install-time lifecycle scripts off, and fetches its inputs from plow's
  inputs server. The inputs server is reachable in this phase only.
- **Phase 2, the agent.** The only network path is sluice's
  [attempt edge](../../features/FEAT-0-founding-the-product-family/glossary/attempt-edge.md). The
  edge checks each model request and adds the attempt's key outside the VM; the agent never sees a
  key. There is no internet, no code host, no CI system and no inputs server in this phase. The
  network denies by default at the network layer, not inside the process. Any credential with a
  right on the code host or the CI that the CI still put into the job is gone from the environment
  before the first dependency is installed.
- **Two checked channels out.** The patch and the report leave as a run artifact of the attempt's
  own CI job, which plow takes only from the job of the run it started for the attempt, and which plow's
  validator checks before anything is pushed ([0009](0009-validate-before-push.md)). Model calls
  leave through the attempt edge, which checks and meters them. Nothing else leaves.
- **The attempt's key** is issued by sluice's key broker for one CI job, after it checks the job's
  [workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md)
  where the CI's identity tier is strong, or a one-time ticket below that tier, once the later
  feature that adds such a CI answers OQ-34; until then no attempt starts there
  ([0015](0015-one-api-over-code-hosts-and-cis.md)). Its
  budget is the smaller of the attempt limit and what is left of the task's budget (for a review
  attempt, no more than what is left of the budget its deep review is charged to), and it lives no
  longer than the job. sluice cannot see plow's record of the attempt, so plow registers the
  attempt before its job can have a key: through `registerAttempt`, naming that budget, the key's
  lifetime and the CI job, on the identity-token path, and through the one-time ticket otherwise.
  sluice reserves the attempt's whole budget at registration, and on the identity-token path the
  key broker issues a key only for a token that matches the registered job, from one of the team's
  registered attempts repositories, on a protected ref. plow registers a repository with sluice as
  an attempts repository only while it passes plow's hardening check for its CI, which makes the
  credentials the CI still puts into a job useless, and the sweep withdraws the registration when
  the check fails. This is FEAT-0's
  [decision 0004](../../features/FEAT-0-founding-the-product-family/adrs/0004-attempts-registered-before-keys.md),
  which answers open question OQ-17 in FEAT-0.
- **No approvals during an attempt.** Every permission the agent could ask for is decided as allow
  or deny before the attempt starts. A refused action is visible to the agent, which looks for
  another way. An agent that truly lacks something ends the attempt with a "blocked" report, and
  plow routes the block to the right person. Their answer reaches the next attempt as data in its
  brief.

## Consequences

- A leaked environment leaks no key and no write right. The worst a hijacked attempt can do is
  spend its own budget and propose a bad patch, which the validator and people then see; a hijacked
  review attempt can spend its own budget and write a misleading report, which stays advisory, as
  every review level is.
- The code arrives as a bundle with no Git remote and no token. Anything the agent needs beyond its
  inputs, it must ask for in its report.
- Agent transcripts are not a third channel today; whether to add one, with a schema and a limit,
  is open question OQ-15 in FEAT-0.
- This is the `no-key-in-vm` obligation, tagged on sluice's attempt edge and plow's agent image.
