# Budget pool

A node of the budget tree that sluice holds: a monthly limit for one part of a company. There is one
pool for the company, a pool for each division, which may nest, each team's monthly budget below
them, and the team's two [lanes](lane.md). Every reservation fits every pool on its way up to the
company, or it is refused with the level that could not cover it.

A pool's limit may be lower than the sum of its children's, and still holds. Each pool names the
owners its alerts go to and may name a cost center for its [statement](statement.md). A person can
put a [hold](hold.md) on it.
