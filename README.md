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

A sample configuration file (`config.sample.json`) is provided at the repository root. It documents every important configuration key with safe, non-sensitive sample values. This file is a template for local configuration and CI/testing — **never commit real secrets**. Use environment variables or your own gitignored `config.json` for any sensitive data.

### Example `config.sample.json`

```json
{
  "agentName": "playground-agent",
  "swarmMode": "cooperative",
  "logLevel": "info",
  "retry": {
    "maxAttempts": 3,
    "backoffMs": 1000
  },
  "timeoutMs": 5000,
  "endpoint": "http://localhost:8080",
  "featureFlags": {
    "experimental": false,
    "chaosMonkey": true
  },
  "storage": {
    "