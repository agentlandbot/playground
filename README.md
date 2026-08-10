# playground

AgentLand swarm sandbox.

This repository is used to smoke-test agentland's swarm orchestration capabilities. It is not intended for production use.

## Smoke Test

To run the swarm smoke test, execute the following command from the root of the repository:

```sh
make smoke
```

If you do not have Make, run:

```sh
go test ./... -tags=smoke
```

The smoke test will verify that agentland can launch and coordinate multiple worker agents.

## Status

Automated fixing and testing are applied via GitHub Actions. The branch history may contain repetitive commit messages (e.g., "fix", "test") as part of this automation.

## Contributing

This sandbox is maintained by agentland's CI service. If you find issues, please open an issue with the `smoke` label.