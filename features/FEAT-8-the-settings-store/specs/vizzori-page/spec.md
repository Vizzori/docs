---
owner: ybotok
---

# vizzori-page: the harness of a review

## Purpose

The page "Harnesses" shows how a review of a pull request works, as a graph: who looks for defects,
who checks what was found, and what comes out. An administrator changes it right there: how many
agents review, which model each has, how much it may spend. Everyone else sees the same graph and
changes nothing.

A harness is what the documents of the core call a flow. People read "harness" on the page.

## ADDED Requirements

### Requirement: A review is seen and changed as a graph
Requirement-ID: PAGE-HARNESS

- The page SHALL open on the graph and nothing else: a card for each agent, who comes after whom, and what is passed on.
- The first card SHALL name the trigger that starts the harness. The programs that always work SHALL be named, and not drawn as agents.
- An administrator SHALL be able to add a reviewer from those that exist, take away one that was added at this level, and set each to on, shadow or off. One task SHALL be possible with two models, and the second one SHALL start in shadow mode.
- The number of reviewers SHALL be the number of their cards. A card in shadow mode or off SHALL look different, and not by its colour alone.
- What follows each answer SHALL be shown. What cannot be changed yet SHALL look so, and what does not work yet SHALL be named "later".
- The page SHALL say that a big change is split, and that more agents then work than the graph shows.

#### Scenario: From two to three
- **Given** a company with two reviewers
- **When** an administrator adds a third one and saves
- **Then** the graph has three cards of reviewers
- **And** the next pull request is reviewed by three

#### Scenario: The same task on a second model
- **Given** the reviewer `bugs`
- **When** an administrator adds `bugs` again with another model
- **Then** the new card is in shadow mode
- **And** both cards say which model they use

### Requirement: A card opens, and the graph stays simple
Requirement-ID: PAGE-AGENT-CARD

- A click on a card SHALL open what can be set for that agent: its mode, its model, its limits, its skills, and how many findings it shows. Limits and skills SHALL be folded at first.
- The page SHALL offer only allowed models and skills that exist, as the closed part names them. While skills do not work, it SHALL name them "later".
- The card of the verifier SHALL also say whether findings of reviewers in shadow mode are verified.
- When the limits of the reviewers together are more than what a pull request may cost after the part kept for verifying, the page SHALL point it out, and SHALL still save.
- A setting that this page does not show SHALL keep its value when the page saves, and the page SHALL say that it exists.

#### Scenario: A setting made by a command
- **Given** a reviewer whose paths were set by a command
- **When** an administrator changes its model on the page
- **Then** the paths stay as they were
- **And** the card says that paths are set, and how to change them

### Requirement: A person sees whose value it is
Requirement-ID: PAGE-LEVELS

- An administrator SHALL be able to choose whose settings they see: those of the company, of a team or of a repository.
- Each value SHALL show whether it was set here or comes from above, and from where. One set here SHALL be possible to give back to the level above.
- A locked value SHALL say who locked it and who can remove the lock, and SHALL NOT be possible to change below. For a number the page SHALL show how high it can go.
- Before a change of the company or of a team is saved, the page SHALL say how many repositories are below it.

#### Scenario: Locked above
- **Given** a company that has locked `bugs` as on
- **When** an administrator looks at `bugs` in the settings of a repository
- **Then** the card says that the company has locked it, and offers no other mode

### Requirement: An administrator sees the settings of the installation
Requirement-ID: PAGE-INSTALLATION

- The page SHALL show an administrator the settings of the installation: the repositories and the team of each, the allowed models, the closed paths for all, the limits for a month and the runs at once.
- They SHALL be read only. The page SHALL say that whoever runs the service changes them by the command on the server.
- Nobody else SHALL see them.

#### Scenario: The limit of a team
- **Given** a team with a limit for a month
- **When** an administrator looks at the settings of the installation
- **Then** they see the limit and cannot change it there
- **And** the page says that whoever runs the service changes it by the command

### Requirement: Saving tells the truth
Requirement-ID: PAGE-SAVE

- Until a change is saved, the page SHALL say what has changed and that it is not in force. It SHALL ask before a person leaves with a change that is not saved.
- Saving SHALL ask for a reason. One save SHALL be one call.
- When a save is refused, the page SHALL say why at the field that is wrong, and SHALL lose nothing that was typed.
- When a fresh sign-in is needed, to save or to confirm, the page SHALL say for which changes, and send the person to the sign-in window. After it they SHALL find their change as they left it, and SHALL save it themselves.
- When a change makes something weaker, the page SHALL say what, and that it waits for a second person. It SHALL NOT say that such a change is in force. It SHALL say who can confirm it: another administrator on the page, or whoever runs the service by the command on the server, with that command written out.
- When another version has come into force in between, the page SHALL show both changes side by side, and SHALL overwrite nothing by itself.

#### Scenario: A limit is raised
- **Given** an administrator who has raised a limit and changed a model, and signed in an hour ago
- **When** they save
- **Then** the page says that the limit asks for a new sign-in
- **And** after it both changes are still there, with the reason they had typed
- **And** when they save again, the page says that the change waits for a second person
- **And** it shows the command by which it can be confirmed on the server

### Requirement: An administrator can see what was changed, and when
Requirement-ID: PAGE-HISTORY

- For each level the page SHALL list the versions with who, when and why, and SHALL show what one changed.
- A version that waits for a second person SHALL be marked, with the day on which it ends by itself and who can confirm it, as in PAGE-SAVE. Another administrator SHALL be able to confirm or refuse it there, after seeing what it changes. The person who made it SHALL be able to take it back.
- A version that was made, confirmed or refused on the server SHALL be marked as such, with the account of the server. One that was never in force SHALL say why.
- An administrator SHALL be able to bring an old version back, after seeing what that changes.

#### Scenario: Since when is it so
- **Given** a reviewer that was turned off three weeks ago
- **When** an administrator opens the versions of that level
- **Then** they find who turned it off, on which day and for what reason

### Requirement: The start page tells an administrator what the settings need
Requirement-ID: PAGE-SETTINGS-NOTICE

Nobody opens the history of two hundred repositories to find the one change that waits. And on the first
day nothing is reviewed until the installation has what it needs.

- The start page SHALL tell an administrator how many versions of the settings wait for a second person and at which levels, and SHALL lead to each of them.
- While the repositories, the models or the limit for a month are missing, the page SHALL say so to an administrator, and that whoever runs the service sets them by the command.
- When no version waits, it SHALL say nothing about it. When this could not be read, it SHALL say so.

#### Scenario: One change waits
- **Given** a repository with a version that another administrator made and that waits
- **When** an administrator opens the start page
- **Then** it says that one version waits, and names the repository
- **And** from there they reach the version and can confirm or refuse it

#### Scenario: The first day
- **Given** a new installation that has repositories and models, and no limit for a month
- **When** the first administrator signs in
- **Then** the start page says that the limit for a month is missing, so that nothing is reviewed yet
- **And** it says that whoever runs the service sets it by the command

### Requirement: The same harness can be read as a list
Requirement-ID: PAGE-HARNESS-LIST

- The harness SHALL also be shown as a list, with the same content and the same changes as the graph. A small screen SHALL show the list first.
- Everything that can be done on the graph by dragging SHALL also be possible with the keyboard.

#### Scenario: On a phone
- **Given** an administrator with a screen 390 pixels wide
- **When** they open the harness and turn a reviewer into shadow mode
- **Then** it works in the list, without scrolling sideways
