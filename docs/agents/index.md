# Domain Agents

This directory defines durable responsibility contracts for agentic workflows.

Runtime sub-agent modules live under `harness/agents/`. The docs in this directory are the source of truth for what those modules are allowed to decide, which documents they must read, and when they should hand work to another module.

## Current Agent Workflows

- `paper-topic-discovery.md`: multi-agent paper analysis and research-topic discovery workflow.

## Relationship To Harness Modules

- `docs/agents/*.md` defines long-lived behavior and boundaries.
- `harness/agents/*/module.yaml` defines orchestration metadata.
- `harness/agents/*/AGENT.md` defines module-local operating instructions.

Do not put PPT, slide deck, or presentation behavior into the paper topic discovery workflow unless a separate product spec explicitly reintroduces it.

