# Attempt ticket

A short-lived credential that buys one [attempt](attempt.md) its [attempt key](attempt-key.md),
once, and shows plow's inputs server which attempt asks for its inputs. It works the same way on every
[CI system](ci-system.md).

plow registers the attempt with sluice, which reserves the attempt's whole budget, and then starts
the attempt's [CI run](ci-run.md). After the run has given its [run proof](run-proof.md), plow's core
asks sluice for the ticket and hands it to the run as the answer to its claim, never through the
CI's variables, parameters, artifacts or logs. sluice shows a ticket only once, and both sluice and
plow keep only its hash. An unused ticket lapses after 300 seconds, or after the time plow asks for,
900 seconds at most. While the attempt has no key, the core may ask for a new ticket, which voids the
one before.

The attempt's virtual machine (VM) sends the ticket in the header where a model request carries its
key. At the first call, before any dependency is installed, the [attempt edge](attempt-edge.md)
exchanges it at the [key broker](key-broker.md) for the attempt's key, and keeps the key outside the
VM. From then on the edge takes the ticket only from the address that first used it.

So the VM holds a ticket and no key. Whoever steals the ticket can spend only that attempt's budget,
only through the attempt edge and only until the key stops. An attempt ticket is not a
[step ticket](step-ticket.md), which lets a run the core started call one privileged step.
