---
service: loam
status: verified
owner: ybotok
sources:
  - README.md
  - AGENTS.md
  - package.json
  - meta/docs/services/loam/spec.md
  - src/cli.ts
  - src/core/envelope/json.ts
  - src/core/envelope/version.ts
  - src/core/vocabulary/issue.ts
  - src/commands/explain/explain.ts
  - src/commands/status/status.ts
  - src/commands/validate/validate.ts
  - src/core/staging/recovery/finding.ts
  - src/commands/tasks/tasks.ts
  - src/core/tasks/packet.ts
  - src/core/tasks/unit.ts
  - src/commands/gherkin/gherkin.ts
  - src/core/gherkin/digest.ts
  - src/core/gherkin/stamp.ts
  - src/core/gherkin/stale.ts
  - src/commands/verify/verify.ts
  - src/commands/verify/results.ts
  - src/core/results.ts
  - src/core/verify/evidence/edited.ts
  - src/core/verify/record.ts
  - test/status.test.ts
  - test/tasks.test.ts
  - src/commands/subsystem/subsystem.ts
  - src/commands/migrate-openspec/migrate-openspec.ts
  - src/commands/init/init.ts
  - src/core/agent/tools/registry.ts
  - src/commands/init/hosts/mcp.ts
  - src/core/jsonschema/refs.ts
  - src/commands/mcp/mcp.ts
  - src/core/explain/lookup.ts
  - src/core/explain/refusals.ts
  - src/core/explain/fix-tables.ts
  - src/core/explain/families.ts
  - src/core/vocabulary/report.ts
  - src/commands/archive/plan/gate.ts
  - src/commands/archive/run.ts
  - CHANGELOG.md
  - src/core/tasks/sources.ts
  - src/core/tasks/stamps.ts
  - src/core/tasks/record.ts
  - src/core/gherkin/emit.ts
  - src/core/gherkin/read.ts
  - src/core/vocabulary/steps.ts
  - src/commands/gherkin/reconcile.ts
  - src/commands/gherkin/commit.ts
  - src/commands/validate/service/service.ts
  - src/commands/verify/record.ts
  - src/core/verify/checklist.ts
  - src/core/envelope/config.ts
  - src/core/diff/scope/changed-paths.ts
  - src/core/staging/lock.ts
  - src/core/staging/recovery/recover.ts
  - test/envelope-identity.test.ts
  - test/cli-entry.test.ts
  - test/explain.test.ts
  - test/validate.test.ts
  - test/gherkin.test.ts
  - test/verify-federation.test.ts
  - test/verify.test.ts
  - test/verify-matching-run.test.ts
  - test/verify-scenario-report.test.ts
  - src/core/staging/txn/transaction.ts
  - src/core/staging/interrupted.ts
  - test/staging-txn.test.ts
  - test/write-path-integrity.test.ts
  - test/lock-break.test.ts
  - src/commands/init/options.ts
  - src/commands/init/example.ts
  - src/commands/init/hosts/write.ts
  - src/core/agent/scaffold.ts
  - src/core/docs.ts
  - test/wiring.test.ts
  - test/agents.test.ts
  - test/init-mcp.test.ts
  - test/init-example.test.ts
  - src/commands/open.ts
  - src/core/workspace/discover.ts
  - test/open.test.ts
  - src/commands/seed/seed.ts
  - src/commands/seed/commit.ts
  - src/commands/seed/plan.ts
  - test/seed.test.ts
  - src/commands/new/new.ts
  - src/commands/new/commit.ts
  - src/commands/new/modifies.ts
  - test/new.test.ts
  - src/commands/adopt/adopt.ts
  - test/adopt.test.ts
  - src/commands/rebase/rebase.ts
  - src/commands/rebase/edit.ts
  - src/commands/rebase/plan.ts
  - src/commands/rebase/living.ts
  - test/requirement-baseline.test.ts
  - src/commands/archive/archive.ts
  - src/commands/archive/plan/specs.ts
  - src/core/staging/snapshot/manifest.ts
  - test/archive.test.ts
  - test/archive-rollback.test.ts
  - src/commands/unarchive/unarchive.ts
  - src/commands/unarchive/restore.ts
  - test/unarchive.test.ts
  - src/commands/vouch/vouch.ts
  - src/commands/vouch/run.ts
  - src/commands/vouch/prompt/confirm.ts
  - src/commands/vouch/vet/verify.ts
  - src/core/provenance/git.ts
  - test/vouch.test.ts
  - test/vouch-pack.test.ts
  - test/vouch-sample.test.ts
  - src/commands/subsystem/edit.ts
  - src/commands/subsystem/move.ts
  - src/commands/subsystem/sync.ts
  - src/commands/subsystem/txn/txn.ts
  - src/core/provenance/gitq/moves.ts
  - test/subsystem-command.test.ts
  - test/subsystem-move.test.ts
  - test/subsystem-sync.test.ts
  - test/platform-views.test.ts
  - src/commands/list/list.ts
  - src/commands/show/show.ts
  - src/commands/show/service.ts
  - test/list.test.ts
  - test/show.test.ts
  - test/introduced-service.test.ts
  - src/commands/context/context.ts
  - src/core/pack/pack.ts
  - src/core/pack/requirement.ts
  - src/commands/delta/delta.ts
  - test/context.test.ts
  - test/delta-json.test.ts
  - test/requirement-outline.test.ts
  - test/intent-ref.test.ts
  - src/commands/explore.ts
  - src/commands/dependencies.ts
  - src/commands/steps/steps.ts
  - test/explore.test.ts
  - test/dependencies.test.ts
  - test/steps-inventory.test.ts
  - src/commands/diff/diff.ts
  - src/core/diff/base-git.ts
  - test/diff.test.ts
  - src/commands/gate/gate.ts
  - src/core/gate/checks.ts
  - src/core/gate/report.ts
  - test/gate-command.test.ts
  - src/commands/doctor.ts
  - src/core/doctor/doctor.ts
  - src/core/doctor/residue.ts
  - test/doctor.test.ts
  - src/commands/mcp/serve.ts
  - src/commands/mcp/dispatch.ts
  - src/core/mcp/tools.ts
  - src/core/mcp/author-tools.ts
  - src/core/mcp/protocol.ts
  - test/mcp-protocol.test.ts
  - test/mcp-serve.test.ts
  - test/mcp-stdio.test.ts
  - src/commands/instructions.ts
  - test/instructions.test.ts
  - src/commands/migrate-openspec/openspec/decisions.ts
  - src/commands/migrate-openspec/materialize/stage.ts
  - src/commands/migrate-openspec/materialize/target.ts
  - test/migrate-openspec-command.test.ts
  - test/migrate-openspec-loss.test.ts
  - test/stress-cli-entry.test.ts
last_verified: 2026-12-11
vouched_by: sPentsov <ybotok@gmail.com>
sources_digest: 9f1613ef9adc63ad
sources_files: |-
  524d80a41708ddf1  AGENTS.md
  06b83a84bd3fbdf1  CHANGELOG.md
  3670053b9a27ef96  README.md
  0a182ac30e22ee40  meta/docs/services/loam/spec.md
  b21ca42ef0625cd6  package.json
  6e3eeb2427e898e3  src/cli.ts
  93d0cb893586e2de  src/commands/archive/plan/gate.ts
  2835fed33549f46d  src/commands/archive/run.ts
  2bb694db2f7e5bba  src/commands/explain/explain.ts
  c4f108941c915746  src/commands/gherkin/commit.ts
  2a989dcdd1b297c6  src/commands/gherkin/gherkin.ts
  0ed1164dda9c8520  src/commands/gherkin/reconcile.ts
  9c59654fe60d03e1  src/commands/init/hosts/mcp.ts
  ca7fdf5150e823dc  src/commands/init/init.ts
  833a4b4e969b7d5e  src/commands/mcp/mcp.ts
  efb9646a2ed19617  src/commands/migrate-openspec/migrate-openspec.ts
  9e231b2f5c81858c  src/commands/status/status.ts
  75cce15fa83e58a3  src/commands/subsystem/subsystem.ts
  46a607869579fbd8  src/commands/tasks/tasks.ts
  aacd48579d1c5066  src/commands/validate/service/service.ts
  4594053d6b0d0011  src/commands/validate/validate.ts
  1266466c3f428261  src/commands/verify/record.ts
  dffbf627f85a4483  src/commands/verify/results.ts
  7b07312e59cd32bf  src/commands/verify/verify.ts
  6717ad2d957f490d  src/core/agent/tools/registry.ts
  f0b4456c2d5c2e5d  src/core/diff/scope/changed-paths.ts
  4b318dafbf5bf73b  src/core/envelope/config.ts
  553f1bc42380ff09  src/core/envelope/json.ts
  ce5fcd36e7e6c471  src/core/envelope/version.ts
  b83d7e9588fff9b1  src/core/explain/families.ts
  d83a458c4e5d8cb0  src/core/explain/fix-tables.ts
  2ea352ee4c425682  src/core/explain/lookup.ts
  af05fb7fe68a1b4b  src/core/explain/refusals.ts
  7bb4adc49aae27ce  src/core/gherkin/digest.ts
  aea6cf1e2b914fb9  src/core/gherkin/emit.ts
  ce029057907444ab  src/core/gherkin/read.ts
  dd22769a5f56355b  src/core/gherkin/stale.ts
  72a60839022774c8  src/core/gherkin/stamp.ts
  44f2f48fedc3afcd  src/core/jsonschema/refs.ts
  3a19a1e5c77e0c3e  src/core/results.ts
  0189e191308bdf20  src/core/staging/lock.ts
  c3deb52d8cb8d332  src/core/staging/recovery/finding.ts
  40f1f9594bccddc6  src/core/staging/recovery/recover.ts
  202b51ff8aad1639  src/core/tasks/packet.ts
  4c79a5fd1f5cfc4d  src/core/tasks/record.ts
  907416d31675ec83  src/core/tasks/sources.ts
  0b55466c2961fce1  src/core/tasks/stamps.ts
  89b4c739c9f805ab  src/core/tasks/unit.ts
  fd3d38c6344da294  src/core/verify/checklist.ts
  1093b129241aa5fe  src/core/verify/evidence/edited.ts
  8a646d579f317db7  src/core/verify/record.ts
  8548225199ea4935  src/core/vocabulary/issue.ts
  cc52d7c91944ce75  src/core/vocabulary/report.ts
  06f24b02496d635a  src/core/vocabulary/steps.ts
  6e909e63594c3c24  test/cli-entry.test.ts
  86e2b42cf0f2f71c  test/envelope-identity.test.ts
  a73d1bbdebff0678  test/explain.test.ts
  788a22022c8d9017  test/gherkin.test.ts
  e442e0fa1e89aeba  test/status.test.ts
  4eaa48e0e217b972  test/tasks.test.ts
  8f8b4cb580ecb411  test/validate.test.ts
  2916218cc9f52401  test/verify-federation.test.ts
  943a6a971dbe84a7  test/verify-matching-run.test.ts
  f679b0a3174233db  test/verify-scenario-report.test.ts
  f6e25daa44529570  test/verify.test.ts
