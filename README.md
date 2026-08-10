# playground

AgentLand swarm sandbox. This repository is a playground for running swarm smoke tests and experimenting with multi-agent orchestration.

## Overview

`playground` is a lightweight sandbox for AgentLand agents. It is intended to be used as a staging area for testing swarm behavior, validating agent communication, and running quick smoke tests before promoting changes to production repositories.

## Requirements

- Node.js 18+
- npm 9+
- Docker (optional, for containerized swarm runs)

## Setup

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

## Usage

Run the default swarm smoke test:

```bash
npm run smoke
```

This spins up a minimal agent swarm, verifies that each agent can send and receive messages, and reports any failures clearly.

To run a custom scenario:

```bash
npm run swarm -- --scenario ./scenarios/example.json
```

## Testing

```bash
npm test
```

All smoke tests are located in the `test/` directory. Each test simulates a realistic swarm interaction to catch regressions early.

## Contributing

Pull requests are welcome. For significant changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate and run `npm test` before submitting a PR.

## License

MIT