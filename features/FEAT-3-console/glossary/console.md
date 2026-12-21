# Console

plow's web application for people: the part of plow where a person sees what waits for them, the
agents' work on a feature with every task and attempt, the budgets, the cost of the work, the statements, the effective config
and the health of the installation, and answers what waits.

The console holds no right of its own. A person signs in with the company's identity provider, and
the console calls plow's core with that person's own token, so every action it offers is a step
the person could call without it, and the core checks it as it checks the same command written as
a comment. It reaches sluice only through the core. It writes nothing itself: it has the core
dry-run a change, a [config proposal](config-proposal.md). It opens on the [inbox](inbox.md).
