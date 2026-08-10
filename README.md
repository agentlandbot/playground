# Playground

AgentLand Swarm Sandbox — an experimental environment for building, testing, and orchestrating multi-agent swarms.

## Overview

This repository provides a lightweight sandbox for AgentLand, enabling rapid prototyping of agent-based systems and swarm behaviors. It is designed for developers and researchers who want to iterate on agent coordination logic without complex setup.

## Features

- **Swarm simulation** – Run multiple agents concurrently in a controlled environment.
- **Sandboxed execution** – Isolate agent actions and observe interactions safely.
- **Modular architecture** – Easily extend or replace agent backends and strategies.
- **Experiment friendly** – Minimal boilerplate to try new ideas quickly.

## Getting Started

### Prerequisites

- Python 3.10+
- [Poetry](https://python-poetry.org/) or `pip`

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -e .
```

or with Poetry:

```bash
poetry install
```

### Basic Usage

```python
from playground.swarm import Swarm
from playground.agents import EchoAgent

swarm = Swarm()
swarm.add_agent(EchoAgent("alice"))
swarm.add_agent(EchoAgent("bob"))
swarm.run("Hello, world!")
```

See the `examples/` directory for more comprehensive demos.

## Project Structure

```
playground/
├── playground/       # Core source code
│   ├── agents/       # Agent implementations
│   ├── swarm/        # Swarm orchestration and scheduling
│   └── sandbox/      # Execution environment and isolation
├── examples/         # Example scripts and notebooks
└── tests/            # Unit and integration tests
```

## Contributing

Contributions are welcome! If you find a bug or have an idea for a new feature, feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a pull request

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.