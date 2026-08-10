# playground

AgentLand swarm sandbox

This repository contains a sandbox environment for building, testing, and simulating agent swarms within the AgentLand ecosystem. It is designed for experimentation and rapid prototyping.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Features

- Lightweight sandbox for multi-agent experiments
- Simple API for defining agent behaviors
- Built-in visualization and logging
- Extensible for custom swarm algorithms

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

## Usage

Start the sandbox with:

```bash
python main.py --config config.yaml
```

For more options, see:

```bash
python main.py --help
```

## Configuration

The sandbox is configured via `config.yaml`. Available parameters include:

- `agents`: number and types of agents
- `swarm_algorithm`: the swarm behavior algorithm
- `environment`: simulation environment settings

Refer to `examples/` for sample configuration files.

## Examples

Check the `examples/` directory for sample swarm simulations:

- `examples/basic.yaml` - minimal two-agent interaction
- `examples/flocking.yaml` - flocking behavior with multiple agents

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code