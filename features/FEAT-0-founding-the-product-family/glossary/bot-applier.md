# Bot-applier

The part of plow's [sealed core](sealed-core.md) that is the only writer to target projects.

It pushes agent branches, opens and updates merge requests, writes comments, labels and status
checks, and merges only when the team turned plow merge on. It writes with a short-lived bot token
from the secret manager, pushes only a patch with a valid [verdict](verdict.md), and cleans every
text the agent wrote before publishing it. It never approves a merge request. Every other part of
the family, the agent and the [driver](driver.md) included, only asks.
