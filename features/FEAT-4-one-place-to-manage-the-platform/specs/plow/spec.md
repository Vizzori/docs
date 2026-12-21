---
owner: ybotok
---

# plow — sign-in and managing the platform

## Purpose

People sign in to plow with the account their company already gave them: through Keycloak or any
other OpenID Connect (OIDC) provider, or with their FreeIPA or LDAP account through a
[sign-in broker](../../glossary/sign-in-broker.md). Their groups give them their roles. In the
console a platform administrator then sees who has which role, what is installed and what a
repository still lacks before its first task, and changes the company's config. plow's core checks
each change against the person's role, applies it at once and keeps it as a commit in the company's
config repository ([the decision](../../../../architecture/adrs/0022-the-core-applies-the-changes-people-make.md)).

## ADDED Requirements

### Requirement: A person signs in through the one provider the installation names
Requirement-ID: PLOW-SIGN-IN
Operations: getMyAccess

Whatever a company keeps its people in, plow sees one thing: a short-lived token of one issuer.

- An installation SHALL name one OIDC issuer, the audience that is plow's own at it, and the one claim that carries the person's groups.
- The core SHALL read the values of that claim as stable ids of groups, and SHALL compare them with the company layer exactly, never by a name or a path.
- The core SHALL refuse with 401 `identity_invalid` a token of another issuer, for another audience, past its expiry, or issued to live longer than 15 minutes.
- A token with no group claim SHALL give the person only the roles given to them by their own stable id.
- When the core holds no key that matches a token and the provider does not answer, the core SHALL refuse the call with 409 `precondition_failed`.
- Tasks, attempts, sweeps and commands written as comments SHALL go on while the provider does not answer.

#### Scenario: A group from Keycloak gives a role
- **Given** a Keycloak that sends the stable ids of a person's groups, and a company layer that gives `team_lead` of `payments-core` to one of those ids
- **When** the person signs in and calls getMyAccess
- **Then** plow answers 200 with the role `team_lead` and the scope `payments-core`

#### Scenario: A group sent by name gives nothing
- **Given** a Keycloak that sends group names, and a company layer that gives `platform_admin` to the stable id of the group `platform`
- **When** a member of that group calls getMyAccess
- **Then** plow answers 200 with no role

#### Scenario: A lost group is a lost role
- **Given** a person whose role comes from a group, and who was taken out of that group
- **When** the token they held expires and they call with a renewed one
- **Then** getMyAccess no longer lists the role

#### Scenario: Tokens the core does not take
- **Given** <token>
- **When** a person calls getMyAccess with it
- **Then** plow answers <status> with the code <code>

| token | status | code |
|---|---|---|
| a token of another issuer | 401 | identity_invalid |
| a token whose audience is sluice | 401 | identity_invalid |
| a token issued to live 24 hours | 401 | identity_invalid |
| a token signed with a key the core does not hold, while the provider does not answer | 409 | precondition_failed |

### Requirement: A FreeIPA or LDAP account signs in through the sign-in broker
Requirement-ID: PLOW-SIGN-IN-DIRECTORY

A company with a directory and no OIDC provider needs nothing else to sign its people in.

- plow's packaging SHALL offer a sign-in broker that is off unless the installation turns it on, with one ready profile for FreeIPA and one for other LDAP servers.
- The broker SHALL reach the directory only over Transport Layer Security (TLS) with a certificate it checks. The packaging SHALL refuse to install a broker configured otherwise.
- The broker SHALL send people and groups by the directory's stable id: `ipaUniqueID` in the FreeIPA profile, `entryUUID` in the LDAP profile. It SHALL never send a login or a group name in their place.
- The broker SHALL read the person and their groups from the directory again each time it renews a token, and SHALL renew none for a person who is gone or whose account is locked. A renewed token SHALL carry either no time of sign-in or the time at which the person last gave their password.
- The account with which the broker reads the directory SHALL only read, and only the broker SHALL hold it.

#### Scenario: A FreeIPA account signs in
- **Given** an installation with the FreeIPA profile, and a company layer that gives `finance` to the `ipaUniqueID` of a group
- **When** a member of that group signs in with their FreeIPA login and password and calls getMyAccess
- **Then** plow answers 200 with the role `finance`

