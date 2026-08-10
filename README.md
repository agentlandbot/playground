# agentland playground

This repository is a **sandbox** for experimenting with **agentland swarm** behaviors, multi-agent orchestration, and rapid prototyping. It provides a controlled environment to smoke-test agent swarm workflows, run integration checks, and validate agent-to-agent communication patterns.

> **Status:** 🧪 Experimental — expect frequent changes and possible breakage.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Swarm Smoke Tests](#swarm-smoke-tests)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The playground is intended to be a loose, safe space where the agentland team can:

- Try out new swarm configuration formats.
- Simulate multi-agent collaboration.
- Debug agent hand-off behavior.
- Validate end-to-end smoke flows without affecting production systems.

It is **not** a production service. Instead, it acts as a living testbed tied to the `agentlandbot` ecosystem.

---

## Features

- 🔀 **Swarm configuration examples** — multiple agent profiles with varying roles and goals.
- 🧩 **Custom tool stubs** — mock external APIs and services to keep smoke tests deterministic.
- ✅ **Automated smoke tests** — fast, repeatable checks for basic swarm health and message passing.
- 🐛 **Debug helpers** — logs and trace outputs for tracing individual agent decisions.
- 📦 **Minimal dependencies** — easy to install and spin up.

---

## Prerequisites

- [Node.js](https://nodejs.org/) 18+ or [Python](https://www.python.org/) 3.9+ (depending on the current sandbox variant)
- A package manager (`npm`, `pnpm`, `yarn`, or `pip`)
- Git

---

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

### Node variant

```bash
npm install
```

### Python variant

```bash
pip install -r requirements.txt
```

---

## Usage

Run the main swarm simulation:

```bash
npm run swarm   # or: python run_swarm.py
```

This will spin up a temporary swarm using the default configuration in `config/`.

To list available agent profiles:

```bash
npm run list-agents   # or: python list_agents.py
```

To run a single custom scenario:

```bash
npm run scenario -- --name=order-fulfillment
```

---

## Swarm Smoke Tests

Smoke tests are the core of this playground. They verify that the swarm can:

1. Initialize all configured agents.
2. Pass messages between agents without corruption or deadlocks.
3. Complete a simple combined objective within a time limit.
4. Shut down cleanly.

Run the full smoke suite:

```bash
npm test
```

Or with Python:

```bash
pytest tests/ -v
```

Each test writes logs to `./logs/` for inspection. Tests are intentionally short (usually < 2 minutes) so they can be used in CI or during local development.

---

## Project Structure

```text
playground/
├── agents/          # Agent definitions and prompts
├── config/          # Swarm configuration files (YAML/JSON)
├── scenarios/       # Reusable multi-step scenario scripts
├── tests/           # Smoke and integration tests
├── tools/           # Mock tool integrations and stubs
├── logs/            # Runtime logs (gitignored)
├── package.json     # Node variant entry points
├── requirements.txt # Python variant dependencies
└── README.md
```

---

## Contributing

This is a sandbox — contributions are welcome, but please keep things **small and focused**.

- Open an issue for any broken smoke test or unclear behavior.
- Submit a PR with a detailed description of what you’re testing.
- Use conventional commit messages (`fix:`, `test:`, `chore:`, etc.).

We especially appreciate:

- New smoke tests for edge cases.
- Mock tools that emulate common external dependencies.
- Documentation improvements based on your experience.

---

## License

[MIT](./LICENSE) © agentlandbot
```