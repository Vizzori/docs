# Key broker

The part of sluice that exchanges an [attempt ticket](attempt-ticket.md) for the key that serves one
[attempt](attempt.md).

It accepts calls only from sluice's two edges, over mutual Transport Layer Security (mTLS). From the
[attempt edge](attempt-edge.md) it takes a ticket that sluice issued for an attempt plow registered,
that has not lapsed and is not revoked, and that names that edge. It issues one
[attempt key](attempt-key.md) for one attempt: the same ticket from the same edge gets the same key
while the key lives. The key has the attempt's budget and never outlives the job, and it stays in the
edge: the job never sees it. From the [trusted edge](trusted-edge.md) it takes no ticket; there it
exchanges a caller's client certificate for a caller key.

The broker reads no token of a continuous integration (CI) system and knows no CI. That a ticket went
to the right run is shown by the [run proof](run-proof.md), which plow's core checks before it asks
for the ticket.
