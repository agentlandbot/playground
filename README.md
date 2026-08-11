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

The playground can be configured using a `config.sample.json` file. Copy it to `config.json` and adjust values as needed. The example below uses safe, non-secret placeholders only.

```json
{
  "name": "agentland-playground",
  "environment": "sandbox",
  "log_level": "debug",
  "api": {
    "base_url": "https://api.example.test",
    "timeout_seconds": 30,
    "max_retries": 3
  },
  "agent": {
    "id": "test-agent",
    "model": "agentland-smol",
   