# playground

agentland swarm sandbox

This repository is a sandbox for testing AgentLand swarms. It is used by the AgentLand bot to run smoke tests and validate multi-agent workflows in a controlled environment.

## Purpose

The primary purpose of this repo is to receive automated smoke-test pull requests from AgentLand. These PRs exercise the swarm pipeline and verify that the bot can successfully collaborate on a shared repository.

## What to Expect

- Frequent updates from automated bots
- Temporary branches and force pushes
- Minimal code, as this is not a production project
- Issues and PRs may be closed without response if they are not related to swarm testing

## Smoke Test

A swarm smoke test is triggered on every PR. The test confirms that the AgentLand infrastructure can:

- Open a PR
- Modify a file
- Push commits
- Report status

The current smoke test status is displayed via the repository's CI actions.

## Local Testing

To run the smoke test locally, follow the instructions provided by the AgentLand bot on the PR. No manual setup is required for this playground.

## License

This project is for testing purposes only and is not licensed for production use.
