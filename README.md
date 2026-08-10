# Agentland Playground

Agentland swarm sandbox — a flexible environment for experimenting with multi-agent systems, swarm coordination, and collective behavior.

## Overview

This playground is built for rapid prototyping of swarm intelligence ideas. It provides a lightweight simulation framework where agents interact within a shared environment, making it easy to test coordination strategies, observe emergent patterns, and iterate on new algorithms.

## Features

- **Modular agent design** – define custom behaviors by extending base agent classes
- **Configurable environments** – adjust world size, obstacles, and agent capabilities
- **Interactive visualization** – watch swarms move and react in real time
- **Minimal dependencies** – start experimenting in minutes

## Getting Started

### Prerequisites

- Python 3.8 or newer
- A virtual environment tool such as `venv` or `conda`

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
python -m venv venv
source venv/bin/activate  # on Windows use `venv\Scripts\activate`
pip install -r requirements.txt
```

### Running the Sandbox

Start the default simulation:

```bash
python main.py
```

Open the printed URL in your browser to view the interactive playground.

## Usage Example

Create a simple flocking agent:

```python
from playground.agents import BaseAgent

class Boid(BaseAgent):
    def step(self, env):
        # Implement your swarm logic here
        return {"move": (1.0, 0.0)}
```

Register the agent in a simulation:

```python
from playground import Simulation
from boid import Boid

sim = Simulation(
    environment