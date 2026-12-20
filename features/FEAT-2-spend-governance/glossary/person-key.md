# Person key

A short-lived sluice key that a person gets by signing in with the company's identity provider, for
the coding and chat tools on their own machine. It is never a model provider key. It works only at
the [person edge](person-edge.md), spends only its person's [allowance](allowance.md) and, where the
team allows it, their team's `people` [lane](lane.md), and lives 12 hours unless the deployment
sets otherwise. A person holds at most three at a time, and all of them stop at once when an
administrator revokes them.
