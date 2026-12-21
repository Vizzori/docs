---
owner: ybotok
---

# loam — architecture

## Purpose

Two products of the family read loam's documents: vizzori, whose loam adapter reads requirements and
open work, and plow, which takes its tasks through that same adapter. Neither links loam in as a
library and neither talks to it over a network. They start loam as a process over a checkout, pass
`--json`, and read the JavaScript Object Notation (JSON) answer the way a continuous integration
(CI) job does. loam makes nothing special for them: they get the same read-only commands, the same
envelope and the same exit codes as a person.

## ADDED Requirements

### Requirement: Other products run loam as a read-only process and read its JSON envelope
Requirement-ID: LOAM-ARCH-RUN-AS-PROCESS

vizzori and plow reach loam only as a command run over a local checkout, and only to read.

- loam SHALL be reachable by another product only as a process started over a local checkout: its package publishes a command and no library entry point, and it listens on no port (`loam mcp` serves only over its own standard input and output).
- vizzori's loam adapter SHALL run loam with `--json`, and only commands that read. The commands loam's own spec pins as writing nothing are those LOAM-READ-ONLY-CHECKS names: `validate`, `status`, `tasks`, `show`, `list`, `context`, `delta`, `explore`, `dependencies`, `steps`, `diff`, `gate`, `doctor`, `adopt`, `explain`, `instructions`, `vouch --pack`, `audit-openspec` without `--write-mapping` and `migrate-openspec` without `--apply`, and `mcp` without `--author`, which serves only those. Which of them the adapter runs is vizzori's choice (OQ-27 in [FEAT-0's intent](../../intent.md)).
- The adapter SHALL NOT run a command that writes: `init`, `new`, `rebase`, `archive`, `unarchive`, `gherkin`, `vouch` without `--pack`, `seed`, `subsystem`, `views`, `open`, `audit-openspec` with `--write-mapping`, `migrate-openspec` with `--apply`, `mcp` with `--author`, or `verify` with `--record`, `--results` or `--contract-results`. `archive --dry-run` and `rebase --dry-run` are writers too: each takes the docs lock and can complete an interrupted commit (LOAM-READ-ONLY-CHECKS).
- plow SHALL reach loam only through vizzori's loam adapter, which runs inside plow's process as part of vizzori's library; plow has no loam integration of its own.
- loam SHALL answer only from the files of the checkout it runs in and the docs repo its loam.json names, so a caller that checks out the commit pinned for a task gets the answer for that commit, and the same files give the same answer.
- A caller SHALL branch on the envelope's `ok`, `error.code`, finding codes and the exit code, never on message text.
- IF loam answers `ok: false`, or prints anything that is not one JSON object, THEN the caller SHALL treat the call as having no answer, never as an empty one.
- IF `loam tasks` exits 1 while its envelope says `ok: true` THEN a document it depends on could not be read, and the caller SHALL NOT take the list as complete. (`loam validate` exiting 1 with `ok: true` is an answer: the documents have errors, listed in its findings.)
- The envelope's `version` SHALL name the loam binary that answered, so a caller can check it is the loam version the version set pinned.
- vizzori's loam adapter SHALL check the envelope's `version` against the loam version the version set pins, and SHALL refuse an envelope that names another version as it refuses output that does not match its schema: the call has no answer (OQ-28 in [FEAT-0's intent](../../intent.md)).

Covers: vizzori -> loam, plow -> loam

#### Scenario: The adapter reads open work without changing the checkout
- **Given** a docs repo checked out at the commit pinned for a task
- **When** vizzori's loam adapter runs `loam tasks FEAT-7 --json` in it
- **Then** it reads one JSON envelope with `ok` true and `command` "tasks"
- **And** every file in the checkout is byte-identical to before

#### Scenario: A refusal is no answer
- **Given** a checkout with no loam.json in it or above it
- **When** vizzori's loam adapter runs `loam tasks FEAT-7 --json` in it
- **Then** loam exits 1 with `ok` false and `error.code` "no-config"
- **And** the adapter reports that it got no task list, not an empty one

#### Scenario: A document loam could not read is no answer
- **Given** a feature whose task list depends on a document loam cannot read
- **When** vizzori's loam adapter runs `loam tasks` for that feature with `--json`
- **Then** the envelope names the unreadable document and loam exits 1
- **And** plow does not treat the feature as having no open work

#### Scenario: The answer names the binary
- **Given** a version set that pins one loam version
- **When** vizzori's loam adapter reads any loam envelope
- **Then** the envelope's `version` names the loam binary that produced it

#### Scenario: An envelope from another loam version is no answer
- **Given** a version set that pins one loam version, and a loam envelope whose `version` names another
- **When** vizzori's loam adapter reads it
- **Then** the adapter refuses it as it refuses an envelope that does not match its schema
- **And** it reports that it got no answer, not an empty one
