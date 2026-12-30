---
owner: ybotok
---

# vizzori: sign-in

## Purpose

People sign in to vizzori before they see anything. A company chooses how: with the names and
passwords of its own directory, through a sign-in provider it already runs, with accounts kept in
vizzori itself, or with several of these at once. Whichever way a person comes, vizzori knows who
they are, and lands them on their own start page. Signing in by itself gives no right to change
anything.

## ADDED Requirements

### Requirement: The company chooses the ways its people sign in
Requirement-ID: SIGNIN-WAYS

There are three ways: the company's directory, a sign-in provider, and vizzori's own accounts.

- An administrator SHALL be able to turn on any one way, and any of them together.
- The sign-in window SHALL show only the ways that are on: a name and a password when the directory or own accounts are on, and one button for each provider.
- Turning a way on or off SHALL need a change of settings only, and no change of code.
- vizzori SHALL refuse a change that would leave no administrator able to sign in, and SHALL say why.
- When one way does not answer, the others SHALL go on working, and the window SHALL say which one does not answer.

#### Scenario: All three ways at once
- **Given** an installation with a directory, a provider and own accounts turned on
- **When** a person opens the sign-in window
- **Then** it shows one form with a name and a password, and a button for the provider
- **And** the form accepts both a name from the directory and an own account

#### Scenario: Only a provider
- **Given** an installation where only a provider is turned on
- **When** a person opens the sign-in window
- **Then** it shows the button of the provider, and no fields for a name and a password

#### Scenario: The directory is down
- **Given** an installation with a directory and own accounts, and a directory that does not answer
- **When** a person signs in with an own account
- **Then** they are signed in
- **And** the window says that the directory does not answer

#### Scenario: The last way in cannot be turned off
- **Given** an installation whose only administrator signs in with an own account
- **When** somebody turns own accounts off
- **Then** the change is refused, and the reason is named

### Requirement: People sign in with the name and password of the company's directory
Requirement-ID: SIGNIN-DIRECTORY

The directory speaks the Lightweight Directory Access Protocol (LDAP). FreeIPA is such a directory.

- A person SHALL sign in with the name and the password they have in the directory.
- vizzori SHALL read the person's name, e-mail address and groups from the directory, and SHALL write nothing to it.
- A person who is locked or deleted in the directory SHALL NOT be able to sign in.
- When the directory does not answer, its people SHALL NOT be signed in from anything remembered earlier.

#### Scenario: A person from FreeIPA
- **Given** an installation connected to FreeIPA, and a person who has an account there
- **When** they enter the name and the password they use in the company
- **Then** they are signed in, and vizzori knows their groups in FreeIPA

#### Scenario: A locked account
- **Given** a person whose account was locked in the directory
- **When** they enter the right password
- **Then** they are not signed in

### Requirement: People sign in through a provider the company already runs
Requirement-ID: SIGNIN-PROVIDER

A sign-in provider is a program that checks people for many others. Keycloak is one.

- vizzori SHALL accept any provider that speaks OpenID Connect (OIDC), and SHALL depend on none of them.
- The password and the second factor SHALL be asked by the provider, in its own window.
- When the person refuses there, or the provider reports an error, vizzori SHALL return them to the sign-in window and say what happened.

#### Scenario: Through the company's Keycloak
- **Given** an installation connected to the company's Keycloak
- **When** a person chooses its button and signs in there
- **Then** they come back to vizzori signed in, and have typed no password into vizzori

#### Scenario: A provider of another maker
- **Given** a provider that speaks OpenID Connect and is not Keycloak
- **When** an administrator enters its address and its client in the settings
- **Then** people sign in through it, and vizzori's code did not change

### Requirement: vizzori can keep accounts of its own
Requirement-ID: SIGNIN-OWN-ACCOUNTS

A team without a directory and without a provider can use vizzori too.

- On the page only an administrator SHALL create an own account. Whoever runs the service SHALL be able to create one by the command on the server. Nobody SHALL be able to register by themselves.
- The first administrator SHALL be created by a command on the server.
- The person SHALL set their password themselves, through a link that works once and for a limited time. A forgotten password is replaced the same way.
- No account SHALL come with a password that is the same in every installation.
- An administrator SHALL be able to lock an own account. Its sessions end at once.
- An own account with the name of a person of the directory SHALL be refused when it is created. When the directory does not answer, the name cannot be checked: on the page the account SHALL be refused with this reason, and the command on the server SHALL still create it, marked as not checked, so that an installation whose directory is away can get a way in.
- A name can still be in both places: the account was made unchecked, or the directory got the name later. Until the own account is renamed, the form SHALL take its password, and the person of the directory cannot sign in. No account SHALL be locked for it.
- While a name is in both places, the start page of an administrator and the answer to whether the service can work SHALL say so and name the own account. The service SHALL go on working.
- An administrator on the page, and whoever runs the service by the command on the server, SHALL be able to rename an own account. It SHALL keep its id and its rights.

#### Scenario: A new person in a team without a directory
- **Given** an installation with own accounts only
- **When** an administrator creates an account and hands over its link
- **Then** the person sets a password and signs in
- **And** the same link does not work a second time

