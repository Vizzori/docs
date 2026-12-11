# Key broker

The part of sluice that exchanges a continuous integration (CI) job's identity for a key that
serves one [attempt](attempt.md).

It accepts calls only from sluice's two edges, over mutual Transport Layer Security (mTLS). It checks a GitLab job's
id_token (signed with RS256, verified against GitLab's JSON Web Key Set (JWKS), its claims checked
against sluice's claim policy; matching them against plow's record of the attempt is open question
OQ-17 in [FEAT-0's intent](../intent.md)) or a [one-time ticket](one-time-ticket.md), refuses
pipelines from forks, and issues at most one key per job. The key has a budget and a time to live,
and it stays in the edge: the job never sees it.
