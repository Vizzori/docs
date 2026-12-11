---
service: loam
status: draft
owner: ybotok
sources:
  - AGENTS.md
  - package.json
  - src/cli.ts
  - src/core/provenance/git.ts
  - src/core/diff/base-git.ts
  - src/commands/verify/results.ts
  - src/commands/mcp/mcp.ts
  - src/commands/mcp/serve.ts
  - src/core/c4/workspace.ts
---

# loam — architecture

## Purpose

loam is one program, and it has one architectural promise that every caller leans on: it works
only on the local checkout it is started in. It opens no network connection, listens on no port and
runs none of the code it reads. That is what makes its answers reproducible from the files alone,
and what lets a team run it on a machine with no network access.

## Requirements

### Requirement: loam makes no network call and runs no code it reads
Requirement-ID: LOAM-ARCH-NO-NETWORK

loam reads files, starts git, and does nothing else outside its own process.

- THE SYSTEM SHALL open no network connection and listen on no port. `loam mcp` SHALL serve the Model Context Protocol (MCP) over standard input and output only.
- THE SYSTEM SHALL execute no code it reads. It parses Markdown, YAML, JSON and LikeC4 documents and reads test reports that a team's own runner produced; it SHALL NOT run a service's code, tests, build or scripts.
- The only program THE SYSTEM starts SHALL be `git`, on the local checkout, without a shell, with a 10-second timeout and a cap on how much output it reads. A git that does not answer in time SHALL be stopped, and loam SHALL treat that as git declining to answer.
- THE SYSTEM SHALL parse LikeC4 models in its own process, through the `likec4` library, over copies placed in a temporary directory under the operating system's temp folder, never inside a repository. The directory SHALL be removed before the command ends; only a process killed mid-run can leave one behind.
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

#### Scenario: A git that hangs does not hang loam
- **Given** a repository where git waits for a credential prompt that nobody answers
- **When** loam asks git a question there
- **Then** git is stopped after 10 seconds
- **And** loam goes on as if git had declined to answer
