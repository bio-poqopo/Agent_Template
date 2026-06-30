# Quality Score

Use this rubric to evaluate major changes.

| Dimension | 1 | 3 | 5 |
| --- | --- | --- | --- |
| Source handling | Paper inputs and rights are unclear. | Input boundaries are documented. | Raw source retention is minimized and auditable. |
| Evidence quality | Claims are unsupported. | Claims cite papers or sections. | Claims, limits, datasets, and metrics are traceable. |
| Topic usefulness | Topics are vague summaries. | Topics include a research question. | Topics include evidence gap, feasibility, risk, and next step. |
| Reliability | Failure behavior is unknown. | Main failures are handled. | Failures are observable, recoverable, and documented. |
| Usability | Workflow is confusing. | Primary flow is usable. | Expert users can complete work confidently and efficiently. |
| Maintainability | Changes are hard to reason about. | Code/docs follow local patterns. | Decisions, tradeoffs, and tests are easy to audit. |

## Release Gate

For any major harness change, no dimension should score below 3 without an explicit documented exception.
