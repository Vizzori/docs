# 3. plow's core is sealed inside its monorepo

Status: accepted; describes archived plow and is edited stage by stage. The Cargo reading of its tooling from [0020](0020-rust-for-the-products-that-hold-rights.md) lapsed on 2026-12-21
Date: 2026-12-11

## Context

plow is one pnpm monorepo with four parts: the core, the client, the agent image and the metrics
gate. Only the core has rights: it signs verdicts, holds the bot token that writes to code repositories,
and owns the journal. The client, the agent image and the metrics gate have none. The agent image
runs next to untrusted code in a disposable virtual machine (VM); the client runs inside a team's
own continuous integration (CI).

[0001](0001-five-repositories.md) keeps the core in plow's repository rather than in a repository
of its own. So the trust boundary between the core and the rest has to be enforced inside the
repository, or a pull request to the client could change what the core trusts.

## Decision

plow's core is a [sealed core](../../features/FEAT-0-founding-the-product-family/glossary/sealed-core.md):

- **Its own directory.** All core packages live in one directory. CODEOWNERS has a line for that
  directory and for every file outside it that changes the core: CODEOWNERS itself, the lock file
  and root pnpm files, the import-check config, the core's Dockerfile and its release workflow. A
  pull request there is approved by a maintainer who is not its author.
- **An import allowlist as a required check.** The core imports only its own packages, vizzori, and
  external dependencies pinned in the lock file. It imports nothing from the client, the agent
  image or the harness adapters. CI fails on any other import, and branch protection requires that
  check.
- **It publishes the steps-protocol schema.** The client takes the schema from the core; the core
  never takes anything from the client.
- **It is built and released apart.** The core image is built only from its directory and signed
  by its own release workflow, separate from the command-line tool (CLI), the daemon and the agent image. The trusted
  zone admits it only by digest from the [version set](0010-version-set.md).
- **It never trusts the client.** Any client version, the daemon, or a call made by hand passes the
  same precondition checks against the journal.

The core is these parts: the journal and state machine, the verdict signer, the bot-applier, the
inputs server, the config resolver, the post-merge reconciler and plow's side of the validator.

## Consequences

- A change to the client, the agent image or a harness adapter cannot widen what the core accepts
  without passing the core's own owners.
- A user installs plow once, at one version: the platform installs the core, a team adds the one CI
  package made for its CI, and the package brings the steps CLI of the same version.
- The model shows each core part as its own container inside plow, and each description says
  "Sealed core" ([FEAT-0 decision 0001](../../features/FEAT-0-founding-the-product-family/adrs/0001-parts-as-containers.md)).
