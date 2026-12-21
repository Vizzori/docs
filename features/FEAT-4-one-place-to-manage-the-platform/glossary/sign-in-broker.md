# Sign-in broker

A small identity provider that plow's packaging can install for a company that has a directory, such
as FreeIPA or another LDAP server, and no OpenID Connect provider. It takes the person's password,
checks it against the directory and signs a token that says who the person is and which groups they
belong to. No product of the family sees the password. A company with Keycloak does not need it.
