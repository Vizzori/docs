# One-time ticket

A single-use credential that stands in for a CI job's
[workload identity token](workload-identity-token.md) when its continuous integration (CI) system
is below the strong identity tier: when no token the CI issues proves everything that tier
requires, the exact job, the commit of its CI definition and a protected ref among them, or the CI
issues none.

Once the later feature that adds a CI below the strong tier answers OQ-34 in
[the intent](../intent.md), plow's core asks sluice for a ticket for one [attempt](attempt.md) of a
run the core started, and hands it to the attempt's edge itself, never through the attempt's VM or
the CI's own variables, by the channel that answer decides; the edge exchanges it at the
[key broker](key-broker.md) for the attempt's key, and the key, as with a workload identity token,
stays in the edge. Until then plow gets no ticket and starts no attempt on such a CI. A ticket is
bound to one attempt, lives a short time and works once. Jenkins is the typical case: the claims of its identity token plugin are built by the controller
from build variables, and none of them is the commit of the CI definition. A one-time ticket buys
only an attempt key; it is not a [step ticket](step-ticket.md), which plow's core issues so that a
run it started can call one step.
