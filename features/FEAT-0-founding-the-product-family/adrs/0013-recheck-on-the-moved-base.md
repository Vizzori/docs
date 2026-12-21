# 13. When the base branch moved, plow rechecks the patch and leaves the pull request alone

Status: accepted
Date: 2026-12-15

## Context

A verdict says that one patch passed every check on one base commit, and the verify run tested the
patch on that base. plow merge needs an approval from a person who did not request the task, which
takes hours, and in a busy repository other merges move the base branch meanwhile. Two changes that
do not touch the same lines can still break each other, for example when one removes a function the
other calls. A merge on a base nobody tested can therefore break the branch.

An approval counts only at the pull request's head it was given at (PLOW-MERGE), and vizzori's review
and the review threads belong to that head too.

Four answers were possible:

| Answer | What it gives | What it costs |
|---|---|---|
| A person merges whenever the base moved | nothing new to build | plow rarely merges in a busy repository |
| Merge while the old base is still in the branch's history | fast | the merged result was never tested |
| Rebase the pull request, then check and test it | the pull request shows what is merged | the head changes, so the approval is lost, a person approves again, and the base may have moved again by then |
| Check and test the same patch on the new base, beside the pull request | the merged result was tested, and the approval and the review stay | one more validate and verify run for each recheck |

## Decision

- plow takes the last answer. A recheck validates and verifies the unchanged patch on the current
  head of the base branch, and writes no commit. Where the pull request holds the patches of several
  attempts of the task, it takes all of them, in the order they were pushed.
- The signer signs a second verdict for the same patch and the new base, marked as a recheck's inside
  what it signs. It allows a merge, and the bot-applier refuses to push on it.
- A driver asks for it with the steps it already uses, `validate` and `verify`. The core stays
  passive and reads the new base itself.
- It is the last thing before a merge: plow starts none while another merge condition does not hold,
  so it spends nothing on a pull request it could not merge anyway.
- By default one head of a pull request gets at most three rechecks. After them, or when one fails, a
  person merges or not. A failed recheck leaves the first verdict and the first verification as they
  are, because they are still true for the first base.

## Consequences

- vizzori does not review the change again: the diff a person approved is the same. What judges the
  change beside the newer code is the test run, so a break no test covers passes, as it does for a
  person's merge.
- Between a recheck and the merge the base can move once more. mergeTask reads the head of the base
  branch just before it merges and refuses, and the reconciler compares the base the merge was made
  on, as it does without a recheck.
- A code host that merges only a branch that is up to date with its base refuses the merge, and there
  a person merges.
- PLOW-RECHECK carries this decision, with PLOW-VALIDATE, PLOW-VERIFY, PLOW-STEP-RUNS, PLOW-MERGE and
  PLOW-RECONCILE; it answers OQ-51.
