# Core

The part of vizzori that leads work: it decides which step comes next, which agent does it, how much
it may cost, and what follows an answer. It is the process called the Decider.

The core asks no model and writes nothing to a code host. Agents answer to it, and it reacts by
[rules](reaction.md) that a person configured. What it did stands in its journal, one entry for
everything it was about to do.
