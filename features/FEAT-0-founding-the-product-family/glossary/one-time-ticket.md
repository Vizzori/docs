# One-time ticket

A single-use credential that stands in for a job's id_token when a continuous integration (CI)
system cannot issue id_tokens that can be trusted.

plow's core asks sluice for a ticket for one [attempt](attempt.md); the attempt's edge exchanges it
at the [key broker](key-broker.md) for the attempt's key, and the key, as with an id_token, stays in
the edge. A ticket is bound to one attempt, lives a short time and works once. Jenkins is the
typical case: its id_token plugin builds claims from values a build can override.