content_digest: 6e32f9891344475d
---

# loam

## Purpose

loam is a command-line tool (CLI) that keeps the design of a software system in one docs
repository, as plain files: C4 models in LikeC4, OpenAPI, AsyncAPI and JSON Schema contracts, requirements with
Gherkin scenarios, obligations and architecture decision records (ADRs). It checks that those
files agree with each other. It is one Node.js program: each command reads the files, answers and
exits; `loam mcp` alone keeps running, serving tool calls over standard input and output until its input closes.

People and machines use it the same way. A person reads a text report. A coding agent or a
continuous integration (CI) job passes `--json`, reads one JavaScript Object Notation (JSON)
object, and branches on stable codes and on the exit code, never on message text.

This baseline was written from loam's code and tests at version 0.2.0-alpha.22 (Vizzori/loam), and
its command requirements from the main branch after it. A person read it against the code and
vouched for it before the command requirements were added; those wait for the next vouch. It states
the promises that callers depend on: plain files, the JSON envelope, exit codes, stable codes, the
task list, the generated Gherkin and its drift check, verification from a test report, and the
commands that only read. It also gives every other command a requirement: the other writers
(`init`, `open`, `seed`, `new`, `rebase`, `archive`, `unarchive`, `vouch`, `subsystem` and `views`)
and how they commit, the lenses (`list`, `show`, `context`,
`delta`, `explore`, `dependencies`, `steps` and `diff`), the brief `adopt` prints, the health checks
(`gate` and `doctor`), the agent surface (`mcp` and `instructions`) and the OpenSpec migration
(`audit-openspec` and `migrate-openspec`).

## Requirements

### Requirement: Every document is a plain file in the repository
Requirement-ID: LOAM-PLAIN-FILES

loam works on files a person can read without it.

- THE SYSTEM SHALL keep every document it reads or writes as a plain file in the user's own git checkout: Markdown, YAML, JSON, LikeC4 or Gherkin, and TOML for the Gemini CLI commands and the Codex MCP configuration that `loam init` can write.
- THE SYSTEM SHALL NOT need a server, a database, a background process or a network call to answer any question about those files.
- THE SYSTEM SHALL keep no state of its own outside those files: a status, a task list or a verdict is derived from the files again on every run.

#### Scenario: The same files give the same answer anywhere
- **Given** a docs repo with a feature in flight, and a copy of its files in another directory
- **When** `loam status --json` runs over each
- **Then** both envelopes report the same features, states and next steps

#### Scenario: What loam writes is plain text
- **Given** an empty directory where `loam init --create --docs .` ran, then `loam new FEAT-1 --title Orders --new-service orders`
- **When** every file under the directory is listed
- **Then** each file that is not empty is Markdown, YAML, JSON or LikeC4 text
- **And** none is a database, a binary file or a link to storage outside the directory

### Requirement: `--json` answers in one versioned envelope
Requirement-ID: LOAM-JSON-ENVELOPE

A machine caller reads one JSON object per run, whatever happened.

- WHEN a command runs with `--json` THE SYSTEM SHALL write exactly one JSON object to standard output (`loam mcp` aside, whose standard output carries protocol frames, and a request for help or the version (`--help`, `-h`, `loam help`, `--version`, `-V`), which prints commander's plain text and exits 0), carrying `contractVersion` (the version of the envelope's shape, `1.0` today), `version` (the version of the loam binary that answered) and `ok`.
- WHEN the command succeeds THE SYSTEM SHALL also carry `command`, naming the verb that produced the payload, beside the payload's own keys.
- WHEN the command refuses THE SYSTEM SHALL carry `ok: false` and an `error` object with a stable `code` and a `message`, still on standard output.
- IF the command line does not parse (an unknown flag, a missing argument) THEN THE SYSTEM SHALL answer with the envelope and the code `invalid-option`; IF an unexpected exception escapes THEN THE SYSTEM SHALL answer with the code `internal`, never with a stack trace on standard output.
- THE SYSTEM SHALL keep `contractVersion` when a payload key is added, and SHALL change it only for an incompatible change to `ok`, `error` or their meaning.

#### Scenario: A success names the binary and the verb
- **Given** a docs repo with a loam.json
- **When** `loam status --json` runs
- **Then** standard output holds one JSON object
- **And** it carries `contractVersion` "1.0", `ok` true and `command` "status"
- **And** its `version` is the version `loam --version` prints

#### Scenario: A refusal is still an envelope
- **Given** a directory with no loam.json in it or above it
- **When** `loam status --json` runs
- **Then** standard output holds one JSON object with `ok` false and `error.code` "no-config"
- **And** the process exits 1

#### Scenario: A usage error is still an envelope
- **Given** any directory
- **When** `loam validate --all --unknown-flag --json` runs
- **Then** standard output holds one JSON object with `ok` false and `error.code` "invalid-option"
- **And** the process exits 1

### Requirement: Exit codes are stable
Requirement-ID: LOAM-EXIT-CODES

The exit code tells a shell or a pipeline whether to go on, without reading any output.

- THE SYSTEM SHALL exit 0 when a command succeeded, and 1 when it refused, failed or found a gating error. It SHALL use no other exit code; a change to this is a breaking change announced in the changelog.
- `loam validate` SHALL exit 1 when it reports any error finding. With `--strict` it SHALL also exit 1 when it reports any warning; `--strict` SHALL NOT change the report or the JSON payload.
- `loam status` SHALL exit 0 whenever it could report, however incomplete or incoherent the work it reports: it reports and does not gate.
- `loam tasks` SHALL exit 1 when a document the task list depends on could not be read, even though it still answers, so that a pipeline never takes an empty list for finished work.

#### Scenario: What validate's exit code means
- **Given** a docs repo whose validation reports <findings>
- **When** `<command>` runs
- **Then** the process exits <exit>

| findings | command | exit |
|---|---|---|
| no error and no warning | loam validate --all | 0 |
| warnings and no error | loam validate --all | 0 |
| warnings and no error | loam validate --all --strict | 1 |
| one error | loam validate --all | 1 |

#### Scenario: Reporting is not gating
- **Given** a feature whose delta.likec4 does not parse and whose intent.md is missing
- **When** `loam status` runs for that feature
- **Then** it reports the feature's state
- **And** the process exits 0
- **And** validating the same feature with `loam validate` exits 1

### Requirement: Finding and error codes are stable and explained by `loam explain`
Requirement-ID: LOAM-STABLE-CODES

A caller branches on a code, and a person looks the same code up.

- Every finding SHALL carry a stable `code` (for example `gherkin.stale`), and every refusal a stable `error.code` (for example `no-config`). The message beside a code MAY be reworded; THE SYSTEM SHALL NOT rename or remove a code without a breaking-change entry in the changelog.
- `loam explain <code>` SHALL say what a code means and, for a finding code, what to do about it, from the same binary that emits it, and SHALL work without a loam.json or a docs repo. The exceptions are the OpenSpec migration codes (`openspec.*` and `mapping.*`, from `loam audit-openspec` and `loam migrate-openspec`) and the two `ok` confirmations `archedge.covered` and `gherkin.current`: it refuses those with `unknown-target`.
- `loam explain --codes --json` SHALL list every refusal code and every finding code the binary can explain: all it emits except the OpenSpec migration codes (`openspec.*`, `mapping.*`) and the `ok` confirmations `archedge.covered` and `gherkin.current`.
- WHEN a command refuses in text mode THE SYSTEM SHALL print the refusal on standard error, ending with the code and the matching `loam explain <code>` line, and SHALL NOT print the refusal on standard output. Whatever a command already wrote to standard output before a later check refused stays there: `loam archive` its warnings and plan lines, `loam unarchive` its header, an interactive `loam vouch` its question. A vouch a person declined prints no `loam explain` line, and an exception that escapes a command unexpectedly prints only its message.

