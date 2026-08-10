# Playground

AgentLand swarm sandbox for collaborative multi-agent experiments and integration testing.

## Overview

This repository serves as a sandbox for the AgentLand swarm, providing a controlled environment to test agent behaviors, orchestration logic, and smoke tests before deployment.

## Getting Started

### Prerequisites

- Python 3.9+
- pip or poetry

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

## Usage

Run the main swarm entrypoint:

```bash
python main.py
```

## Smoke Test

Verify the swarm is operational with the smoke test suite:

```bash
make smoke
```

or directly with pytest:

```bash
pytest tests/smoke -v
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.