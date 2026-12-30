---
owner: ybotok
---

# vizzori: the settings store

## Purpose

How reviews work is kept in a store of vizzori's own. A company sets what holds for all, a team and a
repository adjust it, and a lock keeps a value where the company put it. Every change is a version
with a name and a reason, and none is ever lost. A change on the page that makes a review weaker
waits until a second person has confirmed it.

The next review works by the change. When the settings cannot be read, there is no review, and
vizzori says so, because a review by the wrong settings would look like a right one.

## ADDED Requirements

### Requirement: The nearest level wins
Requirement-ID: RULES-LAYERS

A company decides once, and a team or a repository adjusts what is different there.

- vizzori SHALL take the settings of a repository from four places, from the most general: the release, the company, the team, the repository. The nearer one SHALL win, value by value, unless a lock forbids it.
- A level SHALL hold only the values somebody set there. All others SHALL follow the level above, also when that one changes later.
- For each setting vizzori SHALL say which values it takes, at which levels it can be set, how the levels are merged, and what a lock on it means.
- A limit SHALL never be above the ceiling of the release. The paths of a reviewer SHALL only narrow what the level above covers.
- A reviewer that comes from above SHALL be possible to turn off below, and not to remove.
- The closed paths of all levels and of the release SHALL be added together. No level SHALL be able to take away one that another level closed (COMPANY-CLOSED-PATHS of FEAT-9).
- The settings of the installation (FEAT-9) SHALL be settable for the company only. Which team a repository belongs to is one of them.
- Who has the right of an administrator SHALL be set for the company only (SIGNIN-NO-RIGHT-BY-DEFAULT of FEAT-5).
- How long the words of agents are kept SHALL be set for the company only, 90 days after the pull request is closed by default.

#### Scenario: The company changes a model
- **Given** a company that sets the model of `bugs`, and two repositories, of which one has set another model for itself
- **When** the company changes its model
- **Then** the first repository is reviewed by the new model
- **And** the second one keeps its own

#### Scenario: A repository without a team
- **Given** a repository that nobody gave to a team, so that it belongs to "no team"
- **When** its settings are read
- **Then** they come from the release, the company and the repository

### Requirement: What a higher level locked stays
Requirement-ID: SETTINGS-LOCKS

- An administrator SHALL be able to lock a value of the company.
- A lock on a number SHALL be a ceiling: a lower level can go below it and not above. A lock on anything else SHALL mean exactly that value.
- A lock on a definition SHALL hold for every entry that uses it, whatever the name of the entry: what is locked as off stays off, a ceiling and a locked model hold, and a path that was left out stays out. A lock that keeps a reviewer on SHALL hold for its own entry and for the definition this entry uses.
- A lock SHALL be removed only at the level where it was set. A lock that comes from the settings of the installation SHALL be removed only by whoever runs the service.
- A lock on the set of reviewers SHALL mean that nobody below adds one, or turns one on or off.
- A change below that goes past a lock SHALL be refused, and the refusal SHALL name the level that has the lock.
- When a lock comes later than a value below it that goes past it, the lock SHALL win at once. The value below SHALL stay in its version and SHALL be shown as not in force.

#### Scenario: Less is allowed, more is not
- **Given** a company that locks 4 dollars for a task
- **When** somebody saves 3 dollars for one repository and 5 for another
- **Then** the first is saved
- **And** the second is refused, and the refusal names the company

#### Scenario: A lock that comes later
- **Given** a repository where `bugs` is off
- **When** the company turns `bugs` on and locks it
- **Then** the next pull request of that repository is reviewed by `bugs`
- **And** the settings of the repository show that its own "off" does not count

#### Scenario: A second entry of a locked definition
- **Given** a company that locks 1 dollar for a run of `bugs`
- **When** a repository adds an entry of another name that uses the definition `bugs` and asks for 3 dollars
- **Then** it is refused, and the refusal names the company

