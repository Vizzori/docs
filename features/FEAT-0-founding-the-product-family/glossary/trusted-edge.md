# Trusted edge

sluice's second proxy, for trusted callers only: vizzori and plow's validator.

It runs the same code as the [attempt edge](attempt-edge.md) and checks requests the same way, but
it exchanges no [attempt ticket](attempt-ticket.md), and it is reachable only from plow's core,
vizzori's review service and the trusted [repository](repository.md), each with a mutual TLS (mTLS)
client certificate, which may name only the teams sluice's deployment configuration lists for it.
It is out of reach from attempt virtual machines (VMs) and from the runners of
teams' CI; otherwise an attempt could skip its own key and budget. Calls through it reserve budget
like any other.
