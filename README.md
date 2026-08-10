# Playground

Agentland Swarm Sandbox

This repository serves as a playground for experimenting with Agentland's swarm orchestration. It provides a lightweight environment for testing multi-agent behaviors, running smoke tests, and validating swarm workflows before production deployment.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## About

The Agentland Playground is a controlled sandbox for exploring the swarm capabilities of the Agentland platform. Use this repository to:

- Prototype new swarm behaviors
- Run automated smoke tests
- Verify agent-to-agent communication
- Experiment with configuration changes in a safe environment

This project is intended for development, testing, and community contributions.

## Features

- Simple and fast setup
- Minimal dependencies
- Supports both local and cloud-based swarm configurations
- Predefined smoke test suite
- Cross-platform compatible

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- [Node.js](https://nodejs.org/) (version 18 or later)
- npm or yarn
- [Agentland CLI](https://github.com/agentlandbot/agentland-cli) (optional, for production-like testing)

### Installation

1. Clone the repository:

   ```sh
   git clone https://github.com/agentlandbot/playground.git
   ```

   (Note: If you are viewing this README inside the repository, skip this step.)

2. Install dependencies:

   ```sh
   npm install
   ```

3. Verify the installation:

   ```sh
   npm run doctor
   ```

## Usage

Use the playground to launch a local swarm environment:

```sh
npm start
```

This will spin up a default swarm with a predefined set of agents. You can override the configuration by passing a custom JSON file:

```sh
npm start -- --config my-swarm.json
```

### Smoke Tests

To run the built-in smoke tests:

```sh
npm test
```

These tests verify that the swarm boots correctly, agents handshake, and basic task routing works. They are ideal for CI pipelines.

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.