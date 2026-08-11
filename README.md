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

An example configuration is available in [`config.sample.json`](config.sample.json). Copy this file to `config.json` and adjust the values for your environment.

> ⚠️ **No secrets in `config.sample.json`.** Always use environment variables or a secret manager for real credentials. The sample file contains only safe, non-secret placeholder values.

### Key Reference

The following table documents every important config key, its purpose, and the safe sample value used in `config.sample.json`.

| Key | Description | Sample Value |
| --- | --- | --- |
| `name` | Name of the running service. | `"AgentLand Playground"` |
| `version` | Application version. | `"0.1.0"` |
| `environment` | Runtime environment. | `"development"` |
| `log_level` | Logging verbosity (`debug`, `info`, `warn`, `error`). | `"info"` |
| `agent.default_model` | Default model used by agents. | `"gpt-4o-mini"` |
| `agent.temperature` | Sampling temperature for model responses. | `0.7` |
| `agent.max_tokens` | Maximum token count per response. | `1024` |
| `agent.timeout_seconds` | Agent execution timeout in seconds. | `60` |
| `swarm.max_agents` | Maximum number of concurrent agents in a swarm. | `10` |
| `swarm.coordination_strategy` | Strategy used to coordinate agents (`round_robin`, `priority`, `parallel`). | `"round_robin"` |
| `swarm.task_queue_size` | Maximum number of pending tasks in the queue. | `100` |
| `security.allow_external_network` | Whether agents may access external network resources. | `false` |
| `security.sandbox_mode` | Enables sandboxing for untrusted agent code. | `true` |
| `storage.type` | Storage backend (`local`, `s3`, `memory`). | `"local"` |
| `storage.path` | Filesystem path used when storage type is `local`. | `"./data"` |
| `api.host` | Host address for the HTTP API. | `"0.0.0.0"` |
| `api.port` | Port for the HTTP API. | `8080` |
| `integrations.telemetry_enabled` | Enable/disable telemetry collection. | `false` |
| `integrations.crash_reporting` | Enable/disable crash reporting. | `false` |

### Sample `config.sample.json`

```json
{
  "name": "AgentLand Playground",
  "version": "0.1.0",
  "environment": "development",
  "log_level": "info",

  "agent": {
    "default_model": "gpt-4o-mini",
    "temperature": 0.7,
    "max_tokens": 1024,
    "timeout_seconds": 60
  },

  "swarm": {
    "max_agents": 10,
    "coordination_strategy": "round_robin",
    "task_queue_size": 100
  },

  "security": {
    "allow_external_network": false,
    "sandbox_mode": true
  },

  "storage": {
    "