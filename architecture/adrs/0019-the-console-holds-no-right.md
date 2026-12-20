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
- **It writes no config and no code.** It has the core dry-run a config change in memory, and
  opens a pull request in the company's config repository only as the person, from the person's
  browser, with the authorization the code host gives that person. Where the change belongs in a
  target repository, it hands the person the patch. The bot-applier stays the only writer to
  target repositories and writes no config; a change takes effect only once a person merged it on
  the protected branch, approved by somebody other than its author where it raises a limit.
- **It never shows a number it could not read.** Every figure says when it was read; a figure
  nobody could read shows as unavailable, never as a zero ([0011](0011-fail-closed.md)). No view
  ranks people by spend ([0018](0018-spend-shown-by-outcome.md)).

## Consequences

- Taking the console's server yields no right: at most the tokens of the people signed in at that
  moment, each as strong as its own owner and as short-lived as its own lifetime.
- The console adds operations to the steps API, all of them reads apart from the hold of a budget
  pool, which the core records in its journal. Each can be called without the console.
- A config change made in the console is reviewed like any other, which is slower than a button
  that changes a limit, on purpose: nobody raises their own limit.
- Where the code host gives the console no sign-in of the person, or the layer lives in a target
  repository, the console only hands the person the patch. That is less convenient, and it keeps
  the single writer single.