#### Scenario: A locked account loses access within one token
- **Given** a person signed in through the broker, whose FreeIPA account is then locked
- **When** their token expires and the console asks the broker for a new one
- **Then** the broker gives none, and the console asks the person to sign in again

#### Scenario: A reused login is another person
- **Given** a person who had a role by their own stable id and left, and a new person who got the same login
- **When** the new person signs in and calls getMyAccess
- **Then** the answer does not list that role

#### Scenario: A directory without TLS is refused at installation
- **Given** a broker profile that points at the directory without TLS
- **When** an operator installs the packaging
- **Then** the installation fails and names the setting

### Requirement: A person changes the company's config, and the core applies it at once
Requirement-ID: PLOW-CONFIG-APPLY
Operations: applyConfigChange

A setting changed in the console works when the person has saved it, and git remembers who changed
it and why.

- applyConfigChange SHALL take the whole new text of one config file that lives in the company's config repository, the protected head it was written against, a reason and an idempotency key, and SHALL take them only with the `personToken` scheme.
- The core SHALL check the text as proposeConfigChange does (PLOW-CONSOLE-PROPOSE), and SHALL allow each value that changes by this table. A call with one value the caller may not change SHALL be refused whole.

  | Change | Who may make it |
  |---|---|
  | anything in the company's config | `platform_admin` |
  | raising the limit of a pool or a lane, or a team's overflow per person | also an owner of a pool above it; for a lane and for overflow, the team's own pool is the one above |
  | lowering one of those limits | also an owner of that pool or of a pool above it |
  | a role group's allowance | also an owner of the company pool |

- The core SHALL record the request in the journal, with the person's stable id, before it writes, and the result after.
- The code host port SHALL offer one more operation for this, `commitConfig`: one commit on the protected branch of the config repository, made only while the branch is still at the head the call names, and never a forced push.
- The commit SHALL name the person by their stable id, the reason and the change's id. The change SHALL be in force once the core has read it back at the protected head, and the answer SHALL carry that SHA.
- The same idempotency key SHALL give the same answer and never a second commit. When the result of a write is unclear, the core SHALL read the branch's head back instead of writing again.
- A change somebody commits to the config repository themselves SHALL be in force like one made through plow. Who may do that SHALL be the code host's to decide.
- A task in flight SHALL keep the config it pinned, and a tightened bound SHALL apply at once, as for every change of the config (PLOW-ARCH-READ-FROM-BASE).

#### Scenario: A saved limit works at once
- **Given** a platform administrator, and a team with a monthly limit of 1000
- **When** the administrator applies a change that raises the limit to 1500 with the reason "new project"
- **Then** plow answers 200 with the change in force and its SHA, and puts the team to the gateway with the limit 1500
- **And** the config repository holds one new commit that names the administrator and the reason

#### Scenario: An owner cannot raise the limit they are under
- **Given** an owner of the pool of the team `payments-core` who owns no pool above it
- **When** the owner applies a change that raises that team's monthly limit
- **Then** plow answers 403 with the code not_permitted, and the config repository holds no new commit

#### Scenario: Two people edit the same file
- **Given** two administrators who opened the same file at the same head, the first of whom has saved
- **When** the second applies their change against the old head
- **Then** plow answers 409 with the code precondition_failed, and the first change stays

#### Scenario: A lost reply does not apply a change twice
- **Given** a change the core applied, whose answer never reached the console
- **When** the console sends it again with the same idempotency key
- **Then** plow answers with the same SHA, and the config repository holds one commit for it

#### Scenario: Changes the core does not apply
- **Given** <state>
- **When** a platform administrator applies a change
- **Then** plow answers <status> with the code <code>
- **And** the config in force is the one before

| state | status | code |
|---|---|---|
| a text that does not meet the config schema | 409 | precondition_failed |
| a file that lives in a target repository | 409 | precondition_failed |
| a code host that does not answer | 409 | precondition_failed |
| a journal that cannot record the request | 409 | precondition_failed |
| an installation without a config writer | 409 | precondition_failed |

