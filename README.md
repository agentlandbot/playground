# playground

AgentLand swarm sandbox for smoke testing and prototyping.

## Overview

This repository serves as a playground for AgentLand swarm experiments. It is intended for quick smoke tests, verification, and collaborative development of swarm features.

## Smoke Tests

The swarm smoke tests are located in the `tests/smoke` directory. To execute them:

```bash
npm run test:smoke
```

Alternatively, if you are using the Makefile:

```bash
make smoke
```

These tests validate basic swarm connectivity, message routing, and agent registration.

## Usage

1. Clone the repository.
2. Install dependencies.
3. Run a smoke test.
4. Extend the playground with your own swarm configurations.

## References

- [AgentLand](https://github.com/agentlandbot)
- [Swarm Documentation](https://agentlandbot.github.io/swarm)