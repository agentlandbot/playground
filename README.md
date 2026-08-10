# playground

agentland swarm sandbox

A sandbox environment for experimenting with multi-agent swarms in the AgentLand ecosystem. This repository provides a minimal playground for orchestrating, testing, and observing the behavior of autonomous agent collectives.

## Overview

The playground is designed to let you quickly spin up a swarm of agents, define their roles and interactions, and observe emergent behavior. It is intended for research, prototyping, and educational purposes.

## Features

- Lightweight sandbox runtime
- Configurable agent roles and swarm topologies
- Simple messaging and coordination primitives
- Observability hooks for logging and tracing agent actions
- Easy extension points for custom agent logic

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

### Running the Sandbox

```bash
python main.py --config examples/basic_swarm.yaml
```

Replace the config file with your own swarm definition.

## Configuration

Swarm behavior is defined by a YAML file that specifies:

- Agents: each agent's name, role, model, and system prompt
- Topology: how agents communicate (e.g., broadcast, chain, mesh)
- Tasks: the objectives given to the swarm
- Termination conditions

See `examples/` for sample configurations.

## Usage

After starting a run, the playground will:

1. Initialize all agents.
2. Begin the swarm task loop.
3. Stream logs and results to the console or a configured output.
4. Summarize the final outputs when the swarm completes.

You can modify agent code in `agents/` and add new swarm strategies in `swarms/`.

## Contributing

This is a sandbox project — contributions are welcome, especially new agent patterns, visualizers, and test scenarios. Please open an issue or pull request.

## License

MIT (or your preferred license — see [LICENSE](LICENSE)).
