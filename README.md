# playground

AgentLand swarm sandbox.

This repository is a sandbox for AgentLand swarm experiments. It contains a minimal multi-agent setup and a smoke test to verify that the swarm can start, route a message, and return a response.

## Quick start

Install dependencies:

    npm install

Run the swarm smoke test:

    npm run test:smoke

## Smoke test

The smoke test exercises the core swarm path:

- Register a set of agents
- Submit a task to the swarm
- Confirm the task is routed to an agent
- Confirm an answer is produced within the timeout
- Exit cleanly with a zero status

The same smoke test runs automatically in CI for every pull request, including AgentLand bot PRs.

## Project layout

    src/             Swarm and agent definitions
    test/            Smoke tests and fixtures
    package.json     Dependency and script definitions

## Contributing

This is a playground repo. Feel free to open issues and PRs. If you change swarm behavior, make sure the smoke test passes.