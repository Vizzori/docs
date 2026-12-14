# Run proof

What shows plow's core that a caller is the [CI run](ci-run.md) the core itself started, before the
core gives that run anything.

plow's core starts every [attempt](attempt.md) run and every step run itself, so on every
[CI system](ci-system.md) it has one question to answer: is this caller the run I started? The kind
of the proof is fixed for each CI by its adapter's manifest, as the [capability](capability.md)
`run_proof`, and confirmed for each [repository](repository.md). A call never chooses it, and the
core takes no weaker proof in its place.

| Kind | What proves the run | What it allows |
|---|---|---|
| `signed` | a [workload identity token](workload-identity-token.md) the CI signs, with plow as its audience, that names the run | attempts, step runs and, when the team turned it on, plow merge |
| `read_back` | a key pair made in the run before any other code; the run publishes only the public key in its own output, the core reads it there through the CI port and takes calls signed by that key | attempts and step runs; a person merges |
| `none` | anything else | nothing starts on that CI |

A run proves itself once, before any untrusted code in it starts, and the proof opens exactly one
thing, which the core's record of the run decides: for an attempt its
[attempt ticket](attempt-ticket.md), for a validate, apply or merge run its
[step ticket](step-ticket.md), and for a verify run the code it tests. Only the first execution of
the run counts: a retry or a re-run voids it. Every later call of a step run carries the proof
again. The core also reads back which commit of the CI definition the run runs, and gives the run
nothing unless the repository passed its hardening check at that commit of a
[protected branch](protected-branch.md).

PLOW-RUN-PROOF holds the rules. What is known about each CI is in
[the host notes](../../../hosts/README.md). See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
