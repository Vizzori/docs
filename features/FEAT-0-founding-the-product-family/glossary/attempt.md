# Attempt

One run of an AI coding agent in a fresh virtual machine (VM), of one kind: plan, tests or code.

An attempt is how plow gets work out of an agent without trusting it. The VM is thrown away when the
attempt ends. In its preparation phase the VM installs dependencies from the package mirror and
gets its inputs once; in its agent phase its only network path is sluice's
[attempt edge](attempt-edge.md), which adds the attempt's own key outside the VM. The attempt holds
no key, no write right and no GitLab access. It leaves only through two checked channels: a patch
and a report as a job artifact, and model calls through the edge.

Each attempt belongs to one [task](task.md) and is started by the attempt [step](step.md). Its key
has a budget of its own and lives no longer than the job; plow keeps the task's budget and charges
each attempt's metered spend to it. Deeper review levels also run as attempts, which only read.

A person can stand in for an attempt by bringing its artifact instead, through the provide step.
