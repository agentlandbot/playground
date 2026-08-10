# Playground

Agentland swarm sandbox.

## Overview

This repository is a sandbox environment for experimenting with [Agentland](https://agentland.com) swarms. Use this playground to prototype swarm behaviors, test multi-agent interactions, and validate orchestration patterns before deploying to production.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or yarn

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

### Running the Sandbox

```bash
npm start
```

## Smoke Tests

This repository includes a smoke test suite for validating that swarm connectivity and basic agent responses are working as expected.

Run the smoke tests with:

```bash
npm test
```

## Project Structure

```
playground/
├── src/          # Source code for the swarm sandbox
├── test/         # Smoke tests and integration tests
├── config/       # Swarm configuration files
└── README.md
```

## Contributing

This is a sandbox repo for validation and testing. If you discover issues or want to improve the playground, feel free to open a PR.

## License

MIT