#### Scenario: A refusal points at its explanation
- **Given** a directory with no loam.json in it or above it
- **When** `loam status` runs without `--json`
- **Then** standard error ends with the line `no-config  ·  loam explain no-config`
- **And** nothing is written to standard output

#### Scenario: An explanation needs no setup
- **Given** a directory with no loam.json in it or above it
- **When** `loam explain gherkin.stale` runs
- **Then** it prints what the code means and how to fix it
- **And** it does not refuse with `no-config`

#### Scenario: The codes can be listed
- **Given** any directory
- **When** `loam explain --codes --json` runs
- **Then** the envelope lists the finding codes and the refusal codes, `gherkin.stale` and `no-config` among them

### Requirement: `loam tasks --json` lists a feature's open units with their stage
Requirement-ID: LOAM-TASKS

The open work of one feature, derived from its documents, unit by unit.

- WHEN `loam tasks <feature> --json` runs THE SYSTEM SHALL list the feature's units of work that are not done, each with an `id`, a `kind`, a `subject`, the step it waits at (`at`), the promise it is about (`claim`), and the check that closes it (`done.check`). Run without `--service` in a service repository whose service the feature touches, the list SHALL hold only that service's units.
- The step SHALL be one of `describe` (a requirement with no scenario yet), `generate` (a scenario the service's generated suite does not carry yet; known only when the command runs in that service's own repository), `implement` (any other open unit) and `attested` (confirmed on an agent's word rather than by a test run, so it stays listed).
- A unit's `id` SHALL be the claim id `loam verify` uses for the same promise, so a unit can be handed straight to `loam verify`; a `describe` unit gets an id derived from the feature, the service, the spec file and the requirement's `Requirement-ID`, or its name when it has none.
- THE SYSTEM SHALL keep no "done" flag: a unit that is done is no longer listed.
- `--service <id>` SHALL narrow the list to one service's units, and `--next` SHALL return only the first unit of the frontier, with the rest of the payload unchanged.
- IF the feature is archived, or `--service` names a service that neither the docs repo nor the feature knows, THEN THE SYSTEM SHALL refuse with `unknown-target`.

#### Scenario: A requirement without a scenario waits to be described
- **Given** a feature whose spec delta adds a requirement with no `#### Scenario:`
- **When** `loam tasks` runs for that feature with `--json`
- **Then** the list holds one unit for that requirement at step `describe`
- **And** its `done.check` says the requirement needs at least one scenario

#### Scenario: Done work disappears
- **Given** a feature with one open `scenario.tested` unit at step `implement`
- **When** a passing test report for that scenario's tag is recorded with `loam verify` and `loam tasks` runs again
- **Then** the unit is no longer listed
- **And** the open count is one lower

#### Scenario: An archived feature is refused
- **Given** a feature that has been archived
- **When** `loam tasks` runs for it with `--json`
- **Then** the envelope carries `ok` false and `error.code` "unknown-target"

### Requirement: `loam gherkin` writes one tagged scenario per requirement scenario
Requirement-ID: LOAM-GHERKIN-DIGEST

Scenarios become runnable test skeletons, and each one carries the digest of the words it was made from.

- WHEN `loam gherkin` runs in a service's own repository THE SYSTEM SHALL write one `.feature` file per requirement, with `Feature:` named after the requirement and one `Scenario:` per scenario, its Given, When, Then, And and But bullets becoming steps.
- THE SYSTEM SHALL tag each scenario `@loam-digest-<hex>`, where the hex is the first 16 characters of a SHA-256 hash of the scenario's body, salted with the service id and, for `arch.spec.md`, with the architecture axis. The same words in the same service and axis SHALL give the same tag, and changed words a new one.
- `loam gherkin <feature>` SHALL write the feature's ADDED and MODIFIED requirements for the service, each file tagged with the feature id. `loam gherkin` with no feature (`--service <id>` may name the repository's own service) SHALL write the whole living suite from `spec.md` and `arch.spec.md`, except that a file tagged with a feature still in flight SHALL be kept rather than overwritten. Architecture files SHALL be tagged `@architecture` and named `arch--<slug>.feature`.
- The first Markdown table at the margin of a scenario SHALL become the Examples of a Scenario Outline when it is readable: a `|---|` delimiter row under the header, at least one row, and every row the header's width. An unreadable first table, and every later margin table, SHALL stay in the scenario's description, and `loam gherkin` and `loam validate` (`requirements.examples-malformed`) SHALL report the scenario.
- THE SYSTEM SHALL write only under `<gherkinDir>/loam/` (`features/loam/` by default). Each file SHALL open with a line naming the loam version and saying not to edit it by hand. A run SHALL rewrite its own scope, delete its own orphans and touch nothing outside that directory.
- IF a feature run would overwrite a file that another feature still in flight owns THEN THE SYSTEM SHALL refuse the whole run with `gherkin-conflict`.

#### Scenario: The same words give the same tag
- **Given** a service whose spec.md holds a requirement with one scenario
- **When** `loam gherkin` generates the service's living suite twice, with no change to the spec in between
- **Then** both runs write byte-identical files
- **And** the scenario carries the same `@loam-digest-` tag both times

#### Scenario: Changed words give a new tag
- **Given** a generated suite for a service
- **When** one Then line of one scenario is reworded in spec.md and `loam gherkin` generates the living suite again
- **Then** that scenario's tag changes
- **And** every other scenario keeps its tag

#### Scenario: The team's own features are left alone
- **Given** a hand-written `features/login.feature` beside the generated `features/loam/` directory
- **When** `loam gherkin` generates the living suite
- **Then** `features/login.feature` is unchanged

### Requirement: `loam validate --service` reports Gherkin that drifted from the spec, and `--strict` fails on it
Requirement-ID: LOAM-GHERKIN-DRIFT

A generated suite that no longer says what the spec says is reported, not trusted.

- WHEN `loam validate --service <id>` runs in the service's own repository and `<gherkinDir>/loam/` exists THE SYSTEM SHALL compare the generated suite with the living spec, scenario by scenario, by digest.
- THE SYSTEM SHALL report `gherkin.missing` for a scenario whose digest no generated scenario of the same axis carries.
- THE SYSTEM SHALL report `gherkin.stale` for a generated scenario whose digest matches no current scenario, while its requirement still exists.
- THE SYSTEM SHALL report `gherkin.orphaned` once for a generated file whose requirement no longer exists.
- THE SYSTEM SHALL report `gherkin.edited` for a generated file whose text is not what this loam version writes for the current words, leaving aside the requirement's description, scenario titles and trailing whitespace, and `gherkin.other-version` for the same difference in a file another loam version wrote.
- A generated file tagged with a feature still in flight SHALL be left out of the `gherkin.stale` and `gherkin.orphaned` checks, and SHALL be compared for `gherkin.edited` and `gherkin.other-version` against that feature's delta, not against the living spec. A change to the delta's words after the file was generated is not reported by these checks.
- These findings SHALL be warnings: without `--strict` they do not change the exit code, and with `--strict` the run SHALL exit 1.
- A service repository that never generated a suite SHALL get none of these findings.

#### Scenario: Each kind of drift is named
- **Given** a service repository whose generated suite matched the living spec
- **When** <change>
- **And** `loam validate` runs in that repository, bound to the service by its loam.json
- **Then** it reports the warning <code>

| change | code |
|---|---|
| a new scenario is added to spec.md | gherkin.missing |
| one scenario in spec.md is reworded | gherkin.stale |
| a requirement is removed from spec.md | gherkin.orphaned |
| one step in a generated file is edited by hand | gherkin.edited |

#### Scenario: Strict mode fails on drift
- **Given** a service repository whose validation reports no error and one `gherkin.stale` warning
- **When** `loam validate --strict` runs in that repository
- **Then** the process exits 1
- **And** the same run without `--strict` exits 0

#### Scenario: No suite, no finding
- **Given** a service repository whose loam.json sets no `gherkinDir`, with no `features/loam/` directory
- **When** `loam validate` runs in that repository
- **Then** no `gherkin.` finding is reported

### Requirement: `loam verify --results` confirms a scenario only from a run report that carries its tag
Requirement-ID: LOAM-VERIFY-RESULTS

A scenario counts as tested only when a test run that names it passed.

