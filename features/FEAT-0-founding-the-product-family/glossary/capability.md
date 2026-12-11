# Capability

Something a host, a CI's workload identity token or the installation can do that one of plow's
guarantees depends on. Most capabilities are declared present or missing in the capabilities
manifest of the adapter configured for their port, by plow's schema `plow/capabilities`; the
identity tier and whether the CI names the runner come from the workload identity profile plow
pins for the CI, which no manifest can raise, and whether a tracker is configured comes from the
installation's config (PLOW-CAPABILITIES).

A capability that is missing, or that the adapter cannot confirm for a repository, turns its feature
off and never on: the config resolver's invariant layer refuses to turn the feature on, and a step
that finds the gap at run time refuses with the code `capability_missing`, naming it. The ones plow
depends on most are a merge the host refuses when the head moved, approvals the host enforces, a
label history that names who set each label, who resolved a thread, a written list of the host's
active markup, and a CI identity of the strong tier; without either of the first two, or below strong, plow
merge is off and a person merges. See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).

| Host | What is known to be missing | Adapter |
|---|---|---|
| GitLab | approvals do not block a merge on Free; scoped labels are exclusive only on Premium and Ultimate; a merge at an expected head counts as missing on a project with merge trains enabled, or whose merge-train setting the adapter cannot read, because whether `sha` still guards an `auto_merge` train entry is undocumented | this feature |
| Bitbucket Cloud | pull requests have no labels; its merge API takes no expected head, so plow merge is off | a later feature |
| Azure DevOps | tags record no actor; a merge at an expected head is to be confirmed | a later feature |
| Jenkins | serves the CI port only; the tracker and every code host capability come from the code host's adapter or a tracker adapter | a later feature |
