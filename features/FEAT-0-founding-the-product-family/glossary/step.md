# Step

One idempotent call of plow's steps application programming interface (API), made through the plow
command-line tool (CLI) or directly: intake, attempt, provide, validate, verify, review, apply,
merge or reconcile. The same API also takes a `/plow` command and the metrics gate's result,
explains a config, answers two reads, `getTask` and `getAttempt`, and runs the scheduled
[sweep](sweep.md), `sweepRepository`.

Each step takes and returns artifacts by schema, names what it acts on (a [task](task.md) and its
units, an attempt, or for the sweep a [repository](repository.md)), and exits with a stable code; one code means
["waiting for a person"](waiting-for-person.md). Repeating a step does not repeat its effect: a
retried job starts no second attempt and reserves no second budget.

plow's core checks each step's preconditions against its [journal](journal.md) and refuses a step
that would break an invariant. Which steps run, and in what order, is the [driver](driver.md)'s
choice.
