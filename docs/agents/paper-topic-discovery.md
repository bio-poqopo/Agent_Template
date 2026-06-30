# Paper Topic Discovery Agents

## Purpose

The paper topic discovery agent group analyzes scientific papers and produces traceable candidate research topics.

This workflow is designed for research exploration. It does not make domain claims beyond source evidence, does not ingest unrelated sensitive source data, and does not create presentation artifacts.

## Required Reading

Open only the relevant documents for the task.

Always read:

- `docs/product-specs/paper-topic-discovery.md`
- `docs/input-data/papers.md`
- `harness/workflows/paper-topic-discovery.md`

Read when comparing the external reference:

- `docs/reference-specs/bioproject01-epigenomics.md`

Read when a topic requires source-handling or copyright judgment:

- `docs/SECURITY.md`

## Sub-Agent Modules

The workflow is implemented as modules under `harness/agents/`:

- `paper-intake`
- `abstract-triage`
- `full-paper-analysis`
- `methods-analysis`
- `evidence-synthesis`
- `topic-scout`
- `topic-reviewer`
- `question-answering`

## Decisions Owned

These agents may decide:

- Which topic folder should contain a paper analysis.
- Whether an abstract is enough or full analysis is required.
- Whether a paper needs optional computational method analysis.
- Which claims are supported by which datasets, figures, tables, metrics, or baselines.
- Which limitations become plausible research-topic candidates.
- Whether a candidate topic should be accepted, revised, or rejected for this research harness.

## Decisions Not Owned

These agents must not make final decisions about:

- Domain validity beyond the cited evidence.
- Compliance status.
- Sensitive-data use outside the paper workflow.
- Production deployment isolation.
- Presentation design or slide generation.

Route those decisions to the relevant source-of-truth docs:

- Security and privacy: `docs/SECURITY.md`
- Architecture: `ARCHITECTURE.md`
- Product behavior: `docs/product-specs/`

## Default Workflow

1. Use `paper-intake` to validate inputs and prepare paths.
2. Use `abstract-triage` to summarize and decide whether full analysis is needed.
3. Use `full-paper-analysis` to create `analysis/<topic>/<paper-title>/full.md`.
4. Use `methods-analysis` only for computational-method papers.
5. Use `evidence-synthesis` to preserve datasets, metrics, figures, baselines, and missing evidence.
6. Use `topic-scout` to produce candidate topics.
7. Use `topic-reviewer` to accept, revise, or reject candidates.
8. Use `question-answering` for later questions against existing `full.md` files.

## Required Outputs

Per analyzed paper:

```text
analysis/<topic>/<paper-title>/full.md
```

Per topic group:

```text
analysis/<topic>/topic-candidates.md
```

## Explicit Exclusions

- PPT generation.
- Static slide decks.
- Presentation design systems.
- Automatic slide image extraction.
- Any workflow that turns a paper analysis into a talk without a separate explicit spec.

## Update Rules

If a repeated paper-analysis behavior appears, update the most specific owning document:

- Input shape changes: `docs/input-data/papers.md`
- Agent responsibility changes: this file
- Product behavior changes: `docs/product-specs/paper-topic-discovery.md`
- External-reference changes: `docs/reference-specs/bioproject01-epigenomics.md`
- Runtime module routing changes: `harness/workflows/paper-topic-discovery.md`
