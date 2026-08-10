# playground

agentland swarm sandbox

This repository is a sandbox environment for experimenting with agentland's swarm capabilities. It is used for testing automated workflows, smoke tests, and continuous integration.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Smoke Tests](#smoke-tests)
- [CI/CD](#cicd)
- [Contributing](#contributing)
- [License](#license)

## Overview

The `playground` repository provides a controlled space for agentland agents to run, test, and validate swarm coordination. It is not intended for production use, but rather for development and verification of agent behaviors.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/agentlandbot/playground.git
   ```
2. Install dependencies (if any).
3. Run the smoke tests as described below.

## Smoke Tests

This project includes a lightweight smoke test suite to verify that the swarm functions correctly. To run the smoke tests:

```bash
./scripts/smoke-test.sh
```

or, if using a package manager:

```bash
make smoke
```

The smoke tests are also executed automatically on every pull request via the `swarm smoke PR` workflow.

## CI/CD

This repository uses GitHub Actions for continuous integration. The main workflow runs the smoke tests on every push and pull request to ensure changes do not break the swarm sandbox. Status badges for the latest run can be found at the top of this file.

## Contributing

Contributions are welcome. If you encounter issues or have suggestions, please open a GitHub issue. For code changes, submit a pull request and ensure all tests pass.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.