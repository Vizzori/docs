# 5. Merge is configurable; plow never approves

Status: accepted
Date: 2026-12-11

## Context

Some teams want every merge to stay a person's act. Others want small, well-tested changes merged
without waiting. Making merge an invariant either way would be wrong for one of them.

What must hold for everyone is narrower. Approval is how a person accepts a change, and it is the
control that GitLab's branch protection and approval rules enforce. A tool that could approve, or
could change those rules, would remove the control it is supposed to sit behind.

## Decision

- **A person merges by default.** A team can turn plow merge on in its config, within the bounds
  its company sets.
- **Shadow first.** Turned on, plow merge starts in shadow mode: plow only records whether it would
  have merged, next to what the person did. The team switches it fully on when it is satisfied with
  the match.
- **Stricter conditions than opening a merge request.** plow merges only with a test check or a
  check command (never without one), only files from an allowlist of paths, only within a size cap,
  and only with plumb's verdict at or above a set level.
- **Through the GitLab merge application programming interface (API) with the verdict's commit hash (SHA).** An extra commit on the
  branch and GitLab refuses the merge.
- **GitLab stays the outer switch.** Required approvals still wait for people, and a bot without the
  merge right on the branch merges nothing.
- **plow never approves a merge request, and never changes branch protection or approval rules.**
  This holds whether plow merge is on or off. It is the `no-approval` obligation.
- **Reconciliation after merge is mandatory when plow merge is on.** The post-merge reconciler
  compares each merge with the recorded verdict and review, and calls a person on a mismatch.

## Consequences

- "Merge" is a step like the others ([0004](0004-driver-sets-step-order.md)): the `mergeTask`
  operation refuses unless the team turned plow merge on.
- The bot-applier's GitLab identity gets the merge right only in projects whose team turned plow
  merge on, and it is never an approver.
- On a mismatch of the merge itself, and after a failed metrics gate, the bot-applier opens a
  revert merge request that plow never merges; a person merges or closes it (FEAT-0's decision
  0010, which answers OQ-16).
