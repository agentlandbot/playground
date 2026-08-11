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

### Build and Test

A basic Makefile is provided for contributors. It includes:

- `make build` — prepares or compiles the project (exact behavior may vary by experiment).
- `make test` — runs the test suite or smoke tests.

These targets are intended as a consistent entry point for any contributor who wants to try building or testing the playground.

## Contributing

Contributions are not expected, but if you would like to experiment, you can use `make build` and `make test` to verify your changes. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.