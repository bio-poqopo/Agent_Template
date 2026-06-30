# Input Data Specs

This directory defines how source input data is recognized, validated, summarized, stored, and passed into downstream workflows.

Input data specs are not product specs. They define the data contract for source material before UI behavior, workflow behavior, or analysis behavior is designed around it.

Each spec should define:

- Accepted input shape.
- Required files and fields.
- Validation rules.
- Metadata extracted for the app or harness.
- Data that must not be stored or logged.
- Transformation rules before downstream use.
- Out-of-scope formats or behaviors.

## Current Specs

- `papers.md`: local scientific paper inputs for the paper topic discovery harness.
