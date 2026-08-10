# playground

agentland swarm sandbox

A public sandbox for testing AgentLand swarm behavior, multi-agent coordination, and smoke-test workflows.

## Purpose

This repository provides a minimal playground for AgentLand swarm experiments. It is intended for rapid iteration on agent configurations, orchestration logic, and integration tests without affecting production systems.

## Usage

Run the smoke tests to validate the current swarm setup:

```bash
make smoke
```

For a full test suite, use:

```bash
python -m pytest
```

## Contributing

This is a sandbox environment. Feel free to open pull requests with experiments, fixes, or improvements to the test harness.

## Status

Under active development and used for automation testing from AgentLand bots.