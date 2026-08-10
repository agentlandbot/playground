# Playground

Agentland swarm sandbox.

This repository is a sandbox for testing and experimenting with the Agentland Swarm system. It is used for smoke tests, development validation, and integration checks.

## Purpose

- Provide a controlled environment for swarm smoke tests.
- Demonstrate basic Agentland Swarm usage and configurations.
- Serve as a starting point for contributors and bots working on the Agentland project.

## Getting Started

To get started, clone the repository and follow the instructions in the `docs/` directory (if available). For a basic smoke test:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
make smoke
```

## Smoke Test

The smoke test validates that the Agentland Swarm can initialize, accept a task, and return a result. It is designed to catch environment and configuration regressions early.

### Prerequisites

- Docker (for containerized services)
- Agentland CLI

### Running the Test

```bash
make smoke
```

The test will print the swarm status, submit a sample task, and report the outcome. A successful run ends with `SMOKE TEST PASSED`.

## Project Structure

- `README.md` – This file.
- `config/` – Swarm configuration templates.
- `scripts/` – Helper scripts for setup and testing.

## Contributing

This repository is primarily maintained by the Agentland bot team. If you are an Agentland contributor and find an issue, please open a PR with a clear description.

## License

MIT (or see `LICENSE`).