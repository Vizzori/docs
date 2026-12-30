---
owner: ybotok
---

# vizzori: sign-in, architecture

## Purpose

Three ways to sign in must not become three pieces of code that each handle passwords. One part, the
sign-in window, asks for a password and checks it. The closed part, which holds the rights, learns
only the result. The page people look at takes no part in it.

## ADDED Requirements

### Requirement: The closed part knows one way to learn who a person is
Requirement-ID: ARCH-SIGNIN-ONE-ISSUER

- The closed part SHALL learn who a person is through OpenID Connect only, from one issuer that the installation names. The issuer is vizzori's own sign-in window, or the provider of a company that needs no other way.
- The closed part SHALL contain no code for a directory, for own accounts or for one particular provider.
- Whether a name is in the directory SHALL be asked of the sign-in window, and an own account SHALL be created, renamed and locked there. The closed part SHALL only pass the question on.
- When the issuer does not answer, nobody new SHALL be signed in. Reviews, and the commands on the server, SHALL go on working.

Covers: vizzori, svc_vizzori.closedPart, member -> svc_vizzori.closedPart, svc_vizzori.closedPart -> svc_vizzori.signin, svc_vizzori.closedPart -> companyProvider, svc_vizzori.signin -> companyProvider

#### Scenario: Another way without another release
- **Given** an installation with own accounts only
- **When** the company's directory is turned on as well
- **Then** the closed part runs the same code and the same settings as before

### Requirement: A password is seen by the sign-in window and by nothing else
Requirement-ID: ARCH-PASSWORD-PLACE

- A password SHALL be typed only into the sign-in window or into the company's provider. The page and the closed part SHALL never receive one.
- A password of the directory SHALL be passed to the directory and SHALL NOT be stored.
- A password of an own account SHALL be stored only as a slow, salted hash.
- The connection to the directory SHALL be encrypted, and SHALL be refused when the directory's certificate cannot be checked.
- The account that reads the directory SHALL have no right to write to it.
- No password SHALL appear in a log, an error or a record.

Covers: member -> svc_vizzori.signin, svc_vizzori.signin, svc_vizzori.accounts, svc_vizzori.signin -> svc_vizzori.accounts, svc_vizzori.signin -> companyDirectory, companyDirectory

#### Scenario: Looking for a password
- **Given** a person of the directory who has just signed in with a password made for this test
- **When** the logs, the databases and the traffic of the closed part are searched for it
- **Then** it is found nowhere

#### Scenario: A directory without encryption
- **Given** a directory that offers no encrypted connection
- **When** an administrator connects it
- **Then** the connection is refused, and the reason is named

### Requirement: People and groups are named by ids that do not change
Requirement-ID: ARCH-STABLE-IDS

A name can be given to another group, and a login to another person, and the right would go with it.

- A right SHALL be tied to the id of a group or of a person, never to a name, a path or a login.
- A provider or a directory that sends no such id for groups SHALL give nobody a right, and the settings SHALL say what is missing.

Covers: svc_vizzori.closedPart, companyProvider

#### Scenario: A login is given to a new person
- **Given** an administrator who left the company, and a new person who got the same login
- **When** the new person signs in
- **Then** they have no right of an administrator

### Requirement: A session can be ended and cannot be borrowed
Requirement-ID: ARCH-SESSION

- The browser SHALL hold only a session cookie that scripts of the page cannot read.
- Signing out, and locking an own account, SHALL end the session on the server, so that a copy of the cookie opens nothing.
- A session SHALL end within the configured time, 15 minutes by default, after the person was locked or deleted in the directory or at the provider.
- A request that another site makes in the person's browser SHALL change nothing.

Covers: svc_vizzori.sessions, svc_vizzori.closedPart -> svc_vizzori.sessions

#### Scenario: A copied cookie after signing out
- **Given** a copy of a person's session cookie
- **When** the person signs out, and the copy is used
- **Then** the request is answered as if nobody were signed in

#### Scenario: A person leaves the company
- **Given** a person who is signed in through the directory
- **When** their account is locked there
- **Then** within 15 minutes their session opens nothing
