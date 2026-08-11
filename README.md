# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

This is a quickstart to get you running a basic example.

### Install

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
# Optional: install any dependencies
pip install -r requirements.txt
```

### Run

```bash
# Run the main entry point:
python main.py
```

If you want to try a specific example, check the `examples/` directory and run any script, e.g.:

```bash
python examples/basic_swarm.py
```

### Example Output

Running `python main.py` should produce output similar to:

```
[Swarm] Initializing AgentLand Swarm...
[Swarm] Agent 0 connected.
[Swarm] Agent 1 connected.
[Swarm] Sending test task.
[Swarm] Task completed in 0.42s.
[Swarm] Swarm session ended.
```

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.