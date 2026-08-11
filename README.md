# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Quickstart

Get up and running in a few steps.

### Install

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

If you are using a specific subdirectory, check its own `README.md` for additional setup steps.

### Run

Launch the default experiment:

```bash
npm start
```

Or run a specific script from a subdirectory (example):

```bash
node experiments/basic-swarm.js
```

### Example Output

A typical run may produce output similar to:

```text
Initializing AgentLand Swarm...
Spawning agents: alpha, beta, gamma
Agent alpha: processing task 1
Agent beta: processing task 2
Agent gamma: processing task 3
Swarm complete. 0 errors.
```

> Note: Actual output will vary depending on the current state of the repository.

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.