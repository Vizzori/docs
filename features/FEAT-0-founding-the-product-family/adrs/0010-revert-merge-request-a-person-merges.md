# 10. plow opens a revert merge request, and only a person merges it

Status: accepted
Date: 2026-12-11

## Context

plow checks every merge after the fact, because status checks and review threads can be bypassed
in GitLab, and the metrics gate checks a change after a deploy. When either finds a problem, the
merged change is already on the target branch. Someone must decide whether it comes out.

Two answers were possible. plow could only call a person, open an issue and pause its own merges,
and leave a revert to whoever reads the issue. Or plow could prepare the revert as well, so that
the person decides by one action. A revert merged by plow itself was never an option: plow does
not approve, and a revert is a change like any other.

## Decision

- When the merge itself does not match the record (who merged, the source head or base of a
  merge by the bot, an approver who requested the task or is a bot), and when the metrics gate
  fails, the bot-applier opens a revert merge request of the merge.
- When the review does not match the record (a needed review that did not complete, a thread out
  of order, a merge before plow's review decision), plow opens no revert merge request: a deep
  review of the merged code runs if none ran, its findings go into the issue, the security owner
  is alerted, and a person decides whether to revert.
- plow never merges a revert merge request. A person merges it or closes it, and so decides
  whether the change is reverted.
- On every mismatch the bot-applier opens an issue that names it, the task waits for a person,
  the merge request is labelled `plow::needs-human`, the journal records the case, and plow merge
  pauses for the team until a person resolves it.
- Reconciling the same merge again, or reporting the same gate result again, opens nothing new.

## Consequences

- The bot-applier's writes include issues and revert merge requests. It stays the only writer to
  target projects ([the single writer decision](../../../architecture/adrs/0012-single-writer.md)).
- A revert merge request goes through the target project's own approvals like any other.
- PLOW-RECONCILE, PLOW-GATE and PLOW-ARCH-RECONCILE carry this decision; OQ-16 is answered by it.
