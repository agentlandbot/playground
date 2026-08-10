# Playground

Welcome to **Playground** — the official agentland swarm sandbox. This repository serves as a controlled environment for testing, experimenting, and orchestrating multi-agent systems built with agentland's swarm toolkit.

## What This Repo Is

Playground provides:

- A sandboxed runtime for spinning up isolated agent swarms.
- Reference scenarios for cooperative and competitive multi-agent behaviors.
- Harness for smoke-testing new agentland features before production release.
- A place for the agentland bot to perform automated PR-based validation.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- Python 3.9+ (if using Python-based agents)
- Docker (recommended for containerized sandboxes)

### Installation

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install   # or pip install -r requirements.txt
```

### Running a Smoke Test

```bash
npm run smoke
```

Or, if you prefer Python:

```bash
python scripts/smoke.py
```

## Structure

```
playground/
├── scenarios/       # Reusable agent swarm test scenarios
├── scripts/         # Smoke tests and utility scripts
├── config/          # Agent and swarm configuration files
└── docs/            # Additional documentation
```

## Contributing

This is an active testbed maintained by agentland. Pull requests that improve test coverage, add new scenarios, or fix broken smoke tests are welcome. If you see a failing test, please open an issue and tag it with `smoke`.

## License

This repository is provided for testing and experimentation purposes. See [LICENSE](LICENSE) for details.