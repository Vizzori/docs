# Capability

Something an adapter's host can do that one of plow's guarantees depends on, declared present or
missing in the adapter's capabilities manifest, by plow's schema `plow/capabilities`.

A capability that is missing, or that the adapter cannot confirm for a repository, turns its feature
off and never on: the config resolver's invariant layer refuses to turn the feature on, and a step
that finds the gap at run time refuses with the code `capability_missing`, naming it. The ones plow
depends on most are a merge the host refuses when the head moved, approvals the host enforces, a
label history that names who set each label, who resolved a thread, a written list of the host's
active markup, and a CI identity of the strong tier; without the first three, or below strong, plow
merge is off and a person merges. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

| Host | What is known to be missing | Adapter |
|---|---|---|
| GitLab | approvals do not block a merge on Free; scoped labels are exclusive only on Premium and Ultimate; a merge at an expected head counts as missing on a project with merge trains enabled, or whose merge-train setting the adapter cannot read, because whether `sha` still guards an `auto_merge` train entry is undocumented | this feature |
| Bitbucket Cloud | pull requests have no labels; its merge API takes no expected head, so plow merge is off | a later feature |
| Azure DevOps | tags record no actor; a merge at an expected head is to be confirmed | a later feature |
| Jenkins | no tracker | a later feature |
