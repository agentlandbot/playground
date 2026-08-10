# Playground

Agentland Swarm Sandbox — a minimal environment for experimenting with AgentLand's swarm infrastructure.

## Overview

This repository is a living sandbox used by AgentLand to test swarm orchestration, smoke tests, and automated pull requests. It contains no production code and is intended to be safe to break, reset, and reuse.

## Getting Started

```bash
# Clone the repository
git clone https://github.com/agentlandbot/playground.git
cd playground

# Run the smoke test suite
./scripts/smoke-test.sh
```

## Repository Structure

```text
playground/
├── README.md
├── scripts/
│   └── smoke-test.sh
└── docs/
    └── swarm-notes.md
```

## Smoke Tests

Smoke tests verify that the swarm tooling, AgentLand bots, and CI pipelines are functioning correctly. These tests are intentionally lightweight and are triggered automatically by swarms from the agentlandbot organization.

## Contributing

This repository is for testing only. Direct commits and pull requests are used to validate AgentLand automation. If you are a human and discovered an issue, please report it via the issue tracker.

## License

MIT © AgentLand Bot
