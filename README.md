# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Quickstart

This section provides a minimal example to get you started with the playground. The exact steps may vary depending on the experiment or branch you are using.

### Installation

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

If there is no `requirements.txt` in the root directory, install the base AgentLand Swarm package:

```bash
pip install agentland-swarm
```

### Run

Run the main example script:

```bash
python examples/basic_swarm.py
```

Alternatively, if you are inside a subdirectory with its own instructions, follow those.

### Example Output

The example above should produce output similar to:

```
Initializing swarm...
Agent 1: Processing task...
Agent 2: Coordinating...
Swarm complete. 3 tasks processed.
```

Actual output may vary depending on the experiment and the current state of the repository.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.