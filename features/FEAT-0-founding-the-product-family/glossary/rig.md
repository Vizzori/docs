# Rig

plow's test stand that runs all four products together, on a developer's machine or in continuous
integration (CI).

The rig pins one version of each product, runs their contract tests, and uses sluice's mock provider
instead of a real model. The in-memory host of plow's conformance suite, which implements every
port, stands in for a code host and a CI. A green rig is what lets a [version set](version-set.md)
be tagged. Pull requests run it with the mock only and no secrets.
