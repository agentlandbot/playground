# AgentLand Playground

A sandbox environment for AgentLand swarm experiments.

## Overview

This repository provides a lightweight playground for testing and orchestrating agent swarms built on the AgentLand platform. It is intended for rapid prototyping, smoke tests, and integration validation of multi-agent systems.

## Features

- **Swarm Orchestration**: Run multiple agents concurrently with configurable communication patterns.
- **Smoke Testing**: Quickly validate that agent pipelines are functional.
- **Configuration-Driven**: Define agents and tasks via simple configuration files.
- **Minimal Setup**: Get started with just a few commands.

## Getting Started

### Prerequisites

- Python 3.10+ or your preferred runtime
- [Poetry](https://python-poetry.org/) or pip
- AgentLand API key (if connecting to remote services)

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
poetry install
```

or with pip:

```bash
pip install -r requirements.txt
```

### Running the Swarm Smoke Test

To verify your setup and run a basic swarm smoke test:

```bash
make smoke
```

or

```bash
python -m playground.smoke
```

## Project Structure

```
playground/
├── configs/         # Sample swarm configurations
├── src/             # Source code for agents and orchestration
├── scripts/         # Utility scripts
└── tests/           # Unit and integration tests
```

## Contributing

We welcome contributions! Please open an issue or submit a pull request with your improvements.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.