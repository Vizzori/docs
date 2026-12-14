# Marker

A flag plow sets on a [pull request](pull-request.md) or an issue to route it, such as `needs-human`
on a task that waits for a person; a pull request carries at most one marker of each kind.

The adapter renders a marker in its host's own way, and plow's core keeps each kind exclusive
itself, whatever the host does. Where the host records who set a label, a person can steer a task
with the labels that show plow's markers; where it does not, a label counts for nothing as input, the marker shows as a
pinned comment and a status, and `/plow` comments, whose authors are always known, steer the task
instead.

| Host | How a marker shows |
|---|---|
| GitLab, GitHub, Gitea, Forgejo | a label |
| Bitbucket Cloud | a pinned comment and a status, because pull requests there have no labels |
| Azure DevOps | a pinned comment and a status, because tags record no actor |
