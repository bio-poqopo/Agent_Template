# New User Onboarding

## Summary

New users should understand how to provide paper candidates, how the harness triages them, and where generated analyses are stored.

## Target Users

- Researchers.
- Students.
- Research engineers.
- Lab or project coordinators.

## User Goals

- Create a topic-discovery workspace.
- Provide DOI, URL, abstract, metadata, or optional PDF inputs.
- Understand when PDF parsing is required.
- Find generated per-paper analyses and topic candidates.

## Core Flow

1. User creates or selects a topic workspace.
2. User provides a DOI/URL list, abstract text, metadata queue, or local PDF path.
3. System explains that DOI/URL/abstract triage is preferred before PDF parsing.
4. User confirms or edits the topic label.
5. System runs intake and abstract triage.
6. System performs full-paper analysis only for accepted papers or explicit requests.
7. System writes `full.md` and `topic-candidates.md` outputs.

## Acceptance Criteria

- Users can complete onboarding with DOI or URL inputs only.
- The workflow clearly explains when a PDF is optional versus required.
- The user sees where local inputs and generated outputs are stored.
- The onboarding flow does not request raw PDFs before triage.
- Source metadata is recorded for the sample run.

## Risks

- Users may upload PDFs when links or abstracts are enough.
- Users may treat generated topic candidates as final research claims.
- Users may provide sources that cannot be retrieved or parsed.

## Out Of Scope

- Presentation generation.
- Full literature search automation.
- Publication-readiness review.
