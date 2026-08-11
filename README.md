# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

Get up and running with any experiment in just a few steps.

### Install

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

If a subdirectory has its own `requirements.txt` or package manifest, use that for its specific setup.

### Run

Run the default playground entry point:

```bash
python main.py
```

Individual experiments may have their own entry scripts. Check each subdirectory's README for the correct run command.

### Example Output

```text
AgentLand Playground is running...
Initializing swarm: 3 agents
Agent 1: ready
Agent 2: ready
Agent 3: ready
Simulation started. Press Ctrl+C to stop.
```

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.