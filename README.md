# Playground

AgentLand swarm sandbox for testing and experimentation.

## Overview

This repository is a sandbox environment for AgentLand swarm operations and automated smoke testing. It is intended to serve as a playground for rapid prototyping, integration testing, and CI/CD validation.

## Status

[![CI](https://github.com/agentlandbot/playground/actions/workflows/ci.yml/badge.svg)](https://github.com/agentlandbot/playground/actions/workflows/ci.yml)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

There are no runtime dependencies required to explore this sandbox. Simply modify files, add assets, or run scripts as needed.

## Smoke Tests

A smoke test suite is included to verify that the swarm agent can operate within this repository. Run the tests with:

```bash
./scripts/smoke-test.sh
```

The smoke test validates:

- Repository structure integrity
- Basic file operations
- Agent communication readiness

## Contributing

This is an experimental sandbox. Contributions are welcome, but please keep changes focused and non-destructive.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
