# AGENTS.md

## Purpose

This file is a map, not the source of truth.

Use it to find the smallest relevant set of repository instructions for the task. Do not treat this file as a complete operating manual, and do not add long-lived domain rules here unless they help agents navigate the documentation.

## Source Of Truth

The structured `docs/` directory is the repository knowledge base and record system.

Prefer the most specific document available:

- Domain agent responsibilities: `docs/agents/`
- Multi-agent harness registry and runtime module contracts: `harness/`
- Product behavior: `docs/product-specs/`
- Input data contracts and handling rules: `docs/input-data/`
- External analysis and preprocessing references: `docs/reference-specs/`
- Architecture and technical decisions: `ARCHITECTURE.md`, `docs/design-docs/`
- Security, privacy, and compliance posture: `docs/SECURITY.md`
- Reliability, observability, and failure behavior: `docs/RELIABILITY.md`
- Planning and execution history: `docs/PLANS.md`, `docs/exec-plans/`
- Quality rubric: `docs/QUALITY_SCORE.md`
- Product judgment: `docs/PRODUCT_SENSE.md`
- Generated technical references: `docs/generated/`
- External/tool references for LLMs: `docs/references/`

## Repository Shape

```text
AGENTS.md
ARCHITECTURE.md
analysis/
docs/
  agents/
  design-docs/
  exec-plans/
  generated/
  input-data/
  product-specs/
  reference-specs/
  references/
  PLANS.md
  PRODUCT_SENSE.md
  QUALITY_SCORE.md
  RELIABILITY.md
  SECURITY.md
harness/
  agents/
  workflows/
  registry.yaml
papers/
```

## How Agents Should Use This Map

1. Identify the task type.
2. Open only the relevant source-of-truth docs.
3. For multi-agent work, read `docs/agents/` first, then the matching `harness/registry.yaml`, workflow, and sub-agent module files.
4. Follow existing project code patterns before introducing new ones.
5. Update the specific doc or harness module that owns any changed rule, decision, or convention.
6. When user requests reveal repeated work or a more efficient route, record that learning in the relevant `docs/` file.
7. Keep this file short.

## Self-Improvement Loop

If a pattern repeats across user requests, or if a better workflow is discovered while solving a task, update the relevant source-of-truth document in `docs/` so future agents can reuse the learning. Do not expand `AGENTS.md` with detailed procedures; keep this file as the map.

## Domain Reminder

Think like a senior developer: the best change is often the one that solves the problem with the least necessary code churn.
