# Code host

The system that keeps a team's git [repositories](repository.md) and their
[pull requests](pull-request.md): plow's only writer writes there, and every fact plow re-reads comes
from there.

plow reaches it only through its code host port, `codeHost`: files at a commit, pull requests,
comments and threads, [markers](marker.md), approvals, [permission levels](permission-level.md) and
actors, and merges at an expected head. The [bot-applier](bot-applier.md) holds the code host's
write token, and no other part writes. In the model, the code host is the element `codeHost`; a
team's [CI system](ci-system.md) is a separate element, because the two need not come from one vendor.

| Host | Adapter |
|---|---|
| GitLab, self-hosted or cloud | this feature |
| GitHub, Gitea, Forgejo, Bitbucket, Azure DevOps | a later feature each |
