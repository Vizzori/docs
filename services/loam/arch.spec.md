---
service: loam
status: verified
owner: ybotok
sources:
  - AGENTS.md
  - package.json
  - src/cli.ts
  - src/core/provenance/git.ts
  - src/core/diff/base-git.ts
  - src/commands/diff/diff.ts
  - src/commands/verify/results.ts
  - src/commands/mcp/mcp.ts
  - src/commands/mcp/serve.ts
  - src/core/c4/workspace.ts
  - src/core/c4/likec4.ts
  - src/core/c4/locate/unlocated.ts
  - src/core/c4/project/load.ts
  - src/core/c4/project/batch.ts
  - src/core/c4/project/staged.ts
  - src/core/c4/project/proof/model.ts
  - src/core/usecases/delta/service/stage.ts
  - src/core/jsonschema/refs.ts
  - test/provenance.test.ts
  - test/verify.test.ts
  - test/arch-gate.test.ts
  - test/diff.test.ts
last_verified: 2026-12-11
vouched_by: sPentsov <ybotok@gmail.com>
sources_digest: 80417a32c8d5cb51
sources_files: |-
  524d80a41708ddf1  AGENTS.md
  b21ca42ef0625cd6  package.json
  6e3eeb2427e898e3  src/cli.ts
  833a4b4e969b7d5e  src/commands/mcp/mcp.ts
  9e99e2cd71226966  src/commands/mcp/serve.ts
  dffbf627f85a4483  src/commands/verify/results.ts
  aac8acfe16451079  src/core/c4/likec4.ts
  baf12ed6f12f39b6  src/core/c4/locate/unlocated.ts
  4b1559099a458696  src/core/c4/project/batch.ts
  39b9484006ec0279  src/core/c4/project/load.ts
  7dd164ef03480b3f  src/core/c4/project/proof/model.ts
  a69a09ea9e4a147a  src/core/c4/project/staged.ts
  ec562df53d77c1ac  src/core/c4/workspace.ts
  e8b7c8580d1f017c  src/core/diff/base-git.ts
  44f2f48fedc3afcd  src/core/jsonschema/refs.ts
  24d1be84935b7e3d  src/core/provenance/git.ts
  1f2ff6facce0354d  src/core/usecases/delta/service/stage.ts
  bf4725b3b9f3cb55  test/arch-gate.test.ts
  457fdf32fd67701c  test/provenance.test.ts
  f6e25daa44529570  test/verify.test.ts
content_digest: bc3403483547dea8
---

# loam — architecture

## Purpose

loam is one program, and it has one architectural promise that every caller leans on: it works
only on local files: the checkout it is started in, the docs repo its loam.json names, and the files and folders its command line names (`loam open` also reads the checkouts beside them). It opens no network connection of its own, listens on no port and
runs none of the code it reads. That is what makes its answers reproducible from the files alone,
and what lets a team run it on a machine with no network access.

## Requirements

### Requirement: loam makes no network call and runs no code it reads
Requirement-ID: LOAM-ARCH-NO-NETWORK

loam reads files, starts git, and does nothing else outside its own process.

- THE SYSTEM SHALL open no network connection and listen on no port. `loam mcp` SHALL serve the Model Context Protocol (MCP) over standard input and output only.
- THE SYSTEM SHALL execute no code it reads. It parses Markdown, YAML, JSON and LikeC4 documents and reads test reports that a team's own runner produced; it SHALL NOT run a service's code, tests, build or scripts.
- The only program THE SYSTEM starts SHALL be `git`, on the local checkout, without a shell, with a 10-second timeout and a cap on how much output it reads. A git that does not answer in time SHALL be stopped, and loam SHALL treat that as git declining to answer once git's output closes. loam stops only the git process it started, not a program git itself started (a hook, a credential helper); while such a program holds git's output open, loam waits for it.
- THE SYSTEM SHALL start git with the environment it was itself started with, unchanged, and SHALL set nothing that allows or forbids git's own fetching. In a partial clone (one made with `git clone --filter`), git fetches an object the clone lacks from the clone's remote when loam asks for it: `loam diff --base` reading a file at the base revision is such a question. That fetch is git's, not loam's. A caller that must stay offline turns git's lazy fetch off in loam's environment (`GIT_NO_LAZY_FETCH=1`, which git 2.44 and later honour); `loam diff` then lists the base file it could not read as unreadable, compares nothing on that service's axis, and exits 1.
- THE SYSTEM SHALL parse LikeC4 models in its own process, through the `likec4` library, either from text held in memory or over copies placed in a temporary directory under the operating system's temp folder (as Node.js `os.tmpdir()` names it), never inside a repository unless that temp folder is itself inside one. The directory SHALL be removed before the command ends; only a process killed mid-run can leave one behind.
- THE SYSTEM SHALL depend at run time only on `commander`, `likec4` and `yaml`.

Covers: loam, svc_loam.cli, loam -> checkout

#### Scenario: A check runs with the network off
- **Given** a docs repo checkout on a machine with no network access
- **When** `loam validate --all` runs
- **Then** it reports the same findings it reports with the network on
- **And** it opens no network connection

#### Scenario: A test report is read, not produced
- **Given** a service repository with a test suite and a cucumber report beside it
- **When** `loam verify` runs with `--results` pointing at the report
- **Then** loam reads the report file
- **And** it starts no test runner, build tool or script from the repository
- **And** the only child process it starts is `git`

#### Scenario: The MCP server listens on no port
- **Given** `loam mcp` started by an agent host
- **When** the host sends a tool call on standard input
- **Then** the answer arrives on standard output
- **And** loam has opened no listening socket

#### Scenario: A git that hangs is stopped
- **Given** a repository where the git process loam starts does not answer within 10 seconds
- **When** loam asks git a question there
- **Then** git is stopped after 10 seconds
- **And** loam goes on as if git had declined to answer, as soon as no program git started still holds git's output

#### Scenario: In a partial clone, git fetches what the clone lacks, or loam reports it
- **Given** a docs repo cloned with `git clone --filter=blob:none`, whose clone lacks the base revision's copy of one service's spec.md
- **When** `loam diff --base HEAD~1 --json` runs in it with <environment>
- **Then** <outcome>

| environment | outcome |
|---|---|
| the environment as it is | git fetches the missing copy from the clone's remote, and the diff compares it |
| `GIT_NO_LAZY_FETCH=1` | nothing is fetched, the spec.md is listed as unreadable on the base side, and loam exits 1 |
