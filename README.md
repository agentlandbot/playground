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

A sample configuration file is provided at `config.sample.json`. Copy it to `config.json` and adjust values for your environment. The sample contains only safe, non-secret defaults. Do not commit real secrets.

### config.sample.json

```json
{
  "name": "agentland-playground",
  "environment": "development",
  "logLevel": "debug",
  "http": {
    "host": "0.0.0.0",
    "port": 3000
  },
  "agent": {
    "maxConcurrent": 2,
    "timeoutMs": 30000,
    "retryAttempts": 3
  },
  "swarm": {
    "enabled": true,
    "broadcastChannel": "playground",
    "syncIntervalMs": 5000
  },
  "storage": {
    "type": "memory",
    "memory": {
      "maxItems": 1000
    }
  },
  "telemetry": {
    "enabled": false,
    "endpoint": "http://localhost:4318"
  },
  "auth": {
    "enabled": false,
    "jwtSecret": "",
    "tokenTtlMinutes": 60
  }
}
```

### Key Reference

- `name`: Human-readable instance name.
- `environment`: Runtime environment (`development`, `test`, `production`).
- `logLevel`: Log verbosity (`debug`, `info`, `warn`, `error`).
- `http.host`: Bind address. Use `127.0.0.1` for local-only.
- `http.port`: Listen port.
- `agent.maxConcurrent`: Maximum number of simultaneous agents.
- `agent.timeoutMs`: Per-agent operation timeout in milliseconds.
- `agent.retryAttempts`: Number of retries before a task is considered failed.
- `swarm.enabled`: Enable or disable swarm coordination.
- `swarm.broadcast