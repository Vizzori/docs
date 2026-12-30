---
owner: ybotok
---

# vizzori: the settings store, architecture

## Purpose

One part of vizzori knows the settings: the closed part. It alone opens their tables, it merges the
levels, and it checks every change, whoever asks for it. The core, the commands and the page get the
answer from there. So a lock is checked in one place, and nobody can go around it.

## ADDED Requirements

### Requirement: One description of every setting
Requirement-ID: ARCH-SETTINGS-ONE-DESCRIPTION

- Each setting SHALL be described once in the code: its values, its ceiling, the levels where it can be set, how levels are merged, what a lock on it means, and which direction is the weaker one (ARCH-COMPANY-WEAKER of FEAT-9). The settings file, the store, the commands, the page's calls and the core SHALL use this description.
- The description of a harness that the page draws SHALL be made by the code by which the core leads the work.
- The merge SHALL take a list of levels. The settings file of a repository without a server SHALL be one level among them.
- The same levels SHALL always give the same settings.

Covers: svc_vizzori.closedPart.settings, vizzori-page -> vizzori

#### Scenario: A new setting
- **Given** a release that adds one setting to the description
- **When** it is installed
- **Then** the setting can be set by a command and is in the answer to the page, and no other list was changed

#### Scenario: What was shown is what happens
- **Given** settings with three reviewers, one of them in shadow mode
- **When** the description of the harness is asked for, and then a review runs
- **Then** the steps, the agents and what follows each answer are the same in both

### Requirement: One guard for every way in
Requirement-ID: ARCH-SETTINGS-ONE-GUARD

- The closed part SHALL check the right, the locks, the ceilings and the version a change was made from, and for a change from the page the fresh sign-in and the second person as well. It SHALL do so all in one place, and in the same step in which it saves or confirms.
- The page, a command and an import SHALL all pass that place. No other part SHALL check any of it instead.
- The closed part SHALL take a change, a confirmation or a refusal as made on the server only when it comes in by a way that no other machine can reach. It SHALL take the account from the operating system of the server, never from what the call says. Every call with a session SHALL count as made on the page.
- The settings of the installation SHALL come in only by the command on the server, also once the store is there, and SHALL need no second person. Their rules in ARCH-COMPANY-SETTINGS of FEAT-9 SHALL go on holding.
- Of two changes made from the same version, at most one SHALL come into force, also when both arrive at the same moment. A version that waits for a second person does not count here until it is confirmed.

Covers: vizzori, svc_vizzori.closedPart, svc_vizzori.closedPart.settings, vizzori-page -> vizzori, svc_vizzori.cli -> svc_vizzori.closedPart.settings

#### Scenario: Past the page
- **Given** an administrator without a fresh sign-in, and a value the company has locked
- **When** they send a raised limit, and then a change of the locked value, with a program of their own
- **Then** both are refused, with the same codes the page gets

#### Scenario: A call that says it is a command
- **Given** an administrator with a session
- **When** they send a weaker change with a program of their own, and the call says that a command on the server made it
- **Then** it is treated as a change from the page: it needs a fresh sign-in and waits for a second person
- **And** the history names the administrator, and does not mark it as made on the server

#### Scenario: At the same moment
- **Given** two changes made from version 12 that arrive together and make nothing weaker
- **When** both are sent to be saved
- **Then** one is in force as version 13, and the other is refused

#### Scenario: Two that wait, confirmed at the same moment
- **Given** the versions 13 and 14, which were both made from version 12 and wait for a second person
- **When** both are confirmed at the same moment
- **Then** one is in force, and the confirmation of the other is refused

### Requirement: The tables of the settings only grow
Requirement-ID: ARCH-SETTINGS-TABLES

- The settings SHALL have tables of their own in the one database of the closed part, and an account of their own that can read and add rows there. It SHALL NOT be able to change or delete one, or to reach the tables of another part.
- Only the closed part SHALL have that account. No agent and no agent's machine SHALL be able to reach the database.
- A confirmation, a refusal and a taking back SHALL each be a row of its own, and SHALL change no version.
- The tables SHALL hold no key, no pass and no password.
- The kind of a thing stored SHALL be a value, not a table, so that agents, skills and harnesses need no second store.
- A version SHALL have a name that is never given twice, also after the database was restored from a copy.

Covers: svc_vizzori.settingsTables, svc_vizzori.closedPart.settings -> svc_vizzori.settingsTables

#### Scenario: Rewriting history
- **Given** the account of the settings
- **When** it tries to change a version, to delete one, and to write into the journal
- **Then** the database refuses all three

#### Scenario: Restored from a copy
- **Given** a copy of the database from before version 13
- **When** it is restored, and an administrator saves a change
- **Then** the new version is not mistaken for the lost version 13, which messages in pull requests still name

### Requirement: Whoever starts a run asks the closed part
Requirement-ID: ARCH-SETTINGS-READ

- The Decider and the command SHALL ask the closed part for the settings of one repository, and SHALL get all of them in one answer, with the version of each level.
- The Decider SHALL ask when a task begins and again before each run. It SHALL NOT keep an answer for a later task.
- Which repository it is SHALL come from the code host, and never from the text of a pull request.
- No agent SHALL get the settings. It SHALL get only what its run needs.
- A call that is not answered in the configured time SHALL count as not read.

Covers: svc_vizzori.decider, svc_vizzori.cli, svc_vizzori.decider -> svc_vizzori.closedPart.settings, svc_vizzori.cli -> svc_vizzori.closedPart.settings

#### Scenario: A change between two runs
- **Given** a review with one run under way and one waiting
- **When** an administrator lowers the limit of the waiting reviewer
- **Then** its run starts with the lower limit
- **And** the journal names the new version for this run only
