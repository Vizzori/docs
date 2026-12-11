# Task

The unit of work plow carries from a spec source to a merge request: one change, for one
repository, pinned at intake.

A task comes from a [spec-source adapter](spec-source-adapter.md) as `{source, change, repo, sha}`
and is split into units, each with its own text and acceptance criteria. At intake it is pinned to
a base commit hash (SHA), the config's SHA and a profile, and it is judged by what was read there,
never by what an attempt changes. A task has one branch and one merge request, a budget shared by
all its [attempts](attempt.md), and a record of every [step](step.md) in plow's
[journal](journal.md).

A task whose source changed after intake is stale and is split again. A task stops when an attempt
repeats the previous one, when its budget or deadline runs out, or when it needs a person.
