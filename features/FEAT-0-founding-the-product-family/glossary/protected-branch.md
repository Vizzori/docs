# Protected branch

A branch on which the host refuses, now, direct pushes from anyone below `maintain` and refuses
force-pushes: plow pins each task's base commit on one, and reads its config and inputs from there.

plow counts a branch as protected only when the host refuses direct pushes from anyone below
`maintain` and refuses force-pushes. It counts a commit as on the branch only when the commit is
reachable from the branch's head by git ancestry, never by a branch name. A branch whose protection
the adapter cannot read is unprotected. When plow refuses a branch, it names the role, the account
or the key that may push to it, so the team knows what to change. A protected branch is not a
[protected path](protected-path.md), which is a path a patch may not touch.

| Host | When plow counts a branch as protected | Adapter |
|---|---|---|
| GitLab | a protected branch that Developers cannot push to, on which no user, group or deploy key is granted push on its own, with force-push off; one that still takes Developers' pushes is unprotected | this feature |
| GitHub | as its branch protection or rulesets say, read through its API | a later feature |
| Gitea | as its protected branch settings say | a later feature |
