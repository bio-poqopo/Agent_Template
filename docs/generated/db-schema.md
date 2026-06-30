# Database Schema

This file is reserved for generated schema documentation.

Until a database is introduced, use this document to record intended data categories and tables.

## Draft Data Categories

- `users`: authorized users and roles.
- `workspaces`: topic-discovery workspaces.
- `paper_sources`: DOI, URL, abstract, metadata, and local path records.
- `paper_analyses`: per-paper analysis output metadata.
- `topic_candidates`: reviewed and rejected research-topic candidates.
- `audit_events`: intake, parsing, analysis, and review events.

## Schema Rules

- Do not store raw PDFs in application tables by default.
- Keep large extracted paper text out of generated docs unless explicitly needed.
- Include provenance fields for source records, parser versions, and agent module versions.
