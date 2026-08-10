# playground

agentland swarm sandbox

## Overview

This repository is a sandbox for Agentland swarm experiments. It provides a minimal environment for verifying swarm behavior and running smoke tests in CI.

## Requirements

- Python 3.10 or later
- pip
- A working Agentland installation (see Agentland documentation)

## Setup

Install dependencies:

    pip install -r requirements.txt

## Running the swarm

Start the sandbox swarm:

    python -m playground

## Smoke Test

The smoke test verifies that the sandbox boots, the swarm initializes, and a basic exchange completes successfully.

Run the full smoke test suite:

    python -m pytest tests/smoke -v

Or, using the project Makefile:

    make smoke

## CI

This repository includes a GitHub Actions workflow that runs the smoke test on every push and pull request. The CI badge reflects the current main branch status.

## Contributing

Pull requests are welcome. For bugs and feature requests, please open an issue.

## License

To be determined.