---
owner: ybotok
---

# plow — the console's architecture

## Purpose

The console is a part of plow without rights, beside the client, the agent image and the metrics
gate. These obligations keep it that way: it holds no credential of its own, it reaches only the
core, every action it offers is a step of the steps application programming interface (API) that a
person can call without it, and the only thing it ever writes is a person's own pull request in
the company's config repository. Why: [the decision](../../../../architecture/adrs/0019-the-console-holds-no-right.md).

## ADDED Requirements

### Requirement: The console holds no right and reaches only the core
Requirement-ID: PLOW-ARCH-CONSOLE-NO-RIGHT

A part people reach from their browsers is a target; whatever it held, an attacker who took it
would hold. So it holds nothing that acts.

- The console SHALL hold no right of its own: no signing key, no bot token, no launcher or trigger identity, no machine token, no provider key, no sluice key and no admin client certificate of sluice.
- The console SHALL sign a person in through the platform's OpenID Connect (OIDC) sign-in that the `personToken` scheme names, and SHALL call the core only with that person's token, for no longer than the token lives. Its server SHALL keep the token only in the person's session, and SHALL keep no other record of a person, a task or a figure.
- The console's server SHALL reach only the core. It SHALL have no network path to sluice, to the code host, to the CI system, to the journal or to any store of the core; a figure of sluice's reaches it only through the core.
- The console SHALL be built from a directory outside the sealed core, and the core SHALL import nothing from it, by the same required import check as for the client (PLOW-ARCH-SEALED-CORE).
- The core SHALL treat a call from the console as a call from the person whose token it carries, and SHALL record each call of a step that acts in the journal with the caller kind `person`. A read SHALL add nothing to the journal (PLOW-STEPS-CLI).

Covers: plow, svc_plow.console, developer -> plow, plow -> plow

#### Scenario: A taken console yields no right
- **Given** an attacker with full control of the console's server
- **When** the attacker searches its memory, files and environment
- **Then** the attacker finds no signing key, bot token, launcher or trigger identity, machine token, provider key, sluice key or certificate of sluice
- **And** finds at most the tokens of the people signed in at that moment, each of which expires with its own lifetime

#### Scenario: The console's server cannot reach sluice
- **Given** the console's server in its deployment
- **When** it opens a connection to sluice's admin listener or to either of sluice's edges
- **Then** the connection does not open

#### Scenario: The person, not the console, is on record
- **Given** a person who answers a wait in the console
- **When** the core applies the command
- **Then** the journal records the call with the caller kind `person` and that person as the caller

### Requirement: Every console action is a step the person could call themselves
Requirement-ID: PLOW-ARCH-CONSOLE-PARITY

The console is a convenience, never the only way and never a wider one: what it does, a person can
do with their own token, and what a person may not do, the console cannot.

- Every action the console offers SHALL be one call of the steps API that takes the `personToken` scheme; the console SHALL have no operation, no route and no store of its own that changes anything in plow, in sluice or on the code host.
- The core SHALL decide each call from the console by the same policy as the same call made directly, and the right to a command by the same policy as the same command written as a comment (PLOW-COMMANDS, PLOW-CONSOLE-ACCESS).
- When an answer from the console releases a waiting task, the core SHALL re-run the team's continuous integration (CI) for it exactly as for a comment: through the trigger identity, only after it checked the person's right through the code host port (PLOW-COMMANDS, PLOW-PORT-CI).
- Every read the console shows SHALL be the answer of one such call, so that the same call made directly answers the same, apart from the time it was read.

Covers: plow -> plow, developer -> plow

#### Scenario: The same answer with and without the console
- **Given** two tasks waiting for money in the same repository, and a person with the right
- **When** the person answers the first in the console and the second with their own postCommand call
- **Then** both are open again, the core re-ran the team's CI for each through the trigger identity, and the journal records both the same way, with that person as the caller

#### Scenario: A right the person lacks stays lacking
- **Given** a person with `read` and no more in a repository
- **When** the person answers a wait of that repository in the console
- **Then** plow answers 403 with the code not_permitted
- **And** the task still waits

### Requirement: The console writes only a person's own pull request in the config repository
Requirement-ID: PLOW-ARCH-CONSOLE-CONFIG-WRITES

Config is read from protected branches at a pinned SHA, and only one part of plow writes to target
repositories; a console that wrote either would sidestep both.

- The core SHALL resolve a proposed change in memory only, from the layer as it stands at the head of its protected branch, and SHALL write nothing for it: no branch, no commit, no pull request and no journal entry ([the read-from-base decision](../../../../architecture/adrs/0013-read-from-base.md)).
- The console SHALL open a pull request only in the company's config repository, and only in the person's browser, with the authorization the code host gives that person for the console; the console's server SHALL never receive that authorization, and the core SHALL never hold it.
- The console SHALL write nothing to a target repository, by any credential. The bot-applier SHALL stay the only writer to target repositories, and SHALL write no config ([the single-writer decision](../../../../architecture/adrs/0012-single-writer.md)).
- plow SHALL read a config change only from the protected branch, after a person merged it, at the SHA it is pinned to, as for every change of the config (PLOW-ARCH-READ-FROM-BASE).

Covers: plow -> codeHost, developer -> codeHost, plow -> plow

#### Scenario: The pull request is the person's, opened from the browser
- **Given** a person who proposes a raise of a team's limit through the console, on a code host that gives the console the person's authorization
- **When** the console opens the pull request in the config repository
- **Then** the code host records the person as its author, and the request reached the code host from the person's browser
- **And** the console's server and the core received no authorization of the person's on the code host

#### Scenario: Nothing from the console reaches a target repository
- **Given** a proposal of a repository layer that lives in a target repository
- **When** the person asks the console to propose it
- **Then** the console hands the person the patch
- **And** the code host records no branch, commit or pull request in that repository from the console or from plow's bot

#### Scenario: A proposal that was never merged changes nothing
- **Given** a pull request the console opened in the config repository that raises a team's limit, still open
- **When** the core resolves the config for a task of that team
- **Then** it reads the limit from the protected branch, without the change
