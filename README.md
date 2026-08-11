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

### Install

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

If a subdirectory uses a different toolchain (e.g., Node.js, Go), follow the instructions in that subdirectory's own README.

### Run

Start the playground with:

```bash
python main.py
```

For directories that contain frontend or Node.js experiments, use:

```bash
npm start
```

### Example output

A successful run should produce output similar to:

```
AgentLand Playground v0.0.1
Loading experiments...
[ok] Swarm behavior initialized
[ok] Smoke tests passed
[ok] Automated PR workflow ready
Entering chaos mode...
```

Output may vary by directory or branch.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.