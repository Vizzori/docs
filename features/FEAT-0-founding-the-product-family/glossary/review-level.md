# Review level

How deep a model review of a [pull request](pull-request.md) goes, from vizzori level 0 to level 2.

- **Level 0** is vizzori's own review of every pull request, by a cheap model through sluice's
  [trusted edge](trusted-edge.md). It sees the diff, the units' scenarios and the team's rules, and
  has no tools.
- **Level 1** is a light harness in a virtual machine (VM), reading the repository at the pull
  request's head to answer one narrow question vizzori asked.
- **Level 2** is a full harness in a VM, reading the whole repository and the continuous integration (CI) run logs. It runs on
  plow's triggers, on vizzori's "uncertain" flag or request, on a person's command, or in a sample.

Levels 1 and 2 run as [attempts](attempt.md) of the kind review: they read the code at the pull
request's head, and the files that judge the agent or govern review as they were at the base commit
([decision 0013](../../../architecture/adrs/0013-read-from-base.md)).

A level only goes up: a level that cannot decide asks for the next one. Only a person who did not
request the task may lower it, and that is recorded. Every level is advisory. None of them is the
[model-free checks](model-free-checks.md), which block.
