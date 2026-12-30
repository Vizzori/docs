# 19. The page holds no right

Status: accepted on 2026-12-30 with the [plan for building the page](../../research/admin-plan.md). Replaces the text of 2026-12-19 about the console of plow, which can be read at version [6f4a4ba](https://github.com/Vizzori/docs/blob/6f4a4ba/architecture/adrs/0019-the-console-holds-no-right.md), and what still held of [0022](0022-the-core-applies-the-changes-people-make.md). The five minutes of a fresh sign-in are a default a person can change
Date: 2026-12-30

## Context

vizzori gets a page: people sign in, land on a start page of their own, and an administrator sets
there how reviews work. Later it shows what waits for a person and what the agents do.

It is also the part that most people can reach, from their own browsers, and it is built from
hundreds of libraries. Whatever the page itself could do, somebody who takes it over could do too.
The rights lie in one place already: the closed part knows who a person is
([0021](0021-people-sign-in-with-openid-connect-only.md)) and keeps the settings
([0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)), and sluice
holds the keys of the providers ([0029](0029-every-model-call-goes-through-sluice.md)).

## Decision

- **The page holds no key and no right.** It is a set of files that a browser loads. It has no server
  of its own, so there is none to take over. Its repository
  ([0025](0025-the-page-has-a-repository-of-its-own.md)) and its continuous integration (CI) hold no
  key either.
- **It talks to the closed part and to nobody else,** with the session of the person who is looking.
  Scripts of the page cannot read that session. The closed part decides each call for that person,
  as if there were no page.
- **Every action is a call a person could make without the page.** So nothing depends on it, and a
  lock or a limit is checked where it cannot be gone around.
- **A change is in force at once,** for the next review, unless it makes something weaker. The closed part writes it as a new version
  with a name and a reason. The page writes into no repository.
- **A few changes ask who is there once more.** Raising a limit, removing a lock, turning a reviewer
  off or into shadow mode, and giving the right of an administrator need a sign-in with the second factor from the last five minutes. The
  closed part checks it, and the page never draws the window that asks. More changes join this list
  when people make agents and harnesses of their own. The list is that of the
  [weaker settings](../../features/FEAT-9-a-company-turns-the-review-on-for-its-teams/glossary/weaker-setting.md),
  and each of them also waits for a second person: another administrator on the page, or whoever runs
  the service by a command on the server.
- **What could not be read is never shown as zero.** The page says that it does not know. A number
  that changes says when it was read ([0011](0011-fail-closed.md)).
- **Words of agents are plain text,** whatever they contain.
- **The first thing a person sees is their own start page,** and not the state of the installation.

## Consequences

- Taking over the page's files is still harmful: a changed page could act as each person who opens
  it, until that is noticed. The image is therefore installed by its digest, a policy forbids it any
  other source, and the risky changes need a sign-in the page cannot give.
- Whoever takes an administrator's account can change the settings, and can make nothing weaker
  without a second person. The second factor is the first protection, and the documentation has to say
  so plainly.
- The closed part gets the calls of the page, publishes them as an OpenAPI file with each release,
  and changes their form slowly ([0025](0025-the-page-has-a-repository-of-its-own.md)).
- Without a server of its own the page cannot prepare anything for a browser in advance. What takes
  long to compute is computed by the closed part or the core.
- [0020](0020-rust-for-the-products-that-hold-rights.md) spoke of a server of the page in TypeScript.
  There is none. The page itself is TypeScript, as that record says.
- The requirements are in [FEAT-7](../../features/FEAT-7-the-start-page/intent.md) and
  [FEAT-8](../../features/FEAT-8-the-settings-store/intent.md).
