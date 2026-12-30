---
owner: ybotok
---

# vizzori-page

## Purpose

vizzori-page is what people see of vizzori in a browser. After signing in, a person lands on their
own start page: who they are, what they may do, and the sections open to them. The page shows what
the closed part of vizzori tells it and passes on what a person decides. It decides nothing itself.

It says when it does not know something, it never turns the words of an agent into anything but text,
and it can be used without a mouse and on a phone.

## ADDED Requirements

### Requirement: A person begins at a page of their own
Requirement-ID: PAGE-START

The first thing a person sees is about them, and not about the installation.

- The start page SHALL show the person's name, the way they signed in, and what they may do, in words and not as names of rights.
- It SHALL offer only the sections the person can open.
- A section that does not exist yet SHALL be named "later", without a number or an example that looks real.
- The start page SHALL NOT ask for an account at a code host.
- To an administrator it SHALL say which own accounts have a name that the directory has too, that the person of the directory cannot sign in until the account is renamed, and how it is renamed. When this could not be asked, it SHALL say so.
- Where the person's pull requests can be shown, they SHALL come before everything else.

#### Scenario: The first visit
- **Given** a person who has an account and no right to change anything
- **When** they sign in for the first time
- **Then** they see their own name, and that they can look and not change
- **And** nothing asks them for a login at GitHub or GitLab

#### Scenario: An administrator
- **Given** a person who is an administrator
- **When** they open the start page
- **Then** it says that they may change settings

#### Scenario: One name in two places
- **Given** an own account whose name the directory has too
- **When** an administrator opens the start page
- **Then** it names the account and says that the person of the directory cannot sign in until it is renamed
- **And** a person who is no administrator sees nothing about it

### Requirement: What could not be read is said, and not guessed
Requirement-ID: PAGE-NOT-KNOWN

A wrong number is worse than none, because people act on it.

- A value that could not be read SHALL be shown as not known, and never as zero, as an empty list or as the last value seen.
- A number that changes over time SHALL say when it was read.
- When one part of a page could not be read, the other parts SHALL still be shown.
- When the closed part does not answer, the page SHALL say so, and SHALL offer to try again.

#### Scenario: The closed part is silent
- **Given** a person who is signed in
- **When** the closed part stops answering and they open the start page
- **Then** the page says that it does not know, and offers to try again
- **And** it shows no number

### Requirement: Words of agents and of strangers are only text
Requirement-ID: PAGE-PLAIN-TEXT

Whoever opens a pull request can choose what an agent writes, and so what a person sees.

- Text that came from an agent, from a pull request or from a person SHALL be shown as plain text. Markup in it SHALL be shown as it was written.
- An address in such text SHALL NOT become a link.
- A link SHALL lead only to a page of vizzori, or to an address of the code host that vizzori put together itself.

#### Scenario: A finding with a script in it
- **Given** a finding whose text holds a picture tag with a script
- **When** a person opens the page that shows it
- **Then** they see the tag as text, and nothing runs

### Requirement: Nobody needs a mouse, a big screen or good eyes
Requirement-ID: PAGE-FOR-EVERYONE

- Everything that can be done with a mouse SHALL also be possible with the keyboard alone, and the place of the keyboard SHALL always be visible.
- The page SHALL work on a screen 390 pixels wide without scrolling sideways.
- Every control SHALL have a name that a screen reader can say.
- Text SHALL have at least the contrast that level AA of the Web Content Accessibility Guidelines (WCAG) asks for. A colour SHALL never be the only sign of a state.

#### Scenario: Only the keyboard
- **Given** a person who uses no mouse
- **When** they go through the start page with the Tab and Enter keys
- **Then** they reach every section and can sign out

### Requirement: A person can leave, and leaves nothing behind
Requirement-ID: PAGE-LEAVE

- Every page SHALL offer to sign out.
- After signing out the page SHALL show nothing about the person, also when they go back in the browser.
- When a session has ended by itself, the page SHALL say so and lead to the sign-in window, and afterwards back to where the person was.

#### Scenario: The next person at the same computer
- **Given** a person who has signed out
- **When** somebody else presses "back" in the same browser
- **Then** they see the sign-in window, and nothing of the person before them
