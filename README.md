# playground

This repository is a sandbox for experimenting with Agentland's swarm architecture. It contains small, focused examples and smoke tests to validate multi-agent workflows, orchestration patterns, and tool integrations.

## Purpose

- Provide a safe environment for rapid prototyping of swarm behaviors.
- Serve as a reference for agent-to-agent communication and task delegation.
- Host smoke tests that verify core swarm functionality before deployment.

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

## Usage

Run the main swarm smoke test:

```bash
npm test
```

For a quick demo of agent coordination:

```bash
npm run demo
```

## Structure

- `src/` – Swarm agent definitions and orchestration logic.
- `tests/` – Smoke tests and integration checks.
- `examples/` – Runnable snippets showcasing different swarm patterns.

## Contributing

This is an active sandbox. Feel free to open issues or submit pull requests with new experiments, fixes, or documentation improvements.

## License

MIT