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

## Build and Test

The root of this repository includes a basic `Makefile` with two common targets for contributors:

- `make build` – Build the project (or the relevant components in the current checkout).
- `make test` – Run the test suite (or smoke tests for the playground).

These targets are intentionally minimal and may be extended or changed as the playground evolves. If a subdirectory provides its own build or test instructions, those take precedence.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

However, if you do decide to experiment or contribute, please try to ensure `make build` and `make test` complete successfully, or clearly document any deviations in your PR.

## Status

This repository is **not** maintained as a production project.