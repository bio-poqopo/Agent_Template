# Workflow: Paper Topic Discovery

## Objective

Analyze a set of scientific papers and convert them into defensible candidate research topics. The workflow should preserve what each paper actually claims, separate evidence from speculation, and make follow-up ideas traceable to paper limitations or open gaps.

## Input

- DOI, stable paper URL, abstract text, metadata file, or local paper PDF.
- Optional user-provided topic label.
- Optional domain focus, such as epigenomics, multi-omics, computational biology, or another user-specified research area.

Prefer DOI, URL, metadata, or abstract input for intake and triage. Use local PDF parsing only when full-paper evidence is needed or explicitly requested.

## Output

```text
analysis/<topic>/<paper-title>/full.md
analysis/<topic>/topic-candidates.md
```

`full.md` is per-paper evidence. `topic-candidates.md` is cross-paper synthesis.

## Routing

1. `paper-intake`
   - Validate input contract.
   - Decide topic folder.
   - Extract title, authors, year, venue, field, and source path.
   - Record whether the source is URL, DOI, abstract text, metadata file, or PDF.

2. `abstract-triage`
   - Summarize the abstract.
   - Identify problem, gap, method, results, and claimed contribution.
   - Decide whether the paper needs full analysis.

3. `full-paper-analysis`
   - Write Background, Overview, Figures/Tables, Results, Limitations, and Final Takeaways.
   - Parse PDF lazily only if URL, metadata, and abstract are insufficient.
   - Call `methods-analysis` only for computational method papers.
   - Call `evidence-synthesis` for datasets, metrics, figures, tables, and evidence claims.

4. `topic-scout`
   - Convert limitations, weak links, missing evidence, and future work into candidate topics.
   - Group related ideas across papers.

5. `topic-reviewer`
   - Score topics for evidence base, novelty, feasibility, data availability, user-goal fit, and risk.
   - Reject topics that are only paper summaries or presentation outlines.

6. `question-answering`
   - Use existing `analysis/**/full.md` as the first source for later questions.

## Topic Candidate Format

Each candidate topic should use this structure:

```markdown
## Candidate: <topic title>

- Source papers:
- Core gap:
- Why now:
- Proposed research question:
- Candidate method or experiment:
- Required data:
- User-goal fit:
- Evidence supporting the idea:
- Evidence still missing:
- Feasibility:
- Main risk:
- Next step:
```

## Excluded Routing

Do not route any normal paper analysis to slide, PPT, deck, or presentation generation.
