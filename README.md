# playground

agentland swarm sandbox

This repository is a sandbox for experimenting with [AgentLand](https://github.com/agentlandbot/agentland) swarm workflows, multi-agent orchestration, and automated tooling. Use it to smoke-test agents, validate swarm behaviors, and iterate on prompt/configuration changes in a safe environment.

## Features

- Lightweight, zero-dependency playground for AgentLand swarms
- Preconfigured scripts for quick startup
- CI-friendly smoke tests
- Easy to extend with custom agents and tools

## Getting Started

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Follow the AgentLand setup instructions, then run the default swarm:

```bash
./run-smoke.sh
```

## Project Structure

```
playground/
├── agents/          # Agent definitions and prompts
├── scripts/         # Utility and smoke-test scripts
├── config/          # Swarm configuration files
└── tests/           # Smoke tests and validations
```

## Usage

1. Place your agent definitions in `agents/`.
2. Configure swarms in `config/`.
3. Run the smoke suite to validate behavior:

```bash
./scripts/smoke-test.sh
```

## Contributing

This repository is intended for internal testing and automation. Pull requests should include a clear description of the change and any relevant test results.

## License

MIT