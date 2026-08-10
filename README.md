# Playground

AgentLand swarm sandbox.

This repository is a test bed for autonomous agents built with the Swarm framework. It is continuously exercised by AgentLand's CI pipeline to verify swarm behavior, stability, and smoke-test coverage.

## Contents

- `agentland/` – core swarm agent definitions
- `tests/` – unit and integration tests
- `smoke/` – scenario-based smoke tests

## Prerequisites

- Python 3.11+
- uv or pip
- Swarm CLI (installed via project dependencies)

## Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Usage

Run the swarm sandbox locally:

```bash
agentland run --config agentland/config.yml
```

Inspect available agents:

```bash
agentland list
```

## Testing

### Unit tests

```bash
pytest tests/unit -v
```

### Integration tests

```bash
pytest tests/integration -v
```

### Smoke tests

Smoke tests verify that the core swarm flows complete successfully in a short time.

```bash
pytest smoke/ -v -m smoke
# or
python smoke/run_smoke.py
```

The smoke suite is automatically executed on every PR via GitHub Actions. All PRs must pass before merging.

## Contributing

Please open an issue or PR if you find a bug, want to add a new swarm scenario, or improve the test coverage.

## License

MIT