#### Scenario: Another definition under a locked name
- **Given** a company that locks the entry `bugs`, which uses the definition `bugs`, as on
- **When** a repository keeps the entry on and gives it another definition
- **Then** it is refused, and the refusal names the company

#### Scenario: A lock of the installation
- **Given** a definition that the settings of the installation turned off
- **When** an administrator removes this lock on the page
- **Then** it is refused, and the refusal says that only whoever runs the service removes it

### Requirement: Every value says where it comes from
Requirement-ID: SETTINGS-SOURCE
Operations: listPlaces, getSettings

- For each value vizzori SHALL tell the level it comes from, the version of that level, whether it is locked and by whom, and who can remove the lock: an administrator, or only whoever runs the service.
- When a ceiling or a lock has cut a value down, vizzori SHALL also tell the value that was asked for.
- The page, `vizzori settings show` and `vizzori review config --explain` SHALL give the same answer.

#### Scenario: A value that was cut down
- **Given** a repository that asks for 8 dollars for a task, and a company that later locks 4
- **When** somebody looks at the settings of the repository
- **Then** they see 4 dollars, that it comes from the company, and that the repository asked for 8

### Requirement: A person can see how a review works here
Requirement-ID: SETTINGS-HARNESS
Operations: getFlow

- vizzori SHALL describe how a review works at a level, as its settings are now: the steps, who does each, every answer a step can give, where the answer leads, and which level says so.
- The description SHALL say what no setting can change, and what does not work yet.
- `vizzori flow show` SHALL give the same description.

#### Scenario: One repository is different
- **Given** a company with two reviewers, and a repository that has added a third
- **When** the harness of the company and that of the repository are asked for
- **Then** the first has two reviewers and the second has three
- **And** in both, verifying and writing the message are marked as fixed

### Requirement: Every change is a version, and nothing is lost
Requirement-ID: SETTINGS-VERSIONS
Operations: listSettingsVersions, compareSettings, saveSettings

- Every change SHALL be a new version of one level, with its author, its time and a reason. A change without a reason SHALL be refused.
- No version SHALL ever be changed or deleted.
- Two versions of a level SHALL be comparable, value by value.
- Bringing an old version back SHALL make a new one with the old values. It SHALL pass the same checks as any other change.
- An old version of the company that is brought back, on the page or by the command, SHALL leave the settings of the installation as they are now. They have versions of their own, and only whoever runs the service brings one of those back (SETTINGS-WHO).
- A change SHALL name the version it was made from. When another version has come into force in between, it SHALL be refused, with what is new.

#### Scenario: Back to last week
- **Given** a level with the versions 11 and 12
- **When** an administrator brings version 11 back
- **Then** version 13 has the values of version 11, and the name of who brought it back
- **And** version 12 can still be read

#### Scenario: Two people at the same time
- **Given** two administrators who both opened version 12, and whose changes make nothing weaker
- **When** the first one saves, and then the second one
- **Then** the second change is refused
- **And** the refusal shows what the first one changed

### Requirement: What cannot work is refused when it is saved
Requirement-ID: SETTINGS-REFUSED
Operations: saveSettings, listModels

Nobody finds out from a failed review that a name was mistyped.

- Settings that name a field, a reviewer or a skill vizzori does not know, or a model that is not allowed (COMPANY-MODELS of FEAT-9), SHALL be refused. So SHALL more than eight reviewers, a value outside its limits, and a rule without an end.
- vizzori SHALL check what the settings become together with the other levels, by the same check that a review makes.
- A refusal SHALL name each wrong field and say why. Nothing of a refused change SHALL be saved.
- vizzori SHALL tell which models can be chosen: those the installation allows.
- When a change of a higher level makes a lower one impossible, vizzori SHALL name the repositories and teams where that happens before it saves.

#### Scenario: A model that does not exist
- **Given** a change with one right value and a model nobody knows
- **When** an administrator saves it
- **Then** it is refused, with the name of that field
- **And** the right value is not saved either

