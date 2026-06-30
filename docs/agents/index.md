# Domain Agents

This directory defines specialized domain-agent responsibilities.

Domain agent docs are routing and responsibility contracts. They should explain which source-of-truth docs an agent reads, what decisions it owns, what outputs it should produce, and what it must hand off to another spec or agent.

They should not duplicate full input-data, preprocessing, encryption, security, or product specs.

## Current Agents

- `rna-expression-analysis.md`: domain agent for RNA expression matrix interpretation, Scanpy-style preprocessing decisions, and HE-ready derived artifact selection.
