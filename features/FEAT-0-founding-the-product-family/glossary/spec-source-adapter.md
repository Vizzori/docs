# Spec-source adapter

vizzori code that reads a [task](task.md) from one kind of spec source: loam, OpenSpec, Kiro, Spec Kit
or an issue written from plow's template.

An adapter lists the changes ready for work, splits a change into units (id, text, acceptance
criteria, order, whether a unit can run in parallel, a hint about files), gives the context an
agent's brief and a review need, checks the spec's structure, and names its spec folders, which
become [protected paths](protected-path.md). It reads the source at the pinned base commit, never
from an attempt's tree.

The adapters live in vizzori because plow already depends on vizzori and review needs the same context.
The loam adapter runs loam read-only, as a process.
