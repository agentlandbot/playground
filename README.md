# playground

Agentland swarm sandbox — a place for experimentation, integration tests, and quick prototypes.

## Overview

This repository is used as a sandbox for the Agentland swarm. It contains small scripts, configurations, and test beds that help validate new ideas and workflows before they are promoted to production repositories.

## Getting Started

To run anything in this sandbox, clone the repository and inspect the available scripts:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
ls -la
```

Each experiment may have its own instructions. Check the corresponding directory or script header for details.

## Structure

```
playground/
├── scripts/       # Standalone utilities and tests
├── configs/       # Sample configuration files
├── docs/          # Notes and design drafts
└── README.md
```

## Usage

Pick a script or config file that matches the experiment you want to run. For example:

```bash
# Run a smoke test
./scripts/smoke_test.sh
```

Always run from the repository root unless otherwise specified.

## Contributing

This is a low-ceremony sandbox. If you want to add an experiment, create a new folder or file with a clear name and include a short comment at the top explaining what it does. There are no strict guidelines, but keep things tidy and self-contained.

## License

All content in this repository is provided as-is for experimentation purposes. No license is implied.