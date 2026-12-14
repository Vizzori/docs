# Attempt key

The sluice key that pays for the model requests of one [attempt](attempt.md), and of nothing else.

The [key broker](key-broker.md) issues it to the [attempt edge](attempt-edge.md), and only for an
attempt plow has registered with sluice beforehand: in exchange for the attempt's
[attempt ticket](attempt-ticket.md), on every continuous integration (CI) system. One attempt gets
one key. Its budget is the attempt's, reserved from the team's monthly budget when the attempt was
registered; it allows only the team's models and limits, and it stops at the end of the job's
timeout, or earlier when plow revokes it as the job ends. The edge holds it in memory and adds it to
each request outside the attempt's virtual machine (VM), so the VM never sees it.

A caller key is its counterpart on the [trusted edge](trusted-edge.md): a short-lived key of the team
a trusted caller names, issued for the caller's client certificate rather than for an attempt, with
a budget of its own reserved from that team's monthly budget.