### Requirement: The changes that matter most need a fresh sign-in, and a second person where the company asks for one
Requirement-ID: PLOW-CONFIG-SENSITIVE
Operations: applyConfigChange, confirmConfigChange

A session left open, or stolen, must not be enough to hand the platform over.

- These changes SHALL be sensitive: giving `platform_admin` or `security_owner` to anyone, raising the company pool's limit, loosening a bound or adding a waiver, letting the requesters of a team merge their own tasks (PLOW-RECONCILE), changing which code host account a person is, and switching the second confirmation off.
- The core SHALL apply a sensitive change only when the token's `auth_time` says that the person signed in no more than five minutes before. Otherwise, and for a token with no `auth_time`, it SHALL answer 409 `precondition_failed` with `fresh_sign_in` in `details`, and the console SHALL ask the person to sign in and send the same change again.
- The company layer MAY turn the second confirmation on; it SHALL be off by default. While it is on, a sensitive change SHALL be recorded and not written until another platform administrator confirms it with confirmConfigChange and a fresh sign-in of their own.
- The person who made a change SHALL NOT confirm it. A change nobody confirmed within seven days, or whose file has changed since, SHALL lapse.
- The second confirmation SHALL hold for changes made through plow. It SHALL NOT hold back a commit somebody made in the config repository themselves, where the code host's own rules stand.

#### Scenario: An old session cannot make an administrator
- **Given** a platform administrator who signed in two hours ago
- **When** a change that gives `platform_admin` to another group is applied with their token
- **Then** plow answers 409 with the code precondition_failed and `fresh_sign_in` in the details
- **And** after the administrator signs in again, the same change is in force

#### Scenario: An ordinary change asks for nothing more
- **Given** a platform administrator who signed in two hours ago
- **When** they apply a change that adds a repository to a team
- **Then** plow answers 200 with the change in force

#### Scenario: A second administrator confirms
- **Given** a company with the second confirmation on, and a raise of the company pool's limit that one administrator made
- **When** another platform administrator confirms it with a fresh sign-in
- **Then** plow answers 200 with the change in force, and the commit names both

#### Scenario: Confirmations the core does not take
- **Given** a sensitive change that waits for a confirmation
- **When** <caller> confirms it
- **Then** plow answers <status> with the code <code>, and the change still waits

| caller | status | code |
|---|---|---|
| the person who made it | 403 | not_permitted |
| an owner of the company pool who is not a platform administrator | 403 | not_permitted |
| another platform administrator who signed in an hour ago | 409 | precondition_failed |

### Requirement: Everybody's access is visible in one place
Requirement-ID: PLOW-ACCESS-GRANTS
Operations: listAccessGrants, applyConfigChange

An administrator can answer "who may see or change this, and why" without reading a file of ids.

- listAccessGrants SHALL answer a platform administrator every [access grant](../../glossary/access-grant.md) of the company layer at its protected head: the role, its scope, the stable id of the group or the person, the commit that brought it, and when the core last accepted a token that carried that id.
- A grant SHALL be given and taken away as any change of the config is (PLOW-CONFIG-APPLY). The core SHALL refuse a change that would leave no grant of `platform_admin`.
- The time a token last carried an id SHALL be kept outside the journal, because a read adds nothing to the journal (PLOW-STEPS-CLI).
- The first platform administrator SHALL be named in the first company layer, which whoever installs plow writes in git.

#### Scenario: A person cannot make themselves an administrator
- **Given** a team lead who is not a platform administrator
- **When** the team lead applies a change that gives them `platform_admin`
- **Then** plow answers 403 with the code not_permitted, and the grants are as before

#### Scenario: An id that no token ever carried stands out
- **Given** a grant to a group whose id was mistyped
- **When** a platform administrator calls listAccessGrants
- **Then** the grant shows no time at which a token carried its id

#### Scenario: The last administrator cannot be removed
- **Given** a company layer with one grant of `platform_admin`
- **When** an administrator applies a change that removes it
- **Then** plow answers 409 with the code precondition_failed, and the grant stays

