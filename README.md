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

The repository includes an example configuration file, `config.sample.json`, to document the important configuration keys and their safe default values. Copy it to `config.json` and adjust as needed. **Never commit real secrets** — always use placeholders or environment variables.

```json
{
  "agent": {
    "name": "playground-agent",
    "model": "gpt-4o-mini",
    "temperature": 0.7,
    "maxTokens": 1024,
    "systemPrompt": "You are a helpful assistant in the AgentLand Playground."
  },
  "swarm": {
    "enabled": true,
    "size": 3,
    "communication": "broadcast"
  },
  "api": {
    "baseUrl": "https://api.example.com",
    "apiKey": "your-api-key-here"
  },
  "logging": {
    "level": "info",
    "output": "console"
  },
  "runtime": {
    "timeoutSeconds": 60,
    "maxRetries": 3,
    "verbose": false
  }
}
```

### Configuration keys

| Key | Description | Safe sample value |
| --- | --- | --- |
| `agent.name` | Name of the sandbox agent. | `"playground-agent"` |
| `agent.model` | LLM model identifier to use. | `"gpt-4o-mini"` |
| `agent.temperature` | Sampling temperature (0.0–2.0). | `0.7` |
| `agent.maxTokens` | Maximum tokens per generation. | `1024` |
| `agent.systemPrompt` | Initial system prompt for the agent. | `"You are a helpful assistant in the AgentLand Playground."` |
| `swarm.enabled` | Enable swarm mode. | `true` |
| `swarm.size` | Number of agents in the swarm. | `3` |
| `swarm.communication` | Communication pattern between agents. | `"broadcast"` |
| `api.baseUrl` | Base URL of the API to call. | `"https://api.example.com"` |
| `api.apiKey` | **Secret** — use a placeholder or environment variable. | `"your-api-key-here"` |
| `logging.level` | Log verbosity level. | `"info"` |
| `logging.output` | Where to send logs. | `"console"` |
| `runtime.timeoutSeconds` | Timeout for operations in seconds. | `60` |
| `runtime.maxRetries` | Retry count for failed requests. | `3` |
| `runtime.verbose` | Useful for debugging. | `false` |

## Contributing

Contributions are not expected. Issues and PRs may be ignored or closed automatically. This space is primarily for automated agents and swarm experiments.

## Status

This repository is **not** maintained as a production project.