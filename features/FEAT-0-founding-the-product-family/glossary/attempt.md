# Attempt

One run of an AI coding agent in a fresh virtual machine (VM), of one kind: plan, tests, code or review.

An attempt is how plow gets work out of an agent without trusting it. The VM is thrown away when the
attempt ends. In its preparation phase the VM installs dependencies from the package mirror and
gets its inputs once; in its agent phase its only network path is sluice's
[attempt edge](attempt-edge.md), which adds the attempt's own key outside the VM. The attempt holds
no key, no write right and no GitLab access. It leaves only through two checked channels: a patch
and a report as a job artifact, and model calls through the edge.

Each attempt belongs to one [task](task.md), and its key has a budget of its own and lives no longer
than the job. An attempt of the kind plan, tests or code is started by the attempt [step](step.md),
and plow charges its metered spend to the task's budget. Deeper review levels run as attempts of the
kind review, which plow starts itself in the review step, on a `/plow review deep`, `/plow budget +N`
or `/plow retry` command, or in the reconcile step, and which a driver cannot ask for through the
attempt step. Such an attempt reads the merge request at its head SHA and leaves a report and no
patch. One the reconcile step has run after a merge is charged to the team's budget; every other one
is charged to the merge request's review budget.

A person can stand in for a plan, tests or code attempt by bringing its artifact instead, through
the provide step.
