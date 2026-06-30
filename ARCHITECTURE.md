# Architecture

## System Intent

This system enables useful computation over sensitive genetics and healthcare data while reducing raw-data exposure. The architecture should make it possible to run selected analytics on encrypted feature vectors, clinical attributes, or genomic summaries without giving compute services access to plaintext inputs.

## Architectural Principles

- Keep raw data close to the data owner.
- Encrypt before data leaves a trusted boundary.
- Make trust boundaries explicit in diagrams, APIs, and specs.
- Separate research pipelines from clinical or production workflows.
- Prefer simple, auditable components over clever invisible machinery.
- Make encrypted and plaintext-equivalent execution paths testable against the same fixtures.

## High-Level Components

1. Client or Data Owner Environment
   - Ingests source records.
   - Validates and normalizes data.
   - Encodes features for encrypted computation.
   - Owns encryption keys unless a reviewed delegated-key design is approved.

2. HE Computation Service
   - Receives ciphertexts and public/evaluation keys.
   - Executes approved encrypted programs.
   - Returns ciphertext outputs.
   - Does not access plaintext source data.

3. Result Decryption And Interpretation
   - Decrypts results inside a trusted boundary.
   - Applies post-processing, confidence checks, and reporting.
   - Separates research output from clinical interpretation.

4. Audit And Governance Layer
   - Records job metadata, parameter versions, model versions, and approvals.
   - Avoids sensitive payload logging.
   - Supports reproducibility and compliance review.

## Data Flow

```mermaid
flowchart LR
    A["Data owner: genomic and clinical source data"] --> B["Validation and feature encoding"]
    B --> C["Encryption and key preparation"]
    C --> D["HE computation service"]
    D --> E["Encrypted result"]
    E --> F["Trusted decryption boundary"]
    F --> G["Research or clinical-facing report"]
    H["Audit metadata"] -.-> B
    H -.-> D
    H -.-> F
```

## Trust Boundaries

- Source data boundary: raw PHI/genomic data exists only where explicitly permitted.
- Encryption boundary: plaintext becomes ciphertext before external computation.
- Compute boundary: compute services operate on ciphertext and approved metadata.
- Decryption boundary: outputs are decrypted only in an authorized environment.
- Reporting boundary: interpreted results are labeled by intended use and reviewed risk.

## Cryptography Layer

Scheme selection must be documented per workload. The encryption method specs in `docs/encryption_method/` define the concrete library, encoding, key handling, and ciphertext metadata contracts.

Default library:

- TenSEAL for initial derived-vector workflows.

Expected patterns:

- CKKS for approximate polygenic risk scoring, similarity search, and aggregate analytics.
- BFV/BGV for exact count, set membership, or integer logic where precision matters.
- Bootstrapped Boolean-style FHE only for workflows that cannot be represented efficiently with packed arithmetic.

Every encrypted program should record:

- Scheme and library.
- Parameter set.
- Encoding strategy.
- Multiplicative depth.
- Precision target.
- Batching shape.
- Key material required.
- Expected ciphertext expansion.
- Benchmark envelope.

## Data Model Categories

- Identity metadata: direct identifiers and linkage keys. Avoid in core computation.
- Clinical features: labs, diagnoses, medications, outcomes, phenotype labels.
- Genomic features: variants, genotype encodings, PRS features, annotation vectors.
- Governance metadata: consent, study protocol, data use permissions, audit events.
- Computation artifacts: ciphertexts, public keys, evaluation keys, encrypted outputs.

## Deployment Stance

The default architecture should support local development with synthetic data and a path toward production isolation:

- Local dev: synthetic fixtures and deterministic test vectors.
- Research mode: controlled datasets, explicit approvals, strong audit trails.
- Production mode: formal key management, access controls, incident process, and compliance review.

## Open Decisions

- Primary HE library and language bindings.
- Supported first use case.
- Key ownership and rotation model.
- Whether encrypted computation is batch-only, interactive, or both.
- Whether any secure multi-party computation or trusted execution environment is in scope.
