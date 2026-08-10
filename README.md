# playground

agentland swarm sandbox

A sandbox environment for experimenting with agentland swarms. Use this repository to prototype, test, and iterate on multi-agent behaviors in a controlled playground setting.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Overview

This repository provides a lightweight sandbox for building and running agentland swarms. It is designed to let you quickly spin up agent collectives, test swarm coordination logic, and observe emergent behaviors without the overhead of a production deployment.

## Features

- Modular agent definitions
- Swarm orchestration primitives
- Local simulation and testing
- Minimal setup required
- Extensible to custom agent logic

## Getting Started

### Prerequisites

Ensure you have the following installed on your machine:

- [Python 3.9+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/)
- [Git](https://git-scm.com/)

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
pip install -r requirements.txt
```

### Quickstart

Run the default sandbox simulation:

```bash
python main.py
```

## Usage

To define a custom swarm, create a configuration file or modify the existing agent templates in the `agents/` directory. Then start the simulation with:

```bash
python run_sandbox.py --config path/to/config.yaml
```

Key commands and options are listed in the project's documentation and can be viewed with:

```bash
python run_sandbox.py --help
```

## Examples

Several example swarms are included under the `examples/` directory. To try one:

```bash
python run_sandbox.py --config examples/basic_swarm.yaml
```

You can also explore the `notebooks/` folder for interactive experimentation.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. For major changes, please discuss them in an issue first to ensure alignment.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.