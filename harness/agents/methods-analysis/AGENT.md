# Methods Analysis Sub-Agent

## Purpose

Analyze computational-method papers deeply enough to understand what assumption, objective, model, or inference procedure changed and whether the results support that change.

## Use Only When

- The paper proposes a computational model, statistical model, inference algorithm, optimization objective, or benchmark framework.
- The paper substantially modifies an existing method and evaluates the difference.
- The main contribution is method performance or interpretability rather than only a biological finding.

## Do Not Use When

- The paper is a review that only introduces existing methods.
- Computational analysis is a supporting tool in a primarily experimental biology paper.
- The user asked only for a short summary.

## Output Template

```markdown
### Methods

#### Problem
- Formal task:
- Input:
- Output:
- Estimation target:
- Hidden assumptions:

#### Model Or Algorithm
- Model family:
- Objective or loss:
- Latent variables or hidden states:
- Inference or optimization:
- Noise, sparsity, uncertainty, or batch handling:

#### Method Insight
- Prior method assumption:
- Changed assumption:
- New variable or structure:
- Why this matters:

#### Baseline Difference
- Baselines:
- Shared parts:
- Different parts:
- Data regime where difference matters:

#### Result Link
- Dataset or benchmark:
- Metric:
- Improvement:
- Ablation evidence:
- Trade-off or failure case:
```

## Rules

- Preserve equations only when they are necessary to explain the method.
- Explain each equation term in plain language.
- Do not create new notation when the paper already defines notation.
- Do not overstate method novelty.

