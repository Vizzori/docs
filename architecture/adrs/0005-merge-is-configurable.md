# 5. Merge is configurable; plow never approves

Status: accepted
Date: 2026-12-11

## Context

Some teams want every merge to stay a person's act. Others want small, well-tested changes merged
without waiting. Making merge an invariant either way would be wrong for one of them.

What must hold for everyone is narrower. Approval is how a person accepts a change, and it is the
control that the code host's branch protection and approval policy enforce, where the host enforces
them. A tool that could approve, or could change that protection or policy, would remove the
control it is supposed to sit behind.

## Decision

- **A person merges by default.** A team can turn plow merge on in its config, within the bounds
  its company sets.
- **Shadow first.** Turned on, plow merge starts in shadow mode: plow only records whether it would
  have merged, next to what the person did. The team switches it fully on when it is satisfied with
  the match.
- **Stricter conditions than opening a pull request.** plow merges only with a test check or a
  check command (never without one), only files from an allowlist of paths, only within a size cap,
  and only when vizzori completed its review of the head, is not uncertain, and has no open finding
  more severe than the profile allows, which by default is none. A finding is open until a person
  who did not request the task closes it; a later commit alone never does. A team or a project may
  also let vizzori close findings up to a severity it sets, when vizzori's review of the head finds them
  fixed; by default it lets vizzori close none. When the base
  branch moved since the patch was checked and tested, plow checks and tests it again on the new base
  before it merges (PLOW-RECHECK).
- **Through the code host's merge at an expected head, with the verdict's commit hash (SHA).** The
  host refuses the merge when the head is not that SHA, by comparing the head itself or a value of
  the pull request that changes with every new head. So an extra commit on the branch and the host
  refuses the merge. Where the base branch has a merge queue the call would use, plow does not merge
  and a person does.
- **The code host's approval policy stays the outer switch where the host enforces it.** There,
  required approvals still wait for people, and a bot without the right to merge on the branch
  merges nothing. plow's own floor holds whatever the host enforces: approvals from people who
  neither requested the task, nor brought any of its plan, tests or code, nor are bots.
- **Without a capability a guarantee needs, plow merge is off.** plow merge can be on only where the
  platform adapter declares a merge at an expected head (`merge_at_head`) and approvals the host
  enforces for the repository (`approvals_enforced`), and every run plow started for the attempt
  proved itself with a token its CI signs (`run_proof` is `signed`), a run that got and gave
  nothing aside. Where one is missing, or the
  adapter cannot confirm it, plow merge is off and a person merges ([0011](0011-fail-closed.md)). On
  some hosts and plans approvals do not block a merge, so the host cannot be the outer switch
  everywhere, and a run that was not plow's has to be caught before a merge, not after it
  ([0015](0015-one-api-over-code-hosts-and-cis.md)).
- **plow never approves a pull request, and never changes branch protection or an approval
  policy.** This holds whether plow merge is on or off. It is the `no-approval` obligation.
- **Reconciliation after merge is mandatory when plow merge is on.** The post-merge reconciler
  compares each merge with the recorded verdict and review, and calls a person on a mismatch. A
  mismatch pauses plow merge for the team until the security owner lifts the pause.

## Consequences

- "Merge" is a step like the others ([0004](0004-driver-sets-step-order.md)): the `mergeTask`
  operation refuses unless the team turned plow merge on, and refuses with the code
  `capability_missing`, naming the capability, when one it needs is missing for the repository.
- The bot-applier's identity on the code host gets the right to merge only in repositories whose
  team turned plow merge on; it never approves, and the reconciler counts an approval by its account
  as a mismatch.
- On a mismatch of the merge itself, and after a failed metrics gate, the bot-applier opens a
  revert pull request that plow never merges; a person merges or closes it (FEAT-0's decision
  0010, which answers OQ-16).
