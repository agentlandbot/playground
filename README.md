# AgentLand Playground

A sandbox for testing and experimenting with [AgentLand](https://github.com/agentlandbot) swarm simulations.

This repository is intended as a safe place for swarm smoke tests, quick prototypes, and community experiments. It is not a production service.

## Features

- Minimal setup for running AgentLand swarm simulations
- Preconfigured environment for smoke testing
- Easy-to-extend structure for custom experiments
- Includes sample scripts and configurations to get started

## Requirements

- Python 3.9+
- Node.js 14+ (if using the JS runner)
- Docker (optional, for containerized runs)
- An AgentLand API key (if making live calls)

## Installation

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Install Node dependencies (if applicable):

```bash
npm install
```

## Usage

Start a basic swarm simulation:

```bash
python run_swarm.py --config examples/basic.yaml
```

For the JavaScript version:

```bash
node examples/basic.js
```

View the available options:

```bash
python run_swarm.py --help
```

## Running Smoke Tests

Smoke tests are included to verify the swarm infrastructure is working. Run them with:

```bash
pytest tests/smoke -v
```

Or for the Node smoke suite:

```bash
npm run smoke
```

A successful smoke test should output a summary of simulated agent interactions and exit with code 0.

## Configuration

The repository contains example configuration files under `examples/`. You can customize the swarm size, agent roles, simulation duration, and logging level in these files.

Environment variables:

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `AGENTLAND_API_KEY` | API key for live swarm calls | none |
| `AGENTLAND_LOG_LEVEL` | Logging verbosity | `info` |

## Contributing

This playground is open to contributions. Please open an issue or pull request if you find a bug, want to add a new example, or improve the documentation.

## License

[MIT](LICENSE)
