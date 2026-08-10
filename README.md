# AgentLand Playground

A lightweight sandbox for AgentLand swarm experiments. Use this repo to test, prototype, and smoke-test multi-agent workflows before shipping them to production.

## What is this?

This is the `agentlandbot/playground` repository — a dedicated space for running quick "swarm" changes, such as:

- Smoke tests for new agent configurations
- CI/CD trial runs
- Bot migration and integration checks
- Experimental multi-agent coordination

The repo is intentionally minimal and is not meant to hold production code.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Since this is a sandbox, there are no dependencies or build steps. Simply add your scripts, markdown, or temporary agent files and commit them when needed.

## Usage Examples

- Test a new agent prompt: add a `.md` file with the prompt and a `swarm.agent` config stub.
- Verify bot endpoints: include API test scripts under `scripts/`.
- Run smoke tests: append to the existing test suite or create one-off workflows.

## Contributing

This repo is primarily used by the AgentLand team and automated agents. Please keep changes small and focused, and always use clear commit messages (e.g., `fix: ...`, `test: ...`).

## License

No license required — this is a private playground.