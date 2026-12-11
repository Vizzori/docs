# Trusted edge

sluice's second proxy, for trusted callers only: plumb and plow's validator.

It runs the same code as the [attempt edge](attempt-edge.md) and checks requests the same way, but
it is reachable only from plow's core, plumb's review service and the trusted project, each with a mutual TLS (mTLS) client
certificate. It is out of reach from attempt virtual machines (VMs) and from teams' pipeline runners; otherwise an
attempt could skip its own key and budget. Calls through it reserve budget like any other.
