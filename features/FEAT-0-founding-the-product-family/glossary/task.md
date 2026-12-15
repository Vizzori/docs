# Task

The unit of work plow carries from a spec source to a [pull request](pull-request.md): one change,
for one [repository](repository.md), pinned at intake.

A task comes from a [spec-source adapter](spec-source-adapter.md) as `{source, change, repository, sha}`
and is split into units, each with its own text and acceptance criteria. At intake it is pinned to
a base commit hash (SHA), the config's SHA and a profile, and it is judged by what was read there,
never by what an attempt changes. A task has one branch and one pull request, a budget shared by
its plan, tests and code [attempts](attempt.md) (a deep review is charged to a review budget of its own per
pull request, or to the team's budget when the reconcile step has it run), and a record of every [step](step.md) in plow's
[journal](journal.md).

A task's requesters are the people who asked for it (for a change that lives in files, whoever started
it or, where the team turned start on merge on, whoever merged it), everyone who approved a text of its issue that
changed after the start signal, and everyone who brought its plan, tests or code
themselves. None of them may approve its pull request, resolve its review threads or record its
verification.

A task is judged by what its source said at intake. When its units leave the source before its pull request is merged, it waits for a person (`orphan`); an approved text edited later needs a new approval.

A task is in one of four states: open, [waiting for a person](waiting-for-person.md), stopped or
done; stopped is final, and done is final but for a failed metrics gate or a merge reconciled as a mismatch. It waits for a person, and spends nothing, when an attempt
repeats the previous one, when a stage has used its limit of attempts, when its budget runs out,
or when anything else needs a person; only a person's answer opens it again. It is stopped by a
person's `/plow stop`, or with a report when its deadline passes. It is done when its merge is
reconciled as a match and every unit is done.