#### Scenario: A change that breaks a repository
- **Given** a repository with six reviewers of its own, and a company change that adds three for everybody
- **When** an administrator saves the change of the company
- **Then** they are told the repository by name before anything is saved

### Requirement: Administrators change settings
Requirement-ID: SETTINGS-WHO
Operations: listPlaces, getSettings, saveSettings

- On the page only an administrator SHALL be able to change settings, at every level, and to see who changed them and why. Whoever runs the service SHALL be able to do the same by the commands on the server.
- The settings of the installation SHALL be an exception: only whoever runs the service SHALL be able to change them, by a command on the server. Such a change SHALL take effect at once and SHALL need no second person. An administrator SHALL see these settings.
- While the repositories, the models or the limit for a month are missing, vizzori SHALL tell an administrator which of them, together with the list of places.
- Until there are more roles, a person who administers a team in FEAT-9 is any administrator.
- Every other person SHALL see the settings of the company, except those of the installation and who is an administrator, and SHALL NOT learn the names of repositories or teams from them.
- An agent SHALL never see or change a setting of another level than what its run was given.

#### Scenario: Looking is not changing
- **Given** a person who is signed in and is no administrator
- **When** they look at the settings, and then send a change past the page
- **Then** they see those of the company
- **And** the change is refused, and no version is made

#### Scenario: A model for the whole company
- **Given** an administrator who is signed in, and a model that is not allowed
- **When** they try to add it to the allowed models past the page
- **Then** it is refused, and the refusal says that only whoever runs the service can do it

### Requirement: Risky changes ask who is there once more
Requirement-ID: SETTINGS-FRESH-SIGN-IN
Operations: saveSettings, confirmSettings, startFreshSignIn

A session left open on a desk is not enough to raise a limit.

- A weaker setting made on the page SHALL need a sign-in with the second factor from the last five minutes. Which settings are weaker is said by COMPANY-WEAKER of FEAT-9: among others a person or a group is given the right of an administrator, a limit is raised, a lock is removed, a reviewer is turned off or put in shadow.
- Confirming a weaker setting on the page SHALL need the same: a sign-in with the second factor from the last five minutes.
- It SHALL count as such a change also when it comes from bringing back an old version or from setting a value back to that of the level above.
- Without a fresh sign-in the change SHALL be refused, with the changes that ask for it. All other changes SHALL need none.
- vizzori SHALL ask for the password and the second factor only in its sign-in window.
- When the way a person came by cannot show that a second factor was used, the change SHALL be refused, and the refusal SHALL say so (SIGNIN-SECOND-FACTOR of FEAT-5).

#### Scenario: A limit raised from an open session
- **Given** an administrator who signed in an hour ago
- **When** they raise the limit of a reviewer
- **Then** it is refused, and they are asked to sign in again
- **And** after that the same change is saved, and waits for a second person

#### Scenario: Confirming from an open session
- **Given** a version that waits, and another administrator who signed in an hour ago
- **When** they confirm it
- **Then** it is refused, and they are asked to sign in again
- **And** after that they confirm it, and it is in force

#### Scenario: Through the back door
- **Given** a version from last week with a higher limit than today's
- **When** an administrator who signed in an hour ago brings it back
- **Then** it is refused in the same way

### Requirement: A weaker setting waits for a second person
Requirement-ID: SETTINGS-CONFIRM
Operations: saveSettings, confirmSettings, refuseSettings, takeBackSettings, listPlaces, listSettingsVersions

Which change is weaker and who the second person is, is said in FEAT-9 (COMPANY-WEAKER, COMPANY-SECOND-PERSON, decision CO19). Here is how it goes.