- WHEN `loam verify <feature> --results <report>` runs in a service repository THE SYSTEM SHALL answer the scenario claims from the report, matching a report scenario to a claim only by its `@loam-digest-<hex>` tag, and record the answers, provided every other claim in the run's scope (the feature's, or with `--service` that service's) is answered in the same run, by `--record <answers.json>` or, for `api.exposes` claims, by `--contract-results <report>`; otherwise THE SYSTEM SHALL refuse with `answers-mismatch`, naming the unanswered claims, and record nothing. It records only the claims of the service the repository's loam.json names, bound to the repository's current commit, whether or not `--service <id>` is passed; a `--service` naming another service is refused with `service-mismatch`.
- THE SYSTEM SHALL read two report shapes: a cucumber JSON report, and loam's runner-neutral `{"loamScenarioReport": 1, "results": [{"digest": "<16 hex>", "status": "passed"}]}`, whose status is `passed` or `failed`.
- THE SYSTEM SHALL confirm a claim only when every report scenario carrying its tag passed: at least one step ran, every step and every before or after hook passed, the scenario status passed where the report gives one, and a cucumber run ran as many steps as the generated scenario has.
- THE SYSTEM SHALL leave a claim unconfirmed, with the reason, when no report scenario carries its tag, when a run carrying it failed or was only skipped, or when the generated file was edited by hand (or written by another loam version with different text).
- A feature with at least one claim, whose record answers the feature's current claims, whose every claim is confirmed, and every scenario claim by a passing run, SHALL read `verified`. IF any scenario claim rests on an agent's word instead THEN it SHALL read `attested`. Anything less SHALL read `unverified`: a feature with no claims, and a record written before the feature's claims last changed, read `unverified` however many of the answers are confirmed.

#### Scenario: Whether a run confirms a scenario
- **Given** a cucumber report and a scenario claim whose generated scenario has three steps
- **When** the report holds <run> and `loam verify` reads it with `--results`
- **Then** the claim is <answer>

| run | answer |
|---|---|
| one run with that tag, all three steps passed | confirmed |
| no scenario with that tag | unconfirmed |
| one run with that tag, the second step failed | unconfirmed |
| one run with that tag, all steps skipped | unconfirmed |
| one run with that tag, one step that passed | unconfirmed |
| two runs with that tag, one passed and one failed | unconfirmed |

#### Scenario: A green run of an edited scenario is not evidence
- **Given** a generated scenario whose Then step was weakened by hand under the same tag
- **When** a passing report for that tag is read by `loam verify` with `--results`
- **Then** the claim stays unconfirmed
- **And** the reason names the edited file and says to regenerate it

### Requirement: Writers change the docs repo one at a time, and all or nothing
Requirement-ID: LOAM-WRITE-COMMIT

A command that changes several documents leaves the whole change or none of it, even when it is killed.

- `loam new`, `loam rebase`, `loam archive`, `loam unarchive`, `loam vouch`, `loam seed`, `loam views`, the `loam subsystem` verbs that write (`new`, `move`, `rename`, `rm`, `sync`) and `loam verify` when it records SHALL hold the docs repo's lock, the file `.loam-lock` in its root, while they write. `loam archive`, `unarchive`, `rebase`, `seed`, `views` and the subsystem verbs SHALL also hold it while they read and plan; `loam new` and `loam vouch` read and plan without it, and check again under it before they write. WHEN another loam command that is still running holds the lock THE SYSTEM SHALL answer `docs-busy` and write nothing, rather than wait for it indefinitely. A lock that names a process on this host that no longer exists SHALL be broken and taken.
- Before it writes, such a writer SHALL look for the journal of an interrupted predecessor (`.loam-commit` in the docs repo root) and complete it, checking the digests the journal recorded: an interrupted `loam archive` is undone, unless its last step, the move of the feature into `features/archive/`, had landed, in which case it is kept; an interrupted `loam unarchive` has its file restores finished, and the feature stays archived until `loam unarchive` runs again; an interrupted commit of any other of these writers is rolled forward from the files it had staged. IF that cannot be done safely THEN THE SYSTEM SHALL refuse with `commit-interrupted`; files it repaired before it reached the unsafe one stay repaired.
- WHEN a write fails part-way THE SYSTEM SHALL put back every file it had already changed and refuse: with `merge-failed` in most writers, `restore-failed` in `loam unarchive` and `move-failed` in `loam subsystem move` and `rename`. IF putting them back fails too THEN it SHALL refuse with `rollback-incomplete`. A writer that finds its target changed by someone else between its read and its write refuses instead: `already-exists` in `loam new` and `loam subsystem new`, `vouch-raced` in `loam vouch`.
- `loam init` writes its docs-repo scaffold, its agent files and loam.json directly, without the docs lock or a journal; its `--example` copy and its MCP and Copilot files go through a journal in the directory they are written to. `loam open` and `loam audit-openspec --write-mapping` write their one file directly.

#### Scenario: A second writer waits its turn or refuses
- **Given** a docs repo whose lock is held by another loam command that is still running
- **When** `loam new FEAT-2 --title Refunds --touches orders --json` runs
- **Then** the envelope carries `ok` false and `error.code` "docs-busy"
- **And** no file of the docs repo has changed

#### Scenario: A killed writer is completed by the next one
- **Given** a `loam new` that was killed after it wrote its journal and before it had moved every file into place
- **When** the next `loam new` takes the lock
- **Then** the killed command's scaffold is completed, byte for byte, before anything else is written

### Requirement: `loam init` binds a repository to a docs repo, and creates one only when asked
Requirement-ID: LOAM-INIT

Every other command needs the docs repo that `loam init` names or creates.

- WHEN `loam init` runs THE SYSTEM SHALL write `loam.json` in the current directory, naming the docs repo given by `--docs` (`.loam-docs` by default) as it was typed, with backslashes turned into forward slashes and trailing separators dropped, and the repository's service when `--service` names one. A later run without `--docs` SHALL keep the `docsDir` that loam.json already names.
- IF `--docs` names a directory that does not exist, or that is not a docs repo (one holding `services/` and `AGENTS.md`), THEN THE SYSTEM SHALL refuse with `invalid-option`, unless `--create` is given. With `--create` it SHALL scaffold a docs repo there: `architecture/landscape.likec4`, `services/` and `features/` (each with a `.gitkeep`), `README.md`, `AGENTS.md`, `likec4.config.json` and the docs repo's own loam.json.
- Joining an existing docs repo without `--create` SHALL write nothing into it, unless the current directory is the docs repo itself; with `--create`, the scaffold files it lacks are added. A scaffold file that already exists SHALL never be overwritten, the loam.json of the current directory aside.
- IF a loam.json in a parent directory already governs the current directory THEN THE SYSTEM SHALL refuse with `already-exists`, unless `--force` is given.
- THE SYSTEM SHALL write agent commands and skills for the agent tools `--tools` names, or else for those it detects in the current directory, or else for Claude Code, with the workflows `--agent-profile` selects (`full`, `service` or `docs`), unless `--no-commands` or `--no-skills` turns them off. It SHALL record the digest of each agent file it writes in loam.json's `agentFiles`, and a later run SHALL rewrite such a file only while its bytes still match that digest: a file a person edited stays as it is.
- `--mcp` SHALL also write `.mcp.json` in the current directory (and Codex's or OpenCode's configuration when those tools are selected), so that an MCP host starts `loam mcp` for the repository. An existing file at any of those paths SHALL be left untouched.
- `--example <dir>` SHALL copy the example docs repo packaged with loam into `<dir>`, which must not exist or must be empty (otherwise `already-exists`), and stop: it binds no repository and scaffolds nothing else.

#### Scenario: A docs repo is created once, then joined
- **Given** an empty directory
- **When** `loam init --create --docs . --json` runs in it
- **Then** the envelope's `docsRepo` is "created", and the directory holds `services/`, `features/`, `architecture/landscape.likec4` and `AGENTS.md`
- **And** a second `loam init` there creates no file and overwrites none but its loam.json

#### Scenario: A mistyped docs repo is refused, not created
- **Given** a repository with no docs repo at `../docs-typo`
- **When** `loam init --docs ../docs-typo` runs without `--create`
- **Then** it refuses with `invalid-option`
- **And** no `../docs-typo` directory exists afterwards

#### Scenario: An agent file a person edited is kept
- **Given** a repository where `loam init` wrote `.claude/commands/loam-check.md`, which a person then edited
- **When** `loam init` runs there again
- **Then** the edited file is byte-identical to the person's version

### Requirement: `loam open` writes one workspace file for the docs repo and its bound checkouts
Requirement-ID: LOAM-OPEN

One editor window for the docs repo and the service repositories bound to it.

- WHEN `loam open` runs THE SYSTEM SHALL write one VS Code workspace file (`loam.code-workspace` in the current directory, or the file `--out` names) whose folders are the docs repo, the current repository, and the checkouts it finds one level under the docs repo's parent directory and under the current repository's parent directory whose loam.json names the same docs repo. `--root <dir>` (repeatable) SHALL replace the directories it scans.
- Folders SHALL be written as relative paths with forward slashes (absolute for a checkout on another drive), and two runs over the same checkouts SHALL write byte-identical files.
- IF the workspace file exists THEN THE SYSTEM SHALL refuse with `already-exists`, unless `--force` is given.
- IF two checkouts declare the same service THEN THE SYSTEM SHALL refuse with `binding-duplicate`, and IF it finds no checkout besides the docs repo THEN with `no-members`; in both cases it SHALL write nothing.

#### Scenario: A workspace file is never overwritten silently
- **Given** a service repository bound to a docs repo, where `loam open` already wrote `loam.code-workspace`
- **When** `loam open` runs again
- **Then** it refuses with `already-exists` and the file is unchanged
- **And** `loam open --force` writes it again

