# Protected branch

A branch on which the host refuses, now, direct pushes from anyone below `maintain` and refuses
force-pushes: plow pins each task's base commit on one, and reads its config and inputs from there.

plow counts a branch as protected only when the host refuses direct pushes from anyone below
`maintain` and refuses force-pushes. It counts a commit as on the branch only when the commit is
reachable from the branch's head by git ancestry, never by a branch name. An exception to the host's
rule that lets an account below `maintain` push makes the branch unprotected, whether it is made by
name, by file pattern, for a deploy key or a system account, or as a right to bypass the rule. A
rule whose exceptions the adapter cannot read proves nothing; another rule that it reads completely
is enough. A branch whose protection the adapter cannot read is unprotected. When plow refuses a
branch, it names the role, the account or the key that may push to it, so the team knows what to
change. A protected branch is not a [protected path](protected-path.md), which is a path a patch may
not touch.

What is known about each host's rules is in [the host notes](../../../hosts/README.md).
