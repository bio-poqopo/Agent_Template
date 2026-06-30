# Paper Input Contract

## Purpose

Define the accepted inputs for the paper topic discovery harness.

## Accepted Inputs

- DOI, PubMed, arXiv, bioRxiv, medRxiv, PMC, publisher, or repository URL.
- Abstract text pasted by the user.
- Markdown or text files containing paper metadata and abstract.
- Local PDF files placed under `papers/` when full-text or figure/table evidence is needed.
- Existing `analysis/<topic>/<paper-title>/full.md` files for follow-up questions.

## Preferred Input Order

Prefer low-cost inputs before parsing PDFs:

1. Existing `analysis/**/full.md` for questions about already analyzed papers.
2. DOI or stable paper URL for metadata lookup.
3. Abstract text or metadata file for triage.
4. Local PDF for accepted papers that need full-text evidence.

PDF parsing is optional and should be lazy. Do not parse a full PDF during intake when metadata and abstract are enough to decide whether the paper belongs in the topic set.

## User Input Formats

Users can provide paper candidates in three supported ways.

### Chat List

Use this when the user wants fast triage or topic scouting.

```text
topic: epigenomic lag
goal: find paper topic ideas around chromatin-transcription timing
papers:
- https://doi.org/...
- https://www.biorxiv.org/content/...
- PMID: ...
- arXiv: ...
```

The harness should treat this as metadata and abstract triage first. Do not require PDFs at this stage.

### Metadata Queue File

Use this for batch work. Place a Markdown file under `papers/`, for example `papers/epigenomic-lag-queue.md`.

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

### Paper 2
- title:
- url:
- doi:
- abstract:
- user_note:
```

Fields may be blank when the user does not know them. The intake agent should extract missing metadata when possible.

### Local PDF Request

Use this only when the user wants full-paper analysis or when triage has accepted the paper and evidence extraction needs the full text.

```text
topic: epigenomic lag
full_analysis: true
pdfs:
- papers/example-paper.pdf
```

PDF input should still record source URL or DOI when available.

## Required Metadata

Extract when available:

- Title.
- Authors.
- Year.
- Venue or journal.
- DOI or URL.
- Field or domain.
- Source path.
- Source URL.
- Source type: `analysis_full_md`, `doi_or_url`, `abstract_text`, `metadata_file`, or `pdf`.
- Topic label.
- Title extraction confidence.

## Validation Rules

- Confirm the input exists before analysis.
- For URL inputs, record the URL and retrieval status.
- Confirm the topic before writing analysis output.
- Mark missing metadata explicitly.
- Use metadata and abstract before full PDF parsing when possible.
- If a PDF cannot be parsed reliably, state the parsing limitation in `full.md`.
- Do not treat filenames as paper titles unless title extraction fails.

## PDF Parsing Policy

- Parse PDFs only after abstract triage decides full analysis is needed, or when the user explicitly requests full-paper analysis.
- Prefer section-targeted extraction over full-document extraction when the task only needs title, abstract, methods, results, figures, or references.
- Cache extracted text or derived notes under `analysis/`; do not repeatedly parse the same PDF if a current `full.md` already exists.
- Record parse limitations, missing sections, OCR failures, or inaccessible figure/table text in the analysis output.
- Do not require a local PDF when a stable URL plus abstract is enough for topic triage.

## Storage Rules

- Raw PDFs should remain in `papers/` and are ignored by default.
- Derived notes may be written under `analysis/`.
- Do not commit copyrighted PDFs by default.
- Do not store unrelated sensitive source data in this workflow.

## Output Mapping

```text
doi_or_url | abstract_text | metadata_file
  -> abstract triage
  -> optional PDF parse for accepted papers
  -> analysis/<topic>/<paper-title>/full.md
  -> analysis/<topic>/topic-candidates.md
```

## Out Of Scope

- PPT, slide, or presentation assets.
- Clinical interpretation.
- Unrelated sensitive-data ingestion.
