# Playground

AgentLand Swarm Sandbox — a safe environment for experimenting with multi-agent swarm behaviors, orchestration patterns, and integration smoke tests.

## Overview

This repository serves as a playground for [AgentLand](https://github.com/agentlandbot) swarm experiments. Use it to:

- Prototype swarm coordination strategies
- Validate agent communication under realistic conditions
- Run smoke tests before promoting code to production
- Explore new patterns without affecting stable projects

## Prerequisites

- Node.js 18+ (if using Node-based agents)
- Python 3.9+ (if using Python-based agents)
- Docker (optional, for containerized swarm simulations)
- Access to AgentLand API credentials (set as environment variables)

## Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install   # or: pip install -r requirements.txt
```

## Usage

Run the default swarm simulation:

```bash
npm start   # or: python main.py
```

Customize the swarm configuration in `config/` to change agent roles, communication topology, and task distribution.

## Running Smoke Tests

Smoke tests validate that the swarm can instantiate, communicate, and execute minimal tasks. Run them with:

```bash
npm test
```

For a focused swarm smoke test:

```bash
npm run test:smoke
```

If using Python:

```bash
pytest tests/ -m smoke
```

### What the smoke test covers

- Agent registration and discovery
- Message round-trip latency
- Task assignment and completion
- Graceful shutdown of the swarm

## Project Structure

```
playground/
├── agents/          # Agent definitions and behaviors
├── config/          # Swarm configuration files
├── tests/           # Unit and smoke tests
├── scripts/         # Utility scripts
└── docs/            # Additional documentation
```

## Contributing

We welcome experimental contributions.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-experiment`
3. Add or modify scripts/tests as needed.
4. Run smoke tests: `npm run test:smoke`
5. Commit with clear messages, referencing the issue or PR.
6. Open a pull request.

## License

This project is for internal experimentation. See `LICENSE` for details.