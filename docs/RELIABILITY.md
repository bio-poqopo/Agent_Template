# Reliability

## Reliability Goals

The system should make encrypted computation jobs observable, repeatable, and recoverable. Users should know whether a job is waiting, running, failed, or completed, and they should understand whether failure affected data confidentiality.

## Job Reliability

Every HE job should track:

- Input metadata version.
- Encoding version.
- HE parameter version.
- Program or model version.
- Key artifact references.
- Queue time, start time, end time.
- Failure reason.
- Retry count.

## Failure Handling

- Failed jobs should not leak sensitive payloads through errors.
- Retry behavior should be explicit and bounded.
- Partial outputs should be marked unusable unless validated.
- Decryption failures should be handled inside the trusted boundary.

## Observability

Log:

- Job IDs.
- State transitions.
- Runtime metrics.
- Resource usage.
- Parameter versions.

Do not log:

- Raw PHI.
- Raw genomic records.
- Direct identifiers.
- Private keys.
- Plaintext feature vectors.
- Decrypted outputs unless explicitly approved and protected.

## Performance

Benchmark encrypted workloads with realistic dimensions:

- Number of samples.
- Number of features or variants.
- Ciphertext expansion.
- Batch size.
- Multiplicative depth.
- Memory use.
- Latency and throughput.

