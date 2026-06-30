# Architecture

## System Intent

This repository provides a multi-agent harness for scientific paper analysis and research-topic discovery. The architecture should make paper intake, abstract triage, full-paper analysis, evidence synthesis, topic scouting, and topic review explicit and auditable.

## Architectural Principles

- Keep source inputs and derived analysis notes separate.
- Prefer metadata and abstracts before expensive full-document parsing.
- Make agent responsibilities and handoffs explicit.
- Preserve evidence provenance for every generated topic.
- Keep presentation generation out of the paper topic discovery workflow.
- Prefer simple, inspectable module contracts over hidden orchestration logic.

## High-Level Components

1. Research Harness
   - Organizes paper intake, paper analysis, evidence synthesis, and topic discovery.
   - Stores derived research notes under `analysis/`.
   - Uses sub-agent module contracts under `harness/agents/`.
   - Reads workflow definitions from `harness/workflows/`.
   - Does not generate PPT, slide, or presentation outputs in the paper topic discovery workflow.

2. Paper Input Workspace
   - Accepts DOI, stable URLs, abstract text, metadata files, or local PDFs.
   - Stores local queue files and optional PDFs under `papers/`.
   - Treats PDF parsing as a lazy full-analysis step.

3. Analysis Workspace
   - Stores per-paper `full.md` outputs under `analysis/<topic>/<paper-title>/`.
   - Stores cross-paper topic proposals under `analysis/<topic>/topic-candidates.md`.
   - Keeps generated claims traceable to source papers and sections.

4. Documentation Layer
   - Uses `docs/agents/` for durable agent responsibility contracts.
   - Uses `docs/product-specs/` for product behavior.
   - Uses `docs/input-data/` for input contracts.
   - Uses `docs/reference-specs/` for external workflow references.

## Data Flow

```mermaid
flowchart LR
    A["User-provided DOI, URL, abstract, metadata, or PDF"] --> B["Paper intake"]
    B --> C["Abstract triage"]
    C --> D["Optional full-paper analysis"]
    D --> E["Evidence synthesis"]
    E --> F["Topic scouting"]
    F --> G["Topic review"]
    G --> H["analysis/<topic>/topic-candidates.md"]
    D --> I["analysis/<topic>/<paper-title>/full.md"]
```

## Data Model Categories

- Source records: URLs, DOIs, abstracts, metadata files, and local PDF paths.
- Paper identity: title, authors, year, venue, DOI or URL, and field.
- Analysis artifacts: per-paper `full.md` files and evidence tables.
- Topic artifacts: candidate topics, review decisions, risks, and next steps.
- Operational metadata: retrieval status, parsing status, parse limitations, and module handoffs.

## Deployment Stance

The default architecture supports local development and document-driven iteration:

- Local dev: Markdown specs, YAML module contracts, and local analysis outputs.
- Research mode: topic queues, per-paper notes, and reviewed topic candidates.
- Future runtime: an orchestrator may read `harness/registry.yaml` and workflow YAML files.

## Open Decisions

- Whether the first runtime orchestrator is a CLI, app service, or agent-runner integration.
- How DOI/URL metadata retrieval should be cached.
- Which PDF parser should be used for optional full-paper analysis.
- How topic-candidate scores should be stored when multiple reviewers are involved.