#### Scenario: Only an administrator reads the grants
- **Given** a team lead who is not a platform administrator
- **When** the team lead calls listAccessGrants
- **Then** plow answers 403 with the code not_permitted

### Requirement: The installation shows its parts, its versions and which changes are not in force
Requirement-ID: PLOW-INSTALLATION
Operations: getInstallation

An administrator sees the platform as it is, not as somebody remembers installing it.

- getInstallation SHALL answer a platform administrator with the version set the installation was deployed from, and for each part (plow's core, daemon and console, sluice, vizzori) the version that set names, the version the part itself reported, and the state `match`, `mismatch` or `unknown`.
- A part that reported no version SHALL show as `unknown`, never as `match`.
- It SHALL answer the sign-in issuer, and when the core last fetched its keys.
- It SHALL answer the SHA of the company layer in force, whether the installation has a config writer, every change that waits for a second confirmation (PLOW-CONFIG-SENSITIVE), and every team the gateway refused, with its reason (PLOW-BUDGET-TREE).
- It SHALL read only what plow already holds, SHALL start, install and change nothing, and SHALL add nothing to the journal.

#### Scenario: A part left behind by an upgrade stands out
- **Given** an installation deployed from a new version set, whose daemon still runs the version before
- **When** a platform administrator calls getInstallation
- **Then** the daemon shows the state `mismatch` with both versions

#### Scenario: A version nobody reported is unknown
- **Given** a sluice that has told plow no version
- **When** a platform administrator calls getInstallation
- **Then** sluice shows the version the version set names, and the state `unknown`

#### Scenario: A saved change the gateway refused does not look applied
- **Given** a change that is in the config, and a gateway that refused the team it changed
- **When** a platform administrator calls getInstallation
- **Then** the team shows as refused, with the gateway's reason

#### Scenario: Only an administrator reads the installation
- **Given** a member of a team who is not a platform administrator
- **When** the member calls getInstallation
- **Then** plow answers 403 with the code not_permitted

### Requirement: A repository shows what it still lacks before its first task
Requirement-ID: PLOW-ONBOARDING
Operations: getRepositoryReadiness

Adding a team is a list of steps with an owner for each, not a series of refused attempts.

- getRepositoryReadiness SHALL answer the [readiness](../../glossary/readiness.md) of one repository as these steps, in this order, each `done`, `missing` or `unknown`, with who can do it and where:

  | Step | Done when |
  |---|---|
  | `code_host_access` | plow's bot account reaches the repository through the code host port |
  | `protected_branch` | the code host port proves the protected head of the branch plow serves |
  | `team_in_config` | the company layer gives the repository to a team |
  | `team_in_gateway` | sluice took the last put of that team |
  | `attempts_repository` | the team's attempts repository passes its hardening check |
  | `trusted_repository` | the team's trusted repository passes its hardening check |

- The repository SHALL be ready only when every step is `done`. A step plow could not check SHALL be `unknown`, and SHALL NOT count as done.
- The answer SHALL list the capabilities the repository's adapters lack and the feature each turns off, apart from the steps, because a lacking capability stops no task.
- It SHALL answer a platform administrator, and a lead of the team the company layer gives the repository to. It SHALL refuse anyone else with 403 `not_permitted`, whether or not the repository exists.
- plow SHALL create no repository and change no setting of the code host or the CI for a step. Where a step is a change of the company layer, the console SHALL offer to make it there and then (PLOW-CONFIG-APPLY).

#### Scenario: A new repository shows its next step
- **Given** a repository the bot account reaches, with a protected branch, that no team of the company layer holds
- **When** a platform administrator calls getRepositoryReadiness
- **Then** `code_host_access` and `protected_branch` are done, `team_in_config` is missing with the config repository as the place to do it, and the repository is not ready

#### Scenario: A check that could not be done is not a pass
- **Given** a repository whose every other step is done, and a CI that does not answer the hardening check of the trusted repository
- **When** a platform administrator calls getRepositoryReadiness
- **Then** `trusted_repository` is unknown, and the repository is not ready

#### Scenario: A repository the caller does not answer for
- **Given** a lead of another team
- **When** the lead calls getRepositoryReadiness
- **Then** plow answers 403 with the code not_permitted
