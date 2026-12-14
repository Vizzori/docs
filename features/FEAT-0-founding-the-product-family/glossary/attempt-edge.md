# Attempt edge

sluice's proxy in the network of the attempt virtual machines (VMs): the only place an
[attempt](attempt.md) can send anything during its agent phase.

The edge checks each model request: one of three formats, top-level fields from an allowlist, a cap
on output tokens, no server-side tools, no content the provider would fetch itself, a size limit. It exchanges the attempt's
[attempt ticket](attempt-ticket.md) for the attempt's key at the [key broker](key-broker.md) and
keeps the key in memory only. It takes the ticket out of each request, adds the key and the Host
header outside the VM, and forwards the request to sluice's core over mutual TLS (mTLS). It takes a
ticket only from the address that first used it, and refuses a value that is no live ticket itself,
sending nothing on. It holds no model provider key.
