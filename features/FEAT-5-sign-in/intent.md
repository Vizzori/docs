---
feature: FEAT-5
title: Sign-in
status: proposed
owner: ybotok
---

# Sign-in

## Why

vizzori gets a page where people see their pull requests and an administrator sets up review. Before
it shows anything, it has to know who is looking.

Teams keep their people in different places. One has a directory, such as FreeIPA. Another runs
Keycloak or a program like it. A small team has neither, and still wants to use vizzori. In many
companies several of these are true at once: staff are in the directory, and a contractor is not.
So the way to sign in is a choice of the installation, and the ways can be combined.

## Scope

**In this feature:**

- three ways to sign in: the company's directory (LDAP, FreeIPA), a provider the company runs
  (Keycloak or any other that speaks OpenID Connect), and accounts of vizzori's own;
- any of them together;
- what happens around it: a way that does not answer, a locked account, signing out;
- the person lands on their own start page.

**Not in this feature:**

- what is on the start page, and which pull requests are whose. That is a feature of its own.
  Signing in does not ask for an account at a code host, because not everyone writes code;
- the roles people have. They are thought through separately, later. Until then this feature knows
  an administrator and everyone else;
- who may change which settings, and which changes need a fresh sign-in or a second person
  ([FEAT-8](../FEAT-8-the-settings-store/intent.md)).
  Here it is only said that signing in gives no right;
- the calls between the page and the closed part. They are described with the start page;
- signing in from a terminal, and sign-in of agents and services.

## How to read this feature

One product changes, vizzori. Read [specs/vizzori/spec.md](specs/vizzori/spec.md) first: what a
person and an administrator get. Then [specs/vizzori/arch.spec.md](specs/vizzori/arch.spec.md):
where a password may be, and where it may not. The view `feat_5` in [delta.likec4](delta.likec4)
shows who takes part, and `feat_5_vizzori` shows the parts inside.

A clickable mock-up of the sign-in window, in Russian, is in
[a private artifact](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn). The switch above it shows
the window for each way and for all of them together.

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| A company uses the accounts it already has | SIGNIN-DIRECTORY, SIGNIN-PROVIDER | spec.md |
| A team that has neither can use vizzori too | SIGNIN-OWN-ACCOUNTS | spec.md |
| The ways can be combined, and one that is down does not stop the rest | SIGNIN-WAYS, ARCH-SIGNIN-ONE-ISSUER | spec.md, arch.spec.md |
| Combining them lets nobody pass for somebody else | SIGNIN-SEPARATE-PEOPLE, ARCH-STABLE-IDS | spec.md, arch.spec.md |
| Taking over the page or the closed part yields no passwords | ARCH-PASSWORD-PLACE | arch.spec.md |
| Signing in and having a right are two things | SIGNIN-NO-RIGHT-BY-DEFAULT | spec.md |
| A person who left loses access, and guessing does not help | ARCH-SESSION, SIGNIN-REFUSAL | arch.spec.md, spec.md |
| A person begins at their own start page | SIGNIN-START | spec.md |

## Decisions

The family's decision is
[0021](../../architecture/adrs/0021-people-sign-in-with-openid-connect-only.md).

| ID | Decision | Applied in |
|---|---|---|
| D1 | People sign in through the company's directory (LDAP, FreeIPA), through a provider such as Keycloak, with accounts of vizzori's own, or with any of these together (decided on 2026-12-30) | SIGNIN-WAYS, SIGNIN-DIRECTORY, SIGNIN-PROVIDER, SIGNIN-OWN-ACCOUNTS |
| D2 | A person signs in first, and lands on their own start page (decided on 2026-12-30) | SIGNIN-START |
| D3 | The sign-in window looks like that of Grafana: a card in the middle of a dark page, a name and a password, and under them a button for each provider (decided on 2026-12-30) | The mock-up |
| D4 | Keycloak checks the passwords. It is installed together with vizzori and dressed as its sign-in window; vizzori has no code of its own for passwords or directories (decided on 2026-12-30) | ARCH-SIGNIN-ONE-ISSUER, ARCH-PASSWORD-PLACE |
| D5 | Everyone who has an account in a way that is on may sign in. Signing in gives no right to change anything (decided on 2026-12-30; it was question S2) | SIGNIN-NO-RIGHT-BY-DEFAULT |

## Open questions

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| S3 | Who needs a second factor? | SIGNIN-DIRECTORY, SIGNIN-OWN-ACCOUNTS | vizzori owner | Administrators, whichever way they come. For the others it can be turned on |
| S4 | How soon does a person who was locked lose access? | ARCH-SESSION, SIGNIN-NO-RIGHT-BY-DEFAULT | vizzori owner | 15 minutes. Not checked yet with FreeIPA behind Keycloak |
| S5 | The same name is in the directory and among own accounts. Whose password does the form expect? | SIGNIN-WAYS, SIGNIN-SEPARATE-PEOPLE | vizzori owner | That of the own account, because Keycloak looks there first. The person from the directory cannot get in until an administrator renames the own account |
| S6 | Can several directories be connected at once? | SIGNIN-WAYS | vizzori owner | One directory and any number of providers. With several directories in Keycloak, one that does not answer stops the search in the next |
