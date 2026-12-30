# 25. The page has a repository of its own

Status: accepted on 2026-12-22 by the owner; amends [0023](0023-new-code-goes-into-vizzori.md). The repository's name, the way the API is published and the rule on API versions are proposals the owner can change
Date: 2026-12-22

## Context

The page is the one place where people see and steer everything: what waits for them, each
reviewer's line and cost, the review settings, and the agents' tasks with stop and resume
([services we need](../../research/services-we-need.md), section 4). It arrives at stage 4 together
with the closed part; since 2026-12-30 its first piece comes at stage 1
([plan](../../research/admin-plan.md)). It holds no key: the closed part checks every decision made on it, and it
shows the confirmation window for the sensitive ones (rule 9 there).

[0023](0023-new-code-goes-into-vizzori.md) put the page in vizzori as a folder. It allows a
repository of our own only when a code host requires one, or when a trust boundary cannot be held
inside a repository. The roadmap for several developers
([team roadmap](../../research/team-roadmap.md), section 8) weighed both ways:

- In vizzori, the page and the closed part change their shared API in one pull request, and there
  is one repository fewer to protect, test and release. The page's libraries are then kept out of
  the closed part's image, and out of the continuous integration (CI) jobs that build it, by
  discipline: a lockfile of its own, no shared workspace, a required import check. A web page has
  hundreds of such libraries, and any of them can ship harmful code.
- In a repository of its own, the repository itself holds that boundary: no job of vizzori ever
  installs the page's libraries. A person who builds the page needs no right to write to vizzori,
  and the page can ship on its own cadence.

On 2026-12-22 the owner chose a repository of its own.

## Decision

**The page has a repository of its own.** This is a third exception to the rule of
[0023](0023-new-code-goes-into-vizzori.md), next to a repository a code host requires and a trust
boundary that cannot be held inside one. It opens the rule for no other part: the review, the host
adapters, the runner, the closed part, the agent VM's image, the files that install the server, the
test stand and the templates stay folders in vizzori.

**Its name is `vizzori-page`:** the product's name first, then the part's role, as
[projects and names](../../research/projects-and-names.md) asks in section 4. The repository is
created when the page's code starts, not before.

**The page depends on vizzori's published API, never on its code.** vizzori publishes the closed
part's API for the page as an OpenAPI file in each release. The page pins one vizzori release by tag
and digest, as a team's CI file does, and builds its client and its mock from that file. vizzori
never depends on the page. There is still no shared contracts package: each repository publishes
the schemas of what it emits ([0023](0023-new-code-goes-into-vizzori.md)).

**The closed part keeps every right.** The page holds no host key, no model key, no key of the
gateway and no key of the closed part, and neither does its repository's CI. Every action on the
page is a call of the closed part that a person could make without the page. The closed part decides
each call as the person who signed in, and shows the confirmation window for the sensitive ones.
Text that came from an agent is shown as plain text.

**The server runs the page's image by digest.** The files that install the server stay in vizzori
and pin the page's image next to the closed part's.

## Consequences

- vizzori no longer has to keep the page's libraries out of its image and its CI by discipline: no
  job of vizzori installs them.
- A change of the closed part's API for the page takes two pull requests, one in each repository.
  The closed part keeps the previous form of a call working until the page has moved to the new
  one, so that a page one release behind still works. A value the page cannot read it shows as not
  known, never as zero.
- There is one more repository to protect: its main branch, code owners, CI, release workflow and
  dependency updates.
- In this docs repository the page becomes a service of its own, because a repository's
  `loam.json` binds it to one boundary. The page's feature adds it to the map, with its edge to
  vizzori's closed part: [FEAT-7](../../features/FEAT-7-the-start-page/intent.md).
- The repository is public, like vizzori and sluice, and is created when the page's code starts, with
  sign-in and the start page. Both were decided on 2026-12-30.
- That the page holds no right is decided in [0019](0019-the-console-holds-no-right.md), rewritten on
  2026-12-30. Sign-in is decided in
  [0021](0021-people-sign-in-with-openid-connect-only.md), rewritten on 2026-12-30.
