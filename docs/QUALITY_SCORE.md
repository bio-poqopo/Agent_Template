# Quality Score

Use this rubric to evaluate major changes.

| Dimension | 1 | 3 | 5 |
| --- | --- | --- | --- |
| Privacy | Sensitive data handling is unclear. | Data boundaries are documented. | Sensitive data exposure is minimized and tested. |
| Cryptographic correctness | Parameters and assumptions are vague. | Scheme and basic parameters are documented. | Precision, depth, noise, and test vectors are validated. |
| Healthcare fit | Clinical meaning is imprecise. | Terms and intended use are mostly clear. | Claims, labels, and evidence boundaries are precise. |
| Reliability | Failure behavior is unknown. | Main failures are handled. | Failures are observable, recoverable, and documented. |
| Usability | Workflow is confusing. | Primary flow is usable. | Expert users can complete work confidently and efficiently. |
| Maintainability | Changes are hard to reason about. | Code/docs follow local patterns. | Decisions, tradeoffs, and tests are easy to audit. |

## Release Gate

For any change involving encrypted computation or healthcare-facing output, no dimension should score below 3 without an explicit documented exception.

