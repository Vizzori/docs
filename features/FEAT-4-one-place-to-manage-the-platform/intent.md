---
feature: FEAT-4
title: One place to manage the platform
status: proposed
owner: ybotok
---

# One place to manage the platform

## Why

FEAT-3 gives people a console for the work: what waits for them, the tasks, the money. The people
who run the platform still have no such place. To add a team they edit the config, create two
repositories from templates, set up a bot account and learn what they forgot from the first refused
attempt. To see who may do what they read a file of ids, and to change a limit they edit one by
hand. To see which versions run they ask whoever installed them.

Sign-in is open too. FEAT-2 and FEAT-3 say "the company's identity provider" and stop there, while
companies have Keycloak, an LDAP directory or FreeIPA. And a role goes to a group's stable id, while
Keycloak's usual group mapper sends names.

The model is Rancher: one place, the company's own sign-in, roles by group, and buttons that work at
once. The difference is where the right sits: the console acts only as the person who signed in, and
plow's sealed core checks the change and applies it.

## Scope

What this feature does:

- **Sign-in** with Keycloak or any other OpenID Connect (OIDC) provider, and with FreeIPA or another
  LDAP directory through a [sign-in broker](glossary/sign-in-broker.md)
  ([decision 21](../../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md)).
- **Changes at once**: a person saves a change of the company's config in the console, and the core
  checks their role, applies it and commits it to the config repository (`applyConfigChange`). A few
  changes need a fresh sign-in and, where the company wants it, a second administrator
  (`confirmConfigChange`).
- **Access**: who has which role and through which group (`listAccessGrants`).
- **The installation**: its parts and versions, its sign-in, and which changes are not in force
  (`getInstallation`).
- **Onboarding**: what a repository still lacks before its first task, who can do it and where
  (`getRepositoryReadiness`).

What it leaves alone:

- the inbox, tasks, budgets and health, which are FEAT-3's;
- sluice and vizzori: sluice already takes an OIDC token of the issuer its deployment names (FEAT-2).

Out of scope:

- upgrading, installing or restarting anything from the console, and creating repositories for a
  person ([decision 22](../../architecture/adrs/0022-the-core-applies-the-changes-people-make.md));
- showing a provider key, or whether one is set: those stay with sluice's operator.

## How to read this feature

Read [decision 21](../../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md) and
[decision 22](../../architecture/adrs/0022-the-core-applies-the-changes-people-make.md)
first: they hold the choices. In [delta.likec4](delta.likec4) the `feat_4` view shows the sign-in and
`feat_4_change` shows how a change is applied by the new part, the
[config writer](glossary/config-writer.md).
Then [specs/plow/spec.md](specs/plow/spec.md), [specs/plow/arch.spec.md](specs/plow/arch.spec.md)
and the contract, [specs/plow/openapi.yaml](specs/plow/openapi.yaml).

FEAT-4 builds on FEAT-0, FEAT-2 and FEAT-3 and archives after them.

## Business requirements and what keeps them

| Business requirement | Kept by |
|---|---|
| People sign in with the account they already have: Keycloak, LDAP or FreeIPA | PLOW-SIGN-IN, PLOW-SIGN-IN-DIRECTORY |
| No part of the platform sees a company password | PLOW-ARCH-SIGN-IN |
| Somebody who leaves loses access without anyone editing plow | PLOW-SIGN-IN, PLOW-SIGN-IN-DIRECTORY |
| A setting is changed in the console and works at once, with its history kept | PLOW-CONFIG-APPLY |
| Nobody raises the limit they are under, or makes themselves an administrator | PLOW-CONFIG-APPLY, PLOW-ACCESS-GRANTS |
| A stolen session does not hand the platform over | PLOW-CONFIG-SENSITIVE |
| An agent can never change the config | PLOW-ARCH-CONFIG-WRITER |
| An administrator sees who may do what | PLOW-ACCESS-GRANTS |
| An administrator sees what is installed and which changes are not in force | PLOW-INSTALLATION |
| A team can be added without guessing what is missing | PLOW-ONBOARDING |
| The console holds nothing of its own worth stealing | PLOW-ARCH-CONFIG-WRITER, PLOW-ARCH-CONSOLE-NO-RIGHT |

## Open questions

Each row states the default that is built if nobody answers it.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| OQ-1 | Which sign-in broker does the packaging offer a company with a directory and no provider: Dex, Keycloak, or none? | PLOW-SIGN-IN-DIRECTORY | family owner | Dex, off unless turned on: it does this one thing and sends any group attribute. A company that wants self-service, its own login pages or a second factor brings Keycloak |
| OQ-2 | May a company use group names where its provider cannot send stable ids? | PLOW-SIGN-IN, PLOW-ACCESS-GRANTS | family owner | no, as FEAT-3 already says: whoever can create a group with the right name would get its role |
| OQ-3 | Does the broker serve Active Directory directly? | PLOW-SIGN-IN-DIRECTORY | plow owner | not in this change: its group id, `objectGUID`, is binary and nobody has tested it through Dex. Such a company uses a provider that speaks OIDC |
| OQ-4 | How are hundreds of people tied to their code host accounts? FEAT-0's OQ-44 keeps the mapping in the company layer, by hand. | PLOW-SIGN-IN, PLOW-ONBOARDING | plow owner | as OQ-44 says. An attribute of the directory that holds the code host's stable id, sent as a claim, would remove the manual work and is the likely next step |
| OQ-5 | How does plow learn which versions of sluice and vizzori run? Neither has an operation that says so. | PLOW-INSTALLATION | sluice owner, vizzori owner | it does not: they show the version the version set names, with the state `unknown`, until each product gets such a read in a feature of its own |
| OQ-6 | Does one console serve several installations, as one Rancher serves several clusters? | `getInstallation` | family owner | no: one console for each installation. Nothing here prevents it later, because the console holds no right in any of them |
| OQ-7 | How long may a token and a session live? | PLOW-SIGN-IN, PLOW-ARCH-CONSOLE-NO-RIGHT | plow owner | a token 15 minutes, a session 12 hours. The token's life is how long a lost group still works |
| OQ-8 | How does a person get a token for the steps command-line interface (CLI)? | PLOW-SIGN-IN | plow owner | a `plow login` command with the OAuth 2.0 device authorization grant, as FEAT-2 has for `sluice login`; it comes with the CLI's own feature |
| OQ-9 | Is the second administrator's confirmation on or off by default? | PLOW-CONFIG-SENSITIVE | family owner | off: with one administrator nobody could confirm. A company turns it on |
| OQ-10 | Is anybody told when a sensitive change is made? | PLOW-CONFIG-SENSITIVE | plow owner | no: the commit and the journal hold it, and the code host can notify people of a push. A notice to the other administrators would show a stolen account sooner |
| OQ-11 | Does each code host let one account push to a protected branch at `maintain`, in one repository only? | PLOW-ARCH-CONFIG-WRITER | plow owner | each platform adapter's own feature finds out; where it cannot, the installation has no config writer and the console hands the patch |
