# Sealed core

The parts of plow that hold rights and keep the invariants, built and released apart from the rest
of plow: the journal and state machine, the verdict signer, the bot-applier, the inputs server, the
config resolver, the post-merge reconciler and plow's side of the validator.

The core is sealed inside plow's monorepo rather than given a repository of its own. Its directory
has its own code owners, an import allowlist that continuous integration (CI) enforces, and a
release workflow that builds and signs only the core's image. It publishes the steps-protocol
schema, imports nothing from the client, the agent image or the harness adapters, and never trusts
the client: every call passes the same precondition checks.
