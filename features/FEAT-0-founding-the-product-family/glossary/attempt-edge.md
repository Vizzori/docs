# Attempt edge

sluice's proxy in the network of the attempt virtual machines (VMs): the only place an
[attempt](attempt.md) can send anything during its agent phase.

The edge checks each model request: one of three formats, top-level fields from an allowlist, a cap
on output tokens, no server-side tools, a size limit. It exchanges the job's workload identity
token, or below the strong identity tier the attempt's one-time ticket, for the attempt's key at the
[key broker](key-broker.md), adds that key and the Host header outside the VM,
and forwards the request to sluice's core over mutual TLS (mTLS). It holds no model provider key.
