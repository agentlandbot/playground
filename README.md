# playground

AgentLand swarm sandbox.

This repository is a playground for testing and experimenting with AgentLand swarm automation. It provides a controlled environment to validate swarm behavior, including automated pull requests and smoke tests.

## Purpose

- Test swarm workflows in a safe sandbox.
- Reproduce and fix issues found during swarm operations.
- Validate end-to-end bot behavior without affecting production systems.

## Getting Started

Since this is a sandbox, there are no production dependencies. Simply clone the repository and explore:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

## Smoke Testing

Smoke tests are used to verify that swarm bots can successfully open, update, and merge pull requests in this playground. To manually trigger a smoke test, follow the instructions in `scripts/` or use the repository's CI workflow.

When creating a pull request, ensure it includes:

- A descriptive title.
- A clear purpose.
- No unintended changes to unrelated files.

## Contributing

This project is intended for testing, but contributions are welcome. If you find issues or have ideas for improving the sandbox, please open an issue or submit a pull request.

## License

MIT