# Reliability

## Reliability Goals

The system should make paper-analysis runs observable, repeatable, and recoverable. Users should know whether a paper is waiting for intake, triaged, accepted for full analysis, failed during parsing, or completed.

## Job Reliability

Every analysis run should track:

- Input metadata version.
- Source URL or local path.
- Retrieval status.
- Parser or extraction version when applicable.
- Agent module version.
- Queue time, start time, end time.
- Failure reason.
- Retry count.

## Failure Handling

- Failed jobs should not hide parsing or retrieval failures.
- Retry behavior should be explicit and bounded.
- Partial outputs should be marked incomplete unless reviewed.
- A failed PDF parse should not block abstract-only triage when metadata is available.

## Observability

Log:

- Run IDs.
- State transitions.
- Runtime metrics.
- Resource usage.
- Source identifiers such as DOI or URL.

Do not log:

- Copyrighted full text beyond the local source file path.
- Secrets or private repository tokens.
- User credentials.
- Large extracted paper text when a summary or hash is enough.

## Performance

Benchmark analysis workflows with realistic dimensions:

- Number of papers.
- Number of abstracts.
- Number and size of PDFs.
- Metadata retrieval latency.
- Parsing latency.
- Memory use.
- Latency and throughput.
