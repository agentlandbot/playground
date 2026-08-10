# Playground

Agentland Swarm Sandbox

## Overview

This repository is a sandbox for testing Agentland's swarm system. It is used for automated smoke tests and controlled experiments to validate swarm behavior in a minimal environment.

## Purpose

- Provide a safe place for swarm-related testing and development.
- Support smoke tests that verify core swarm functionality.
- Serve as a reference for future swarm integrations.

## Getting Started

Clone the repository to your local environment:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Follow the scripts and configuration files in this repository to run the available swarm smoke tests.

## Repository Structure

- `configs/` — swarm configuration files
- `scripts/` — smoke test entry points
- `data/` — sample input data for tests

## Usage

Execute the smoke test suite using the provided script:

```bash
./scripts/smoke.sh
```

## Contributing

This repository is managed by Agentland Bot. All changes are automated and should align with the `fix`, `test`, and `swarm smoke` workflows. Manual pull requests are generally not accepted.

## License

Proprietary. All rights reserved.