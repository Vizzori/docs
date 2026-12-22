# 27. Heavy agents plug in: a machine driver, an image and a harness adapter; sluice stays narrow

Status: accepted on 2026-12-22 for the owner's requirement (the layer under the decider connects different machines with different agents and tools, and administers them, in an abstract way). Extends [0026](0026-triggers-wake-one-trusted-service.md) and amends [0008](0008-attempt-in-disposable-vm.md) (who creates the machine). Where the abstraction lives, the contracts' shapes, field names and the defaults are proposals the owner can change
Date: 2026-12-22

## Context

[0026](0026-triggers-wake-one-trusted-service.md) gives each run of a heavy agent a disposable
machine of its own. Until now every note assumed one kind of machine, an Incus virtual machine, and
one agent, Claude Code, with other agents "later"
([own agents](../../research/own-agents.md), sections 1 and 6).

On 2026-12-22 the owner pointed at Shannon and said (translated): the gateway must be able to
connect different machines with different agents and tools and administer them somehow, so that it
is fairly abstract.

Shannon ([KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)) is an open-source AI
penetration tester for web applications, under AGPL-3.0. From its README and two of its documentation
pages, read on 2026-12-22:

- each scan runs in a disposable Docker container, with the repository mounted read-only;
- recon and code analysis feed specialist agents per kind of weakness; their candidates are merged
  and deduplicated, then exploited, and only a working proof of concept reaches the report;
- the harness is Pi, which reaches many model providers, or a gateway at a custom address;
- each agent's progress is checkpointed, so a resumed scan skips finished work;
- the open-source edition is managed from the command line; roles, single sign-on and audit logs
  are in the paid editions, where model requests go through the vendor's own gateway.

We did not read its other pages, and we did not run it.

## Decision

**The abstraction lives in the runner and the closed part, not in sluice.** sluice holds the model
key, and [0007](0007-own-narrow-gateway.md) keeps it narrow. A program that also creates machines
and administers them would hand over the key with any of those powers. sluice stays abstract in one
way only: it does not know which agent calls it. Any harness, from any image, reaches the model at
sluice's address with a pass for one run.

**Four things plug in, each behind one contract:**

| What plugs in | What it is | Its contract | First one |
|---|---|---|---|
| Machine driver | What creates machines: Incus, a cloud machine, a team's own server | Create a machine from an image, put the code in, set the network, run, stream events, snapshot, restore, delete, report health | Incus |
| Image | Operating system, packages, an agent harness and tools | Built from a file in a repository, pinned by digest, versioned, revocable | An image with Claude Code |
| Harness adapter | A small program inside the image that translates our run contract for one agent | Start with a task, pass a message, emit progress in our event format, stop, hand back the result | Claude Code |
| Tools and network | What the agent may use inside the machine, and where it may connect | Closed by default: sluice and the package store only. A target, such as a test environment for a penetration test, only by a name from the organization's list | A closed network |

The runner speaks only to drivers. The decider and the closed part speak only to the runner. A
second machine kind, agent or tool set is one more driver, image or adapter, not a change of the
layers above.

**A heavy agent's profile names all four.** The fields are proposals:

```yaml
agent: pentest
image: vizzori/pentest@sha256:…     # operating system, Playwright, scanners, the harness
harness: pi                          # adapter inside the image
machine: { class: large, timeout: 2h }
network: { allow: [preview] }        # names from the organization's list, never raw addresses
model: strong
```

**Images are built by us from source.** An image is built from a file in a repository at a recorded
commit and pinned by digest. A ready-made image from a public registry is never run as is: the
lesson of LiteLLM ([own agents](../../research/own-agents.md), section 2). An image holds no key.

**Progress is checkpointed per step, not only as machine files.** The adapter reports each finished
step in our event format, so "continue" can skip steps already done, as Shannon's resumed scans do.
The snapshot rules of [own agents](../../research/own-agents.md), section 4, stay.

**Administration is rules in files, enforced by the closed part.** What is administered:

- the image registry: versions, who built each, which profiles use it, revocation;
- hosts and pools: capacity, health, draining a host for an update;
- machine classes and each team's share of machines;
- which team may use which image, tools and network: the organization sets the ceiling, a team
  chooses inside it;
- live runs: list, stop, progress, snapshots.

The rules lie in the settings repository, are read at base and change through a reviewed pull
request ([0024](0024-review-is-a-set-of-configurable-reviewers.md)). The closed part checks them,
the runner carries them out, and the page shows them and edits them by commit
([0025](0025-the-page-has-a-repository-of-its-own.md)). Neither sluice nor a machine holds an
administrative right.

**Defaults, chosen without asking the owner.** The owner can change each one:

- The adapter contract is written for two agents from the start, so that it is not shaped by
  Claude Code alone. The second agent is plugged in after piece 3c. Candidates: Pi, which reaches
  Anthropic's API through sluice, and Codex, which needs a second provider in sluice.
- Incus is the only driver until a team brings infrastructure of its own.
- A heavy agent reaches a target only by a name from the organization's list. A team cannot add
  one.
- Shannon's own code goes into none of our parts: it is under AGPL-3.0. Running Shannon as an
  image of its own, as a penetration-testing agent, is an idea for later, after a license check.

## Consequences

- In wave 0 of the [team roadmap](../../research/team-roadmap.md) the run contract on the machine
  becomes three contracts: the driver, the harness adapter and the progress events. The agent
  profile gets the fields `image`, `harness`, `machine` and `network`.
- The runner's stream (R4) holds the driver contract, the Incus driver, the adapter contract, the
  Claude Code adapter and the first image. With five people or more, images and tools can become a
  stream of their own.
- The administration rules are written in the closed part's stream (R2); their screens are the
  page's (R5).
- Shannon's rule "no exploit, no report" supports the idea of checking a light reviewer's finding
  with a heavy run ([roadmap](../../research/roadmap.md), section 4). For findings about security
  it is proposed as a rule wherever a check by execution is possible.
- [0008](0008-attempt-in-disposable-vm.md) still says CI starts the machine. It is rewritten at
  stage 3: our runner starts it through a driver, and the machine stays disposable and keyless.
- [Own agents](../../research/own-agents.md), sections 4 and 6, describe one machine kind and one
  agent. Where they differ from this record, this record wins.
- The facts about Shannon come from its pages on 2026-12-22. Its other documentation pages were not
  read, and the claim that it uses a workflow engine was not confirmed.
