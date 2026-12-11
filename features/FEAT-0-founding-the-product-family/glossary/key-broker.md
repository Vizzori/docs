# Key broker

The part of sluice that exchanges a continuous integration (CI) job's identity for a key that
serves one [attempt](attempt.md).

It accepts calls only from sluice's two edges, over mutual Transport Layer Security (mTLS). It checks a GitLab job's
id_token (signed with RS256, verified against GitLab's JSON Web Key Set (JWKS), its claims checked
against sluice's claim policy and against the attempt plow registered for that job) or a
[one-time ticket](one-time-ticket.md), refuses pipelines from forks, and issues at most one
[attempt key](attempt-key.md) per job. The key has the attempt's budget and a time to live no
longer than the job, and it stays in the edge: the job never sees it.
