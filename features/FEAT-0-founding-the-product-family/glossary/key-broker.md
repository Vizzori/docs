# Key broker

The part of sluice that exchanges a continuous integration (CI) job's identity for a key that
serves one [attempt](attempt.md).

It accepts calls only from sluice's two edges, over mutual Transport Layer Security (mTLS). It checks a CI job's
[workload identity token](workload-identity-token.md), and only from a CI of the strong identity
tier: its signature against the JSON Web Key Set (JWKS) of the issuer that the CI's workload
identity profile pins, with an algorithm the profile allows, and the run identity the profile maps
from its claims against sluice's claim policy (not from a fork, from a repository that one team
registered as its attempts repository, on a protected ref) and against the attempt plow registered
for that CI job. Below the strong tier it checks a [one-time ticket](one-time-ticket.md) instead.
It issues at most one [attempt key](attempt-key.md) per CI job. The key has the attempt's budget and
a time to live no longer than the job, and it stays in the edge: the job never sees it.
