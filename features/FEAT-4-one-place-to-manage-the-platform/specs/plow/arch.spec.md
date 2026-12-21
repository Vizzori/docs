---
owner: ybotok
---

# plow — the architecture of sign-in and of managing the platform

## Purpose

Managing the platform from one place must not create one place to steal it from. No part of plow
sees a password, the console holds no credential of its own, and the one part that writes the
company's config can write nothing else and acts only on a person's call. Why:
[sign-in](../../../../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md),
[managing](../../../../architecture/adrs/0022-the-core-applies-the-changes-people-make.md).

## ADDED Requirements

### Requirement: No part of plow sees a password or speaks to a directory
Requirement-ID: PLOW-ARCH-SIGN-IN

The company password opens far more than plow, so plow never touches it.

- A person SHALL type their password only on a page the identity provider serves.
- No part of plow SHALL hold an LDAP client, take a password, or have a network path to the directory.
- plow SHALL have no account of its own for a person, and no way to sign in that the identity provider does not decide.
- The core SHALL fetch the provider's signing keys only over TLS and only from the issuer the installation names, never from an address a token gives.
- The sign-in broker, where it is installed, SHALL run as a process of its own, admitted only by the digest the version set names, and SHALL hold no credential of plow or of sluice.

Covers: plow -> idp, developer -> idp, idp -> companyDirectory

#### Scenario: A taken console collects no password
- **Given** an attacker with full control of the console's server
- **When** a person signs in
- **Then** the password goes from the person's browser to the identity provider, and the console's server receives only a code and a token

#### Scenario: A token cannot choose its own keys
- **Given** a token whose header names a key address that is not the issuer's
- **When** the core checks it
- **Then** the core sends no request to that address and answers 401 with the code identity_invalid

### Requirement: One part of the core writes the config, and only for a person
Requirement-ID: PLOW-ARCH-CONFIG-WRITER

Whoever writes the config sets every limit and every role, so that right sits in one small part,
far from anything an agent can reach.

- The [config writer](../../glossary/config-writer.md) SHALL be a part of the sealed core that runs as its own process, and SHALL be the only part of plow that writes the company's config repository.
- It SHALL write with an identity of its own, which holds the permission level `maintain` in the config repository (PLOW-PORT-CODE-HOST) and no right in any other. It SHALL get a short-lived token from the secret manager for each write, as the bot-applier does for its own (PLOW-ARCH-SINGLE-WRITER).
- The bot-applier's identity SHALL hold no right to write the config repository. The core SHALL apply no change while the code host port shows that it does, or cannot show that it does not.
- The config writer SHALL write only through `commitConfig` (PLOW-CONFIG-APPLY), and only a change the core has checked and recorded for one person's call. No attempt, driver, sweep or machine identity SHALL cause a write.
- No part of plow SHALL hold a credential that can install, upgrade or restart a part of the platform.

Covers: plow, svc_plow.configWriter, plow -> codeHost, plow -> secrets, plow -> plow, developer -> plow

#### Scenario: An agent cannot raise its own limit
- **Given** an attempt whose agent was told by a text in the repository to raise the team's limit
- **When** the agent calls applyConfigChange with everything it can find in its virtual machine
- **Then** the change is refused, and the config repository holds no new commit

#### Scenario: A bot that could write the config stops every change
- **Given** a bot-applier account that somebody gave `write` in the config repository
- **When** an administrator applies a change
- **Then** plow answers 409 with the code precondition_failed and names the account's right

#### Scenario: A taken console holds nothing that writes
- **Given** an attacker with full control of the console's server, and nobody signed in
- **When** the attacker uses everything the server holds
- **Then** the config repository holds no new commit, and no part of the platform changes its version
