# 23. New code goes into vizzori

Status: accepted; supersedes [0001](0001-five-repositories.md); amended on 2026-12-22 (the `review/` folder and the review settings templates, [0024](0024-review-is-a-set-of-configurable-reviewers.md)); amended by [0025](0025-the-page-has-a-repository-of-its-own.md) on 2026-12-22 (the page has a repository of its own); amended by [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) on 2026-12-23 (no team settings repository: settings live in the closed part's database); amended by [0031](0031-the-test-platform-is-a-project-of-its-own.md) on 2026-12-27 (the test platform is a project of its own)
Date: 2026-12-21; amended 2026-12-22

## Context

[0001](0001-five-repositories.md) fixed exactly five repositories: loam, vizzori, sluice, plow and
docs. On 2026-12-21 the owner changed the plan:

- Our own agents are run by our own runner, not by a ready-made platform and not inside a team's
  continuous integration (CI) ([own agents](../../research/own-agents.md)). plow's core is a stub of
  116 lines and cannot create a virtual machine (VM); what is still useful in plow is its
  requirements in this repository, not its code. plow was archived on 2026-12-21.
- sluice was archived and returned on the same day, because it is the gateway our agents need
  ([0002](0002-sluice-is-its-own-product.md)).
- The product is called Vizzori. The old Vizzori repository, which held Java code, was deleted to
  free the name, and the repository plumb was renamed to vizzori
  ([projects and names](../../research/projects-and-names.md), the decision at its top).
- The work is split into stages ([services we need](../../research/services-we-need.md), section 4),
  and it needs about ten new pieces, listed under Decision.

These pieces sit in different trust zones. The closed part holds the key that writes to code
repositories. The runner sits next to untrusted code and controls the VMs, so whoever breaks it must
not get that key ([own agents](../../research/own-agents.md), section 4). The page holds no key. As
in 0001, it is tempting to give each zone a repository of its own.

## Decision

**Four repositories are live:**

| Repository | What it is |
|---|---|
| loam | Unchanged. Keeps a system's design as checked plain files in one docs repo. vizzori can take tasks from it but never requires it |
| docs | This repository: the blueprint of the product, kept as a loam docs repo. It ships nothing |
| vizzori | The product, formerly plumb: the review, the question to a person, our own agents and the page, whose code has a repository of its own ([0025](0025-the-page-has-a-repository-of-its-own.md)). New code goes in as folders; its old code stays frozen until the owner decides ([services we need](../../research/services-we-need.md), section 10, question 2) |
| sluice | The model gateway, its own product ([0002](0002-sluice-is-its-own-product.md)) and the one part written in Rust ([0020](0020-rust-for-the-products-that-hold-rights.md)) |

plow is archived and its name is not used again, not for the runner either.

**All new code goes into vizzori, as folders:** the review program, in `review/`, with the built-in
reviewer definitions and the published schemas of a reviewer, the review settings, a glossary and a
review result ([0024](0024-review-is-a-set-of-configurable-reviewers.md)); the adapters for GitHub, GitLab
and Bitbucket; the CI files a team copies; the runner; the closed part; the recipe of the
agent VM's image; the files that install the server; the test stand; the templates; and the
documentation for people. The page was in this list until [0025](0025-the-page-has-a-repository-of-its-own.md) gave it a repository of
its own. What sluice still lacks, a Dockerfile and an image release, goes into
sluice's own repository ([projects and names](../../research/projects-and-names.md), sections 1
and 2).

**A trust boundary is drawn inside a repository, not by adding one, unless it cannot be held there
(see below).** This is the part of 0001 that holds. A program that runs in a trust zone of its own
has a folder and an image of its own: the runner and the closed part share the repository and the
language, and are separate programs.
Each boundary is enforced by checks a pull request cannot skip: directory ownership (CODEOWNERS), an
import check that CI requires, and a release workflow of its own.

The closed part holds the code host's key, so inside vizzori:

- its image is built only from its own code;
- the adapters for GitHub, GitLab and Bitbucket, which the review uses too, live inside the closed
  part's boundary, and a named person reviews every change to them;
- the review takes the adapters from the closed part, never the reverse;
- the page's libraries never get into the closed part's image.

**A new repository is created only when a code host requires one, or when a trust boundary cannot
be held inside a repository.** [0025](0025-the-page-has-a-repository-of-its-own.md) adds a third exception: the page. [0031](0031-the-test-platform-is-a-project-of-its-own.md) adds a fourth: the test platform. A host requires one for:

- a marketplace listing (GitHub Marketplace, the GitLab catalog, an Atlassian listing);
- a test repository on each host, because a host's CI runs only on that host.

Listings and test repositories are not products and do not break this rule. Their content comes
from a folder in vizzori.

A team's settings repository is the team's, not ours: it is made from a template in vizzori when
GitLab or a second team arrives, and this rule does not count it. On GitLab the team needs one,
because there the CI definition the review runs by must lie in another project. Since [0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md) a team
needs no settings repository: settings live in the closed part's database.

**Templates come from vizzori, not plow.** This covers everything a team keeps on its own side,
such as the CI files it copies, its review settings file `.vizzori/review.yaml`, and its settings
repository with that repository's `review.yaml`.

**Dependencies still point one way.** The rule of [0014](0014-dependency-direction.md) that still
holds: loam and sluice depend on nothing; vizzori may use either and needs neither. From stage 3
vizzori's closed part talks to a gateway through four calls only, so sluice can be replaced behind
them ([0002](0002-sluice-is-its-own-product.md)). Each repository publishes the schemas of what it
emits, and there is no shared contracts package. 0014 itself, whose other rows name plow, is
expected to go with the rewrite of FEAT-0, together with [0004](0004-driver-sets-step-order.md) and
[0010](0010-version-set.md) ([research](../../research/README.md)); the one rule of it that still
holds is kept here.

## Consequences

- A new part goes into a folder of vizzori. A proposal for a new repository of our own is answered
  by this record, unless a code host requires one or a boundary cannot be held inside.
- vizzori now holds programs of different trust zones: the review in a team's CI, the runner beside
  untrusted code, the closed part with the host key. The page, which holds no key, has a repository of its own ([0025](0025-the-page-has-a-repository-of-its-own.md)). Each boundary has to be
  enforced inside vizzori, as [0003](0003-plow-core-sealed.md) described for plow's core. 0003
  still describes plow, and like the other records of the old design it is edited stage by stage.
- A change to the host adapters always waits for a named person, even when only the review needs
  it.
- GitHub redirects plumb's old addresses for the browser and for git, but not the `uses:` lines in
  CI files. The CI files and templates in vizzori name vizzori.
- Whether this docs repository later moves into vizzori is open; this record does not decide it.
