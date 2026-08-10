# playground

agentland swarm sandbox

This repository is a sandbox environment for experimenting with [agentland](https://github.com/agentlandbot) and swarm-based agent orchestration. It provides a minimal playground for running smoke tests, validating integrations, and testing multi‑agent workflows in a controlled setting.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Running Smoke Tests](#running-smoke-tests)
- [Contributing](#contributing)
- [License](#license)

## Overview

The playground is designed to help developers and agents interact with a simple, disposable environment. It is intentionally lightweight so you can quickly spin up test scenarios, verify swarm behavior, and debug agent interactions without the overhead of a full production stack.

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or newer
- [npm](https://www.npmjs.com/) v9 or newer
- A basic understanding of agent-based systems

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

## Usage

The playground exposes a set of commands to help you interact with the swarm:

```bash
npm start
```

This starts the local playground and initializes the agent swarm. You can then send test prompts or run automated scenarios.

For a list of available commands, use:

```bash
npm run help
```

## Running Smoke Tests

Smoke tests verify that the swarm starts correctly and responds to basic prompts. To run the smoke test suite:

```bash
npm run test:smoke
```

This will launch the swarm, execute a set of predefined interactions, and report any failures. Use the `--verbose` flag to see detailed output:

```bash
npm run test:smoke -- --verbose
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request if you would like to improve the playground. Ensure that any changes pass the existing smoke tests and include relevant updates to the documentation.

## License

This project is licensed under the [MIT License](LICENSE).