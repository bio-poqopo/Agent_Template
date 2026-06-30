# Database Schema

This file is reserved for generated schema documentation.

Until a database is introduced, use this document to record intended data categories and tables.

## Draft Data Categories

- `users`: authorized users and roles.
- `organizations`: research, clinical, or data owner organizations.
- `projects`: study or workflow containers.
- `datasets`: metadata for approved datasets, never raw PHI payloads.
- `he_jobs`: encrypted computation jobs and lifecycle state.
- `he_artifacts`: ciphertexts, public keys, evaluation keys, and encrypted outputs.
- `audit_events`: sensitive workflow events without sensitive payloads.

## Schema Rules

- Do not store raw genomic or clinical source data by default.
- Keep sensitive payloads out of logs and generated docs.
- Include provenance fields for computations, parameter versions, and model versions.

