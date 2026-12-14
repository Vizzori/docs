# Bot-applier

The part of plow's [sealed core](sealed-core.md) that is the only writer to target repositories.

It pushes agent branches, opens and updates [pull requests](pull-request.md), writes comments,
[markers](marker.md) and status checks, and merges only when the team turned plow merge on and the
host has every [capability](capability.md) plow merge needs. It writes only through the write
operations of the code host port and, for the issues it opens, the tracker port, with a short-lived
bot token that it fetches from the secret manager for each write. The token never leaves the
bot-applier's process and ends when the write, or a short batch of writes, ends: revoked or rotated
where the host offers that, and otherwise by the host's shortest expiry. It acts only within the
rights of the person who asked for the [task](task.md). It pushes only a patch with a valid
[verdict](verdict.md), and cleans every text the agent wrote before publishing it. It never approves
a pull request. Every other part of the family, the agent and the [driver](driver.md) included, only
asks.
