---
feature: FEAT-7
title: The start page
status: proposed
owner: ybotok
---

# The start page

## Why

Everything vizzori does is seen today in messages of pull requests and in commands on a server. A
person who wants to know what applies to them, or an administrator who wants to change a review, has
no place to go. The page is that place.

It is also the part of vizzori that most people can reach, from their own browsers. So it must be
worth nothing to somebody who takes it over: it holds no key, and it can do no more than the person
who is looking at it.

## Scope

**In this feature:**

- the page as a part of its own, with its own repository, `vizzori-page`, that joins the map here;
- the [start page](glossary/start-page.md): who a person is, what they may do, and which sections
  are open to them;
- the first calls between the page and the closed part: start signing in, who am I, sign out;
- what holds for every later screen: a value that could not be read, text of agents, the keyboard
  and the phone.

**Not in this feature:**

- signing in itself. That is [FEAT-5](../FEAT-5-sign-in/intent.md);
- the review settings and their graph, and what the start page tells an administrator about them.
  That is [FEAT-8](../FEAT-8-the-settings-store/intent.md);
- **the list of a person's pull requests.** It comes first on the start page once it exists. It
  waits for the roles, and for how a person is matched with their login at the code host. Step 6 of
  the [plan](../../research/admin-plan.md) says what is decided about it already, and
  [the page of a run](../../research/run-page.md) says what opens from a row;
- what waits for a person, agent tasks, usefulness and price of reviewers. The start page names them
  as "later".

**Never:** a decision of the page's own, a write into a repository, approving or merging a pull
request.

## How to read this feature

Two products change. [specs/vizzori-page/spec.md](specs/vizzori-page/spec.md) says what a person
sees, and [its architecture](specs/vizzori-page/arch.spec.md) why taking the page over yields
nothing. [specs/vizzori/spec.md](specs/vizzori/spec.md) and
[its architecture](specs/vizzori/arch.spec.md) say what the closed part answers, and the contract is
in [openapi.yaml](specs/vizzori/openapi.yaml). The view `feat_7` in [delta.likec4](delta.likec4)
shows both.

A clickable mock-up of the start page, in Russian and with invented data, is in
[a private artifact](https://claude.ai/artifact/RP782zTLzeLeYfroHR41xn).

## Business requirements and what keeps them

| Business requirement | Kept by | Where |
|---|---|---|
| After signing in a person begins at a page of their own | PAGE-START, ACCOUNT-ME | vizzori-page spec.md, vizzori spec.md |
| Nobody is asked for an account at a code host, because not everyone writes code | PAGE-START | vizzori-page spec.md |
| The page shows what is known and says what is not | PAGE-NOT-KNOWN | vizzori-page spec.md |
| Text of an agent cannot do anything in a person's browser | PAGE-PLAIN-TEXT, ARCH-PAGE-FILES | vizzori-page spec.md, arch.spec.md |
| The page is for everyone, also without a mouse and on a phone | PAGE-FOR-EVERYONE | vizzori-page spec.md |
| A person can leave, and leaves nothing behind | PAGE-LEAVE, ACCOUNT-SIGN-OUT | vizzori-page spec.md, vizzori spec.md |
| Taking over the page yields no right | ARCH-PAGE-NO-RIGHT, ARCH-PAGE-REPOSITORY, ARCH-API-DECIDES | vizzori-page arch.spec.md, vizzori arch.spec.md |
| Nothing depends on the page: each action can be made without it | ARCH-API-DECIDES, ARCH-API-PUBLISHED | vizzori arch.spec.md |
| The page is seen only inside the company | ARCH-PAGE-SERVED | vizzori arch.spec.md |
| The page and the closed part can be released separately | ARCH-API-PUBLISHED, ARCH-PAGE-PINNED | vizzori arch.spec.md, vizzori-page arch.spec.md |

## Decisions

The family's decisions are [0019](../../architecture/adrs/0019-the-console-holds-no-right.md) and
[0025](../../architecture/adrs/0025-the-page-has-a-repository-of-its-own.md).

| ID | Decision | Applied in |
|---|---|---|
| P1 | A person signs in, then lands on their own start page (decided on 2026-12-30) | PAGE-START |
| P2 | Nobody is asked for their account at a code host when they sign in. An administrator connects vizzori to a GitHub or a GitLab (decided on 2026-12-30) | PAGE-START |
| P3 | The person's pull requests and how each review ended come first on the start page, once they can be shown (decided on 2026-12-30) | PAGE-START |
| P4 | The repository `vizzori-page` is created when the page's code starts, and it is public (decided on 2026-12-30) | ARCH-PAGE-REPOSITORY |
| P5 | The page is a set of files, without a server of its own (accepted with the plan on 2026-12-30) | ARCH-PAGE-FILES |
| P6 | The page is open only inside the company's network (accepted with the plan on 2026-12-30) | ARCH-PAGE-SERVED |
| P11 | The start page tells an administrator which own accounts have a name that the directory has too (D7 in FEAT-5). Decided on 2026-12-30. The wording is not accepted yet | PAGE-START, ACCOUNT-ME |

## Open questions

Work can begin without the answers. The last column is what is built until somebody answers.

| ID | Question | Blocks | Owner | Current default |
|---|---|---|---|---|
| P7 | Which roles are there, and what does each see on the start page? | PAGE-START, ACCOUNT-ME | vizzori owner | Two: an administrator, and everyone else |
| P8 | Which languages does the page speak? | PAGE-START | vizzori owner | Russian. All texts of the page lie in one place, so that another language needs no change of code |
| P9 | How far does signing out reach? | ACCOUNT-SIGN-OUT | vizzori owner | It ends the session in vizzori and in vizzori's own sign-in window. It does not sign the person out of the company's provider |
| P10 | How long does the closed part keep the old form of a call? | ARCH-API-PUBLISHED | Whoever builds the closed part | Until the page that this release installs no longer uses it, and for one release at least |
