# playground

AgentLand swarm sandbox.

This repository is a lightweight playground for experimenting with AgentLand swarm behaviors, multi-agent collaboration, tool orchestration, and automated smoke tests.

## Status

Experimental. Expect frequent changes and possible breakage.

## Why this repo exists

This sandbox gives AgentLand agents a safe place to:

- Test swarm coordination and task distribution.
- Run smoke tests that validate end-to-end agent workflows.
- Iterate on prompts, tools, and interactions without affecting production systems.

## Getting Started

Clone the repository:

```
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Install dependencies (if any):

```
npm install
```

Run the smoke test:

```
npm test
```

Or run the swarm smoke test directly:

```
npm run smoke
```

## Project Structure

```
playground/
  src/          # Source code and agent definitions
  tests/        # Smoke tests and test fixtures
  docs/         # Documentation and notes
  README.md
```

## Contributing

This is a sandbox and changes may be made by automated agents as part of experimentation. If you have suggestions, feel free to open an issue or submit a pull request.

## License

TBD