- A version from the page that makes something weaker SHALL be saved and SHALL NOT be in force. vizzori SHALL say so at once, with the settings that became weaker and who can confirm it. Until it is confirmed, the version before it SHALL hold whole.
- Another administrator SHALL be able to confirm it on the page, and whoever runs the service by the command on the server. The account of the page that made it SHALL be refused.
- An account of the server SHALL count as another person than every account of the page. The history SHALL mark a confirmation by the command as such, with the account of the server. So one person who has both can confirm their own change. This is accepted, and the history shows it.
- A version that is made by a command on the server SHALL be in force at once, also when it makes something weaker. The history SHALL mark it as made on the server. What counts as made on the server is said by ARCH-SETTINGS-ONE-GUARD.
- A confirmation SHALL name the exact version. It SHALL be refused when another version has come into force since that one was made.
- A version that no longer passes the checks when it is confirmed SHALL be refused with the codes of a save, and SHALL go on waiting until it ends.
- The person who confirms on the page SHALL need the same fresh sign-in as the one who saved (SETTINGS-FRESH-SIGN-IN).
- A version that waits SHALL hold up no other change of this level.
- A version that waits SHALL end as never in force when another version of its level comes into force, when the person who made it takes it back, when the second person refuses it, or seven days after it was saved. Taking back and refusing SHALL need no fresh sign-in, because they make nothing weaker.
- The list of places, the start page of an administrator and `vizzori settings history` SHALL say how many versions wait and at which level.
- The history SHALL show which versions wait, which were confirmed and by whom, and which were never in force and why.

#### Scenario: Confirmed by somebody else
- **Given** an administrator who has raised a limit, so that version 13 waits
- **When** another administrator confirms version 13
- **Then** the next review works by version 13
- **And** the history names both people

#### Scenario: Confirmed on the server
- **Given** an installation with one administrator, who has raised a limit on the page, so that version 13 waits
- **When** whoever runs the service confirms version 13 by the command
- **Then** the next review works by version 13
- **And** the history names the administrator, and says that it was confirmed on the server and by which account there

#### Scenario: Another version came into force in between
- **Given** version 13, which waits and was made from version 12
- **When** version 14, which was made from version 12 as well and makes nothing weaker, is saved, and then somebody confirms version 13
- **Then** version 14 is in force, and version 13 has ended as never in force
- **And** the confirmation is refused, and the refusal names version 14

#### Scenario: What waits no longer fits
- **Given** version 13, which waits and gives a reviewer another model
- **When** the installation no longer allows this model, and another administrator confirms version 13
- **Then** it is refused, and the refusal names the model
- **And** version 13 goes on waiting, and version 12 still holds

#### Scenario: Nobody confirms
- **Given** version 13, which waits, while version 12 is in force
- **When** seven days pass and nobody confirms or refuses it
- **Then** version 13 has ended as never in force, and version 12 still holds
- **And** the list of places no longer counts it

#### Scenario: The second person says no
- **Given** version 13, which waits
- **When** another administrator refuses it
- **Then** it is never in force, and the history names who refused it

#### Scenario: A weaker setting made on the server
- **Given** a team whose reviewer `bugs` is on
- **When** whoever runs the service turns it off by the command
- **Then** the next review of this team works without it, and nobody had to confirm
- **And** the history marks the version as weaker and as made on the server

### Requirement: The next review works by the change
Requirement-ID: SETTINGS-IN-FORCE

- A saved change SHALL count for the next review of each repository it reaches, without a restart. One that waits for a second person SHALL count from its confirmation on.
- A review under way SHALL keep its steps and its rules. What an agent is, its limits and whether it is on SHALL be read again before each of its runs. The text of a skill that lies as a file SHALL stay that of the start of the task, and one that is named only later is not used in it (SETTINGS-FILE-OR-STORE).
- The record of a run and the message in the pull request SHALL name the version of each level they were made with.

#### Scenario: Another model
- **Given** a pull request that was reviewed by one model
- **When** an administrator changes the model, and a new commit comes
- **Then** the new commit is reviewed by the new model
- **And** its message names the new version of the settings

### Requirement: Without its settings a review does not happen
Requirement-ID: SETTINGS-NOT-READ