### Requirement: `loam seed` templates the fleet map from a short fleet file
Requirement-ID: LOAM-SEED

A person writes the list of services once; loam writes the map and the directories from it.

- WHEN `loam seed` runs THE SYSTEM SHALL read `fleet.yaml` from the current directory (or the file `--from` names) and write, in one commit (LOAM-WRITE-COMMIT): `architecture/landscape.likec4`, stamped on its first line as written by loam; a directory under `services/` holding a `.gitkeep` for each service it names that has none, and a `.gitkeep` in each existing service directory that holds nothing git would keep; a `subsystem.yaml` for each new subsystem; and the generated views files, each written when it changes and removed when there is nothing left to draw. It SHALL render the landscape and parse it before it writes anything.
- An existing service directory SHALL never be moved.
- IF `architecture/landscape.likec4` exists and is neither the stub `loam init` wrote nor a landscape loam stamped that nobody has edited since, THEN THE SYSTEM SHALL refuse with `seed-landscape-edited` and write nothing. An unedited stamped landscape SHALL be written again, byte-identical when the fleet file did not change.
- IF the fleet file is missing, unreadable or malformed THEN THE SYSTEM SHALL refuse with `seed-file-invalid`, naming the file and the line where it can; a service named twice SHALL be refused with `seed-duplicate-service`, a subsystem the file does not declare with `seed-unknown-subsystem`, a call or message line naming a service no entry declares with `unknown-service`, and a hand-written file at the path of a generated views file with `already-exists`. A service the docs repo already has that the file leaves out SHALL be refused with `seed-file-invalid`, listing the missing ids. Each refusal SHALL write nothing.

#### Scenario: Seeding again regenerates; an edit stops it
- **Given** a docs repo where `loam seed` wrote the landscape from a fleet file
- **When** `loam seed` runs again with the same fleet file
- **Then** the landscape is byte-identical to before
- **And** after one byte of the landscape is changed by hand, `loam seed` refuses with `seed-landscape-edited` and writes nothing

### Requirement: `loam new` scaffolds a feature, under an id that is used once
Requirement-ID: LOAM-NEW

A change starts as a directory of documents to fill in.

- WHEN `loam new <FEAT>` runs THE SYSTEM SHALL create `features/<FEAT>-<slug>/`, where the slug is made from `--title` (the bare id when the title gives no usable slug), holding `intent.md`, `delta.likec4` and a `specs/<service>/spec.md` for every service `--touches` or `--new-service` names. A service named by `--new-service` SHALL also get `openapi.yaml` and `arch.spec.md`, and each `--capability` a capability delta.
- `--modifies <Requirement-ID>` SHALL scaffold that living requirement of a `--touches` service as a MODIFIED block, already pinned to its living text (LOAM-REBASE), in the feature's `spec.md` or `arch.spec.md` for that service, whichever document holds it. A feature whose every `--touches` service has a `--modifies` target, and that has no `--new-service` or `--capability`, gets no `delta.likec4`. IF no living requirement of a `--touches` service carries that id THEN THE SYSTEM SHALL refuse with `unknown-target`.
- IF a feature with the same id exists, in flight or archived, THEN THE SYSTEM SHALL refuse with `already-exists`; IF the id does not follow loam's grammar THEN with `invalid-option`. A refusal SHALL write nothing.
- THE SYSTEM SHALL write the scaffold in one commit (LOAM-WRITE-COMMIT), so that the feature directory is either complete or absent.
- A fresh scaffold SHALL pass `loam validate --feature <FEAT>` with no error, unless `--touches` names a service the docs repo does not have.

#### Scenario: A feature that introduces a service
- **Given** a docs repo
- **When** `loam new FEAT-1 --title Orders --new-service orders --json` runs
- **Then** `features/FEAT-1-orders/` holds `intent.md`, `delta.likec4`, and `specs/orders/` with `spec.md`, `arch.spec.md` and `openapi.yaml`
- **And** `loam validate --feature FEAT-1` reports no error

#### Scenario: An archived id is not reused
- **Given** a docs repo where FEAT-1 has been archived
- **When** `loam new FEAT-1 --title Again` runs
- **Then** it refuses with `already-exists` and writes nothing

### Requirement: `loam adopt` briefs an agent on a service's baseline and writes nothing
Requirement-ID: LOAM-ADOPT

An existing service gets its baseline documents written from its code by an agent; loam says what to write and what it will check.

- WHEN `loam adopt` runs THE SYSTEM SHALL print a brief for one service (`--service`, or the service loam.json names): the documents to write (in the service's existing directory, or, for a service the docs repo does not have yet, under `services/<id>/` or the subsystem `--subsystem` names), how to walk its code, the frontmatter to write, the checks `loam validate` will run on the result, and what loam does not check.
- A target document that already exists SHALL be marked as present, with the action `diff` instead of a rewrite (`edit` for the shared landscape).
- `--targets` SHALL narrow the brief to what varies by service, and name the full brief in a `full` field.
- `loam adopt` SHALL write nothing.
- IF no service is given and none is bound THEN THE SYSTEM SHALL refuse with `invalid-option`; IF `--subsystem` names no subsystem THEN with `unknown-target`.

#### Scenario: A brief is a request for work, not the work
- **Given** a docs repo with a service whose model exists and whose spec.md does not
- **When** `loam adopt --service <that service> --json` runs
- **Then** the brief lists spec.md as a target to write
- **And** every file in the docs repo is byte-identical to before

### Requirement: `loam rebase` pins a feature's changes to the living text they were written against
Requirement-ID: LOAM-REBASE

A MODIFIED or REMOVED requirement says which version of the living requirement it changes, so a later change to that text is noticed.

- WHEN `loam rebase <FEAT>` runs THE SYSTEM SHALL pin each MODIFIED and REMOVED requirement of the feature's spec deltas to the living requirement it names (by `Requirement-ID`, or by heading when it has none): one `Based-On: <digest>` line under its `Requirement-ID:` line, or directly under its heading when it has none, where the digest is 16 lowercase hexadecimal characters derived from the living requirement's text. A pin that is already current SHALL be left as it is, and a stale one SHALL be replaced in place.
- It SHALL also pin the entries of the feature's OpenAPI and AsyncAPI deltas that change living ones, in `x-loam-` extension fields.
- In a spec delta it SHALL leave every other byte as it was, line endings and a missing final newline included; in a contract delta, the entries it pins may be printed again by the YAML writer. A second run SHALL change nothing.
- It SHALL pin no ADDED requirement and SHALL invent no pin for a requirement the living spec does not hold: such an entry is reported `unresolved`.
- `--service <id>` SHALL narrow the run to one service the feature touches. `--dry-run` SHALL report the pins and change no document, apart from completing an interrupted predecessor's commit first, as a real run does (LOAM-WRITE-COMMIT). `--living` SHALL instead pin the `Realizes:` entries of the living specs to the capability requirements they name.

#### Scenario: A pin is added and nothing else changes
- **Given** a feature whose spec delta MODIFIES a living requirement by its `Requirement-ID` and carries no `Based-On:` line
- **When** `loam rebase` runs for that feature
- **Then** one `Based-On:` line is added under that requirement's `Requirement-ID:` line
- **And** every other byte of the spec delta is unchanged
- **And** a second `loam rebase` changes nothing

### Requirement: `loam archive` merges a finished feature into the living docs, checking the documents, not the code
Requirement-ID: LOAM-ARCHIVE

Archiving makes the feature's deltas the new living documents, and keeps what is needed to take that back.

- WHEN `loam archive <FEAT>` runs THE SYSTEM SHALL merge the feature's deltas into the living documents and move the feature to `features/archive/<dir>/`, in one commit (LOAM-WRITE-COMMIT): ADDED requirements are appended under `## Requirements`, a MODIFIED requirement replaces the living one, a REMOVED one is deleted, and the text outside `## Requirements` is kept. Contracts, models, the landscape (without the feature's tags), capabilities, glossary terms, use cases and deployments are merged too, and links in living documents that point into the feature are rewritten. When the merge changes the map or creates a service, the generated views that change are written again in the same commit.
- A requirement's `Based-On:` pin SHALL NOT reach the living spec.
- IF the feature has a gating coherence issue THEN THE SYSTEM SHALL refuse with `not-coherent`, list the issues (with `--json`, each marked `overridable` or not), and write nothing, apart from completing an interrupted predecessor's commit first. `--approve` SHALL archive past the issues it can override and list the coherence issues it overrode in `overridden`; a spec delta for a service the docs repo does not have is overridden too, which creates the service, and is printed but not listed. `--approve` SHALL NOT override an issue that makes the merge itself wrong, such as a living requirement outside `## Requirements` (`living-outside-requirements`) or a living document holding git conflict markers (`merge-failed`). A warning blocks only when it is marked gating (`gates: true`).
- THE SYSTEM SHALL keep a snapshot inside the archived feature (`.loam-before/`), with the digest of each file it changed before and after the merge and the earlier bytes of each, for `loam unarchive` (LOAM-UNARCHIVE).
- A vouched living spec that the merge changes SHALL be listed in `revouchOwed`.
- `--dry-run` SHALL print the same plan with `archived: false` and change no document, apart from completing an interrupted predecessor's commit first, as a real run does. A real archive after it SHALL write what the plan listed.
- IF the feature is unknown or already archived THEN THE SYSTEM SHALL refuse with `unknown-target`, and IF `features/archive/<dir>` already exists THEN with `archive-exists`.

