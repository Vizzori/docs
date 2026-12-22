# 8. Each attempt runs in a disposable virtual machine with no key

Status: accepted; amended by [0027](0027-heavy-agents-plug-in.md) on 2026-12-22 (our runner creates the machine through a pluggable driver, from an image that carries any agent harness; the machine stays disposable and holds no key)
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
integration (CI) system**. The one credential it holds is its
[attempt ticket](../../features/FEAT-0-founding-the-product-family/glossary/attempt-ticket.md), which
spends only this attempt's budget, only through sluice's attempt edge and only until the attempt's
key stops.

- **Phase 1, preparation.** The VM first shows its ticket to sluice's attempt edge, which exchanges
  it for the attempt's key, and fetches its inputs from plow's inputs server with the same ticket.
  Only then does it install dependencies, from the package mirror, without credentials and with
  install-time lifecycle scripts off. The inputs server is reachable in this phase only.
- **Phase 2, the agent.** The only network path is sluice's
  [attempt edge](../../features/FEAT-0-founding-the-product-family/glossary/attempt-edge.md). The
  edge checks each model request, takes the ticket out of it and adds the attempt's key outside the
  VM; the agent never sees a key. There is no internet, no code host, no CI system and no inputs
  server in this phase. The network denies by default at the network layer, not inside the process.
  Any credential with a right on the code host or the CI that the CI still put into the job, one
  with which a job can ask for a
  [workload identity token](../../features/FEAT-0-founding-the-product-family/glossary/workload-identity-token.md)
  included, is gone from the job's variables, files, git configuration and any local proxy before
  the first dependency is installed.
- **The CI's own runner stays outside.** Where the CI's runner process must reach its server during
  the job, the job starts the VM and stays outside it. The machine that untrusted code runs in has
  no path to the code host, the CI or plow's core while that code runs.
- **Two checked channels out.** The patch and the report leave as a run artifact of the attempt's
  own CI run, which plow takes only from the first execution of the run it started for the attempt,
  and which plow's validator checks before anything is pushed
  ([0009](0009-validate-before-push.md)). Model calls leave through the attempt edge, which checks
  and meters them. Nothing else leaves.
- **The attempt's key** is bought in one way on every CI
  ([0015](0015-one-api-over-code-hosts-and-cis.md)). sluice cannot see plow's record of the attempt,
  so plow registers the attempt with sluice before it starts anything, naming the team and the
  attempt's budget, and sluice reserves that whole budget: no reservation, no attempt. The core then
  starts the CI run and gives it nothing before the run has given its
  [run proof](../../features/FEAT-0-founding-the-product-family/glossary/run-proof.md). After that
  plow asks sluice for the attempt ticket and hands it to the run, and sluice's key broker issues
  the one key of the attempt to the attempt edge, in exchange for the ticket. The key's budget is
  the smaller of the attempt limit and what is left of the task's budget (for a review attempt, no
  more than what is left of the budget its deep review is charged to), and the key never outlives
  the job. This is FEAT-0's
  [decision 0004](../../features/FEAT-0-founding-the-product-family/adrs/0004-attempts-registered-before-keys.md),
  which answers open questions OQ-17 and OQ-34 in FEAT-0.
- **No attempt without a hardened repository.** plow starts an attempt only in an attempts
  repository that passes plow's hardening check for its CI, which makes the credentials the CI still
  puts into a job useless. It runs the check again before it asks for the ticket, and when the
  sweep finds the check failing, plow revokes the open attempts of that repository.
- **No approvals during an attempt.** Every permission the agent could ask for is decided as allow
  or deny before the attempt starts. A refused action is visible to the agent, which looks for
  another way. An agent that truly lacks something ends the attempt with a "blocked" report, and
  plow routes the block to the right person. Their answer reaches the next attempt as data in its
  brief.

## Consequences

- A leaked environment leaks no key and no write right. It leaks the attempt ticket, which the
  attempt edge takes only from the address that first used it. The worst a hijacked attempt can do
  is spend its own budget and propose a bad patch, which the validator and people then see; a
  hijacked review attempt can spend its own budget and write a misleading report, which stays
  advisory, as every review level is.
- The code arrives as a bundle with no Git remote and no token. Anything the agent needs beyond its
  inputs, it must ask for in its report.
- Agent transcripts are not a third channel. The report holds a short work log instead, with a schema
  and a size limit, so that people can see what an agent did (PLOW-CONSOLE-ATTEMPT-WORK in FEAT-3, which was removed
  on 2026-12-21).
- This is the `no-key-in-vm` obligation, tagged on sluice's attempt edge and plow's agent image.