A review by default values would look like a real one, while a lock had stopped working.

- When the settings cannot be read, vizzori SHALL NOT review with defaults or with what it read before. The message SHALL say that the review did not happen, and why.
- When that happens in the middle of a review, no further run SHALL start. What was finished and verified SHALL be shown, and the message SHALL name what was not reviewed.
- Settings that cannot be read are a reason that can pass (CORE-TASK of FEAT-6): the task SHALL try again as it says there. After the last try it SHALL end as failed, and the message SHALL say why.

#### Scenario: The store does not answer
- **Given** a company that has locked `bugs` as on
- **When** the store does not answer, and a pull request is opened
- **Then** no model is asked, and the message says that the review did not happen
- **And** when the store answers again before the next try of the task, that try reviews the pull request

#### Scenario: The store is away for longer than three tries
- **Given** a store that does not answer for two hours, and a pull request whose task failed at its third try
- **When** the store answers again
- **Then** no round starts another task for this commit
- **And** the review happens when a person asks for it, or when whoever runs the service asks again for all commits that failed in this time

### Requirement: Everything can be done by commands
Requirement-ID: SETTINGS-COMMANDS

- `vizzori settings` SHALL show, set, lock, unlock, confirm, refuse, compare, bring back, export and import. `vizzori settings history` SHALL list the versions and SHALL mark what became weaker and what was made, confirmed or refused on the server. Without a level it SHALL print for each level how many versions wait. A change by a command SHALL pass the same checks as one from the page, except the fresh sign-in and the second person, and SHALL name the account on the server as its author.
- `export` SHALL write a level as files that a person can read. `import` SHALL show what would change and SHALL save only after a yes.
- Importing what was just exported SHALL change nothing.
- `import` SHALL name the level it is for. Without a name it SHALL take over the settings of the installation (ARCH-COMPANY-SETTINGS of FEAT-9).
- `import` SHALL also read the `.vizzori/review.yaml` of a repository, as the settings of that repository.

#### Scenario: Out and in again
- **Given** a level with several versions
- **When** it is exported, and the files are imported unchanged
- **Then** vizzori says that nothing would change, and makes no version

#### Scenario: A file that was used before
- **Given** a repository with a `.vizzori/review.yaml` on its main branch
- **When** whoever runs the service imports it and says yes
- **Then** the next review of this repository works by the same values as before

### Requirement: Either the file or the store, never both
Requirement-ID: SETTINGS-FILE-OR-STORE

- An installation with the store SHALL read settings only from it. A settings file in a repository SHALL then be a file like any other, and `vizzori review config --explain` SHALL say that it is not read.
- Without the store, a review SHALL read the settings file of the repository as before.
- A skill that lies as a file in the repository SHALL be read from the main branch as RULES-REGISTERED-ONLY of FEAT-1 says, also with the store: once at the start of a task, and every run of the task SHALL get this text. Without the store it comes from the commit the settings came from. With the store no settings come from a commit, so it SHALL come from the newest commit of the main branch at the start of the task. The record of the run SHALL name the commit.
- A skill that a definition names only after the task began SHALL NOT be used in this task.
- What happens when such a file is missing, longer than 4 KB or not text, and the mark of a pull request that changes it, SHALL be the same with the store.
- A pull request SHALL NOT be able to change what it is reviewed by, in either case.

#### Scenario: A pull request that edits the old file
- **Given** an installation with the store
- **When** a pull request turns `bugs` off in `.vizzori/review.yaml`
- **Then** `bugs` reviews it, by the settings of the store

#### Scenario: A skill with the store
- **Given** an installation with the store, and a reviewer with a skill that lies as a file in the repository
- **When** a pull request changes this file, and it is reviewed
- **Then** the reviewer gets the text of the main branch
- **And** the message is marked "changed the check"

#### Scenario: Only the command, on a laptop
- **Given** a computer with the command and no server
- **When** a person reviews a branch
- **Then** the settings come from the file of the repository
