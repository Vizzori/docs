# Capability

Something a host, a CI or the installation can do that one of plow's guarantees depends on. Most
capabilities are declared in the capabilities manifest of the adapter configured for their port, by
plow's schema `plow/capabilities`; whether a tracker is configured comes from the installation's
config (PLOW-CAPABILITIES).

A capability that is missing, or that the adapter cannot confirm for a repository, turns its feature
off and never on: the config resolver's invariant layer refuses to turn the feature on, and a step
that finds the gap at run time refuses with the code `capability_missing`, naming it. The ones plow
depends on most are a merge the host refuses when the head moved, approvals the host enforces, a
label history that names who set each label, who resolved a thread, a written list of the host's
active markup, and the [run proof](run-proof.md) a CI run can give. Most are present or missing;
`run_proof` has a kind. Without either of the first two, or where the run proof is not `signed`,
plow merge is off and a person merges. Where it is `none`, no attempt and no step run starts.

What is known about each host is in [the host notes](../../../hosts/README.md). See
[the one API decision](../../../architecture/adrs/0015-one-api-over-code-hosts-and-cis.md).
