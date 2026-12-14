# Waiting for a person

The state of a [task](task.md) that plow cannot carry further alone. plow starts no new
[attempt](attempt.md), keeps no virtual machine (VM) and reserves no money while a task waits, apart
from the deep review of merged code that the reconcile step has run after a mismatch of the review,
which the team's budget pays.

A wait has a kind, which says why: the agent is blocked or cannot do the work, the budget is
reached, the patch was refused or touched a [protected path](protected-path.md), the task made no
progress or used a limit, a deep review needs a person, a merge did not match the record, the
metrics gate failed, an attempt probed, or its infrastructure failed twice. The kind decides who is
asked. The [bot-applier](bot-applier.md) marks the [pull request](pull-request.md) with the
`needs-human` [marker](marker.md) and with a marker for the kind, and mentions that person; the
team's chat gets a digest.

Only a person's answer ends a wait: a `/plow` command, a plow marker where the host names who set
it, an approval, or the verification they record where a repository has no runnable tests. It counts
only from someone with the right for it: the code host proves who the person is and their
[permission](permission-level.md), and the config names the team lead and the security owner, whom
some waits need. Without an answer plow reminds, then asks the team lead, and at the task's
deadline stops the task with a report. The answer reaches the agent only through the next
attempt's brief, and never widens its rights.
