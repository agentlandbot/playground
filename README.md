# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

Get up and running in a few minutes.

### Install

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

If you’re using a Python-based experiment, install Python dependencies instead:

```bash
pip install -r requirements.txt
```

### Run

Start the playground:

```bash
npm start
```

Or, for Python experiments:

```bash
python main.py
```

### Example Output

A typical run looks like this:

```text
AgentLand Playground is running...
Available experiments:
  - swarm-demo
  - chaos-test

Choose an experiment:
```

> Note: The exact commands and output depend on the active branch or subdirectory. Check the `README.md` in the relevant subdirectory for specific instructions.

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.