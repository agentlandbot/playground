# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

Get up and running in a few minutes with the basic playground setup.

### Install

Clone the repository and install any required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

If your current branch or experiment does not include a `requirements.txt`, skip the install step and continue to the run step.

### Run

The primary entry point is `main.py`:

```bash
python main.py
```

You can also run one of the example swarm experiments:

```bash
python examples/agent_swarm.py
```

### Example output

```text
[AgentLand] Initializing playground...
[AgentLand] Agent swarm experiment started.
[AgentLand] Agent 1: sending message
[AgentLand] Agent 2: acknowledged
[AgentLand] Done.
```

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details. For an introductory walkthrough, see the [Quickstart](#quickstart) section above.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.