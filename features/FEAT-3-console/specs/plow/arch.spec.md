---
owner: ybotok
---

# plow — the console's architecture

## Purpose

The console is a part of plow without rights, beside the client, the agent image and the metrics
gate. These obligations keep it that way: it holds no credential of its own, it reaches only the
core, every action it offers is a step of the steps application programming interface (API) that a
person can call without it, and it writes nothing itself. Why: [the decision](../../../../architecture/adrs/0019-the-console-holds-no-right.md).

## ADDED Requirements

### Requirement: The console holds no right and reaches only the core
Requirement-ID: PLOW-ARCH-CONSOLE-NO-RIGHT

A part people reach from their browsers is a target; whatever it held, an attacker who took it
would hold. So it holds nothing that acts.

- The console SHALL hold no right of its own: no signing key, no bot token, no launcher or trigger identity, no machine token, no provider key, no sluice key and no admin client certificate of sluice.
- The console SHALL sign a person in through the platform's OpenID Connect (OIDC) sign-in that the `personToken` scheme names, and SHALL call the core only with that person's token, for no longer than the token lives. Its server SHALL keep the token, and the refresh token with which it asks the identity provider for the next one, only in the person's session, in memory, and SHALL keep no other record of a person, a task or a figure.
- A session SHALL end when the person signs out, when the identity provider refuses to renew the token, and at the latest 12 hours after the person signed in.
- The console's server SHALL reach only the core and the identity provider the installation names. It SHALL have no network path to sluice, to the code host, to the CI system, to the journal or to any store of the core; a figure of sluice's reaches it only through the core.
- The console SHALL be built from a directory outside the sealed core, and the core SHALL import nothing from it, by the same required import check as for the client (PLOW-ARCH-SEALED-CORE).
- The core SHALL treat a call from the console as a call from the person whose token it carries, and SHALL record each call of a step that acts in the journal with the caller kind `person`. A read SHALL add nothing to the journal (PLOW-STEPS-CLI).

Covers: plow, svc_plow.console, developer -> plow, plow -> plow

#### Scenario: A taken console yields no right
- **Given** an attacker with full control of the console's server
- **When** the attacker searches its memory, files and environment
- **Then** the attacker finds no signing key, bot token, launcher or trigger identity, machine token, provider key, sluice key or certificate of sluice
- **And** finds at most the tokens and refresh tokens of the people signed in at that moment, none of which gives a new token later than 12 hours after its person signed in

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

### Requirement: The console itself writes nothing, and a dry run leaves nothing behind
Requirement-ID: PLOW-ARCH-CONSOLE-WRITES-NOTHING

Config is read from protected branches at a pinned SHA, and only one part of plow writes to target
repositories; a console that wrote either would sidestep both.

- The core SHALL resolve a proposed change in memory only, from the layer as it stands at the head of its protected branch, and SHALL write nothing for it: no branch, no commit, no pull request and no journal entry ([the read-from-base decision](../../../../architecture/adrs/0013-read-from-base.md)).
- The console SHALL write nothing to the code host, neither from its server nor from the person's browser. Every change it offers SHALL be a call to the core with the person's token.
- The bot-applier SHALL stay the only writer to target repositories, and SHALL write no config ([the single-writer decision](../../../../architecture/adrs/0012-single-writer.md)).
- plow SHALL read a config change only from the protected branch, at the SHA it is pinned to, as for every change of the config (PLOW-ARCH-READ-FROM-BASE).

Covers: svc_plow.console, plow -> plow, developer -> plow

#### Scenario: Nothing from the console reaches a target repository
- **Given** a dry run of a repository layer that lives in a target repository
- **When** the person asks the console for the change
- **Then** the console hands the person the patch
- **And** the code host records no branch, commit or pull request in that repository from the console or from plow's bot

#### Scenario: A dry run changes nothing
- **Given** a dry run that raises a team's limit, which nobody made
- **When** the core resolves the config for a task of that team
- **Then** it reads the limit from the protected branch, without the change
