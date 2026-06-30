# Input Data Specs

This directory defines how source input data is recognized, validated, summarized, stored, and passed into downstream workflows.

Input data specs are not product specs. They should define the data contract for a source dataset before UI behavior, encrypted job behavior, or analysis behavior is designed around it.

Each spec should define:

- Accepted input shape.
- Required files and fields.
- Validation rules.
- Metadata extracted for the app.
- Data that must not be stored or logged.
- Transformation rules before downstream use.
- Out-of-scope formats or behaviors.

## Current Specs

- `10x_filtered_data/10x-filtered_data.md`: handling a `10x_filtered_data` directory containing a filtered 10x Genomics Gene x Cell RNA expression matrix and its PBMC3k reference fixture.
- `10x_filtered_data/preprocessing.md`: preprocessing contract for 10x filtered RNA expression matrices, using Scanpy's PBMC3k workflow as a reference pattern.
