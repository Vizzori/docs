# Namespace

What holds [repositories](repository.md) on a [code host](code-host.md), given as a chain of the
host's stable ids from the outermost down.

plow's config has a namespace layer between the company and the repository, and a team names the
namespace ids it owns. plow matches both by id, never by path, so a renamed or moved namespace keeps
its config and its team, and a new namespace that takes an old path takes nothing with it.

| Host | Its word |
|---|---|
| GitLab | group, nested groups included |
| GitHub | organization |
| Bitbucket | workspace and project |
| Azure DevOps | organization and project |
