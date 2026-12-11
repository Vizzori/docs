# Step

One idempotent call of plow's steps application programming interface (API), made through the plow
command-line tool (CLI) or directly: intake, attempt, provide, validate, verify, review, apply,
merge or reconcile.

Each step takes and returns artifacts by schema, is addressed by [task](task.md) and unit id, and
exits with a stable code; one code means "waiting for a person". Repeating a step does not repeat
its effect: a retried job starts no second attempt and reserves no second budget.

plow's core checks each step's preconditions against its [journal](journal.md) and refuses a step
that would break an invariant. Which steps run, and in what order, is the [driver](driver.md)'s
choice.
