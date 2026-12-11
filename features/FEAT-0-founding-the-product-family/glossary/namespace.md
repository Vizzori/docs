# Namespace

What holds [repositories](repository.md) on a [code host](code-host.md), given as a chain of the
host's stable ids from the outermost down.

plow's config has a namespace layer between the company and the repository, and a team names the
namespace ids it owns. plow matches both by id, never by path, so a renamed or moved namespace keeps
its config and its team, and a new namespace that takes an old path takes nothing with it.

| Host | Its word | Adapter |
|---|---|---|
| GitLab | group, nested groups included; GitLab's own API calls the id `namespace_id` | this feature |
| GitHub | organization | a later feature |
| Bitbucket | workspace and project | a later feature |
| Azure DevOps | organization and project | a later feature |
