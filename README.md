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

To run experiments with a local configuration, copy `config.sample.json` to `config.json` and adjust the values. The sample below is intentionally safe and contains no secrets; any real credentials should be supplied through environment variables instead.

    {
      "project": "agentland-playground",
     