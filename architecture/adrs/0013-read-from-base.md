# 13. Config and specs are read at the pinned base

Status: accepted
Date: 2026-12-11

## Context

An attempt changes files in a working copy. If anything that judges the attempt were read from that
working copy, the attempt could change what it is judged by: edit its own task, loosen its
acceptance criteria, or switch off a check in the team's config.

Config also changes while work is in flight. A task that started under one process and finished
under another would be judged by rules nobody chose for it.

## Decision

- At intake, a [task](../../features/FEAT-0-founding-the-product-family/glossary/task.md) is pinned
  to a base commit hash (SHA), to the config's SHA and to a profile.
- plow's config resolver reads the config layers (company, namespace, repository, profile) from
  [protected branches](../../features/FEAT-0-founding-the-product-family/glossary/protected-branch.md)
  at that pinned SHA, through the code host port, which proves now that the branch is protected
  and that the SHA is on it by git ancestry, never by a branch's name. It matches the namespace and
  the repository by the code host's stable ids, never by path.
- The trusted side reads the spec at the base SHA, never from the attempt's tree. vizzori's loam
  adapter runs loam on a checkout at that SHA.
- The inputs server serves an attempt only files at the base SHA. The one exception is the code a
  review attempt reviews: the pull request at its head SHA. Everything the review judges that code
  by (the spec, the brief, the rule packs and the config) is still read at the base SHA, and so are
  the files on protected paths that judge the agent or govern review, such as agent instruction
  files, spec folders, vizzori rule files and plow's config files: the review attempt's bundle holds
  them as they were at the base SHA, and a change the pull request makes to them reaches the review
  only as data in its brief.
- Spec folders and plow's config files are protected paths ([0009](0009-validate-before-push.md)),
  so an attempt cannot even propose to change them.
- A task whose source changed after intake (for example a regenerated `tasks.md`) is stale and is
  split again, rather than carried on under the old text.
- A process change does not reach a task in flight: the task finishes under the config it pinned.
  Tightened bounds and expired waivers are the exception; they apply at once.

## Consequences

- Nothing an attempt changes can change what it is judged by.
- `plow config explain` can say exactly which layer each value came from, at which SHA.
- This is the `read-from-base` obligation, tagged on plow's config resolver, on the config
  resolver's and the inputs server's reads from the code host, and on the core's read of tasks from
  loam.
