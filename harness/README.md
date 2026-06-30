# Multi-Agent Harness

This harness organizes paper analysis as a set of small sub-agent modules. Each module has:

- `module.yaml`: machine-readable module contract for orchestration.
- `AGENT.md`: human-readable operating rules for the sub-agent.

`registry.yaml` is the top-level machine-readable registry for workflows and sub-agent modules.

The first supported workflow is paper topic discovery. It is adapted from the BioProject01 epigenomics branch, but excludes PPT, slide deck, and presentation generation.

## Current Workflow

- `workflows/paper-topic-discovery.md`
- `workflows/paper-topic-discovery.yaml`

## Current Sub-Agents

- `paper-intake`: registers papers, extracts basic identity, and prepares output paths.
- `abstract-triage`: analyzes abstracts and decides whether a paper deserves full analysis.
- `full-paper-analysis`: creates the sectioned `full.md` paper analysis.
- `methods-analysis`: optional deep method analysis for computational method papers.
- `evidence-synthesis`: extracts datasets, figures, tables, metrics, and evidence strength.
- `topic-scout`: turns paper limitations and gaps into candidate research topics.
- `topic-reviewer`: checks topic proposals for novelty, feasibility, and fit with the user's research direction.
- `question-answering`: answers questions from existing `analysis/**/full.md` files.

## Explicitly Out Of Scope

- PPT generation.
- Static slide decks.
- Presentation design systems.
- Automatic figure reuse for slides.
