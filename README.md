# Agentland Playground

Agentland Playground is a sandbox repository for building and testing agent swarms. It provides a minimal, isolated environment for swarm smoke tests, rapid prototyping, and validation of agentland integrations.

## Purpose

This playground is designed to:

- Exercise swarm orchestration and communication patterns.
- Run smoke tests against the latest agentland builds.
- Reproduce issues and verify fixes in a controlled setting.
- Serve as a starting point for new swarm experiments.

## Getting Started

Clone the repository and run the smoke test:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
./smoke_test.sh
```

All required dependencies are listed in the `Makefile` or `requirements.txt`. For custom experiments, modify the existing examples under `examples/`.

## Project Structure

```
playground/
├── Makefile            # Build and test commands
├── smoke_test.sh       # End-to-end swarm smoke test
├── examples/           # Example swarm configurations
└── src/                # Reusable integration code
```

## Contributing

Contributions are welcome. Please open an issue for bugs or feature requests, and submit a pull request with a clear description of the changes. All PRs must pass the existing smoke tests.

## License

MIT