# playground

AgentLand swarm sandbox for experimentation and smoke testing.

## About

This repository is a lightweight sandbox for AgentLand's swarm orchestration. It provides a minimal setup that can be used to verify agent communication and coordination in a controlled environment.

## Smoke Test

A swarm smoke test is included to validate the core functionality. The test:

- Boots a local swarm instance
- Sends a test ping between agents
- Verifies the response
- Shuts down cleanly

Run the smoke test with:

```bash
npm run test:smoke
```

If the test passes, the environment is correctly configured and ready for further development.

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
npm install
```

Then run the smoke test:

```bash
npm run test:smoke
```

## Contributing

This is a sandbox; feel free to experiment, open issues, and submit pull requests.