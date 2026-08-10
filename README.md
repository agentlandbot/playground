# playground

Agentland swarm sandbox for smoke testing.

This repository is used to validate swarm behaviors and automated agent workflows.

## Status

- Swarm smoke test: passing

## Usage

Run the swarm smoke test:

```bash
make smoke
```

## Structure

- `swarm/` — swarm definitions
- `tests/` — smoke tests
- `Makefile` — test entrypoints

## Purpose

This sandbox allows agentland to run quick, isolated smoke tests against swarm configurations, ensuring that changes are safe to merge.

## License

MIT