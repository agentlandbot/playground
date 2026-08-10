# AgentLand Playground

A sandbox for building and testing AgentLand swarm simulations.

## What is this?

This repository is a playground for AgentLand swarms — experiments, prototypes, and tests that explore multi-agent behavior. Use it to try out new ideas before moving them into production.

## Getting Started

### Prerequisites

- Python 3.10 or later
- AgentLand SDK installed

### Setup

Clone and install in editable mode:

    git clone https://github.com/agentlandbot/playground.git
    cd playground
    pip install -e .

### Run a swarm

Start with an example:

    python examples/basic_swarm.py

Or import in your own script:

    from agentland import Swarm
    from playground.examples.basic_swarm import build_swarm

    swarm = build_swarm()
    swarm.run()

## Repository Layout

- `examples/` – ready-to-run swarm examples
- `src/playground/` – reusable components and helpers
- `tests/` – unit and integration tests

## Contributing

Contributions are welcome. Open an issue or submit a pull request.

## License

MIT (or choose the license that fits this project).