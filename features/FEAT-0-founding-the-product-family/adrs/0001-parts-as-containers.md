# 1. plow's and sluice's parts are containers

Status: accepted
Date: 2026-12-11

## Context

plow's core is several parts with different jobs and different rights: the journal, the config
resolver, the inputs server, the validator, the verdict signer, the bot-applier and the post-merge
reconciler. A natural drawing nests them as components inside one "core" container, beside the
client, the agent image and the metrics gate.

Some of those parts talk to other products and to the [code host](../glossary/code-host.md) and
the [CI system](../glossary/ci-system.md): the validator to vizzori, sluice and the CI system, the
bot-applier to the code host, the config resolver to sluice and the code host. Three measured loam
behaviours (0.2.0-alpha.22) decide how such edges can be drawn:

1. After the archive, a product's interior lives in `services/<id>/model.likec4`, which sees the
   map but no other product's interior. An edge that names two products' parts is routed into the
   source product's model, and the archive refuses it (`merge-failed`). `loam validate --feature`
   does not predict this; it was found only by archiving a scratch copy.
2. A component-depth edge from a new, bound product to another product's top-level element is
   refused (`delta.merge-refused`), while the same edge drawn from a container passes.
3. A product element without `metadata { service '<id>' }` cannot have its interior routed at all.

## Decision

- Every part of plow and of sluice is a **container** directly inside its product. There are no
  components in FEAT-0.
- An edge names the interior of at most one product: part to product, or product to part, never
  part to part across products. Calls between products are also drawn product to product, one edge
  per operation; those are the edges the fleet flows walk.
- Every product element carries its `metadata { service '<id>' }` binding.
- Which parts form plow's sealed core is said in words: each core part's description opens with
  "Sealed core", as [the system decision](../../../architecture/adrs/0003-plow-core-sealed.md)
  defines it.

## Consequences

- The model is flatter than the design: the sealed core is not one box around its parts. A reader
  finds the boundary in the descriptions and in the `feat_0_plow` view.
- The validator and the bot-applier are deployed and owned as separate parts in the design anyway,
  so a container is a fair picture of each.
- If loam later routes component-depth edges across products, the core can be redrawn as one
  container with components, in a feature of its own.
