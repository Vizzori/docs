# Step

One idempotent call of plow's steps application programming interface (API), made through the plow
command-line tool (CLI) or directly: intake, attempt, provide, validate, verify, review, apply,
merge or reconcile. The same API also takes a `/plow` command and the metrics gate's result,
explains a config, answers two reads, `getTask` and `getAttempt`, runs the scheduled
[sweep](sweep.md), `sweepRepository`, starts a step run on request, `requestStepRun`, and gives a
run the core started what it may have, `claimRun`: its [attempt ticket](attempt-ticket.md), its
[step ticket](step-ticket.md) or the code a verify run tests.

Three steps are privileged: validate, which signs a verdict; apply, which pushes; and merge. A driver
only asks for them, and on every CI the core starts a step run that makes the call. A driver also
only asks for verify: the core starts the run that tests the code and reads the result from it. Where
a repository has no runnable tests, a person records the verification.

Each step takes and returns artifacts by schema, names what it acts on (a [task](task.md) and its
units, an attempt, or for the sweep a [repository](repository.md)), and exits with a stable code; one code means
["waiting for a person"](waiting-for-person.md). Repeating a step does not repeat its effect: a
retried job starts no second attempt and reserves no second budget.

plow's core checks each step's preconditions against its [journal](journal.md) and refuses a step
that would break an invariant. The journal records every step that acts; the two reads and the
config explanation change nothing and add nothing to it, except that `getAttempt` records a run's
end or a verify result it finds. Which steps run, and in what order, is the [driver](driver.md)'s
choice.
