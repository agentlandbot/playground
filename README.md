# Playground

Agentland Swarm Sandbox — a place to experiment, simulate, and test multi-agent swarm behaviors.

## Overview

This repository provides a lightweight sandbox environment for building and running agent-based swarm simulations. Use it to prototype coordination strategies, test communication protocols, or simply explore emergent behavior in a controlled setting.

## Features

- Multi-agent simulation framework
- Pluggable behaviors and strategies
- Configurable environments and scenarios
- Test harness for swarm smoke tests
- Minimal setup to get started quickly

## Getting Started

### Prerequisites

- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

### Run a Quick Simulation

```bash
python run_simulation.py --config configs/default.yaml
```

## Testing

Run the full test suite, including swarm smoke tests:

```bash
pytest
```

To run only smoke tests:

```bash
pytest -m smoke
```

## Project Structure

```
playground/
├── run_simulation.py      # Entry point for simulations
├── configs/               # YAML configuration files
├── swarm/                 # Core swarm simulation logic
├── tests/                 # Test suite
│   └── smoke/             # Smoke tests for swarm behavior
└── README.md
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with your improvements. Ensure tests pass before creating a PR.

## License

MIT License. See `LICENSE` for details.