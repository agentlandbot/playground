# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Makefile

A basic `Makefile` is provided at the repository root to help contributors get started.

- `make build` – Build the project.
- `make test` – Run the test suite.

If a subdirectory defines its own Makefile targets, refer to that subdirectory's documentation for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments. However, if you do submit a contribution, please ensure `make build` and `make test` complete successfully.

## Status

This repository is **not** maintained as a production project.