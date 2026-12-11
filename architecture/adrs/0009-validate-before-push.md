# 9. A patch is validated before any push

Status: accepted
Date: 2026-12-11

## Context

An attempt's patch is untrusted output ([0008](0008-attempt-in-disposable-vm.md)). Once it is
pushed, it can trigger the target project's continuous integration (CI) pipelines, which run with that project's rights. A
patch that edits the CI config, weakens a test, hides an instruction in invisible characters or
carries a secret does its harm at push time, before any person reviews it.

Review by a model, and by a person, comes later and is advisory. It cannot be the barrier.

## Decision

The validate step runs before any push, in plow's validator, outside the attempt.

1. **plumb's [model-free checks](../../features/FEAT-0-founding-the-product-family/glossary/model-free-checks.md)**,
   called in process as a library:
   - the patch schema;
   - `git apply --check` against the base commit hash (SHA) pinned at intake;
   - limits: size, no binary files, no symbolic links that point out of the working copy;
   - [protected paths](../../features/FEAT-0-founding-the-product-family/glossary/protected-path.md);
   - hidden Unicode: invisible, bidirectional-control and Unicode tag characters;
   - secrets (including base64- and hex-encoded ones) and personal data;
   - test weakening.
2. **The model patch check**, through sluice's trusted edge. It looks for harmful changes the
   rules cannot express. It can only add a refusal; it can never let a patch through that the
   model-free checks refused.
3. **A signed [verdict](../../features/FEAT-0-founding-the-product-family/glossary/verdict.md).**
   When every check passes, the verdict signer signs a verdict bound to the patch's digest. A
   refused patch gets the refusal and its reason, and nothing is signed. The bot-applier accepts
   only a patch whose digest matches a valid verdict.

Beside plumb's checks, the validate step scans the patched tree before any push: static application
security testing (SAST), a secret search that decodes base64 and hex, and software composition
analysis (SCA). A finding refuses the patch like a failed check. The same scanners stay blocking
gates in the target project's own pipeline, and their rules and suppression files are protected
paths.

A **protected path** is one a patch may not touch. The list covers at least: CI configuration and
the files it includes; CODEOWNERS; scripts that CI calls; dependency manifests and lock files;
existing tests and test configuration; Dockerfiles and Git hooks; scanner configuration and
suppression files; agent instruction files and folders; plumb rule files and `loam.json`; spec
folders (`.kiro/`, `openspec/`, `specs/`, `.specify/`, and a loam docs repo); generated Gherkin;
plow's own config files; and any path the team adds.

"plumb level 0" is a cheap-model review that plumb runs on every merge request. It is **not** the
model-free checks, and the two are kept apart: the model-free checks block, level 0 advises.

## Consequences

- Two obligations point here. `verdict-before-push`: nothing reaches a target project before the
  validator has checked the patch and a verdict bound to its digest is signed. `protected-paths`: a
  patch touching a protected path is refused.
- An agent cannot rewrite its own task, its acceptance criteria, or the tests that judge it.
- A change that legitimately needs a protected path is made by a person.
- The model-free checks are plumb's, so the same checks run in a team pipeline without plow. Only
  plow's core signs a verdict, though; a check run elsewhere is advisory.
