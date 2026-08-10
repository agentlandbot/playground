# Playground

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AgentLand swarm sandbox — a place to experiment with multi-agent swarms, test orchestration, and run smoke tests.

## Overview

This repository serves as a lightweight playground for AgentLand's swarm framework. It provides a minimal setup for:

- Prototyping swarm configurations
- Testing new agent behaviors
- Running smoke tests to validate swarm health
- Experimenting with orchestration patterns

## Getting Started

### Prerequisites

- Node.js >= 18
- npm or yarn
- AgentLand CLI (optional, for local development)

### Installation

```bash
npm install
```

### Usage

Run the default swarm:

```bash
npm start
```

Run a specific example:

```bash
npm run example -- --name=basic
```

## Testing

### Swarm Smoke Test

A smoke test verifies that the entire swarm can start, communicate, and complete a minimal task without errors. This is essential for catching integration issues early.

To run the swarm smoke test:

```bash
npm run test:smoke
```

The smoke test will:

1. Spin up a swarm with the default configuration
2. Send a simple test message to one agent
3. Verify the response propagates through the swarm
4. Shut down cleanly and report results

For verbose output:

```bash
npm run test:smoke -- --verbose
```

### Full Test Suite

Run all tests (including unit, integration, and smoke tests):

```bash
npm test
```

## Project Structure

```
.
├── src/                  # Swarm definitions and agent logic
├── examples/             # Runnable examples
├── tests/                # Test suite
│   ├── unit/             # Unit tests for individual components
│   ├── integration/      # Cross-component integration tests
│   └── smoke/            # End-to-end swarm smoke tests
├── config/               # Swarm configuration files
└── README.md
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing`)
3. Commit your changes (`git commit -m 'Add some amazing'`)
4. Push to the branch (`git push origin feature/amazing`)
5. Open a pull request

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.