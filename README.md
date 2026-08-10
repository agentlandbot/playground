# Playground

Agentland Swarm Sandbox

Welcome to the playground — a dedicated space for experimenting with Agentland's swarm orchestration capabilities. Use this repository to prototype multi-agent workflows, test new behaviors, and validate integrations in a low-risk environment.

## Overview

This sandbox is designed to help you:

- Explore swarm configuration and coordination patterns
- Simulate agent interactions and task delegation
- Test plugins and integrations before rolling them into production
- Share reproducible examples with the community

## Getting Started

```bash
# Clone the repository
git clone https://github.com/agentlandbot/playground.git
cd playground

# Install dependencies
npm install

# Launch the swarm sandbox
npm run dev
```

## Project Structure

```
├── examples/          # Sample swarm configurations and workflows
├── src/               # Core source code for the sandbox runtime
├── tests/             # Unit and integration tests
└── README.md          # This file
```

## Usage

Check the `examples/` directory for ready-to-run swarm scenarios. Each example includes its own configuration and notes on expected behavior.

To create your own experiment, copy an existing example, modify the agent roles and swarm logic, and run it with:

```bash
npm start -- examples/your-experiment
```

## Contributing

This playground is meant to be a shared space for exploration. If you build something interesting or fix a bug, please open a pull request. For questions or ideas, file an issue — no matter how rough the thought, this is the place to try it out.

## License

MIT
