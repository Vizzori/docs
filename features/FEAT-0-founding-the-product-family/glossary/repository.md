# Repository

A git repository on a [code host](code-host.md), named by the host's stable id and never by its
path.

plow knows three kinds: a target repository, where a task's code goes; the team's attempts
repository, where each attempt runs as a [CI run](ci-run.md) and which holds no right in any target
repository; and the trusted repository that serves the team, where plow's core starts the runs that
call the privileged [steps](step.md) or test an attempt's code, and whose top-level CI definition is
the company's own; how plow checks that the team cannot change it is OQ-46 in
[the intent](../intent.md). A repository sits in a chain of [namespaces](namespace.md), and plow's
config is read in layers from the company down through the namespace to the repository.

| Host | Its word |
|---|---|
| GitLab | project |
| GitHub, Gitea, Forgejo, Bitbucket | repository |
| Azure DevOps | repository, inside a project that holds several repositories, which is why plow does not say project |
