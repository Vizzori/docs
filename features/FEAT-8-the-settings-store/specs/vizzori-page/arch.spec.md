---
owner: ybotok
---

# vizzori-page: the harness of a review, architecture

## Purpose

The page draws what it is told. Which steps a review has, which settings exist, which values they
take and which models can be chosen, all of it comes from the closed part. So the page cannot show a
review that does not exist.

## ADDED Requirements

### Requirement: The page has no lists of its own
Requirement-ID: ARCH-PAGE-OWN-LISTS

- The page SHALL take the steps of a harness, the answers each can give, the settings, their values and ceilings, and the models from the closed part. It SHALL hold only the words by which it calls them to people.
- A step, an answer or a setting it has no words for SHALL be shown by its name, and SHALL NOT be left out.
- What the page checks before it saves SHALL only spare a person a refused call. It SHALL NOT replace the check of the closed part.
- A change that waits for a fresh sign-in SHALL be kept only in that tab of the browser, and SHALL go when it is saved, thrown away or the tab is closed.
- Where the cards stand SHALL NOT be a setting, and moving one SHALL make no version.

Covers: vizzori-page, svc_page.app, vizzori-page -> vizzori

#### Scenario: A step the page does not know
- **Given** a closed part whose harness has one step more than the page has words for
- **When** a person opens the harness
- **Then** the step is on the graph under its name, at the right place
