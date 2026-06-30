# BioProject01 Epigenomics Reference

## External Reference

- Repository: `https://github.com/biospin/BioProject01/tree/epigenomics`
- Branch: `epigenomics`
- Local inspection path used during setup: `/tmp/BioProject01_epigenomics_codex`

## What The Reference Is Used For

The reference demonstrates a paper-analysis workflow organized around:

- Topic-first analysis paths.
- Per-paper `full.md` outputs.
- Section-specific analysis responsibilities.
- Question answering from existing analysis files.
- Conversion of limitations into next-paper ideas.

## Adopted Locally

- Topic folder convention: `analysis/<topic>/<paper-title>/`.
- Per-paper `full.md` as the durable analysis artifact.
- Abstract triage before full analysis.
- Sectioned full-paper analysis:
  - Background.
  - Overview.
  - Optional computational Methods.
  - Figures and Tables.
  - Results.
  - Limitations.
  - Final Takeaways.
- Existing-analysis-first question answering.
- Explicit separation between author claims, evidence, analyst interpretation, and missing evidence.

## Not Adopted

- `full-slides`.
- PPT or slide deck generation.
- Presentation design references.
- Figure extraction for slide reuse.
- Browser-previewable presentation outputs.

## Local Adaptation

This repository uses a multi-agent harness module structure:

```text
harness/agents/<agent-name>/module.yaml
harness/agents/<agent-name>/AGENT.md
```

The reference repository's local skills are adapted into sub-agent module contracts rather than copied as a standalone skill tree.

## Stability Notes

The reference was used as a design pattern, not a vendored dependency. If the external repository changes, update this reference only when the local harness should intentionally adopt the new behavior.

