# Repository

A git repository on a [code host](code-host.md), named by the host's stable id and never by its
path.

plow knows three kinds: a target repository, where a task's code goes; the team's attempts
repository, where each attempt runs as a [CI run](ci-run.md) and which holds no right in any target
repository; and the trusted repository that serves the team, where plow's core starts the runs that
call the privileged [steps](step.md), and whose top-level CI definition is the company's own; how plow checks that the team cannot change it is OQ-46 in [the intent](../intent.md). A
repository sits in a chain of [namespaces](namespace.md), and plow's config is read in layers from
the company down through the namespace to the repository.

| Host | Its word | Adapter |
|---|---|---|
| GitLab | project, which also holds the project's CI and issues | this feature |
| GitHub, Gitea, Forgejo, Bitbucket | repository | a later feature |
| Azure DevOps | repository, inside a project that holds several repositories, which is why plow does not say project | a later feature |
