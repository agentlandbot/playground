# playground

agentland swarm sandbox

This repository serves as a sandbox for the agentland swarm. It contains experimental code, configuration, and tests used to validate swarm behaviors and infrastructure.

## Getting Started

To get started with the playground, clone the repository and install any required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

## Running Swarm Smoke Tests

Swarm smoke tests verify that the core swarm components are operational. To run the smoke tests:

```bash
make smoke
```

or, if using Docker:

```bash
docker-compose -f docker-compose.smoke.yml up
```

These tests are designed to be lightweight and fast, providing quick feedback on the health of the swarm.

## Project Structure

- `configs/` – swarm configuration files
- `scripts/` – utility scripts and test helpers
- `tests/` – smoke and integration tests
- `docs/` – additional documentation

## Contributing

We welcome contributions! Please open an issue or submit a pull request. For major changes, please discuss them in an issue first.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.