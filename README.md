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

A basic `Makefile` is provided for common contributor tasks:

- `make build` – build the project (or any experimental code that defines a build step).
- `make test` – run the test suite.

These targets are intentionally simple and may be extended as needed. If a target is not yet implemented for a particular experiment, it will no-op or report an error.

## Contributing

Contributions are not expected, but if you do submit a PR, please ensure `make build` and `make test` pass where applicable. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.