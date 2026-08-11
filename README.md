# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

The playground is not a stable product, but you can still run a basic experiment to see how AgentLand Swarm behaves. The commands below assume Python 3.9+ and `pip`.

### Install

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

If you are working with AgentLand Swarm as a package, you can also install it in editable mode:

```bash
pip install -e .
```

### Run

Start the default swarm demo:

```bash
python examples/quickstart.py
```

If that script is not available in the current branch, try any example under `experiments/`:

```bash
python experiments/hello_swarm.py
```

### Example output

```text
$ python examples/quickstart.py
[AgentLand] Initializing playground swarm...
[AgentLand] Agent Alice joined the swarm
[AgentLand] Agent Bob joined the swarm
[AgentLand] Swarm is live
[AgentLand] Sending test message: "hello swarm"
[AgentLand] Alice responded: "hello world"
[AgentLand] Bob responded: "echo: hello swarm"
[AgentLand] Cleaning up swarm
```

The exact output will vary depending on the branch and the experiment code.

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.