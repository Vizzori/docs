# Attempt

One run of an AI coding agent in a fresh virtual machine (VM), of one kind: plan, tests, code or review.

An attempt is how plow gets work out of an agent without trusting it. plow's core starts it as a
[CI run](ci-run.md) of the team's attempts [repository](repository.md). The VM is thrown away when
the attempt ends. In its preparation phase the VM gets its inputs once and then installs
dependencies from the package mirror; in its agent phase its only network path is sluice's
[attempt edge](attempt-edge.md), which adds the attempt's own key outside the VM. The attempt holds
no key, no write right and no access to the [code host](code-host.md) or the CI. It holds only its
[attempt ticket](attempt-ticket.md), which spends nothing but its own budget. It leaves only through
two checked channels: a patch and a report as a run artifact of its own CI run, and model calls
through the edge.

Each attempt belongs to one [task](task.md), and its key has a budget of its own and lives no longer
than the job. An attempt of the kind plan, tests or code is started by the attempt [step](step.md),
and plow charges its metered spend to the task's budget. Deeper review levels run as attempts of the
kind review, which plow starts itself in the review step, on a `/plow review deep`, `/plow budget +N`
or `/plow retry` command, or in the reconcile step, and which a driver cannot ask for through the
attempt step. Such an attempt reads the [pull request](pull-request.md) at its head SHA and leaves a
report and no patch. One the reconcile step has run after a merge is charged to the team's budget;
every other one is charged to the pull request's review budget.

A person can stand in for a plan, tests or code attempt by bringing its artifact instead, through
the provide step.
