---
service: loam
status: draft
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
---

# loam

## Purpose

loam is a command-line tool (CLI) that keeps the design of a software system in one docs
repository, as plain files: C4 models in LikeC4, OpenAPI and AsyncAPI contracts, requirements with
Gherkin scenarios, obligations and architecture decision records (ADRs). It checks that those
files agree with each other. It is one Node.js program: each command reads the files, answers and
exits.

People and machines use it the same way. A person reads a text report. A coding agent or a
continuous integration (CI) job passes `--json`, reads one JavaScript Object Notation (JSON)
object, and branches on stable codes and on the exit code, never on message text.

This baseline was written from loam's code and tests at version 0.2.0-alpha.22 (Vizzori/loam). It
is a draft until a person reads it against the code and vouches for it. It states the promises
that callers depend on: plain files, the JSON envelope, exit codes, stable codes, the task list,
the generated Gherkin and its drift check, verification from a test report, and the commands that
only read. It does not yet describe every command. `init`, `adopt`, `new`, `rebase`, `archive`,
`unarchive`, `vouch`, `seed`, `subsystem`, `diff`, `list`, `show`, `explore`, `context`, `delta`,
`dependencies`, `steps`, `gate`, `doctor`, `instructions`, `open`, `mcp` and `migrate-openspec`
have no requirement of their own here yet.

## Requirements

### Requirement: Every document is a plain file in the repository
Requirement-ID: LOAM-PLAIN-FILES

loam works on files a person can read without it.

- THE SYSTEM SHALL keep every document it reads or writes as a plain file in the user's own git checkout: Markdown, YAML, JSON, LikeC4 or Gherkin.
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

- WHEN a command runs with `--json` THE SYSTEM SHALL write exactly one JSON object to standard output (`loam mcp` aside, whose standard output carries protocol frames), carrying `contractVersion` (the version of the envelope's shape, `1.0` today), `version` (the version of the loam binary that answered) and `ok`.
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
- `loam explain <code>` SHALL say what a code means and how to fix it, from the same binary that emits it, and SHALL work without a loam.json or a docs repo.
- `loam explain --codes --json` SHALL list every finding code and refusal code the binary knows.
- WHEN a command refuses in text mode THE SYSTEM SHALL print the code and the matching `loam explain <code>` line on standard error, and nothing on standard output; the one exception is a vouch a person declined.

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

- WHEN `loam tasks <feature> --json` runs THE SYSTEM SHALL list the feature's open units of work, each with an `id`, a `kind`, a `subject`, the step it waits at (`at`), the promise it is about (`claim`), and the check that closes it (`done.check`).
- The step SHALL be one of `describe` (a requirement with no scenario yet), `generate` (a scenario the service's generated suite does not carry yet; known only when the command runs in that service's own repository), `implement` (any other open unit) and `attested` (confirmed on an agent's word rather than by a test run, so it stays listed).
- A unit's `id` SHALL be the claim id `loam verify` uses for the same promise, so a unit can be handed straight to `loam verify`; a `describe` unit gets an id derived from the feature, the service, the spec file and the requirement's name.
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
- `loam gherkin <feature>` SHALL write the feature's ADDED and MODIFIED requirements for the service, each file tagged with the feature id. `loam gherkin --service <id>` with no feature SHALL write the whole living suite from `spec.md` and `arch.spec.md`. Architecture files SHALL be tagged `@architecture` and named `arch--<slug>.feature`.
- A Markdown table at the margin of a scenario SHALL become the Examples of a Scenario Outline.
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
- THE SYSTEM SHALL report `gherkin.edited` for a generated file whose text is not what this loam version writes for the current words, and `gherkin.other-version` for the same difference in a file another loam version wrote.
- A generated file tagged with a feature still in flight SHALL be graded against that feature's delta, not against the living spec.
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
- **Given** a service repository with no `features/loam/` directory
- **When** `loam validate` runs in that repository
- **Then** no `gherkin.` finding is reported

### Requirement: `loam verify --results` confirms a scenario only from a run report that carries its tag
Requirement-ID: LOAM-VERIFY-RESULTS

A scenario counts as tested only when a test run that names it passed.

- WHEN `loam verify <feature> --results <report>` runs in a service repository THE SYSTEM SHALL answer the scenario claims from the report, matching a report scenario to a claim only by its `@loam-digest-<hex>` tag, and record the answers. With `--service <id>` it records only that service's claims, bound to the repository's current commit.
- THE SYSTEM SHALL read two report shapes: a cucumber JSON report, and loam's runner-neutral `{"loamScenarioReport": 1, "results": [{"digest": "<16 hex>", "status": "passed"}]}`, whose status is `passed` or `failed`.
- THE SYSTEM SHALL confirm a claim only when every report scenario carrying its tag passed: at least one step ran, every step and every before or after hook passed, the scenario status passed where the report gives one, and a cucumber run ran as many steps as the generated scenario has.
- THE SYSTEM SHALL leave a claim unconfirmed, with the reason, when no report scenario carries its tag, when a run carrying it failed or was only skipped, or when the generated file was edited by hand (or written by another loam version with different text).
- A feature whose every claim is confirmed, and every scenario claim by a passing run, SHALL read `verified`. IF any scenario claim rests on an agent's word instead THEN it SHALL read `attested`. Anything less SHALL read `unverified`.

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

### Requirement: `validate`, `status` and `tasks` write nothing
Requirement-ID: LOAM-READ-ONLY-CHECKS

The commands that check and report can run anywhere, any number of times, without changing what they look at.

- `loam validate`, `loam status` and `loam tasks` SHALL write nothing into the docs repo or the service repo, in text or JSON mode, whatever they find.
- They SHALL take no lock and SHALL NOT repair anything. IF a writer was interrupted mid-commit THEN `loam validate` SHALL report the error `docs.commit-interrupted` and leave the half-written files and the journal as they are; re-running the writer is what recovers.
- Reading LikeC4 models MAY copy them into a temporary directory under the operating system's temp folder; THE SYSTEM SHALL remove that directory before the command ends and SHALL never place it inside a repository.
- Run twice over the same files, each command SHALL give the same answer.

#### Scenario: Status leaves the tree as it was
- **Given** a docs repo with a feature in flight
- **When** `loam status`, `loam status --json`, `loam status` for the feature and `loam status` for the feature with `--service` all run
- **Then** every file in the docs repo is byte-identical to before

#### Scenario: Tasks leaves the tree as it was
- **Given** a docs repo with a feature in flight
- **When** `loam tasks` runs for the feature with `--json`, and again with `--next`
- **Then** every file in the docs repo is byte-identical to before

#### Scenario: An interrupted writer is reported, not repaired
- **Given** a docs repo holding the journal of an interrupted `loam archive`
- **When** `loam validate --all` runs
- **Then** it reports the error `docs.commit-interrupted` and exits 1
- **And** the journal and every other file are unchanged
