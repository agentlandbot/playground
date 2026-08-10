# playground

AgentLand swarm sandbox — a place for experimenting with multi-agent systems, swarm behaviors, and smoke tests.

## Overview

This repository is a lightweight sandbox for AgentLand. Use it to try new agents, test swarm orchestration, and validate ideas before moving them to production projects.

It is intentionally simple and open-ended. Expect frequent changes, incomplete features, and spontaneous experiments.

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git
- A virtual environment (recommended)

### Setup

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Run a Smoke Test

To verify the environment is working and perform a quick swarm smoke run:

```bash
python -m tests.swarm_smoke
```

You should see a simple output showing that agents were instantiated and a swarm round-trip completed.

## Project Layout

While the sandbox is meant to be flexible, a typical structure looks like:

- `agents/` – individual agent definitions
- `swarms/` – swarm configuration and orchestration logic
- `tests/` – smoke tests and experimental test cases
- `docs/` – notes, design discussions, and README-related documentation

## Why a Playground?

This space exists to allow fast iteration without the constraints of production systems. It is the first place new AgentLand features are tried and stress-tested. Break things here, so they don't break elsewhere.

## Contributing

This is a sandbox, but contributions, ideas, and bug reports are still welcome. Feel free to open an issue or submit a pull request with your experiment.

If you add something new, please keep the README updated and mention what you were testing so others can reproduce your results.

## License

See [LICENSE](LICENSE) for details.