# 10. plow opens a revert pull request, and only a person merges it

Status: accepted
Date: 2026-12-11

## Context

plow checks every merge after the fact, because status checks and review threads can be bypassed
on a code host, and the metrics gate checks a change after a deploy. When either finds a problem, the
merged change is already on the base branch. Someone must decide whether it comes out.

Two answers were possible. plow could only call a person, open an issue and pause its own merges,
and leave a revert to whoever reads the issue. Or plow could prepare the revert as well, so that
the person decides by one action. A revert merged by plow itself was never an option: plow does
not approve, and a revert is a change like any other.

## Decision

- When the merge itself does not match the record (who merged, the head or base of a
  merge by the bot, an approver who requested the task, brought any of its work or is not a person,
  a merge while the pull request was on hold for the security owner), and when the metrics gate
  fails, the bot-applier opens a revert pull request of the merge. plow reads the merge from the
  code host itself, never from its caller (PLOW-PORT-CODE-HOST).
- When the review does not match the record (a needed review that did not complete, a thread out
  of order, a merge before plow's review decision), plow opens no revert pull request: a deep
  review of the merged code runs if none ran, its findings go into the issue, the security owner
  is alerted, and a person decides whether to revert.
  A thread whose resolver the code host cannot name is never in order (PLOW-CAPABILITIES).
- When a person merges a pull request whose verify failed or never ran, plow opens no revert pull
  request either: the issue names it, and a person decides.
- A requester who merges their own task with no approval is such a mismatch, unless the config's
  company layer names their team as one whose requesters may, such as a team of one person. No team
  can name itself, and the journal records such a merge as accepted by its own requester. In such
  a team a requester may also resolve review threads and drop findings of their own task, but never
  skip its review: for one person it is the only second look.
- plow never merges a revert pull request. A person merges it or closes it, and so decides
  whether the change is reverted.
- On every mismatch the bot-applier opens an issue that names it, the task waits for a person
  unless it was stopped,
  the pull request gets the `needs-human` marker, the journal records the case, and plow merge
  pauses for the team until the security owner lifts the pause with `/plow merge resume`. The
  pause stops only merges by plow, so a strict right to lift it costs a team little, and a mismatch
  may mean the bot's own account was misused.
  With no tracker, the mismatch and a review's findings go into a comment on the pull request.
- Reconciling the same merge again, or reporting the same gate result again, opens nothing new.

## Consequences

- The bot-applier's writes include issues and revert pull requests. It stays the only writer to
  target repositories ([the single writer decision](../../../architecture/adrs/0012-single-writer.md)).
- A revert pull request goes through the target repository's own approval policy like any other.
  On every host it is a git revert, a push and a new pull request, because the bot-applier writes
  code only through git.
- PLOW-RECONCILE, PLOW-GATE and PLOW-ARCH-RECONCILE carry this decision; OQ-16 is answered by it.