#### Scenario: A name that the directory has
- **Given** an installation with a directory and own accounts, and a person `anna` in the directory
- **When** an administrator creates an own account with the name `anna`
- **Then** it is refused, and the reason is named
- **And** the person from the directory signs in as before

#### Scenario: A way in while the directory is away
- **Given** an installation with a directory and own accounts, and a directory that does not answer
- **When** whoever runs the service creates an own account by the command on the server
- **Then** the account is created and marked as not checked
- **And** a person signs in with it

#### Scenario: The same name in the directory
- **Given** an own account `anna`, and a directory that has a person `anna` too, because the account was made unchecked or the directory got the name later
- **When** somebody enters `anna` in the form
- **Then** only the password of the own account is accepted
- **And** the start page of an administrator and the answer to whether the service can work name the account
- **And** once the own account is renamed, the person of the directory signs in with their own password

#### Scenario: Registering by oneself
- **Given** an installation with own accounts turned on
- **When** a stranger opens the sign-in window
- **Then** nothing there lets them create an account

### Requirement: The same name in two places is two people
Requirement-ID: SIGNIN-SEPARATE-PEOPLE

With several ways on, a name or an address alone does not prove who somebody is.

- vizzori SHALL tell people apart by the way they came and by the id they have there, never by a name or an e-mail address.
- Accounts from two ways SHALL become one person only when somebody has signed in to both, or when an administrator joins them.
- The history of changes SHALL name the way next to the person's name.

#### Scenario: An own account with somebody else's address
- **Given** an administrator who signs in through the company's provider
- **When** another person gets an own account with the same e-mail address and signs in with it
- **Then** they do not get the rights of that administrator

### Requirement: Signing in gives no right to change anything
Requirement-ID: SIGNIN-NO-RIGHT-BY-DEFAULT

Who somebody is and what they may do are two questions.

- A person whom nobody gave a right SHALL see their own start page and what applies to them, and SHALL NOT be able to change anything that is shared.
- Rights SHALL come from groups of the directory or the provider that an administrator named in the settings. For an own account an administrator gives them.
- Giving a person or a group the right of an administrator SHALL count as a weaker setting (COMPANY-WEAKER of FEAT-9). On the page it SHALL wait for a second person; by the command on the server it counts at once. Until the settings store of FEAT-8 is there, it SHALL be given only by the command.
- Joining two accounts, of which only one has this right, SHALL count as giving it.
- A person taken out of such a group SHALL lose the right within the configured time, 15 minutes by default.

#### Scenario: The first visit
- **Given** a person who has an account in the directory and is in no group that the settings name
- **When** they sign in for the first time
- **Then** they see their own start page
- **And** a request of theirs to change review settings is refused

#### Scenario: A second administrator
- **Given** an installation with one administrator
- **When** they create an own account for another person on the page and give it the right of an administrator
- **Then** the other person can sign in and has no such right yet
- **And** they have it once whoever runs the service has confirmed it by the command on the server

### Requirement: An administrator has a second factor
Requirement-ID: SIGNIN-SECOND-FACTOR

A stolen password alone must not be enough to change how a company reviews.

- An administrator SHALL have a second factor, whichever way they come. A way that cannot show that one was used SHALL NOT give the right to make a setting weaker, and the settings of sign-in SHALL say so.
- For everyone else an administrator SHALL be able to turn a second factor on.

#### Scenario: A provider that does not say it
- **Given** a provider that does not tell vizzori whether a second factor was used
- **When** an administrator who came through it makes a setting weaker
- **Then** it is refused, and the reason is named
- **And** the settings of sign-in say next to this provider that it gives no right to make a setting weaker

#### Scenario: An administrator from the directory
- **Given** an administrator who signs in with the name and the password of the directory
- **When** they sign in for the first time
- **Then** they have to set up a second factor before they can change anything

### Requirement: A refused sign-in tells an attacker nothing
Requirement-ID: SIGNIN-REFUSAL

The sign-in window is open to anyone who can reach it, so its answers give nothing away.

- A wrong name and a wrong password SHALL get the same answer.
- After the configured number of wrong passwords in a row for one account, 5 by default, each next attempt SHALL have to wait longer. The account SHALL NOT be locked for good by it.
- Every sign-in and every refusal SHALL be recorded with its time and its way, without the password.

#### Scenario: Guessing names
- **Given** a name that exists nowhere and a name that exists
- **When** somebody tries each with a wrong password
- **Then** both answers are the same

### Requirement: After signing in a person lands on their own start page
Requirement-ID: SIGNIN-START

The start page is where a person begins, whichever way they came.

- After signing in, a person SHALL land on their own start page, or on the page of vizzori they asked for before signing in.
- vizzori SHALL never send a person to an address outside itself after sign-in, whatever the link they came by says.
- A person SHALL be able to sign out from any page.

#### Scenario: From the sign-in window
- **Given** a person who opened vizzori without being signed in
- **When** they sign in
- **Then** they are on their own start page, and it shows their name

#### Scenario: A link that leads away
- **Given** a link to the sign-in window that names an address of another site as the place to return to
- **When** a person signs in by it
- **Then** they are on their own start page, and not on that site
