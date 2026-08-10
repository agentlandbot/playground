# playground

Agentland swarm sandbox for experimenting with multi-agent systems.

## Overview

This repository serves as a lightweight playground for exploring Agentland's swarm orchestration capabilities. Use it to spin up agent swarms, run smoke tests, and validate agent behaviors in a controlled environment.

## Getting Started

### Prerequisites

- Node.js (>= 18)
- npm or yarn
- Agentland CLI

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

### Running the Swarm

Start a basic swarm with:

```bash
npm run swarm:start
```

This launches the default swarm configuration defined in `swarm.config.js`.

### Smoke Tests

Run the swarm smoke test suite to verify that agents spin up, communicate, and shut down cleanly:

```bash
npm run test:smoke
```

The smoke test will:

- Launch a minimal swarm with 2 agents
- Verify agent registration
- Send a hello-world message between agents
- Confirm successful message delivery
- Terminate the swarm cleanly

All smoke tests must pass before merging any changes to this repository.

## Project Structure

```
├── agents/              # Agent definitions
├── swarms/              # Swarm configurations
├── tests/               # Smoke and integration tests
└── swarm.config.js      # Default swarm settings
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -am 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a pull request

Please include relevant smoke test updates with your PR.

## License

MIT
