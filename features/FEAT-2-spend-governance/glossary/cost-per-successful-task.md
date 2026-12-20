# Cost per successful task

What one result of agent work cost: everything spent on the tasks that ended in a month, failed
attempts and failed tasks included, divided by those of them that succeeded. A task succeeded when
its pull request was merged and it did not come back for a reconcile mismatch or a failed metrics
gate within its settle window, seven days by default.

plow gives it two ways. The direct cost counts the attempts of those tasks. The fully loaded cost
divides the team's whole `agents` [lane](lane.md) spend for the month, from its
[statement](statement.md), which also carries the reviews and model patch checks no attempt pays
for. With no success there is no figure, never zero.
