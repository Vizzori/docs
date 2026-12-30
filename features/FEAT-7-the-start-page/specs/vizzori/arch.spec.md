---
owner: ybotok
---

# vizzori: the calls of the page, architecture

## Purpose

The closed part is the only thing the page talks to. It never trusts the page: each call is decided
for the person who makes it, as if there were no page. And because the page is released from a
repository of its own, the form of the calls is published, and changes slowly.

## ADDED Requirements

### Requirement: Each call is decided for the person who makes it
Requirement-ID: ARCH-API-DECIDES

- Every call of the page's interface SHALL need a session, except the one that starts signing in. Without one it SHALL be refused with 401.
- The closed part SHALL check the right of the person anew for each call, and SHALL refuse with 403 what they may not do.
- A call that changes something SHALL be refused when it was sent from the page of another site.
- A person with a session SHALL be able to make every call without the page, with the same result.
- A refusal SHALL have a code that does not change with the wording, and SHALL NOT tell a person about things they may not see.

Covers: vizzori, svc_vizzori.closedPart, vizzori-page -> vizzori

#### Scenario: Without the page
- **Given** a person with a session, and no page installed
- **When** they make the same call with a program of their own
- **Then** the answer is the same

#### Scenario: From another site
- **Given** a person who is signed in and opens the page of a stranger
- **When** that page sends the call that signs them out
- **Then** it is refused, and they are still signed in

### Requirement: The form of the calls is published and changes slowly
Requirement-ID: ARCH-API-PUBLISHED

- Each release of vizzori SHALL carry the page's interface as an OpenAPI file. The closed part SHALL be tested against that file.
- A change of the form SHALL keep the old one working until the page that the release installs no longer uses it, and for one release at least.
- vizzori SHALL use no code of the page.

Covers: vizzori-page -> vizzori

#### Scenario: A page one release behind
- **Given** a closed part of the newest release, and the page of the release before
- **When** a person signs in and opens the start page
- **Then** everything on it works

### Requirement: The page is installed with vizzori, and only for the company
Requirement-ID: ARCH-PAGE-SERVED

- The files that install the server SHALL name the image of the page by its digest.
- The page and the closed part SHALL be reached under one address, so that the session is sent nowhere else.
- By default that address SHALL be reachable only inside the company's network, and only over an encrypted connection.

Covers: vizzori-page, vizzori-page -> vizzori

#### Scenario: From outside
- **Given** an installation with the default settings
- **When** somebody opens its address from outside the company's network
- **Then** nothing answers
