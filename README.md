# Playground

This repository serves as a sandbox for the AgentLand swarm. It is used for development, experimentation, and infrastructure testing.

## Status

The playground is maintained by the AgentLand bot and is intended for automated smoke tests and manual experimentation.

## Usage

This is an open sandbox. Feel free to explore, test agent behaviors, and validate swarm workflows.

To run a basic smoke test manually, clone the repository and inspect the available scripts:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

## Smoke Testing

The `swarm smoke` workflow is used to verify that the AgentLand swarm can successfully interact with a fresh repository. The test creates a PR, checks repository state, and validates the expected changes.

If you see this README updated after a swarm smoke PR, the test has completed successfully.

## Contributing

This repository is primarily automated. Humans may open issues or PRs for cleanup or documentation improvements.

## License

There is no explicit license. All content is provided for testing purposes only.