---
owner: ybotok
---

# vizzori: who a person is, for the page

## Purpose

The page asks the closed part of vizzori two things before anything else: who is looking, and what
may they do. The closed part answers from the session that signing in opened, and ends that session
when the person leaves.

## ADDED Requirements

### Requirement: A person learns who they are here and what they may do
Requirement-ID: ACCOUNT-ME
Operations: getMe

- vizzori SHALL tell a signed-in person their name, the way they signed in, until when their session lasts, and what they may do.
- To an administrator it SHALL also name the own accounts whose name the directory has too (SIGNIN-OWN-ACCOUNTS of FEAT-5). When this could not be asked, it SHALL say so.
- What they may do SHALL be true at the moment of the answer, and not when they signed in.
- Without a session vizzori SHALL refuse, and SHALL say nothing about the installation or its people.

#### Scenario: A right that was taken away
- **Given** an administrator who is signed in
- **When** they are taken out of the group of administrators, and the configured time has passed
- **Then** the next answer no longer says that they may change settings

#### Scenario: Nobody is signed in
- **Given** a browser without a session
- **When** it asks who is there
- **Then** the answer is 401, and names no person and no group

### Requirement: Signing in starts from any page, and ends with one call
Requirement-ID: ACCOUNT-SIGN-OUT
Operations: startSignIn, signOut

- vizzori SHALL have one address that sends a person to the sign-in window and brings them back to the page they came from. An address outside vizzori SHALL be replaced by the start page.
- Signing out SHALL end the session at once, and SHALL also end it in vizzori's own sign-in window. It SHALL NOT sign the person out of the company's provider.
- Signing out without a session, or twice, SHALL give the same answer as signing out once.

#### Scenario: Signing in again after signing out
- **Given** a person who signed in with an own account and has signed out
- **When** they choose to sign in
- **Then** they are asked for the password again

#### Scenario: Back to where they were
- **Given** a person who opened a page of vizzori and has no session
- **When** they sign in
- **Then** they are on that page
