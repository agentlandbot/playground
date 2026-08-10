# Playground

AgentLand Swarm Sandbox — a place to experiment, test, and iterate on swarm behaviors in a controlled environment.

## Overview

This repository serves as a sandbox for AgentLand's swarm testing. It provides a lightweight playground where multi-agent swarms can be deployed, observed, and debugged before moving to production systems. Use this space to validate agent coordination, communication protocols, and task distribution strategies.

## Features

- **Sandboxed environment** — Isolate swarm experiments without affecting live agents.
- **Swarm simulation** — Run multiple agents concurrently to observe emergent behaviors.
- **Testing utilities** — Built-in helpers for smoke tests and scenario validation.
- **Quick iteration** — Minimal setup so you can spin up and modify experiments fast.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or yarn
- Docker (optional, for containerized environments)

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

### Usage

Run the default smoke test:

```bash
npm run smoke
```

Start the swarm simulation:

```bash
npm start
```

Use the provided scripts to create custom scenarios, or modify the existing ones under the `scenarios/` directory.

## Project Structure

```
playground/
├── scenarios/       # Swarm scenario definitions
├── src/             # Core simulation and testing logic
├── tests/           # Test suites, including smoke tests
├── scripts/         # Utility scripts for common tasks
└── README.md
```

## Contributing

We welcome contributions! Please open an issue or submit a pull request. For major changes, please discuss them in an issue first.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
