# Agentland Playground

Agentland Swarm Sandbox. This repository is a playground for experimenting with agentland swarm orchestration, running smoke tests, and validating PRs.

## Overview

This is a lightweight sandbox environment used by Agentland to:

- Prototype and test swarm behavior.
- Run smoke tests against new agent configurations.
- Exercise CI/CD workflows in a safe, temporary space.

## Getting Started

```bash
# Clone the repository
git clone https://github.com/agentlandbot/playground.git
cd playground

# Install dependencies (if any)
make install

# Run the swarmer
make swarm
```

## Project Structure

```text
playground/
├── agents/          # Example agent configurations
├── smoke/           # Smoke test scripts
├── scripts/         # Utility scripts
└── README.md
```

## Smoke Tests

Use the smoke test suite to validate agent registration, messaging, and task execution. Run all tests with:

```bash
make smoke
```

To run a single test:

```bash
./smoke/test_one.sh
```

## Contributing

This repository is primarily used for automated testing and experimentation. If you would like to contribute:

1. Open an issue to describe your change.
2. Submit a pull request with a clear description.
3. Ensure all smoke tests pass.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.