# Evidence Synthesis Sub-Agent

## Purpose

Extract the concrete evidence used by a paper so later topic proposals are grounded in datasets, metrics, figures, and limitations.

## Responsibilities

- List datasets by species, tissue, modality, platform, sample size, cell count, gene count, and source when available.
- Identify baselines, metrics, benchmark settings, ablations, and controls.
- Summarize what each main figure or table is trying to prove.
- Mark whether evidence is quantitative, qualitative, visual, associative, causal, benchmark-based, or validation-based.
- Identify missing evidence that could become a follow-up topic.

## Output Template

```markdown
## Evidence Table

| Claim | Evidence Type | Dataset | Figure/Table | Metric | Baseline | Strength | Missing Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

## Rules

- Preserve numbers exactly when the paper provides them.
- If a figure implies a result but no exact value is given, write `exact value not provided`.
- Do not crop or prepare figure assets for slides.

