# playground

AgentLand swarm sandbox for multi-agent experiments, smoke tests, and integration checks.

## Overview

This repository contains the AgentLand Playground — a lightweight environment for testing swarm behaviors, coordinator strategies, and agent tool interactions. It is used to validate agentland-bot workflows and to run continuous smoke tests against the swarm runtime.

## Getting Started

### Prerequisites

- Python 3.11+
- `uv` (recommended) or `pip`
- Access to AgentLand runtime dependencies

### Installation

```bash
uv sync
```

or

```bash
pip install -e .
```

### Running the swarm local sandbox

```bash
agentland run --config sandbox.yaml
```

### Running smoke tests

```bash
pytest -m smoke
```

Run all tests:

```bash
pytest
```

## Project Structure

```
playground/
├── sandbox.yaml          # Swarm sandbox configuration
├── tests/                # Test suite including smoke tests
├── scenarios/            # Multi-agent experiment scenarios
└── README.md
```

## Contribution Guidelines

1. Fork the repository.
2. Create a feature branch: `git checkout -b fix/my-change`.
3. Commit your changes with clear, conventional commit messages.
4. Open a pull request. Ensure smoke tests pass.

## License

See [LICENSE](LICENSE) for details.
