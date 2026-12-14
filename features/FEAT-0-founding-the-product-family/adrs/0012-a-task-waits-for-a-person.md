# 12. A task waits for a person, and only a person ends the wait

Status: accepted
Date: 2026-12-11

## Context

An agent inside an attempt cannot ask anyone anything: every permission is decided before the
attempt starts, and the virtual machine (VM) is thrown away at its end. Many things still need a
person: a unit whose meaning is unclear, a missing command or package, a protected path, money, a
loop with no progress, a probe, a merge that did not match its record. A team's CI also needs to
tell "refused, try something else" from "stop and wait".

## Decision

- A task has four states: open, waiting for a person, stopped and done. Stopped is final, and
  done is final but for a failed metrics gate or a merge reconciled as a mismatch. Each move is recorded in the journal with what caused it.
- A wait has a kind and a person asked, routed by the kind: content to the requester, code to
  the code owners, a sandbox permission to the platform, a package to the mirror's owners, money to a
  person with write permission or, above a threshold, to the team lead, a probe to the security
  owner, infrastructure to the platform's on-call.
- While a task waits, plow keeps no VM, reserves nothing and starts no attempt, apart from the deep
  review of merged code that the reconcile step has run after a mismatch of the review, which the
  team's budget pays. The pull request is marked with the `needs-human`
  [marker](../glossary/marker.md) and with a marker for the kind, the person asked is mentioned,
  and the team's chat gets a digest.
- Only a person's answer, a `/plow` command, a plow marker whose setter the code host names or an
  approval, from someone with the right for it, moves a waiting task back to open. The code host
  proves who that person is and their permission level, and the config names the team lead and the
  security owner, whom some waits need. Without an answer plow reminds after one working day, asks the team lead after
  three, and stops the task with a report at its deadline; the team's config sets these waits.
- An answer reaches the agent only through the next attempt's brief. No comment widens an agent's
  rights or sandbox; a sandbox permission changes only through the config.
- The steps CLI exits with its own "waiting for a person" code, so that the team's CI stops
  calling steps for the task.

## Consequences

- An attempt is cheap to abandon and never blocks on a person.
- Every override a person has is a command with a stated right, listed in PLOW-COMMANDS.
- PLOW-TASK-STATES, PLOW-ATTEMPT-STATES and PLOW-WAITING carry this decision.
