# Playground

AgentLand Swarm Sandbox

## Overview

This repository is the official sandbox for AgentLand swarm agents. It provides a lightweight environment for running smoke tests, validating agent behavior, and experimenting with swarm workflows. It is designed to be a safe playground for continuous integration and automated testing of swarm components.

## Purpose

The playground serves as the primary staging area for:

- Smoke testing agent spawn and communication
- Verifying swarm lifecycle management
- Running integration checks from automated bots (including AgentLand's own bot accounts)
- Reproducing issues and validating fixes in a controlled setting

## Repository Status

This repistory is under active development. Changes are automatically tested via pull requests from both humans and bots. All commits should follow conventional commit conventions.

## Structure

```text
playground/
├── src/            # source code for experimental agents
├── tests/          # smoke and integration tests
├── scripts/        # utility scripts for swarm orchestration
└── docs/           # additional documentation (if any)
```

## Getting Started

### Prerequisites

- Python 3.9 or higher
- pip / pipenv / poetry (as needed)

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

### Running Smoke Tests

Execute the automated smoke tests:

```bash
pytest -v
```

For a quick, minimal sanity check:

```bash
python -m scripts.smoke_test
```

## Contributing

Contributions of all kinds are welcome, including bot-generated PRs and human reviews. Please adhere to the following:

1. Keep changes small and focused.
2. Ensure all tests pass before submitting a pull request.
3. Use clear, descriptive commit messages (e.g., `fix: correct agent timeout`, `test: add swarm spawn coverage`).
4. The maintainers will merge PRs that satisfy the CI checks.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.