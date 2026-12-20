# 17. People reach models through sluice, with a person key from the company's sign-in

Status: proposed
Date: 2026-12-19

## Context

The family promises that nobody holds a model provider key: not a CI job, not a person
([0002](0002-sluice-is-its-own-product.md)). Until now sluice served only agents in attempt
virtual machines (VMs) and two trusted services, so a person who used a coding tool on their own
machine still needed a provider key of their own, or a key a team shared. A shared key has no
owner and no budget of its own; a personal provider key cannot be capped per month, cannot be
taken back when the person leaves without a call to the provider, and puts people's spend outside
every report.

Separate budgets for people and for agents need people's requests to pass the same place agents'
do. People already sign in with the company's identity provider, which knows their groups, and
groups are what a role group and a team are made of.

## Decision

- sluice gets a third edge, the **person edge**, on the company's network. A person's tool sends
  its model requests there, in the same three formats, with a **person key**.
- A person gets a person key by signing in: the person edge takes an OpenID Connect (OIDC) ID
  token from the company's identity provider, the key broker checks it against the issuer the
  deployment names and maps the person's groups to one team and one role group. The key is shown
  once, lives 12 hours unless the deployment sets otherwise, and is never a provider key.
- Every request of a person key reserves from the person's monthly allowance, their team's
  `people` lane, their team and every pool above it ([0016](0016-budget-tree.md)). A spent
  allowance is final until the month turns, unless the team lets its people draw on the lane.
- sluice verifies an identity provider's token, never a CI's. This adds the identity provider as a
  system sluice depends on; it adds no dependency on another product of the family
  ([0014](0014-dependency-direction.md)).

## Consequences

- People's spend shows in the same tree, the same forecasts and the same statements as agents'.
- A person who leaves the company loses their keys within one key lifetime, or at once when an
  administrator revokes them.
- A person key lives on a person's machine, so it can leak. It spends only that person's allowance,
  only at the person edge, and only until it expires: the same bound an attempt ticket has in an
  attempt VM.
- The person edge is reachable from the company's network and never from the network of attempt
  VMs, so an agent cannot use a person's allowance.
