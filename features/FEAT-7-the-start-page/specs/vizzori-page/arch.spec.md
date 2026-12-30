---
owner: ybotok
---

# vizzori-page: architecture

## Purpose

The page is the part of vizzori that most people can reach. So it is built to be worth nothing to
whoever takes it over: it is a set of files, it holds no key, and it knows one address, that of the
closed part. Everything it can do, the person in front of it could do without it.

## ADDED Requirements

### Requirement: The page holds no right
Requirement-ID: ARCH-PAGE-NO-RIGHT

- The page SHALL hold no key: not of a code host, a model provider, the gateway or the closed part.
- It SHALL call the closed part and nothing else, with the session of the person who is looking. It SHALL NOT be able to read that session's cookie.
- Every action on the page SHALL be a call that the person could make without the page.
- The page SHALL NOT decide who may do something. What it hides or shows SHALL only follow what the closed part said.
- It SHALL keep nothing about a person in the browser that outlives the session.

Covers: vizzori-page, svc_page.app, vizzori-page -> vizzori, member -> svc_page.app

#### Scenario: A button that should not be there
- **Given** a person without the right to change settings, and a page changed so that it shows them the button
- **When** they press it
- **Then** the closed part refuses the call

#### Scenario: Looking for a key
- **Given** the image of the page and everything a browser gets from it
- **When** both are searched for keys and tokens
- **Then** none is found

### Requirement: The page is a set of files
Requirement-ID: ARCH-PAGE-FILES

- The image of the page SHALL only hand out files. It SHALL run no code of the page and SHALL reach no other part.
- The page SHALL load nothing from an address outside the installation: no script, no font, no picture, no counter of visitors.
- The image SHALL send a policy that forbids the browser any other source, any script written into a page, and showing the page inside another site.

Covers: svc_page.files, svc_page.app -> svc_page.files

#### Scenario: Without the internet
- **Given** a browser that can reach only the installation
- **When** a person opens the page
- **Then** it works and looks the same as with the internet

### Requirement: The page is built against one released form of the calls
Requirement-ID: ARCH-PAGE-PINNED

- The page SHALL name one release of vizzori, by tag and digest, and SHALL build its client and its stand-in for tests from the OpenAPI file of that release.
- It SHALL use no code of vizzori.
- A field it does not know SHALL NOT break it. A value it does not know SHALL be shown as not known.

Covers: vizzori-page -> vizzori

#### Scenario: A closed part that is one release ahead
- **Given** a closed part whose answer has one field and one value more than the release the page names
- **When** a person opens the page
- **Then** everything else is shown, and the new value is shown as not known

### Requirement: Its repository can be public and holds nothing to steal
Requirement-ID: ARCH-PAGE-REPOSITORY

- The repository SHALL have a protected main branch and named owners of its code.
- Its continuous integration (CI) SHALL hold no key of an installation, of a code host other than its own token for the run, or of a model.
- Libraries SHALL be pinned by a lock file. Installing them SHALL run no script of theirs.
- A release SHALL be an image that is named by its digest.

Covers: svc_page.files

#### Scenario: A harmful library
- **Given** a library that runs a script when it is installed
- **When** the CI of the page installs it
- **Then** the script does not run
