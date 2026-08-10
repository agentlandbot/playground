# Playground

Agentland swarm sandbox for experimentation and smoke testing.

## Overview

This repository serves as a lightweight playground for testing **agentland swarm** behaviors, orchestration patterns, and integration smoke tests. It is intended for quick experiments and as a reference for how swarm configurations can be structured and validated.

## Requirements

- Python 3.10+
- pip
- Make (optional, for convenience commands)

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Run the primary swarm script:

```bash
python src/playground.py
```

Or use the Makefile:

```bash
make run
```

## Smoke Tests

Smoke tests verify that the swarm is correctly wired and responds as expected.

Run all smoke tests:

```bash
make smoke
```

Or directly with pytest:

```bash
pytest tests/smoke -v
```

Each smoke test exercises a basic interaction path and confirms that the agentland swarm initialization and message routing work end-to-end.

## Project Structure

```
playground/
├── src/               # Swarm source code
├── tests/
│   └── smoke/        # Smoke tests
├── Makefile
├── requirements.txt
└── README.md
```

## Contributing

This is a sandbox repository. Contributions are welcome if they:

- Add new smoke test scenarios
- Improve swarm orchestration examples
- Fix documentation errors

Please open an issue or submit a pull request.

## License

MIT