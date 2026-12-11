# Journal

plow's append-only record of every [step](step.md) and its result, kept in Postgres.

The journal is what plow's core reads to decide whether the next step's preconditions hold, and
what the post-merge reconciler compares a merge with. It is append-only by construction: it belongs
to its own database role, plow's role may only insert and read, and triggers refuse UPDATE, DELETE
and TRUNCATE. A step the core cannot record fails; an unrecorded step did not happen.
