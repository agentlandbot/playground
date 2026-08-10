# playground

Agentland swarm sandbox for building and testing multi-agent systems.

## Overview

This repository is a safe experimental environment for AgentLand developers and contributors. It is used to prototype swarm patterns, run smoke tests, and validate new agent orchestration ideas before they are promoted to production repositories.

The playground is intentionally lightweight: feel free to open a branch, run an experiment, and submit a pull request.

## Getting Started

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

Set up environment variables in a `.env` file for any API keys or agent endpoints you need.

## Available Scripts

- `smoke_test.py` – runs a basic swarm execution smoke test to verify the sandbox is operational
- `examples/` – sample swarm and workflow definitions to use as starting points
- `tests/` – automated tests for playground utilities and configurations

## Running a Smoke Test

Issue the following command to verify your setup:

```bash
python smoke_test.py
```

Expected output includes a short summary of each agent response plus a final status report.

## Contributing

This sandbox exists for collaboration and experimentation. Please keep changes small, add relevant tests, and include a clear description in your pull request. All experimental results and findings are welcome.

## License

MIT © AgentLand