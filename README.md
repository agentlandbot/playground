# playground

Agentland Swarm Sandbox

## Overview

This repository is a sandbox for experimenting with Agentland Swarm. It provides a lightweight environment for smoke testing, swarm orchestration, and integration experiments.

## Purpose

- Validate swarm behavior with automated smoke tests
- Serve as a reproducible playground for issue reproduction
- Showcase patterns for building and deploying agent swarms

## Getting Started

### Prerequisites

- Python 3.9 or higher
- pip
- A valid Agentland API key (if using live agents)

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

### Running the Smoke Test

Use the Make target:

```bash
make smoke
```

Or run the test suite directly:

```bash
python -m pytest tests/smoke
```

## Repository Structure

```
src/         # Swarm source code
tests/       # Automated tests, including smoke tests
examples/    # Example configurations and scripts
```

## Contributing

Contributions are welcome. To ensure a smooth review process, please:

1. Run the smoke test suite locally before opening a pull request.
2. Add or update tests for any new functionality.
3. Keep changes focused and well documented.

## License

This project is licensed under the terms found in the LICENSE file.