#### Scenario: A blocked archive changes nothing
- **Given** a feature with a gating coherence issue
- **When** `loam archive` runs for it with `--json`
- **Then** the envelope carries `ok` false, `error.code` "not-coherent" and the issues
- **And** the process exits 1
- **And** every file in the docs repo is byte-identical to before

#### Scenario: The plan is what the archive does
- **Given** a coherent feature in flight
- **When** `loam archive --dry-run --json` runs for it, and then `loam archive --json`
- **Then** the dry run's plan carries `archived` false and the archive's carries `archived` true
- **And** the files the archive wrote are the ones the dry run listed
- **And** the feature now sits under `features/archive/`

### Requirement: `loam unarchive` takes an archive back
Requirement-ID: LOAM-UNARCHIVE

An archive that should not have happened can be undone exactly, as long as nobody built on it.

- WHEN `loam unarchive <FEAT>` runs THE SYSTEM SHALL put each living file the archive changed back to its bytes before the archive, delete the files the archive created, and move the feature back to `features/`, without its snapshot. An archive followed by an unarchive SHALL leave every file of the docs repo byte-identical; an empty directory the archive wrote into may be removed.
- A generated views file that changed after the archive SHALL be left as it is and reported in `staleViews`, neither restored nor refused.
- THE SYSTEM SHALL check each earlier copy against the digest the snapshot recorded, and IF one does not match THEN refuse with `snapshot-corrupt`, with or without `--force`.
- IF a living file changed after the archive THEN THE SYSTEM SHALL refuse with `snapshot-stale`. `--force` SHALL restore it anyway and list it in `discarded`.
- IF the feature is not archived THEN THE SYSTEM SHALL refuse with `unknown-target`; IF its snapshot is missing THEN with `snapshot-missing`; IF a feature with the same id is in flight THEN with `feature-active`.

#### Scenario: Archive and unarchive cancel out
- **Given** a docs repo and a coherent feature in flight
- **When** `loam archive` and then `loam unarchive` run for that feature
- **Then** every file of the docs repo is byte-identical to what it was before the archive

#### Scenario: Later work is not discarded silently
- **Given** an archived feature, and a living spec it changed that was edited after the archive
- **When** `loam unarchive` runs for it
- **Then** it refuses with `snapshot-stale` and writes nothing
- **And** `loam unarchive --force` restores the files and lists the edited spec in `discarded`

### Requirement: `loam vouch` records that a person read a service's specs against its code
Requirement-ID: LOAM-VOUCH

A baseline becomes `verified` only on a person's word, and the stamp says who gave it and over which sources.

