# playground

AgentLand Swarm Sandbox

This repository is a playground for experimenting with multi-agent swarm patterns, coordination, and orchestration. It is intended for rapid prototyping, smoke testing, and validating AgentLand swarm behaviors.

## Overview

The playground provides a lightweight environment for:

- Testing swarm formation and communication
- Validating agent behavior under different directives
- Running smoke tests before upstream integration
- Iterating on orchestration logic

The repository is not intended for production use; it exists for experimentation and cross-team collaboration.

## Requirements

- Python 3.10+
- pip
- (optional) virtualenv or uv

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/agentlandbot/playground.git
   cd playground
   ```

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Verify the setup:

   ```bash
   python -m playground --help
   ```

## Usage

Use this sandbox to run small swarm experiments. The entry point accepts a command file or inline agent instructions.

Example:

```bash
python -m playground --agents 5 --task "explore the environment"
```

## Smoke Test

The swarm smoke test ensures the core orchestration path is healthy. It can be run with:

```bash
pytest tests/smoke -v
```

For a quick check without pytest, use:

```bash
python -m playground --smoke
```

If the smoke test fails, check the logs and verify that all dependencies are installed.

## Project Layout

```
playground/
  agents/           # Agent definitions and capabilities
  core/             # Orchestration, event bus, and utilities
  tests/            # Unit and integration tests
    smoke/          # Smoke tests for swarm behavior
  pyproject.toml    # Project metadata
  README.md
```

## Contributing

This is a shared sandbox. When contributing:

- Keep experiments self-contained.
- Avoid introducing breaking changes to the smoke test path.
- Document any new agent behavior in the corresponding module.
- Open a PR with a clear description of the experiment or fix.

## License

See the [LICENSE](./LICENSE) file for details.