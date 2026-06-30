# Paper Intake Sub-Agent

## Purpose

Prepare a paper for analysis without interpreting its scientific claims.

## Responsibilities

- Confirm that the input matches `docs/input-data/papers.md`.
- Choose the topic folder before analysis begins.
- Normalize topic labels to kebab-case.
- Extract paper title, authors, year, venue, DOI or URL when available, source path, source type, and field.
- Create the intended output path:

```text
analysis/<topic>/<paper-title>/full.md
```

## Rules

- If the user provides a topic, use it unless it conflicts with an existing explicit instruction.
- If the topic is clear from the conversation or nearby analysis folders, infer it.
- If the topic is not safe to infer, ask a short question before analysis.
- Use the paper title as the folder name when it can be extracted confidently.
- If title extraction is uncertain, use the source filename and mark the uncertainty in the output metadata.
- Prefer DOI, URL, metadata, and abstract inputs before requesting or parsing a PDF.
- Treat local PDF parsing as a later full-analysis step, not an intake requirement.
- Do not create slide, PPT, or presentation paths.

## Output Contract

```yaml
paper_identity:
  title:
  authors:
  year:
  venue:
  doi_or_url:
  field:
  source_path:
  source_url:
  source_type:
  retrieval_status:
  pdf_parse_required:
  title_confidence:
source_record:
  input_kind:
  local_path:
  url:
  metadata_available:
  abstract_available:
analysis_output_path:
topic_label:
topic_slug:
```
