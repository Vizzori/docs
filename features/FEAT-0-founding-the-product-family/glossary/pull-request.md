# Pull request

A proposed change from a head branch into a base branch of a [repository](repository.md), which
people review and approve, and which is merged when they accept it.

plow says pull request on every host, in prose and in its contracts (`pullRequest`,
`PullRequestRef`, `revertPullRequest`, `--pull-request`); it never calls one a change, because a
change is what a spec source names. The bot-applier opens one pull request per task and keeps it a
draft until verify passes, but a draft is a signal and never a control: what holds is that plow
merges no head that did not pass verify. A pull request is named by an opaque reference: the
adapter, the repository and the host's number for it. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

| Host | Its word | Adapter |
|---|---|---|
| GitLab | merge request, numbered by its `iid` | this feature |
| GitHub, Gitea, Forgejo, Bitbucket | pull request | a later feature |
| Azure DevOps | pull request | a later feature |
