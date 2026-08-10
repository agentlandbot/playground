# playground

Agentland swarm sandbox.

> This is an internal sandbox repository. Expect frequent changes and force pushes.

## Overview

This repository is a sandbox for experimenting with and validating Agentland's swarm behavior. It provides a lightweight environment to spin up multi-agent scenarios, run smoke tests, and manually explore how agents coordinate in a swarm.

## Table of Contents

- [Getting Started](#getting-started)
- [Usage](#usage)
- [Running Tests](#running-tests)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm (v9 or higher)
- Docker (optional, for containerized runs)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/agentlandbot/playground.git
   cd playground
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

## Usage

Start the sandbox environment:

```bash
npm start
```

To run a specific swarm scenario, use:

```bash
npm run swarm -- --scenario <scenario-name>
```

Replace `<scenario-name>` with one of the available scenarios in the `scenarios` directory.

## Running Tests

Run the full test suite:

```bash
npm test
```

### Swarm Smoke Tests

Smoke tests verify that the swarm can be instantiated and that agents are able to talk to each other without crashing. To run only the smoke tests:

```bash
npm run test:smoke
```

These tests require a local swarm cluster to be running. You can start one with:

```bash
npm run swarm:local
```

## Project Structure

```text
playground/
├── src/                  # Core source code for the sandbox
├── scenarios/            # Predefined swarm scenarios
├── test/                 # Unit and integration tests
│   ├── smoke/            # Smoke tests
│   └── unit/             # Unit tests
├── package.json
└── README.md
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

When contributing, ensure that all existing tests pass and that new swarm scenarios include appropriate smoke tests.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.