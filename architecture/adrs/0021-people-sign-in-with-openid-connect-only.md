# 21. People sign in with OpenID Connect only, and a directory stands behind a provider

Status: proposed
Date: 2026-12-20

## Context

Companies keep their people in different places: Keycloak, a directory that speaks the Lightweight
Directory Access Protocol (LDAP), FreeIPA, which is such a directory with more around it. plow's
console ([0019](0019-the-console-holds-no-right.md)) and sluice's person edge
([0017](https://github.com/Vizzori/docs/blob/0382362/architecture/adrs/0017-people-reach-models-through-sluice.md), withdrawn on 2026-12-21) both need to know who a person is and which
groups they belong to.

Speaking LDAP ourselves would mean that a person types the company password into our page. The
console is the part people reach from their browsers, and whoever took it would then collect
passwords, which is worse than any right we kept out of it. plow and sluice would each need the
same LDAP code, and plow's core would have to sign tokens for people, which makes it an identity
provider.

What a provider sends differs too, and it was read in the sources on 2026-12-20:

| Provider | Who it is for | Groups as stable ids |
|---|---|---|
| Keycloak, also in front of LDAP or FreeIPA | a company that runs it already | not with the Group Membership mapper, which sends [a name or a path](https://github.com/keycloak/keycloak/blob/main/services/src/main/java/org/keycloak/protocol/oidc/mappers/GroupMembershipMapper.java). The LDAP group mapper copies the directory's id into an attribute of the group, and the [User Attribute mapper](https://github.com/keycloak/keycloak/blob/main/services/src/main/java/org/keycloak/protocol/oidc/mappers/UserAttributeMapper.java), multivalued and aggregated, sends that attribute of every group |
| Dex, in front of LDAP or FreeIPA | a company with a directory and no provider | yes: the group attribute it sends is [a setting](https://github.com/dexidp/dex/blob/master/connector/ldap/ldap.go) |

FreeIPA gives every group an `ipaUniqueID` that [any client may read](https://github.com/freeipa/freeipa/blob/master/ipaserver/plugins/group.py).
Other LDAP servers have `entryUUID` (RFC 4530).

## Decision

- **OpenID Connect (OIDC) is the only way a person signs in** to plow and to sluice. An
  installation names one issuer, and each product has an audience of its own at it.
- **No product of the family speaks LDAP or sees a password.** A directory stands behind a
  provider: the company's Keycloak, or a sign-in broker that plow's packaging can install beside
  the core. The broker is Dex, off unless the installation turns it on, pinned by digest in the
  [version set](0010-version-set.md).
- **Groups and people are named by stable ids**, never by a name, a path or a login. A name can be
  given to another group, and a login to another person, and the role would go with it.
- **There is no local account**, not even for an emergency. The console holds no right, so without
  sign-in people lose sight, not control: the conveyor runs on, and `/plow` commands in comments
  go on working, because the code host identifies their authors.

## Consequences

- Keycloak, LDAP and FreeIPA are three installations of one mechanism, not three features.
- A Keycloak set up the usual way gives nobody a role until its group mapper is changed. The
  documentation has to say so first.
- The broker signs tokens for people, so it is as sensitive as any identity provider. A company
  that has one should not install a second.
- The broker checks the password only at sign-in. On renewal Dex reads the person and the groups
  again, not whether the account is locked, so the search filter must leave locked accounts out.
- Dex 2.46 has sessions that can be turned on, and with them it renews from what it
  [remembers](https://github.com/dexidp/dex/tree/v2.46.1/server/grants) instead of reading the
  directory. The packaging leaves them off, or a lost group would go on working. Without them a
  renewed token names no time of sign-in, which is how the core tells it from a fresh one.
