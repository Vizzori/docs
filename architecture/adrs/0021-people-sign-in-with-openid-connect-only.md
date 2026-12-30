# 21. People sign in through the company's directory, its provider, or accounts of our own

Status: accepted on 2026-12-30: the requirement (a directory, a provider, own accounts, or several of them together), and Keycloak, installed together with vizzori, as the part that checks passwords. The rest of how it is built is a default a person can change. Replaces the text of 2026-12-20, which allowed OpenID Connect only and no local account; it can be read at version [c18f80c](https://github.com/Vizzori/docs/blob/c18f80c/architecture/adrs/0021-people-sign-in-with-openid-connect-only.md)
Date: 2026-12-30

## Context

vizzori gets a page of its own ([0025](0025-the-page-has-a-repository-of-its-own.md)), and people
sign in before they see it. Companies keep their people in different places: a directory that
speaks the Lightweight Directory Access Protocol (LDAP), FreeIPA, which is such a directory with
more around it, or a sign-in provider such as Keycloak. A small team may have none of these. And one
company may need several at once, for example when a contractor is not in the directory.

The earlier text of this decision sent everyone through a provider and allowed no local account. A
team without a directory and a provider could not sign in at all.

Two things from it still hold. A part that people reach from their browsers must not collect the
company's passwords. And speaking LDAP, keeping hashes and asking for a second factor is work that
ready-made programs already do.

What Keycloak can do was read in [its manual](https://www.keycloak.org/docs/latest/server_admin/) on
2026-12-30, and not tried:

| What we need | What the manual says |
|---|---|
| A directory, and FreeIPA | It connects LDAP servers, and FreeIPA through LDAP or through SSSD |
| Accounts of our own | It keeps users itself, and looks among them before it asks a directory |
| Another provider | It passes people on to other OpenID Connect providers |
| A second factor | One-time codes and passkeys. For people from a directory it can keep the second factor itself |
| One way is down | Its own accounts go on working. If a directory fails during the search, the next directory is not asked |

## Decision

- **An installation chooses the ways its people sign in:** the company's directory (LDAP, FreeIPA),
  a provider the company runs, accounts of vizzori's own, or any of them together. The requirements
  are in [FEAT-5](../../features/FEAT-5-sign-in/intent.md).
- **One part asks for passwords, and it holds no right in vizzori.** This is the sign-in window. It
  is Keycloak, installed together with vizzori, pinned by digest and dressed in vizzori's look.
- **The closed part learns who a person is through OpenID Connect only,** from one issuer: our
  sign-in window, or the company's own provider when the company needs no other way. It has no code
  for a directory or for passwords.
- **People and groups are named by ids that do not change,** never by a name, a path or a login. A
  name can be given to another group, and a login to another person, and the right would go with it.
- **Accounts from two ways are two people** until somebody has signed in to both, or an administrator
  joins them. An equal e-mail address proves nothing.
- **Giving the right of an administrator is a weaker setting.** On the page it waits for a second
  person.
- **Own accounts are created by an administrator, or by whoever runs the service.** The first one is
  created by a command on the server, and so is one that is needed while the directory is away.

## Consequences

- One more program runs beside the closed part. A company that already runs a provider and needs no
  other way does without it.
- The sign-in window signs who people are, so it is as sensitive as the closed part. It is updated
  and backed up with it.
- Own accounts make us answer for passwords: their hashes, lost ones, people who left. In a company
  with a directory it is best to keep them for administrators in an emergency and for people the
  directory does not know.
- With several directories one that is down can stop the others. The first version connects one.
- Keycloak set up the usual way sends the names of groups, not their ids. The LDAP group mapper can
  copy the id of the directory into an attribute of the group, and the
  [User Attribute mapper](https://github.com/keycloak/keycloak/blob/main/services/src/main/java/org/keycloak/protocol/oidc/mappers/UserAttributeMapper.java)
  can send it. FreeIPA has `ipaUniqueID` for this, and other LDAP servers have `entryUUID` (RFC 4530).
  Our installation sets this up; a company with its own Keycloak has to do it itself, and the
  documentation says so first.
- How soon Keycloak notices that a person was locked in FreeIPA is not known. It is tried before
  sign-in is built.
