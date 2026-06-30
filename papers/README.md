# Paper Inputs

Place local paper PDFs, abstracts, or metadata files here when the paper topic discovery harness needs local files.

Prefer DOI, stable paper URL, or abstract text for intake and triage. Use local PDFs only when full-text or figure/table evidence is needed.

Do not commit raw PDFs by default. Many papers are copyrighted, and the harness should work from local or linked inputs without assuming redistribution rights.

Accepted input contracts are defined in `docs/input-data/papers.md`.

## Queue File Example

For batch topic discovery, create a Markdown queue like:

```markdown
# Paper Queue: epigenomic lag

goal: Find topic ideas around chromatin-transcription timing.
domain_focus: epigenomics, single-cell multi-omics

## Papers

### Paper 1
- title:
- url:
- doi:
- abstract:
- user_note:
```

For quick triage, pasting DOI/URL lists in chat is enough. Local PDFs are for full analysis after triage.
