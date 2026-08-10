# playground

agentland swarm sandbox

This repository is a sandbox environment for building and experimenting with multi-agent swarms using the Agentland platform. Use it to test swarm strategies, coordination patterns, and agent behaviors in a controlled local setup.

## Features

- Lightweight local sandbox for Agentland swarms
- Preconfigured environment for rapid prototyping
- Easily extendable with custom agents and tools
- Includes sample swarm configurations and examples

## Requirements

- Python 3.10+
- Agentland CLI (optional, for deployment)
- Docker (for containerized runs)

## Installation

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the default swarm example:

```bash
python run_swarm.py --config configs/default.yaml
```

Run with a custom agent set:

```bash
python run_swarm.py --config configs/my_swarm.yaml
```

## Project Structure

```
playground/
├── configs/          # YAML configuration files for swarms
├── agents/           # Custom agent definitions
├── strategies/       # Coordination and communication strategies
├── run_swarm.py      # Main entry point
├── requirements.txt  # Python dependencies
└── README.md
```

## Adding a New Swarm

1. Create a new YAML file in `configs/`.
2. Define agents, tools, and communication topology.
3. Run it with `python run_swarm.py --config configs/your_config.yaml`.

See `configs/default.yaml` for a complete example.

## License

MIT
