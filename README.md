# Playground

Welcome to **Agentland Playground** – a sandbox for experimenting with agent swarms, multi-agent coordination, and AI workflows.

This repository provides a lightweight environment where you can test agent behaviors, swarm logic, and integration patterns without affecting production systems.

---

## Features

- 🧪 **Swarm smoke tests** – Quickly validate that your agent swarm can spin up, communicate, and complete simple tasks.
- ⚡ **Minimal setup** – Get started in minutes with only a few dependencies.
- 🛠 **Extensible** – Add your own agents, tools, and orchestration logic.
- 🐳 **Container-friendly** – Works seamlessly with Docker for isolated and reproducible experiments.

---

## Getting Started

### Prerequisites

- Python 3.10+
- Poetry or pip
- (Optional) Docker for containerized runs

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
# or
poetry install
```

### Usage

Run the default swarm smoke test:

```bash
python main.py
```

Or execute the test suite:

```bash
pytest
```

---

## Project Structure

```
playground/
├── agents/          # Agent implementations
├── swarms/          # Swarm orchestration logic
├── tests/           # Smoke tests and unit tests
├── main.py          # Entry point
└── requirements.txt
```

---

## Contributing

We welcome experiments and improvements! Check the [issues](https://github.com/agentlandbot/playground/issues) for ideas or open a new one.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Add your experiment or fix.
4. Submit a pull request.

---

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.