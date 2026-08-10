# agentland/playground

A sandbox for experimenting with agentland swarms. This repository is used for smoke testing, integration checks, and quick prototypes.

## Overview

This playground provides a lightweight environment to validate swarm behavior, test agent coordination, and run smoke tests before changes are promoted to production systems.

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

No runtime dependencies are required for the base sandbox. Additional tools can be added per experiment.

## Smoke Test

To run the swarm smoke test:

```bash
./scripts/smoke_test.sh
```

The smoke test verifies that:

- The swarm starts and reports health checks.
- Agents can register and communicate.
- Basic task assignment and completion work end-to-end.

If the smoke test passes, the swarm is ready for further integration testing.

## Repository Structure

```
playground/
├── scripts/          # Utility scripts including smoke tests
├── config/           # Sample swarm configurations
├── docs/             # Notes and experiment outcomes
└── README.md
```

## Contributing

This is a sandbox repo. Feel free to open issues or PRs for experiments, fixes, or improvements. For swarm-related changes, include a passing smoke test with your PR.

## License

MIT
