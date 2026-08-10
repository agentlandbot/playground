# AgentLand Playground

AgentLand swarm sandbox for running smoke tests on patches from the `agentland` bot.

## Purpose

This repository is the test ground for AgentLand's swarm orchestration. It receives pull requests from the agentland bot and runs a suite of smoke tests to validate multi-agent behavior in a controlled environment.

## Smoke Tests

To run the swarm smoke tests locally:

```bash
pytest tests/smoke
```

If you have been directed here because of a PR, your changes will be validated with these tests. Ensure all smoke tests pass before requesting a review.

## Repository Layout

- `src/` — AgentLand swarm modules and simulation logic
- `tests/` — all test suites, including the smoke tests
- `configs/` — swarm configuration profiles

## Getting Started

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

Then run the smoke tests:

```bash
pytest
```

## Contributing

Please review the [AgentLand Contribution Guidelines](https://github.com/agentlandbot/agentland) before submitting changes.

## License

MIT