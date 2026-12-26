# 31. The test platform is a project of its own

Status: accepted on 2026-12-27 by the owner; amends [0023](0023-new-code-goes-into-vizzori.md). The name, the split into engine and suites, and the way the fakes are published are proposals the owner can change
Date: 2026-12-27

## Context

We need component, load, chaos and end-to-end tests of vizzori, sluice and the parts that come later
([the test platform](../../research/test-platform.md)). They need the same things: a fake model, a
fake code host, an environment for one run, faults, and rules that must always hold.

[0023](0023-new-code-goes-into-vizzori.md) puts new code into vizzori and names the test stand among
its folders. A folder was proposed for the platform too, with an import check between it and the
products. The other way is a repository of its own:

- The platform tests programs in two repositories and two languages. In a folder of one of them, the
  others depend on that one for their tests.
- Whoever changes a product cannot change its end-to-end tests in the same pull request. So a test
  is not quietly weakened together with the code it checks.
- It costs a second pull request when a promise changes, and one more repository to protect.

On 2026-12-27 the owner chose a fully independent project.

## Decision

**The test platform is a project of its own, with its own repository.** This is a fourth exception to
the rule of [0023](0023-new-code-goes-into-vizzori.md). It opens the rule for no other part. Its
working name is `testbed`. It is written in TypeScript, as all new code is
([0020](0020-rust-for-the-products-that-hold-rights.md)).

**It knows a product only from outside:** its image or command, its HTTP and git traffic, its logs and
its published schemas. It imports no code of a product.

**A product may use its fakes in tests, and nothing else of it.** The fakes are published as an image
and a command, pinned by version. No product needs the platform to be built or to run.

**The engine and the suites are apart.** The engine is the fakes, the environment, the faults and the
report; it names no product. A suite holds the scenarios and the rules of one product. So the engine
can later serve a team's own tests as well.

**Component tests stay with the code they test,** in the product's repository.

**It holds no real key.** Only the weekly comparison with a real model and a real code host needs one.
That is a separate job with a small limit, and no pull request can start it.

## Consequences

- A change of a promise takes two pull requests: the product's, and the suite's. The suite names the
  product version it is for.
- The stand in vizzori-infra stays what it is: one long-lived place where people look at the product.
- There is one more repository to protect: its main branch, code owners, CI and dependency updates.
- Whether it is public, like vizzori and sluice, is open.
- Whether it becomes a service on the map of this docs repository is open. Until then its
  requirements are in the research note.
