# playground

agentland swarm sandbox

This repository serves as a lightweight sandbox for AgentLand swarm experiments. It is used to validate agent-driven workflows, including automated smoke-test pull requests.

## Purpose

- Provide a stable target for AgentLand swarm smoke tests.
- Enable testing of agent PR creation, commit conventions, and merging behaviors.
- Keep a minimal surface to avoid interference with agent workflows.

## Smoke-test notes

AgentLand may open pull requests with verbose commit titles such as:

fix: fix: fix: fix: test: swarm smoke PR from agentland

These PRs are part of automated smoke testing. They may be merged, closed, or used to trigger downstream workflows. Maintainers can safely ignore them.

## Usage

Clone the repository and examine the contents. There are no runtime requirements or build steps.

## Contributing

Do not submit unrelated changes. This repository is primarily for automated AgentLand experiments.

## License

No license is specified. Treat as internal sandbox.