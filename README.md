# playground

AgentLand swarm sandbox

This repository is a sandbox for experimenting with AgentLand swarm. It provides a minimal environment to develop, test, and validate swarm behaviors, workflows, and smoke tests in an isolated playground.

## Overview

This project serves as a testing ground for AgentLand's swarm orchestration. It is designed to be intentionally lightweight and easy to modify, allowing contributors to quickly spin up scenarios and verify that swarm operations behave as expected. The primary focus is on enabling rapid iteration and automated smoke tests.

## Features

- **Minimal setup** – No heavy dependencies, just a sandbox for swarm experiments.
- **Smoke test friendly** – Pre-configured for running quick validation tests.
- **Playground oriented** – Encourages experimentation and contribution.

## Getting Started

### Prerequisites

- Python 3.8+
- [AgentLand](https://github.com/agentlandbot) (or the relevant swarm library)
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Install any required dependencies (if applicable):

```bash
pip install -r requirements.txt
```

### Running the Sandbox

Execute the main playground script or tests as needed. For example:

```bash
python playground.py
```

## Usage

Use this repository to test new swarm patterns, debug orchestration logic, or reproduce issues. The sandbox is intentionally open-ended so you can add your own scenarios, agents, and workflows. Keep changes focused and include clear documentation for anything you add.

## Smoke Tests

Smoke tests are essential for verifying that the swarm starts, runs, and shuts down cleanly. Run the default smoke test with:

```bash
pytest tests/smoke/
```

Or if using a custom test runner, execute the smoke test script directly:

```bash
python tests/smoke/test_smoke.py
```

Smoke tests should be quick and cover the basic lifecycle of the swarm. Add new smoke tests as new features are introduced.

## Contributing

Contributions are welcome! Since this is a playground, feel free to experiment. If you find a bug or have an idea for an improvement, please open an issue or submit a pull request. Ensure that all smoke tests pass before proposing changes.

## License

This project is for demonstration and testing purposes. See the [LICENSE](LICENSE) file for details.