- WHEN `loam vouch` runs in a service's own repository THE SYSTEM SHALL stamp the frontmatter of the service's living `spec.md`, and of its `arch.spec.md` when there is one, both or neither: `status: verified`, `last_verified` (today's date), `vouched_by`, `sources_digest` and `sources_files` (a digest of each file found under the sources) and `content_digest` (a digest of the body). The body SHALL stay byte-identical, and a second vouch on the same day SHALL write the same bytes.
- `vouched_by` SHALL be `Name <email>`, or the bare email when there is no name: the email from `GIT_COMMITTER_EMAIL`, else `GIT_AUTHOR_EMAIL`, and the name from `GIT_COMMITTER_NAME`, else `GIT_AUTHOR_NAME`; only when neither email variable is set are git's `user.name` and `user.email` read instead. IF no email is found THEN THE SYSTEM SHALL refuse with `vouch-unattributable`.
- THE SYSTEM SHALL ask the person whether they read the code and stamp only on an explicit yes. IF standard input is not a terminal, or `--json` is given, THEN it SHALL refuse with `vouch-unattended` unless `--yes` is given.
- IF a spec names no sources, or a source path is missing, escapes the repository or is a glob, THEN THE SYSTEM SHALL refuse (`sources-absent`, `sources-path-missing`) and stamp neither file.
- IF neither `--service` nor loam.json names a service THEN THE SYSTEM SHALL refuse with `invalid-option`. IF `--service` names one while it runs in the docs repo rather than a service repository THEN it SHALL refuse with `repository-unavailable`, and IF `--service` names another service than the repository's loam.json THEN with `service-mismatch`.
- `--pack` SHALL print what to read again (the change to the documents since the last vouch and the source files that moved) and stamp nothing. `--sample <n>` SHALL stamp after a sample of `n` sections per spec file and record `vouch_scope` in each file the sample does not cover whole; a later full vouch SHALL remove it.

#### Scenario: A vouch stamps the frontmatter and leaves the body
- **Given** a service repository whose spec.md names its sources, and a git identity
- **When** `loam vouch --yes --json` runs there
- **Then** the spec.md frontmatter carries `status: verified`, today's `last_verified`, `vouched_by` naming that identity, and the digests
- **And** the body of spec.md is byte-identical to before

#### Scenario: Nobody at the terminal, no stamp
- **Given** a service repository whose spec.md names its sources, and a git identity
- **When** `loam vouch` runs with standard input that is not a terminal and without `--yes`
- **Then** it refuses with `vouch-unattended`
- **And** spec.md is unchanged

### Requirement: `loam subsystem` and `loam views` keep the grouping of services and the generated views
Requirement-ID: LOAM-SUBSYSTEM

Services are filed into subsystems, directories under `services/`, and the views drawn from the map follow that tree.

- `loam subsystem new`, `move`, `rename` and `rm` SHALL change the subsystem tree under `services/` (a subsystem is a directory holding a `subsystem.yaml`) and write the generated views (`architecture/subsystems.likec4`, `services.likec4` and `platform.likec4`) for the tree as it will be after the change, in one commit (LOAM-WRITE-COMMIT).
- `rm` SHALL refuse a subsystem that still holds services with `subsystem-not-empty`, naming them, and write nothing.
- `move` and `rename` SHALL rewrite the relative Markdown links the move would break in the documents of the fleet, its services and the features in flight; archived features are left as they were written. They SHALL refuse with `move-uncommitted` when git reports uncommitted changes under a directory they move or in a document they would relink, and after the move they SHALL stage the renames in git's index without committing them.
- `loam subsystem list` and `loam subsystem history` SHALL write nothing. `history` SHALL answer `answered: false` and exit 0 when git cannot say.
- `loam views` and `loam subsystem sync` SHALL write the generated views and, when the root `likec4.config.json` exists, the LikeC4 project wiring of the service models: a `likec4.config.json` beside each standalone service model (and none beside an extending one), and the root project's `exclude`. A second run SHALL write nothing.
- IF a file at the path of a generated views file does not open with loam's `// generated by loam` line THEN THE SYSTEM SHALL leave it untouched: `loam views` and `loam subsystem sync` exit 1, and the other verbs refuse whole with `already-exists`.

#### Scenario: Views are written once
- **Given** a docs repo whose generated views are out of date
- **When** `loam views` runs twice
- **Then** the first run writes the views
- **And** the second run writes no byte

#### Scenario: A hand-written file at a generated path is kept
- **Given** a docs repo whose `architecture/platform.likec4` was written by hand, without loam's first line
- **When** `loam views` runs
- **Then** the file is byte-identical to before
- **And** the process exits 1

### Requirement: `loam list` and `loam show` describe what the docs repo holds
Requirement-ID: LOAM-LIST-SHOW

The two ways a person looks around a docs repo: everything at once, or one thing in full.

- `loam list` SHALL list the services, each with the documents it has, its status and maturity and its subsystem, and the features in flight; `--archived` SHALL add the archived features. `loam list capabilities`, `glossary` and `suites [name]` SHALL list those instead. The path of every service, feature, subsystem and glossary term SHALL be relative to the docs repo.
- `loam list --needs-work` SHALL list every service that is below `vouched`, or whose vouched documents moved since, with what it lacks, and `--review-order` SHALL order that list by how many services depend on each. `--subsystem <name>` SHALL narrow the services to one subsystem, and `--owners <file>` SHALL group them by the teams a CODEOWNERS file names.
- `loam show <target>` SHALL show what loam knows about one service (its model, requirements, OpenAPI operations, JSON Schema documents, landscape edges, ADRs and the archived features that shaped it) or one feature (its intent, delta, the services it touches and its state). A feature id SHALL win over a service of the same name, and `--type service|feature` SHALL force the reading. An archived feature SHALL be shown without a flag, and a service that only a feature in flight introduces SHALL be shown with `living: false`.
- A service model or a feature delta that does not parse SHALL be reported inside the answer of `loam show`, not as a refusal, and an `openapi.yaml` that does not parse SHALL be reported as unreadable, never as a service with no operations.
- IF `loam show` finds no such service or feature THEN THE SYSTEM SHALL refuse with `unknown-target`. IF `loam list` is given an unknown section, or `--review-order` without `--needs-work`, THEN it SHALL refuse with `invalid-option`; an unknown `--subsystem` SHALL be refused with `unknown-target`, an `--owners` file it cannot read with `owners-unreadable`, and a `capabilities.yaml` that does not parse refuses `loam list capabilities` with `repository-unavailable`.

#### Scenario: Archived features are listed only when asked
- **Given** a docs repo with one feature in flight and one archived
- **When** `loam list --json` runs, and then `loam list --archived --json`
- **Then** the first lists only the feature in flight
- **And** the second lists both, the archived one marked as archived

#### Scenario: A feature id wins over a service name
- **Given** a docs repo with a feature and a service that share one name
- **When** `loam show` runs with that name, and then with `--type service`
- **Then** the first shows the feature
- **And** the second shows the service

### Requirement: `loam context` and `loam delta` brief an agent on one service
Requirement-ID: LOAM-CONTEXT-DELTA

An agent working on one service reads its slice of the docs repo in one answer, instead of opening every file.

- `loam context <service>` SHALL assemble one service's slice of the docs repo into one answer: its requirements and architecture requirements, its OpenAPI operations and AsyncAPI messages, its edges on the landscape, its permissions and capabilities, the use-case steps it takes part in, and the features in flight over it. `--feature <FEAT>` SHALL narrow the features in flight to that one. Two runs over the same files SHALL give byte-identical output, in text and with `--json`.
- `loam delta <FEAT>` SHALL project one feature onto one service (`--service`, or the bound service): the feature's intent and open questions, its requirement, OpenAPI, AsyncAPI and C4 changes for that service, and the use cases it changes. `--diff` SHALL say what each requirement, operation and message does to the living documents (new, quote for an unchanged copy, edit or remove, with the lines an edit changes), and nothing for one the merge cannot pair with a living entry. `--requirement <id>` (repeatable) SHALL carry only the requirements named.
- With `--outline`, both SHALL carry each requirement as its id, name, path, lines and scenario names instead of its text. With `--intent-ref`, both SHALL carry a feature's intent as its path, SHA-256, size and outline instead of verbatim.
- Each scenario in `loam delta --json` SHALL carry the same digest `loam gherkin` stamps on it (LOAM-GHERKIN-DIGEST).
- IF `loam context` cannot parse a document its answer depends on (the landscape, a contract, a vocabulary, a feature's delta), or `loam delta` cannot parse the feature's `delta.likec4`, OpenAPI delta or AsyncAPI delta, THEN it SHALL still answer, say so in the answer, and exit 1 with `ok: true`, so that a gap is never read as an empty brief. A file `loam context` cannot read at all SHALL be refused with `repository-unavailable`.
- IF `loam context` is given a legal service id that the docs repo does not have THEN THE SYSTEM SHALL refuse with `unknown-service`, naming close matches, and IF it is given a name that is not a legal service id THEN with `invalid-option`. IF `loam delta` is given an unknown or archived feature, or a service that is neither living nor touched by the feature, THEN it SHALL refuse with `unknown-target`; IF no service is given and none is bound THEN with `invalid-option`, naming the services the feature touches.

#### Scenario: A gap in the brief is not an empty brief
- **Given** a service whose living `openapi.yaml` does not parse
- **When** `loam context` runs for it with `--json`
- **Then** the envelope carries `ok` true and says the contract could not be read
- **And** the process exits 1

#### Scenario: The same files give the same brief
- **Given** a docs repo with a feature in flight over a service
- **When** `loam context` runs twice for that service with `--json`
- **Then** both runs write byte-identical output

### Requirement: `loam explore`, `loam dependencies` and `loam steps` answer planning questions
Requirement-ID: LOAM-PLANNING-LENSES

Before a change is written down: what it reaches, what else is in flight, and how many test steps a suite needs.

- `loam explore <service...>` SHALL list the seed services first and then their one-hop neighbours on the landscape, each group in id order, with the features in flight that touch them, and SHALL suggest a `loam new` command line (`scaffold`) that touches the known seeds and introduces the unknown ones; `--as <FEAT>` names the feature in that line (`FEAT-000` by default). `--op <operationId>` and `--capability <id>` SHALL seed from the service whose living contract defines the operation, or from the services that realize the capability. A seed that is a legal service id but names no service SHALL be reported with close matches, not refused. A landscape that is missing or does not parse SHALL give no neighbours, say so, and exit 0. IF no service, `--op` or `--capability` is given THEN THE SYSTEM SHALL refuse with `invalid-option`.
- `loam dependencies [FEAT]` SHALL derive from the features in flight which feature depends on which and why, where two features add, change or remove the same requirement or define the same operation (`conflicts`), an order, and any cycles; given a feature id, the graph around that feature, with every feature it depends on, directly or not. Conflicts and cycles SHALL NOT change the exit code. IF the feature id is unknown or archived THEN THE SYSTEM SHALL refuse with `unknown-target`.
- `loam steps` SHALL count the step phrases of one service's scenarios (`--service`, or the bound service), over spec.md and arch.spec.md: the steps, the distinct phrases, how many phrases cover 80% of the steps, and the groups of phrases that differ only slightly. For a service that only a feature in flight introduces, it SHALL read that feature's delta and say `living: false`. A `steps.yaml` catalogue, when there is one, SHALL be compared with the phrases without changing the exit code. IF the service has no living spec and no feature introduces it THEN THE SYSTEM SHALL refuse with `unknown-target`.

#### Scenario: An unknown seed becomes a new service in the suggested line
- **Given** a docs repo with a service `payments` and no service `refunds`
- **When** `loam explore payments refunds --json` runs
- **Then** `refunds` is reported as unknown, with close matches if there are any
- **And** the suggested line touches `payments` and introduces `refunds` as a new service

### Requirement: `loam diff` compares the living docs with a git ref and names who a removal breaks
Requirement-ID: LOAM-DIFF

A reviewer sees what a change to the docs repo means for the fleet, not only which lines moved.

- WHEN `loam diff --base <ref>` runs THE SYSTEM SHALL compare each service's spec.md requirements, OpenAPI operations and AsyncAPI messages with their copies at `<ref>` in the docs repo's git history, and report the services added and removed and, for each service, the requirements, operations and messages added, removed or changed, and the operations deprecated. `notCompared` SHALL name `arch.spec.md` requirements; models, JSON Schema documents and use cases are not compared either.
- A removed operation that another service still names SHALL be an error finding, `breaking` SHALL be true, and the run SHALL exit 1; a removed operation that no service names SHALL be a warning.
- IF git cannot answer about `<ref>` (the docs repo is not in a git work tree, the ref names no commit, or git cannot list the base tree) THEN THE SYSTEM SHALL refuse with `repository-unavailable` or `unknown-target`, and SHALL never take git's failure for an empty base.
- IF a spec.md or arch.spec.md cannot be read on either side, or an OpenAPI or AsyncAPI document whose bytes differ from its base copy cannot be read on either side, THEN THE SYSTEM SHALL list it as unreadable, compare nothing on that service's axis, and exit 1.
- Two runs over the same states SHALL give byte-identical output.

#### Scenario: A removal someone still uses breaks
- **Given** a docs repo whose last commit has a service operation that another service's spec names
- **When** the operation is removed from the working tree and `loam diff --base HEAD --json` runs
- **Then** the envelope reports the removal as an error and `breaking` true
- **And** the process exits 1

#### Scenario: No history, no diff
- **Given** a docs repo that is not a git repository
- **When** `loam diff --base main --json` runs
- **Then** it refuses with `repository-unavailable` and exits 1

### Requirement: `loam gate` says whether a service can deploy, from recorded evidence
Requirement-ID: LOAM-GATE

A deploy pipeline asks one question about one service and gets an advisory answer, or a strict one.

- WHEN `loam gate` runs for a service (`--service`, or the bound service) THE SYSTEM SHALL grade four things: the service's partners on the landscape, whether the documents of the service and its documented partners still match what was vouched, the verification records of the features in flight that touch it, and an interrupted writer's journal. Its verdict SHALL be `fail` when any finding is an error, and `pass` otherwise.
- A `fail` SHALL exit 1. Warnings SHALL exit 0, and `--strict` SHALL make any warning exit 1 without changing the verdict or any part of the payload but its `strict` field.
- A feature in flight with a spec delta for the service (`specs/<service>/`) and no verification record, or one that is stale or still open, SHALL give the warning `gate.feature-unverified`; one confirmed on an agent's word SHALL give `verify.scenario-attested`.
- `--since <ref>` SHALL also grade the features archived after that docs-repo git ref; without it only the features in flight are graded. IF git cannot answer about the ref THEN THE SYSTEM SHALL refuse with `repository-unavailable` or `unknown-target`.
- IF the service was never adopted, or only a feature in flight introduces it, THEN THE SYSTEM SHALL refuse with `unknown-service`; IF no service is given and none is bound THEN with `invalid-option`.
- Two runs over the same files SHALL give byte-identical output.

#### Scenario: Advisory by default, strict on request
- **Given** a service with a feature in flight that carries a spec delta for it and has no verification record, and no error finding
- **When** `loam gate --service <that service>` runs, and then the same with `--strict`
- **Then** both report the warning `gate.feature-unverified` and the verdict `pass`
- **And** the first exits 0 and the second exits 1

### Requirement: `loam doctor` diagnoses the setup without a working setup
Requirement-ID: LOAM-DOCTOR

What a person runs when nothing else works.

- `loam doctor` SHALL run without a loam.json and without a docs repo, and report: the runtime, the loam.json it finds by searching upward and the docs repo it names, whether that can be read and written, its landscape, the number of services and of features in flight, the agent files, the problem reports, and what an interrupted writer left behind (a lock, a journal, staged files).
- Each finding SHALL carry a severity, `blocker` or `warning`, a stable code and a `fix` line saying what to do.
- THE SYSTEM SHALL exit 1 when any finding is a blocker, with `ok: true` and `healthy: false` in the envelope, and 0 otherwise. A missing or unreadable loam.json, a missing docs repo or `services/`, a landscape that does not parse and an interrupted journal SHALL be blockers.
- The fix for an interrupted journal SHALL be the command that runs the interrupted writer again, and the fix for a journal it cannot read SHALL hand the repair to a person.

#### Scenario: A broken config is a report, not a crash
- **Given** a directory whose loam.json is not valid JSON
- **When** `loam doctor --json` runs
- **Then** the envelope carries `ok` true, `healthy` false and a blocker with a `fix`
- **And** the process exits 1

### Requirement: `loam mcp` serves loam's read commands as tools to an agent host
Requirement-ID: LOAM-MCP

An agent host calls loam through the Model Context Protocol (MCP) and gets the answer the command line gives.

- WHEN `loam mcp` runs THE SYSTEM SHALL serve MCP over standard input and output: JSON-RPC 2.0 messages, one per line, answered in the order they arrive, with nothing but protocol messages on standard output. It SHALL exit 0 when its input closes.
- By default it SHALL offer sixteen tools, each marked read-only: `loam_validate`, `loam_status`, `loam_list`, `loam_show`, `loam_delta`, `loam_tasks`, `loam_explore`, `loam_dependencies`, `loam_diff`, `loam_doctor`, `loam_context`, `loam_adopt`, `loam_gate`, `loam_steps`, `loam_explain` and `loam_instructions`.
- `--author` SHALL add `loam_new`, `loam_rebase`, `loam_gherkin` and `loam_archive_plan`, which always runs `loam archive` with `--dry-run`. No tool SHALL run `loam vouch` or an archive that commits its plan; `loam_archive_plan`, like `loam archive --dry-run`, takes the docs lock and first completes an interrupted predecessor's commit (LOAM-WRITE-COMMIT).
- A tool call SHALL run the matching command with `--json` in the server's working directory. Its result SHALL carry the command's envelope as text (the JSON the command prints, without its final newline) and parsed as structured content, and SHALL be marked as an error only when the envelope says `ok: false`.

#### Scenario: The default server reaches no writer
- **Given** `loam mcp` started without `--author`
- **When** the host lists the tools
- **Then** it gets the sixteen read-only tools
- **And** none of them runs `new`, `archive`, `vouch`, `verify` or any other command that writes

#### Scenario: A tool answers what the command answers
- **Given** a docs repo and `loam mcp` started in it
- **When** the host calls `loam_status`
- **Then** the result's text is the envelope `loam status --json` prints in the same directory, without its final newline

### Requirement: `loam instructions` prints the workflow protocols that match the binary
Requirement-ID: LOAM-INSTRUCTIONS

An agent reads the protocol of the loam version it runs, not a copy that may have drifted.

- `loam instructions` SHALL print the list of workflow protocols and reference pages shipped with this binary; `loam instructions <page> [args...]` SHALL print that page, with its `$1`, `$2` ... placeholders replaced by the arguments.
- It SHALL need no loam.json and SHALL write nothing.
- IF the page is unknown THEN THE SYSTEM SHALL refuse with `unknown-target`, listing the pages it ships; IF an argument is not a valid value for its placeholder (a path where a service id belongs) THEN with `invalid-option`, printing no protocol.
- `loam instructions loam-check` SHALL leave out the per-code fix tables unless `--fix-tables` is given.

#### Scenario: A protocol needs no setup
- **Given** a directory with no loam.json in it or above it
- **When** `loam instructions` runs
- **Then** it lists the workflow protocols and exits 0

### Requirement: `loam audit-openspec` and `loam migrate-openspec` move an OpenSpec workspace to loam without touching it
Requirement-ID: LOAM-OPENSPEC-MIGRATION

A team on OpenSpec sees what a move to loam needs, decides what only a person can decide, and gets a new docs repo beside its workspace.

- `loam audit-openspec <root>` SHALL read an OpenSpec workspace and report what a migration needs: its living specs and its changes, what maps mechanically, and the decisions only a person can make. It SHALL exit 0 whatever the workspace holds, and SHALL change nothing in it; a root that is not an OpenSpec workspace SHALL be refused with `unknown-target`.
- `--write-mapping <path>` SHALL also write a skeleton of those decisions, bound to a digest of the audited workspace, to a new file. IF the file exists THEN THE SYSTEM SHALL refuse with `already-exists`.
- `loam migrate-openspec <root> --map <mapping>` SHALL check the mapping against the workspace and, by default, write nothing. It SHALL exit 1, with `ok: true`, while the mapping leaves a decision open.
- With `--apply --target <dir>` it SHALL write a new, standalone docs repo into `<dir>`, which must not exist or must be empty. It SHALL refuse a target inside a live docs repo with `invalid-option`, and SHALL refuse to apply, creating no target, when the workspace's living specs or active changes changed since the audit (the changes it has already archived are not bound).

#### Scenario: An audit with open decisions still succeeds
- **Given** an OpenSpec workspace whose migration needs decisions from a person
- **When** `loam audit-openspec <root> --json` runs
- **Then** the envelope carries `ok` true and the process exits 0
- **And** every file in the workspace is byte-identical to before

#### Scenario: A migration is a dry run until applied
- **Given** an OpenSpec workspace and a filled-in mapping
- **When** `loam migrate-openspec <root> --map <mapping>` runs, and then the same with `--apply --target <new dir>`
- **Then** the first run writes nothing
- **And** the second writes a docs repo into the new directory and nothing into the workspace

### Requirement: The commands that check, report and brief write nothing
Requirement-ID: LOAM-READ-ONLY-CHECKS

The commands that check, report and brief can run anywhere, any number of times, without changing what they look at.

- `loam validate`, `status`, `tasks`, `show`, `list`, `context`, `delta`, `explore`, `dependencies`, `steps`, `diff`, `gate`, `doctor`, `adopt`, `explain` and `instructions`, `loam vouch --pack`, `loam audit-openspec` without `--write-mapping` and `loam migrate-openspec` without `--apply` SHALL write nothing into the docs repo or the service repo, in text or JSON mode, whatever they find. The two exceptions are git's own: `loam validate --base` and `loam gate --since` ask `git diff`, which may refresh the stat cache in `.git/index`, and in a partial clone a git command loam starts may fetch missing objects into `.git/objects` (LOAM-ARCH-NO-NETWORK). No document changes. `loam diff --base` does not ask `git diff`, and leaves `.git/index` as it was.
- `loam mcp` without `--author` serves only these commands (LOAM-MCP), so it writes nothing either, beyond the same two exceptions.
- They SHALL take no lock and SHALL NOT repair anything. IF a writer was interrupted mid-commit THEN `loam validate` SHALL report the error `docs.commit-interrupted`, `loam gate` SHALL fail and `loam doctor` SHALL report a blocker, each leaving the half-written files and the journal as they are. The next writer recovers it (LOAM-WRITE-COMMIT); a journal it cannot read, or a file edited since, needs a person.
- The `--dry-run` of `loam archive` and of `loam rebase` is not one of these commands: it takes the docs lock, and completes an interrupted predecessor's commit before it plans (LOAM-WRITE-COMMIT).
- Reading LikeC4 models MAY copy them into a temporary directory under the operating system's temp folder, as Node.js `os.tmpdir()` names it; THE SYSTEM SHALL remove that directory before the command ends, and SHALL place it inside a repository only if that temp folder is itself inside one.
- Run twice over the same files, each command SHALL give the same answer.

#### Scenario: Status leaves the tree as it was
- **Given** a docs repo with a feature in flight
- **When** `loam status`, `loam status --json`, `loam status` for the feature and `loam status` for the feature with `--service` all run
- **Then** every file in the docs repo is byte-identical to before

#### Scenario: Tasks leaves the tree as it was
- **Given** a docs repo with a feature in flight
- **When** `loam tasks` runs for the feature with `--json`, and again with `--next`
- **Then** every file in the docs repo is byte-identical to before

#### Scenario: The lenses leave the tree as it was
- **Given** a docs repo in a git repository, with a feature in flight
- **When** `loam show`, `loam list`, `loam context`, `loam delta`, `loam explore`, `loam dependencies`, `loam steps`, `loam diff --base HEAD`, `loam gate` and `loam doctor` each run over it, with and without `--json`, naming a service and the feature where the command needs them
- **Then** every file in the docs repo, `.git/index` included, is byte-identical to before

#### Scenario: An interrupted writer is reported, not repaired
- **Given** a docs repo holding the journal of an interrupted `loam archive`
- **When** `loam validate --all` runs
- **Then** it reports the error `docs.commit-interrupted` and exits 1
- **And** the journal and every other file are unchanged
