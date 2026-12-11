# Model-free checks

plumb's deterministic checks of a patch, run without any model: the patch schema,
`git apply --check` against the pinned base, limits (size, no binary files, no symbolic links out of
the working copy), [protected paths](protected-path.md), hidden Unicode (invisible,
bidirectional-control and Unicode tag characters), secrets and personal data, and test weakening.

plow's validator calls them in process, as a library, before anything is pushed. A team can also
run them in its own pipeline without plow; there the result is advisory, because only plow's core
signs a [verdict](verdict.md).

They are not "plumb level 0". Level 0 is a review by a cheap model
([review level](review-level.md)); the model-free checks block, level 0 advises.
