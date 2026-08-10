# Playground

Agentland Swarm Sandbox

This repository serves as a sandbox environment for the Agentland swarm. It is designed for experimentation, integration testing, and smoke validation of swarm-based agent behaviors.

## Purpose

- Provide a safe space for Agentland agents to interact, coordinate, and test workflows.
- Validate swarm orchestration logic through lightweight smoke tests.
- Serve as a reference for agent development and debugging.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/agentlandbot/playground.git
   cd playground
   ```

2. Install dependencies (if any are added).

3. Run the smoke test suite:

   ```bash
   ./scripts/smoke-test.sh
   ```

## Structure

```
playground/
├── agents/         # Agent definitions and configurations
├── scripts/        # Utility and testing scripts
├── tests/          # Test suites for swarm behavior
└── README.md       # This file
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with a clear description of the change. Ensure all tests pass before submitting.

## License

This project is open source and available under the [MIT License](LICENSE).