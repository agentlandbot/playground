# playground

AgentLand swarm sandbox. This repository serves as a testing and experimentation playground for multi-agent swarm behaviors, orchestration, and tool interactions.

## Overview

This sandbox provides a controlled environment for running and evaluating AgentLand swarm scenarios. It is intended for:

- Prototyping new agent behaviors
- Testing swarm coordination and communication patterns
- Running smoke tests and integration checks
- Demonstrating AgentLand capabilities in a lightweight setup

## Getting Started

### Prerequisites

- [Python 3.9+](https://www.python.org/downloads/)
- [Poetry](https://python-poetry.org/) (or pip and virtualenv)
- An [AgentLand](https://github.com/agentlandbot/agentland) installation or compatible runtime

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
poetry install
```

Or with pip:

```bash
pip install -r requirements.txt
```

### Running a Swarm

Execute a basic swarm smoke test:

```bash
python -m playground.smoke
```

Run the full test suite:

```bash
pytest
```

## Project Structure

```
playground/
├── agents/       # Agent definitions and configurations
├── scenarios/    # Swarm scenario scripts
├── tools/        # Custom tools available to agents
├── tests/        # Test suite and smoke tests
└── playground/   # Core package source
```

## Usage

Describe your swarm scenario in a configuration file or script, then launch it using the provided command-line interface:

```bash
python -m playground.run --scenario examples/hello_world.yaml
```

See the `examples/` directory for ready-to-run scenarios.

## Contributing

Contributions are welcome! If you find issues or have ideas for new swarm patterns, please open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.