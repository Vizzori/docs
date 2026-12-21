# 19. The console holds no right

Status: proposed
Date: 2026-12-19

## Context

People steer the conveyor today through `/plow` commands in comments, through markers, through the
steps command-line interface (CLI) and through pull requests to the company's config repository.
That works, but a person who answers for several teams, a budget pool or the platform has to look
in many places to find what waits for them, and has no one place to see what the work costs or how
the installation is doing. A console, a web application for people, answers that.

A console is also the most exposed part a product can have: people reach it from their browsers,
it shows money and the state of every task, and whatever it can do, an attacker who takes it can
do. The family has kept every right in one place so far: plow's sealed core holds the signing key,
the bot token and the journal, sluice's core holds the provider keys, and the client, the agent
image and the metrics gate only ask ([0003](0003-plow-core-sealed.md),
[0012](0012-single-writer.md)). Config is read only from protected branches at a pinned SHA
([0013](0013-read-from-base.md)). A console with rights of its own, or one that wrote config or code
itself, would break all three at once.

## Decision

- **The console is a part of plow, and it holds no right.** It is a web application in plow's
  repository, outside the sealed core, like the client ([0001](0001-five-repositories.md): no sixth
  repository). It holds no signing key, no bot token, no launcher or trigger identity, no machine
  token, no provider key, no sluice key and no certificate of sluice.
- **It acts only as the person who signed in.** A person signs in with the company's identity
  provider; the console calls plow's core with that person's own token, and the core decides each
  call as it would decide the same call made directly, and a command as it would decide the same
  command written as a comment. The console reaches sluice only through the core, never directly.
- **Every action is a step a person could call without it.** The console has no operation the
  steps application programming interface (API) lacks, so nothing depends on it and nobody is
  locked into it.
- **It writes nothing itself.** A change of the company's config is a call to the core with the
  person's token, and the core decides it, writes it and applies it
  ([0022](0022-the-core-applies-the-changes-people-make.md)). Where a change belongs in a target
  repository, the console hands the person the patch. The bot-applier stays the only writer to
  target repositories and writes no config.
- **It never shows a number it could not read.** Every figure says when it was read; a figure
  nobody could read shows as unavailable, never as a zero ([0011](0011-fail-closed.md)). No view
  ranks people by spend ([0018](0018-spend-shown-by-outcome.md)).

## Consequences

- Taking the console's server yields no right of its own: at most the sessions of the people signed
  in at that moment, each as strong as its own owner, until it ends.
- The console adds operations to the steps API: reads, the hold of a budget pool and changes of the
  company's config, each recorded in the core's journal. Each can be called without the console.
- A change of a layer that lives in a target repository is less convenient than one of the company's
  config, because plow only hands the patch. That keeps the single writer single.
