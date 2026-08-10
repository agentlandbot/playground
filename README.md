# agentland playground

This repository is a sandbox for experimenting with AgentLand's agent orchestration and swarm-based workflows. It is intended for lightweight smoke tests, prototype scripts, and configuration checks before changes are promoted to production repositories.

## Purpose

- Validate swarm behavior in a controlled, disposable environment
- Run quick smoke tests against agentland infrastructure
- Serve as a reference for issue-driven fixes and automated pull requests
- Provide a safe space for maintainer and bot experiments

## Getting Started

Clone the repository:

```bash
git clone https://github.com/agentlandbot/playground.git
cd playground
```

Install dependencies if any are defined in this sandbox:

```bash
make install
```

Run the basic swarm smoke test:

```bash
make smoke
```

## Project Structure

```
playground/
├── README.md
├── Makefile
└── (other sandbox files, scripts, and tests)
```

## Workflow

1. Open a branch for a fix or test.
2. Commit minimal changes that reproduce or resolve an issue.
3. Push and open a pull request.
4. Let automated bots and maintainers run smoke checks.
5. Merge after verification.

## Contributing

This is a low-stakes playground. Feel free to open issues and pull requests for experiments, smoke tests, or documentation improvements. Keep changes simple and focused.

## License

See the repository license file for details.