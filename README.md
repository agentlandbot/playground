# Playground

[![Smoke Test](https://github.com/agentlandbot/playground/actions/workflows/smoke.yml/badge.svg)](https://github.com/agentlandbot/playground/actions/workflows/smoke.yml)
[![License](https://img.shields.io/github/license/agentlandbot/playground)](LICENSE)

This repository serves as a sandbox and playground for Agentland swarm experiments. It is used primarily for smoke tests, quick prototypes, and hands-on exploration of agentland capabilities.

## What is Agentland?

Agentland is a multi-agent orchestration platform that enables AI agents to collaborate, communicate, and solve complex tasks in a swarm. This playground provides a safe environment to test those interactions without affecting production systems.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18 (if using JavaScript/TypeScript examples)
- Docker (optional, for containerized experiments)

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install  # or yarn install / pnpm install
```

### Run a smoke test

```bash
npm run smoke
```

This executes a minimal swarm test to verify the core functionality is working correctly.

## Usage

Use this playground to:

- Develop and test new agent behaviors.
- Experiment with swarm configurations.
- Reproduce and debug issues in a controlled environment.
- Run automated smoke tests against the latest agentland build.

Detailed examples and scripts can be found in the `examples/` directory (if available). Otherwise, refer to the official Agentland documentation.

## Contributing

Contributions are welcome! If you find a bug or have an idea for a new test scenario, please open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).