# Bot-applier

The part of plow's [sealed core](sealed-core.md) that is the only writer to target repositories.

It pushes agent branches, opens and updates [pull requests](pull-request.md), writes comments,
[markers](marker.md) and status checks, and merges only when the team turned plow merge on and the
host has every [capability](capability.md) plow merge needs. It writes only through the write
operations of the code host port and, for the issues it opens, the tracker port, with a bot token from the secret manager that it fetches for each write
and whose life the adapter keeps short, by expiry or rotation. It pushes only a patch with a valid
[verdict](verdict.md), and cleans every text the agent wrote before publishing it. It never
approves a pull request. Every other part of the family, the agent and the [driver](driver.md)
included, only asks.
