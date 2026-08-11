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

The root configuration file is `config.sample.json`. This file documents the important configuration keys used by the playground. Copy it to `config.json` and adjust values as needed for your experiments. **Do not commit real secrets.**

Example `config.sample.json`:

```json
{
  "name": "agentland-playground",
  "environment": "sandbox",
  "logLevel": "info",
  "timeoutSeconds": 30,
  "agents": {
    "maxInstances": 3,
    "defaultRole": "explorer",
    "allowedRoles": ["explorer", "builder", "tester"]
  },
  "swarm": {
    "enabled": true,
    "coordinationMode": "dynamic",
    "heartbeatIntervalSeconds": 10
  },
  "features": {
    "experimental": true,
    "telemetry": false,
    "retryFailedTasks": true
  },
  "storage": {
    "type": "local",
    "path": "./data"
  }
}
```

### Config key reference

| Key | Description | Safe sample value |
| --- | --- | --- |
| `name` | The name of this playground instance. | `"agentland-playground"` |
| `environment` | Deployment environment. Use `"sandbox"` for testing. | `"sandbox"` |
| `logLevel` | Minimum log level to output. Options: `debug`, `info`, `warn`, `error`. | `"info"` |
| `timeoutSeconds` | Default timeout for agent operations, in seconds. | `30` |
| `agents.maxInstances` | Maximum number of concurrent agent instances. | `3` |
| `agents.defaultRole` | Role assigned to agents when none is specified. | `"explorer"` |
| `agents.allowedRoles` | List of roles agents are permitted to use. | `["explorer", "builder", "tester"]` |
| `swarm.enabled` | Master switch for swarm behavior. | `true` |
| `swarm.coordinationMode` | How agents coordinate. Use `"dynamic"` for autonomous experiments. | `"dynamic"` |
| `swarm.heartbeatIntervalSeconds` | Seconds between swarm heartbeat messages. | `10` |
| `features.experimental` | Enables experimental features that may be unstable. | `true` |
| `features.telemetry` | Toggles sending telemetry data. Keep `false` in sandbox. | `false` |
| `features.retryFailedTasks` | Whether to retry tasks that fail due to transient errors. | `true` |
| `storage.type` | Storage backend. Use `"local"` for file-based storage. | `"local"` |
| `storage.path` | Directory for local storage artifacts. | `"./data"` |

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.