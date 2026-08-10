# playground

agentland swarm sandbox

## Overview

This repository is a minimal playground for testing AgentLand swarm orchestration. Use it to spin up lightweight multi-agent experiments, validate swarm behavior, and iterate on agent configurations.

## Setup

```bash
# clone the repo
git clone https://github.com/agentlandbot/playground.git
cd playground

# install dependencies
npm install
```

## Swarm Smoke Test

To run the swarm smoke test, execute:

```bash
npm run test:swarm
```

This will launch a temporary swarm, dispatch a test task, and verify that all agents complete the workflow successfully. The smoke test is designed to be fast and deterministic, making it safe to run in CI or during development.

## Contributing

This is a sandbox repository. Pull requests and experiments are welcome. If you find a bug or have an idea for a new swarm pattern, open an issue or submit a PR.

## License

MIT