# AgentLand Playground

> ⚠️ **This is a sandbox repository.** It is used for testing and experimentation with AgentLand Swarm. Content here may be incomplete, temporary, or intentionally broken.

## Purpose

This repository is a playground for:

- Swarm behavior experiments
- Smoke tests
- Automated PR/agent workflows
- General chaos

## Usage

There is no stable API or feature set. Each directory or branch may contain its own experimental code. If a subdirectory has its own `README.md`, refer to that for details.

## Configuration

A sample configuration file is provided at `config.sample.json`. Copy it to `config.json` and adjust the values for your local environment.

```json
{
  "name": "playground-example",
  "description": "Example configuration for AgentLand Playground",
  "log_level": "info",
  "timeout_seconds": 30,
  "agents": {
    "max_concurrent": 5,
    "default_model": "gpt-4o-mini",
    "temperature": 0.2,
    "memory_enabled": true
  },
  "swarm": {
    "strategy": "round_robin",
    "max_iterations": 10,
    "task_retries": 3
  },
  "tools": {
    "enabled": ["web_search", "code_interpreter"],
    "allowlist_only": false
  },
  "features": {
    "experimental": true,
    "telemetry": false,
    "sandbox_mode": true
  }
}
```

### Configuration keys

| Key | Description | Safe sample value |
| --- | --- | --- |
| `name` | Instance name used in logs and metrics | `"playground-example"` |
| `description` | Human-readable description of the setup | `"Example configuration for AgentLand Playground"` |
| `log_level` | Log verbosity: `debug`, `info`, `warn`, or `error` | `"info"` |
| `timeout_seconds` | Default timeout for operations | `30` |
| `agents.max_concurrent` | Maximum number of simultaneously active agents | `5` |
| `agents.default_model` | Default model used by agents | `"gpt-4o-mini"` |
| `agents.temperature` | Sampling temperature (0.0–1.0) | `0.2` |
| `agents.memory_enabled` | Whether agent memory/context persistence is enabled | `true` |
| `swarm.strategy` | Swarm orchestration strategy (`round_robin`, `priority`, `dynamic`) | `"round_robin"` |
| `swarm.max_iterations` | Maximum total iterations per swarm task | `10` |
| `swarm.task_retries` | Number of retries for failed tasks | `3` |
| `tools.enabled` | List of tool identifiers used by agents | `["web_search", "code_interpreter"]` |
| `tools.allowlist_only` | Restrict tools to the enabled list | `false` |
| `features.experimental` | Enable experimental features | `true` |
| `features.telemetry` | Send usage telemetry | `false` |
| `features.sandbox_mode` | Isolate execution from the host system | `true` |

> **No secrets** should ever be placed in `config.sample.json` or committed to the repository. Use environment variables, a local secret store, or a separate untracked file for API keys and tokens.

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.